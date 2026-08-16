# Timecode — versions publiées

Ce dépôt ne contient que les versions publiées de **Timecode** : l'installeur
Windows, l'exécutable seul, leurs signatures et leurs sommes de contrôle. Le
code source est ailleurs et n'est pas public.

**[→ Télécharger la dernière version](../../releases/latest)**

## Ce qu'il y a dans une version

| Fichier | À quoi il sert |
|---|---|
| `Timecode_<version>_x64-setup.exe` | l'installeur, pour une première installation |
| `Timecode_<version>_x64.exe` | l'exécutable seul, que l'application utilise pour se mettre à jour |
| `*.sig` | la signature de chacun — l'application refuse toute mise à jour qu'elle ne reconnaît pas |
| `SHA256SUMS.txt` | de quoi vérifier un téléchargement à la main |
| `latest.json` | ce que l'application lit pour savoir si elle est en retard |

## Vérifier un téléchargement soi-même

Dans PowerShell :

```
Get-FileHash Timecode_<version>_x64-setup.exe
```

La réponse doit correspondre à la ligne du fichier `SHA256SUMS.txt`.

## Ce que Windows va dire

**« Windows a protégé votre PC »**, au premier lancement, pour tout le monde.
Le binaire n'est pas signé par un certificat Authenticode — c'est dit ici plutôt
que laissé découvrir au moment de décider s'il faut faire confiance. *Informations
complémentaires* puis *Exécuter quand même*.

L'application, elle, vérifie une **signature** avant d'installer la moindre mise
à jour, et refuse tout fichier que la clé de ce dépôt n'a pas signé.
