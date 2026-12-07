# Captures d'écran

Les preuves du lab, par phase : infrastructure, Active Directory, attaques, détections, constats défensifs.

>  Les mots de passe en clair, hash NTLM et clés sensibles ont été censurés avant publication.

## Comment les organiser

| Phase | Exemples de fichiers |
|---|---|
| Infra | `lab_vmware_toutes_vm`, `opnsense_regle_firewall`, `wazuhdashboard` |
| Active Directory | `addomainuser`, `adsvc_sql`, `win01_domaine_joint` |
| Kerberoasting | `attaque_kerb_getuserspn_hash`, `john-hash-kerb`, `kerberoasting_detected_rule`, `kerberoast_remedier_pas_de_hash` |
| Mouvement latéral | `mouvement_lateral_systeme`, `mouvement_lateral_report_wazuh`, `defender_bloque_psexec_t1021` |
| Vol d'identifiants LSASS | `dump_sam_reussi`, `defender_detecte_hacktool_dumplsass_t1003`, `detection_lsass_live_92900_powershell`, `detection_lsass_forensic_grantedaccess_0x1010` |
| Detection engineering | `wazuh_regles_custom_localrules`, `mitre_id_hashdump`, `faux_positif_100003_detail_msmpeng_0x101000` |
