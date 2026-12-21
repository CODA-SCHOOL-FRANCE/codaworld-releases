# CodaWorld

Le jeu de l'école Coda où l'on programme son personnage : on écrit son comportement, et il se bat tout seul.

**[Télécharger la dernière version](https://github.com/CODA-SCHOOL-FRANCE/codaworld-releases/releases/latest)**

Il faut un compte de l'école pour jouer. Ce dépôt ne contient que les installateurs.

## Installer le jeu

| Votre système               | Le fichier à prendre |
| --------------------------- | -------------------- |
| Windows 10 ou 11            | `…_x64-setup.exe`    |
| macOS, puce Apple (M1 et +) | `…_aarch64.dmg`      |
| macOS, processeur Intel     | `…_x64.dmg`          |
| Ubuntu, Debian, Kali        | `…_amd64.deb`        |
| Arch, Manjaro et les autres | `…_amd64.AppImage`   |

Les autres fichiers servent aux mises à jour, que le jeu propose ensuite de lui-même à l'accueil.

**Windows** avertit à la première installation : « Informations complémentaires », puis « Exécuter quand même ».

**macOS** refuse la première ouverture. Glissez le jeu dans Applications, ouvrez-le une fois, puis allez dans Réglages Système, « Confidentialité et sécurité », et choisissez « Ouvrir quand même ».

**Ubuntu, Debian, Kali** : `sudo apt install ./CodaWorld_*_amd64.deb`, dans le dossier du téléchargement.

**Arch, Manjaro** : `chmod +x CodaWorld_*.AppImage`, puis lancez-le. S'il réclame FUSE : `sudo pacman -S fuse2`.
