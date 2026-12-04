# EduPlus — codes de retour de l'installateur

Document de référence pour le Microsoft Store (page **Packages**).

## Nature de l'installateur

- Nom : `EduPlus-Setup-1.0.0-x64.exe`
- Technologie : NSIS (Nullsoft Scriptable Install System), généré par electron-builder
- Installation **par utilisateur** (aucun droit administrateur requis)
- Dossier d'installation : `%LOCALAPPDATA%\Programs\EduPlus`
- Commutateur d'installation silencieuse : `/S`
- Aucun accès réseau pendant l'installation
- Aucun redémarrage demandé

## Correspondance utilisée dans Partner Center

Chaque scénario reçoit un code **unique**, car Partner Center refuse les
doublons. Les codes sont ceux de Windows lorsque la situation correspond à une
erreur système connue.

| Scénario | Code | Origine du code |
|---|---|---|
| Installation réussie | `0` | NSIS : succès |
| Installation annulée par l'utilisateur | `1` | NSIS : fenêtre fermée / annulation (mesuré) |
| L'application existe déjà | `183` | Windows `ERROR_ALREADY_EXISTS` |
| Installation déjà en cours | `1618` | Windows Installer `ERROR_INSTALL_ALREADY_RUNNING` |
| L'espace disque est plein | `112` | Windows `ERROR_DISK_FULL` |
| Redémarrage requis | `3010` | Windows `ERROR_SUCCESS_REBOOT_REQUIRED` |
| Échec du réseau | `53` | Windows `ERROR_BAD_NETPATH` |
| Package rejeté pendant l'installation | `2` | NSIS : erreur fatale / abandon du script |
| Divers échecs d'installation | `2` | NSIS : erreur fatale |

## Comportement réel mesuré

Ces codes ont été mesurés sur Windows 11 (build 10.0.26300), x64 :

```text
EduPlus-Setup-1.0.0-x64.exe /S   -> 0   (installation neuve)
EduPlus-Setup-1.0.0-x64.exe /S   -> 0   (réinstallation au-dessus de l'existante)
EduPlus-Setup-1.0.0-x64.exe      -> 1   (fenêtre fermée = annulation)
Uninstall EduPlus.exe /S         -> 0   (désinstallation)
```

L'installateur ne renvoie donc que `0`, `1` et `2` dans la pratique. Les codes
`112`, `183`, `1618`, `3010` et `53` servent à décrire à Microsoft les
situations d'échec standard, afin que le Store affiche le bon message.

## Remarques

- Une réinstallation au-dessus d'une version existante **réussit** (`0`) : elle
  sert de mise à jour.
- Une seconde instance du programme d'installation ne démarre pas ; Windows ne
  lance pas deux fois le même installateur.
- L'installation ne télécharge rien : un échec réseau ne peut pas survenir.
- Un blocage par SmartScreen ou AppLocker intervient avant le lancement de
  l'installateur ; s'il est interrompu, le code est `2`.
- Aucun redémarrage n'est jamais demandé (`3010` n'est pas renvoyé).
