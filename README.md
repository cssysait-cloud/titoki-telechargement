# Titoki : téléchargement

Ce dépôt ne contient que les fichiers à télécharger de Titoki pour Windows 10 et 11, avec leur empreinte SHA-256. Le code n'est pas ici.

- Le site : https://titoki-site.pages.dev
- Les versions : onglet « Releases ». La première bêta est la version 0.1.0.

## Vérifier un fichier

Dans PowerShell, compare l'empreinte affichée avec celle de la page de la version :

```powershell
Get-FileHash .\Titoki.exe -Algorithm SHA256
```
