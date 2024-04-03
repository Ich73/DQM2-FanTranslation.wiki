> [!IMPORTANT]
> Ces instructions vous montrent comment installer [Release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) sur Citra.

## Prérequis
Vous avez besoin:
  * une 3DS avec CFW (voir [Guide Hacks 3DS](https://3ds.hacks.guide/fr_FR/))
  * l'émulateur 3DS [Citra](https://citra-emu.org/)
  * les correctifs de la [Release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) que vous voulez installer
    * p. ex. [Patches-v1.0-FR.zip](https://github.com/Ich73/DQM2-FanTranslation/releases/latest/download/Patches-v1.0-FR.zip)
    * p. ex. [Patches-v1.1-FR.zip](https://github.com/Ich73/DQM2-FanTranslation/releases/latest/download/Patches-v1.1-FR.zip)
  * [Game Patcher](https://github.com/Ich73/GamePatcher/releases/latest)

## Configuration
> [!NOTE]
> La configuration n'est à faire qu'une seule fois. Une fois que c'est fait, vous pouvez passer à [Patching](#patching) pour mettre à jour le jeu.  

### Dumping
Tout d'abord, vous devez obtenir un fichier `.cia` _ou_ `.3ds` du jeu à partir de votre copie originale du jeu: [Dumping the Game (English)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#game-cia) _ou_ [Dumping the Game (3DS) (English)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#game-3ds).  
_Optional:_ Si vous avez installé la mise à jour officielle v1.1, vous pouvez également en extraire un `.cia`: [Dumping the Update (English)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#update-cia).

### Espace de travail
Créez un nouveau dossier et placez-y les éléments suivants:
  * Le fichier `.cia` _ou_ `.3ds` du jeu original
  * Les correctifs pour le jeu original (e.g. `Patches-v1.0-FR.zip`)
  * `GamePatcher.exe` à partir du fichier `Game Patcher` téléchargé précédemment

_Optionnel:_ Si vous disposez de la mise à jour officielle v1.1, placez les éléments suivants dans le dossier, en plus des fichiers ci-dessus:
  * Le fichier `.cia` de la mise à jour officielle
  * Les correctifs pour la mise à jour officielle (e.g. `Patches-v1.1-FR.zip`)

## Patching
Pour appliquer les correctifs téléchargés au(x) fichier(s) `.cia`/`.3ds` ciblés, procédez comme suit:
  * Exécutez `GamePatcher.exe`
  * Attendez que le processus soit terminé
  * Lorsqu'on vous demande de nettoyer, vous avez trois possibilités:
    * `n` pour conserver tous les dossiers et outils et ainsi accélérer l'exécution suivante
    * `y` pour supprimer tous les dossiers créés dans l'exécution courante
    * `all` pour supprimer tous les dossiers du répertoire courant ainsi que tous les outils téléchargés

## Installation
La dernière étape consiste à installer le(s) fichier(s) corrigé(s) sur Citra.
  * Exécutez `Citra`
  * _Pour la CIA:_ Choisissez "Fichier > Installer un fichier CIA..." et sélectionnez le fichier "cia" du jeu corrigé
  * _Optionnel:_ Choisissez "Fichier > Installer un fichier CIA..." et sélectionnez le fichier ".cia" de la mise à jour corrigée
  * _Pour la 3DS:_ Choisissez `Fichier > Charger un fichier...` et sélectionnez le fichier `.3ds` du jeu patché
    * _(méthode alternative):_ Mettez les fichiers `.3ds` dans un dossier puis dans citra, double-cliquez sur le `+` au centre ou sur `ajouter un répertoir de jeu` si vous avez déjà d'autres jeu et choississez le dossier contenant les fichiers.

Vous avez maintenant le jeu traduit installé sur Citra.
