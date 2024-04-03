> [!IMPORTANT]
> Ces instructions vous montrent comment installer [Release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) sur votre 3DS avec CFW.  
> Si vous voulez installer un Release sur Citra, lisez [Installation sur Citra (Release)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Installation-sur-Citra-(Release)).

## Prérequis
Vous avez besoin:
  * une 3DS avec CFW (voir [Guide Hacks 3DS](https://3ds.hacks.guide/fr_FR/))
    * y compris [FBI](https://github.com/Steveice10/FBI)
  * les correctifs de la [Release](https://github.com/Ich73/DQM2-FanTranslation/releases/latest) que vous voulez installer
    * p. ex. [Patches-v1.0-FR.zip](https://github.com/Ich73/DQM2-FanTranslation/releases/latest/download/Patches-v1.0-FR.zip)
    * p. ex. [Patches-v1.1-FR.zip](https://github.com/Ich73/DQM2-FanTranslation/releases/latest/download/Patches-v1.1-FR.zip)
  * [Game Patcher](https://github.com/Ich73/GamePatcher/releases/latest)

## Configuration
> [!NOTE]
> La configuration n'est à faire qu'une seule fois. Une fois que c'est fait, vous pouvez passer à [Patching](#patching) pour mettre à jour le jeu.  

### Dumping
Tout d'abord, vous devez obtenir un fichier `.cia` du jeu à partir de votre copie originale du jeu: [Dumping the Game (Ennglish)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#game-cia).  
_Optional:_ Si vous avez installé la mise à jour officielle v1.1, vous pouvez également en extraire un `.cia`: [Dumping the Update (English)](https://github.com/Ich73/DQM2-FanTranslation/wiki/Dumping#update-cia).

### Espace de travail
Créez un nouveau dossier et placez-y les éléments suivants:
  * Le fichier `.cia` du jeu original
  * Les correctifs pour le jeu original (e.g. `Patches-v1.0-FR.zip`)
  * `GamePatcher.exe` à partir du fichier `Game Patcher` téléchargé précédemment

_Optionnel:_ Si vous disposez de la mise à jour officielle v1.1, placez les éléments suivants dans le dossier, en plus des fichiers ci-dessus:
  * Le fichier `.cia` de la mise à jour officielle
  * Les correctifs pour la mise à jour officielle (e.g. `Patches-v1.1-FR.zip`)

## Patching
Pour appliquer les correctifs téléchargés au(x) fichier(s) `.cia` ciblés, procédez comme suit:
  * Exécutez `GamePatcher.exe`
  * Attendez que le processus soit terminé
  * Lorsqu'on vous demande de nettoyer, vous avez trois possibilités:
    * `n` pour conserver tous les dossiers et outils et ainsi accélérer l'exécution suivante
    * `y` pour supprimer tous les dossiers créés dans l'exécution courante
    * `all` pour supprimer tous les dossiers du répertoire courant ainsi que tous les outils téléchargés

## Installation
> [!WARNING]
> Pour éviter de perdre votre fichier de sauvegarde, je vous recommande de faire une copie de votre sauvegarde en utilisant [Checkpoint](https://github.com/FlagBrew/Checkpoint) avant d'installer le jeu.  

La dernière étape consiste à installer le ou les fichiers `.cia` corrigés sur votre 3DS.
  * Copiez le(s) fichier(s) `.cia` dans le dossier `/cias` sur la carte SD de votre 3DS
  * Démarrez la 3DS et lancez FBI
  * Naviguez jusqu'à `SD > cias`
  * Sélectionnez le fichier `.cia` patché du jeu original et appuyez sur `A`
    * Sélectionnez "Installer et supprimer le CIA" et appuyez sur "A" pour confirmer
    * Attendez que l'installation soit terminée
  * _Optionnel:_ Sélectionnez le fichier `.cia` corrigé de la mise à jour officielle et appuyez sur `A`.
    * Sélectionnez "Installer et supprimer le CIA" et appuyez sur "A" pour confirmer.
    * Attendez que l'installation soit terminée

Vous avez maintenant le jeu traduit installé sur votre 3DS.
