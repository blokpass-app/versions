# Registre public des versions de BlokPass

Chaque version de BlokPass est inscrite ici avant d'être proposée. L'application compare toute mise à
jour à ce registre et refuse celle qui n'y figure pas, même si elle porte notre signature.

- `registre.json` contient une ligne par version : système, numéro, date (secondes Unix), taille,
  empreinte SHA-256 et nom du fichier.
- Rien n'est effacé ni modifié. Une version fautive reçoit une seconde ligne, « retiree ».
- Le fichier est signé (ECDSA P-384 et ML-DSA-87), par une clé certifiée en SLH-DSA.

## Vérifier votre fichier d'installation

Windows, dans PowerShell : `Get-FileHash .\BlokPass_X.Y.Z_x64-setup.exe -Algorithm SHA256`

Linux : `sha256sum blokpass_X.Y.Z_amd64.deb`

L'empreinte obtenue doit figurer dans `registre.json`, sur la ligne de votre version.

## Ce que ce registre ne prouve pas

Il ne dit pas qu'une version est sans défaut. Il dit que tout le monde reçoit la même, et qu'une version
piégée pour une seule personne laisserait une trace ici.

Une ligne vous surprend, ou manque ? https://blokpass.com/.well-known/security.txt
