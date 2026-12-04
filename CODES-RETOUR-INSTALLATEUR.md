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

## Codes de retour

| Code | Signification | Scénario |
|------|---------------|----------|
| `0` | Installation réussie | Installation neuve **et** mise à jour au-dessus d'une version déjà installée |
| `1` | Installation annulée par l'utilisateur | Fermeture de la fenêtre ou clic sur « Annuler » |
| `2` | Erreur fatale d'installation | Échec de l'extraction, échec de la désinstallation de l'ancienne version, abandon du script |
| `3010` | Redémarrage requis | Jamais renvoyé par cet installateur (aucun redémarrage n'est demandé) |

### Codes spéciaux

| Code | Signification |
|------|---------------|
| `6710886` (`0x666666`) | Valeur interne NSIS renvoyée lorsqu'une élévation de privilèges est refusée. Ne concerne pas l'installation par utilisateur d'EduPlus. |

## Absence de codes spécifiques

L'installateur EduPlus ne comporte pas de code dédié pour les situations
suivantes, car elles ne peuvent pas survenir ou sont traitées par Windows
avant l'exécution de l'installateur :

- **L'application existe déjà** : l'installateur met à jour l'installation
  existante et renvoie `0`.
- **Installation déjà en cours** : une seconde instance ne s'exécute pas ;
  Windows ne lance pas deux fois le même programme d'installation.
- **Espace disque plein** : Windows interrompt l'extraction, l'installateur
  renvoie `2`.
- **Échec réseau** : aucun téléchargement n'est effectué, aucun code réseau
  n'existe.
- **Package rejeté par une stratégie de sécurité** : le blocage est effectué
  par Windows (SmartScreen, AppLocker) avant le lancement ; l'installateur
  renvoie `2` s'il est interrompu en cours d'exécution.

## Vérifications effectuées

Ces codes ont été mesurés sur Windows 11 (build 10.0.26300), x64 :

```text
EduPlus-Setup-1.0.0-x64.exe /S   -> 0   (installation neuve)
EduPlus-Setup-1.0.0-x64.exe /S   -> 0   (réinstallation au-dessus de l'existante)
EduPlus-Setup-1.0.0-x64.exe      -> 1   (fenêtre fermée = annulation)
Uninstall EduPlus.exe /S         -> 0   (désinstallation)
```
