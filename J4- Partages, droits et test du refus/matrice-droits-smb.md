# Matrice des droits NTFS et partage - Sonagri

## Principe

- Niveau partage (SMB) : Tout le monde, Contrôle total.
- Niveau NTFS : droits fins par groupe, héritage coupé.
- Droit effectif : le plus restrictif des deux, donc celui du NTFS.

## Matrice

| Dossier | Partage | Permission de partage | Groupe | Droit NTFS | Système et Administrateurs | Héritage | Testé le / résultat |
|---|---|---|---|---|---|---|---|
| C:\Partages\Public | Public$ | Tout le monde : Contrôle total | Utilisateurs du domaine | Modification | Contrôle total | Coupé | 17/12/2026 : droits vérifiés avec Get-Acl. Test d'accès non réalisé |
| C:\Partages\Compta | Compta$ | Tout le monde : Contrôle total | GS_Comptabilite | Modification | Contrôle total | Coupé | 17/12/2026 : droits vérifiés avec Get-Acl. Test d'accès non réalisé |
| C:\Partages\Qualite | Qualite$ | Tout le monde : Contrôle total | GS_Qualite | Modification | Contrôle total | Coupé | 17/12/2026 : l.kpadonou (membre) lit et écrit, OK. t.refus (hors groupe) : accès refusé, OK |
| C:\Partages\Direction | Direction$ | Tout le monde : Contrôle total | GS_Direction | Modification | Contrôle total | Coupé | 17/12/2026 : droits vérifiés avec Get-Acl. Test d'accès non réalisé |

## Preuves

- Droits NTFS : captures droits-ntfs.png et heritage-coupe.png
- Autorisation : capture test-autorisation.png
- Refus : capture test-refus.png
- Lecteur Q: : à faire