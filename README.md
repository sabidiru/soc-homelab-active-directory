# Lab SOC — Détection d'attaques sur Active Directory

Projet perso que j'ai monté pour apprendre le côté défensif (SOC / détection) de façon concrète, pas juste en théorie. L'idée de départ était simple : monter un petit réseau d'entreprise, jouer de vraies attaques dessus depuis une machine attaquante, et regarder ce que mon SIEM arrive (ou pas) à détecter. Puis améliorer les détections quand elles ne marchent pas.

Tout tourne sur mon PC portable, avec VMware, en machines virtuelles imbriquées. Pas de serveur, pas de cloud : juste une contrainte matérielle que j'ai assumée.

---

## Pourquoi ce projet

Je voulais apprendre la cybersécurité défensive en profondeur, en pratiquant moi-même la chaîne complète d'un incident : monter l'infra → se faire attaquer → détecter → analyser → corriger. Lancer un outil d'attaque, beaucoup savent le faire. Comprendre pourquoi une détection se déclenche (ou pas), et la corriger, c'est ça le vrai boulot d'un analyste SOC — et c'est ce que j'ai voulu creuser.

---

## Architecture

```mermaid
graph TD
    Host["PC Hôte / Admin"]
    FW["SDR-FW01<br/>OPNsense"]
    Host --- FW

    subgraph ENT["LAN-ENTREPRISE — 10.10.10.0/24"]
        DC["SDR-DC01<br/>Windows Server 2022<br/>AD DS — sabino.lab"]
        WS["SDR-WIN01<br/>Windows 11<br/>Poste employé"]
    end

    subgraph SRV["LAN-SERVEURS — 10.10.20.0/24 (SOC isolé)"]
        SOC["SDR-SOC01<br/>Wazuh 4.14"]
    end

    subgraph ATK["LAN-ATTAQUANT — 10.10.99.0/24"]
        KALI["SDR-KALI"]
    end

    FW --- ENT
    FW --- SRV
    FW --- ATK
    DC -. "agent + Sysmon" .-> SOC
    WS -. "agent + Sysmon" .-> SOC
```

Quatre zones derrière OPNsense, politique **deny-all** par défaut. J'ai volontairement **isolé le SOC** dans sa propre zone : si un attaquant compromet un poste, il ne doit pas pouvoir atteindre le collecteur de logs.

---

## Les choix que j'ai faits (et pourquoi)

- **VMware Workstation** plutôt que VirtualBox : la virtualisation imbriquée et les snapshots sont plus stables, et Workstation Pro est devenu gratuit pour un usage perso.
- **OPNsense** plutôt que pfSense : interface plus claire pour moi, à jour, et ça fait très bien le job pour segmenter 4 zones.
- **Wazuh** comme SIEM : open-source, gratuit, agents Windows + intégration Sysmon, et surtout le **mapping MITRE ATT&CK** intégré, ce qui colle à ma façon de raisonner.
- Un compte de service volontairement vulnérable (`svc-sql` avec un SPN) : c'est le point d'entrée réaliste pour le Kerberoasting.
- **SOC isolé** : voir l'architecture — c'est un réflexe de défense que je voulais mettre en pratique, pas juste connaître.

---

## Ce que j'ai fait, étape par étape

1. **Infra & réseau** — OPNsense, 4 zones, DHCP, DNS, deny-all, SOC isolé.
2. **Active Directory** — domaine `sabino.lab`, OU, utilisateurs, un compte de service exploitable.
3. **SOC** — Wazuh (indexer / manager / dashboard), agents + Sysmon sur les endpoints.
4. **Attaques → détection → remédiation**, depuis Kali :
   - **Kerberoasting** (`T1558.003`)
   - **Mouvement latéral** via psexec (`T1021.002`)
   - **Vol d'identifiants LSASS** (`T1003.001`)

---

## Detection engineering

J'ai écrit mes règles Wazuh (voir [`rules/local_rules.xml`](rules/local_rules.xml)) plutôt que de me contenter des règles natives :

- **`100002`** — Kerberoasting : TGS en RC4 (`0x17`) pour un SPN non-machine.
- **`100003`** — accès en lecture mémoire à LSASS.

Et c'est là que j'ai le plus appris. Ma règle `100003` se déclenchait sur… **l'antivirus lui-même** (`MsMpEng.exe`). En creusant, j'ai compris : mon motif `0x1010` n'était pas ancré, donc il correspondait aussi à `0x101000` (l'accès légitime de Defender). Je l'ai corrigé avec un ancrage `^...$` + une liste blanche de processus système. Classique, mais je ne l'aurais pas vu sans tester pour de vrai.

Autre moment marquant : quand j'ai voulu dumper LSASS, ça échouait même avec l'antivirus coupé. Ma première hypothèse était « c'est la règle ASR de Defender ». En allant chercher la preuve dans les logs, j'ai découvert que c'était en fait **LSA Protection (PPL)** qui bloquait au niveau de l'OS. J'avais tort sur la cause, et c'est en vérifiant que je l'ai corrigé. La leçon que je retiens : **ne pas conclure sans la trace**.

---

## Difficultés rencontrées (il y en a eu)

- L'install d'OPNsense ratée parce que j'avais retiré l'ISO trop tôt.
- Wazuh qui plantait à l'install faute de RAM (il a fallu lui en donner plus le temps du setup).
- Sysmon qui ne loggait pas l'Event 10… parce que l'activation d'un nouveau type d'événement demande un reboot (le callback noyau ne se charge pas à chaud).
- Un faux positif qui m'a bien occupé, et qui m'a appris à ne pas faire confiance à une règle tant qu'on ne l'a pas vraiment éprouvée.

---

## Ce que j'ai appris

- La différence concrète entre « détecté » et « bloqué » — ce ne sont pas les mêmes couches.
- Que SAM/registre et **LSASS/mémoire** sont deux techniques de dump distinctes, bloquées par des contrôles différents.
- L'importance du tuning : une règle qui crie tout le temps, c'est une règle qu'on finit par ignorer.
- La défense en profondeur vue de l'intérieur : OS (PPL) + EDR (Defender) + SIEM (Wazuh), chacune rattrape ce que l'autre laisse passer.

---

## Structure du dépôt

```
soc-homelab-active-directory/
├── README.md
├── docs/
│   └── rapport-detaille.pdf     # le rapport complet (choix, analyses, limites)
├── rules/
│   └── local_rules.xml          # mes règles Wazuh custom
├── config/
│   └── sysmon-processaccess-lsass.xml
└── screenshots/                 # preuves (secrets caviardés)
```

---

## Limites & suite

Honnêtement, le projet n'est pas « fini » — un lab ne l'est jamais. Ce que je compte faire ensuite :
- vérifier/finaliser la règle `100003` (la brancher sur la règle native `92900` si besoin) ;
- passer les comptes de service en **gMSA** et activer la **signature SMB** ;
- ajouter AS-REP Roasting et une cartographie BloodHound ;
- enchaîner sur un **assistant SOC basé IA** (projet suivant) qui s'appuiera sur ce lab.

---

## Une note honnête

J'ai utilisé une IA surtout pour mettre mon rapport en ordre : organisation, relecture, mise au propre de mes notes. Le lab, les attaques, les analyses et les décisions techniques sont les miens — c'est moi qui ai cliqué, cassé, cherché et corrigé.

---

## Avertissement

Environnement de laboratoire **isolé**, à but pédagogique et défensif. Aucun identifiant, mot de passe ou secret réel n'est présent dans ce dépôt (les captures sont censurées). Les techniques offensives servent uniquement à **valider les détections**.

---

*Di Ruggiero Sabino — projet personnel réalisé pour apprendre la cybersécurité défensive en profondeur.*
