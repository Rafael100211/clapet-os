# CLAPET-OS : le téléphone à clapet des années 2000 sur ta NumWorks

**CLAPET-OS remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par l'écran d'un téléphone à clapet des années 2000** :
barre d'état avec le réseau et l'enveloppe des SMS, grosse horloge sur le
fond d'écran, touches de fonction « Menu » et « Messages », et un menu de
neuf icônes brillantes.

![Aperçu de CLAPET-OS](docs/accueil.png)

<p align="center"><img src="docs/clapet.gif" alt="Le téléphone s'allume" width="480"></p>

> Au démarrage, le logo CLAPET apparaît, le téléphone cherche le réseau
> (les barres se remplissent)… et l'écran de veille s'affiche avec
> « 1 nouveau message ».

## Ce que fait CLAPET-OS

### L'écran de veille

L'heure en très grand, l'opérateur « NUM MOBILE », le fond d'écran et la
notification du nouveau message. OK (ou une flèche) ouvre le menu.

### Le menu

- **Une grille de 3 x 3 icônes** : les applis, puis **tes jeux `.nwa`** sur
  la page suivante.
- L'icône choisie **rebondit** dans sa case, et son nom s'affiche dans la
  barre de titre.
- **OK** : « Chargement... » avec la barre de petits carrés, puis l'appli
  s'ouvre.

<p align="center"><img src="docs/menu.gif" alt="Le menu de CLAPET-OS" width="480"></p>

### Les messages (touche 1)

La boîte de réception : Maman (« T ou ? Rentre manger »), le prof de maths
(le DM est pour lundi), Lucas qui veut la réponse du 3b, l'opérateur et son
forfait « illimité (100 SMS) »… et un message d'un inconnu écrit en binaire.

### Le fond d'écran (touche 2)

Coucher de soleil, Océan (les vagues bougent), Prairie ou Espace (les
étoiles scintillent). La couleur des barres de titre suit le fond.

### L'heure (touche 3)

Règle l'horloge : ▲ ▼ pour les heures, ◀ ▶ pour les minutes.

## Images

| | | |
| --- | --- | --- |
| ![Logo](docs/logo.png) | ![Recherche du réseau](docs/reseau.png) | ![Menu](docs/menu.png) |
| ![Sélection](docs/selection.png) | ![Jeux](docs/jeux.png) | ![Chargement](docs/ouverture.png) |
| ![Messages](docs/messages.png) | ![SMS de Maman](docs/sms_maman.png) | ![SMS du prof](docs/sms_prof.png) |
| ![SMS en binaire](docs/sms_binaire.png) | ![Océan](docs/fond_ocean.png) | ![Prairie](docs/fond_prairie.png) |
| ![Espace](docs/accueil_espace.png) | ![Régler l'heure](docs/heure.png) | ![Message lu](docs/accueil_lu.png) |

## Touches

| Touche | Action |
| --- | --- |
| OK ou EXE | ouvrir le menu, puis ouvrir l'appli choisie |
| Flèches | se déplacer dans le menu (▲ ▼ changent aussi de page) |
| 1 | les messages (▲ ▼ pour choisir, OK pour lire, OK pour le suivant) |
| 2 | le fond d'écran (◀ ▶) |
| 3 | régler l'heure |
| Retour | revenir en arrière (jusqu'à l'écran de veille) |

## Installation

### 1. Obtenir CLAPET-OS

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. CLAPET-OS ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/clapet-os-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new
   repository**, coche **Private** (obligatoire : la compilation refuse de
   tourner dans un dépôt public, pour que le firmware ne soit pas
   téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Chaque jeu apparaît sur
   l'accueil.
3. Dans ta copie : onglet **Actions** > **Build CLAPET-OS** > **Run
   workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page
   de la compilation, télécharge **CLAPET-OS-Mac** ou **CLAPET-OS-Windows**
   et décompresse-le (deux fois pour la version Mac : GitHub met le zip dans
   un zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/clapet-os.git && cd clapet-os
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`,
applique le patch, compile, prépare les jeux de `games/` et remplit le
dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer CLAPET-OS.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8793).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **CLAPET-OS-Windows** (clic droit > *Extraire tout*).
2. Double-clique sur **`Installer CLAPET-OS.exe`** (si SmartScreen
   s'affiche : *Informations complémentaires* > *Exécuter quand même*).
   Laisse la fenêtre noire ouverte, ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer CLAPET-OS**.

Seul le **slot B** est écrit : le système officiel (slot A) n'est jamais
modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, logiciel
  officiel **26.4.1** dans le slot A. L'installateur choisit tout seul le
  firmware du modèle branché.
- **Un seul système dans le slot B** : CLAPET-OS remplace TEL AVIV OS, AERO-OS,
  PS5-OS… (et inversement). Les installateurs peuvent tourner en même temps
  (CLAPET-OS utilise le port 8793).
- **L'heure** : la NumWorks n'a pas d'horloge qui tourne quand elle est éteinte ; règle l'heure avec la touche 3 après chaque redémarrage. Les SMS sont faux et rien n'est envoyé.
- **Mode examen** : les jeux sont refusés, et Python, Éléments ou Équations
  suivent les règles de l'examen comme d'habitude.
- **Accents** : la police de la NumWorks n'a pas de lettres accentuées ; les
  textes s'affichent sans accents.
- **Home et On/Off** : le correctif du plantage Home / On-Off de Windows-OS
  est repris. Home ramène toujours à l'accueil.
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans un dépôt public.

## Comment c'est fait

| Fichier (dans le patch) | Rôle |
| --- | --- |
| `apps/home/ds/shell.cpp` | tout le téléphone : démarrage et réseau, écran de veille, menu à icônes qui rebondissent, messages, fonds d'écran, réglage de l'heure, chargement |
| `apps/home/ds/base.inc` | la liste des applis et des jeux, l'horloge, les petits outils communs |
| `apps/home/ds/gfx.cpp` | rendu par bandes en RAM (repris de mes autres systèmes), images avec transparence, texte, formes arrondies, traits antialiasés |
| `apps/home/ds/gen_icons.py` + `iconlib.py` | dessine les icônes brillantes des applis dans `ds_icons.h` |
| `apps/home/controller.cpp` | relie l'accueil à Escher et dessine les animations directement à l'écran |
| `escher/include/escher/palette.h`, `theme/light_theme.h` | la couleur de toute la calculatrice |
| `escher/src/run_loop.cpp` | animations : l'appli d'accueil peut demander une image toutes les 40 ms |
| `scripts/photos.py` | transforme la séance photo du simulateur (`DS_SHOTS=dossier`) en PNG et GIF |

## Licence

Le code de CLAPET-OS est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
Les icônes, les logos et les images sont des dessins originaux. CLAPET-OS est un projet de fan non officiel, sans lien avec NumWorks ni avec aucun fabricant de téléphones.
