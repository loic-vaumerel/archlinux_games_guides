# Installation initiale
- Installez FF7 (la version Steam de 2013) et lancez-le une fois avec Steam, puis quittez.
- Le jeu doit être en Anglais (pour 7th Heaven) : dans Steam, clic droit sur FINAL FANASY VII (2013), puis Properties, dans General, Language = English

# Installez 7th Heaven (lanceur mods)
- Télécharger 7thDeck (<> Code > Download Zip) : https://github.com/dotaxis/7thDeck
- Décompresser le Zip
- Lancer install.sh
- Lancez ensuite 7th Heaven depuis Steam, et non le jeu lui-même.

# Dans 7th Heaven
- Installez les 7 plugins [Tsunamods] SYW Unified ... de Satsuki
- Settings > General Settings, changer FF7 Exe : Z:/mnt/linuxapp/SteamLibrary/steamapps/common/FINAL FANTASY VII/ff7.exe
- Settings > Language = English
- Settings > Game Driver
    - Graphics
        - Graphic API = Vulkna
        - Resolution = max
        - Window Mode = Fullscreen
        - Antialiasing = 4x MSAA
        - Vertical Uncrop = On
        - Anisotropic Filtering = On
        - Vertical Sync = On
        - Advanced Lighting = Off
        - NTJC-J Gamut Mode = Off
        - Auto-size Field TextBox = Off

# Installez Neo Midgar (traduction Fr)
- Telecharger et décompresser le fichier https://ff7.fr/neo-midgar/download/Neo-Midgar.zip
- $root : pacman -Sy binutils upx
- $user :
    - cd "/mnt/linuxapp/SteamLibrary/steamapps/common/FINAL FANTASY VII"
    - cp -a data data.backup-en
    - upx -d Neo-Midgar.exe -o Neo-Midgar-unpacked.exe
    - WINEPREFIX=~/.wine-neomidgar wine Neo-Midgar-unpacked.exe
        - Version PC
        - Choisir le dossier du jeu : Z:\mnt\linuxapp\SteamLibrary\steamapps\common\FINAL FANTASY VII

# Lancer le jeu depuis 7th Heaven
