# XCloud DZ

[English](README.md) · Français · [العربية](README.ar.md)

Client **non officiel** d'**Xbox Cloud Gaming** pour la **Xbox 360**, avec une interface
inspirée de la Xbox Series X|S.

> **Non affilié à Microsoft.** Xbox, Xbox 360 et Xbox Cloud Gaming sont des marques de
> Microsoft. Cette application n'inclut aucun élément, logo ou image de jeu Microsoft.

| | |
|---|---|
| Version | v1.2 - 2026-12-21 |
| Title ID | `0x5843445A` |
| Plateforme | Xbox 360 (XEX) sur console acceptant les XEX non signés (RGH/JTAG) ou devkit |
| Langues | English, Français, العربية (RTL) |
| Licence | GPL-3.0 |

## Prérequis

- Xbox 360 avec une manette, sur un réseau avec accès Internet.
- Un compte Xbox Cloud Gaming.
- Un lanceur (Aurora, FreeStyle Dash, gestionnaire de fichiers...) ou un devkit pour
  démarrer le XEX.

## Installation

1. Copiez `default.xex` dans un dossier de la console (ou sur une clé USB).
2. Lancez-le depuis votre lanceur.
3. Connectez-vous avec votre compte Xbox : ouvrez `https://www.microsoft.com/link` sur
   un téléphone ou un PC, saisissez le code affiché, approuvez, puis appuyez sur **A**.
4. Choisissez un jeu sur l'accueil et appuyez sur **A** pour lancer le streaming.

## Fonctionnalités

**Accueil**
- Lignes : jeux récents, favoris, free-to-play et tous les jeux A-Z.
- Fond « hero » 16:9 avec l'illustration du jeu sélectionné (téléchargée au moment de
  l'exécution depuis le service d'images Microsoft et mise en cache sur la console).
- Barre supérieure avec l'icône de l'application, le nom du compte, le Gamerscore et
  l'heure.
- LB/RB changent Jeux/Paramètres ; **Y** recherche ; **START** options.

**Recherche**
- Clavier à l'écran (A-Z, 0-9, Space, Del, Clear) avec filtrage en direct.
- Lancer le jeu sélectionné ou l'ajouter aux favoris.

**Paramètres**
- **Streaming** : débit Auto / 1-10 Mbps, 30 ou 60 fps, demande 720p ou 1080p, threads du
  décodeur, deblocking, test de connexion, région du serveur.
- **Réseau et serveurs** : liste des régions avec latence TCP mesurée et « mesurer à
  nouveau », plus **Région personnalisée** : saisissez un code de région (`weu`, `brs`,
  `fra`...) ou un hôte complet `*.core.gssv-play-prod.xboxlive.com`, avec ou sans
  connexion. Enregistrée et appliquée à la prochaine connexion.
- **Contrôles** : remapper A/B/X/Y (menus et jeux), réinitialiser la disposition.
- **Affichage** : fond hero (illustration / captures / couleur unie), réduire les
  animations, HUD de stats, thème (Xbox vert / Midnight / contraste élevé), marge d'écran
  0-8 % pour les téléviseurs qui coupent les bords.
- **Audio** : sons de navigation.
- **Langue** : anglais, français, arabe (de droite à gauche avec liaison des lettres).
- **Compte** : profil, Gamerscore, état, connexion au démarrage, PIN de connexion
  (définir / changer / supprimer), changer de compte, se déconnecter, effacer l'historique.
- **Diagnostics** : mesures de connexion, compteurs et export local `DIAG.TXT`.
- **À propos** : version et contacts Telegram du développeur.

**Pendant une partie**
- **BACK** ouvre le menu en jeu : Reprendre, Quitter la session, Paramètres.
- **BACK+START** arrête directement le flux.
- **B** annule une tentative de connexion avant le début du flux.
- HUD de stats optionnel : temps d'image, fps, débit/latence/pertes vidéo et compteurs audio.

## Commandes

| Où | Boutons |
|---|---|
| Menus | D-pad / stick gauche, **A** sélectionner, **B** retour, **LB/RB** onglets, **START** menu |
| Connexion | **A** se connecter avec le compte enregistré, **Y** nouveau code, **B** annuler |
| Pavé PIN | Haut/Bas changer, Gauche/Droite déplacer, **A** valider, **B** annuler |
| En jeu | **BACK** menu, **BACK+START** arrêter, **B** annuler pendant la connexion |

## Stockage et confidentialité

- Les réglages et données sont dans le dossier privé `hdd:\XCDZ\` (retour à `game:\` si
  le disque n'est pas inscriptible). Les anciennes copies du dossier de l'application
  sont migrées puis supprimées.
- `TOKEN.TXT` (jeton de connexion) et `SEED.BIN` sont chiffrés en AES-256-GCM quand un PIN
  est défini ; seul un sel et un vérificateur sont stockés. Le PIN n'est jamais écrit.
- Aucune télémétrie, mise à jour automatique ou proxy. Les diagnostics restent locaux.
- La liste des régions vient de la réponse de Microsoft pour votre propre compte.

## Dépannage

- **La carte de connexion dit que le compte n'a pas de profil Xbox** : ce compte Microsoft
  n'a jamais servi sur Xbox. Ouvrez `xbox.com` sur un téléphone ou un PC, connectez-vous
  avec ce compte et créez un Gamertag, puis appuyez sur **A** (ou **Y** pour un autre
  compte).
- **L'image est brouillée ou se fige dans une scène lourde** : le flux a perdu des images
  et l'application garde la dernière bonne image jusqu'à une keyframe propre ; elle se
  rétablit seule. Un débit plus bas (Paramètres > Streaming) ou une région plus proche
  aide sur une connexion faible.
- **Une région personnalisée n'affiche aucun jeu** : elle est peut-être injoignable.
  Remettez Région sur Auto dans Paramètres > Réseau et serveurs (le catalogue revient à la
  région annoncée, la session utilise celle choisie).

## Limites

- L'interface est rendue en 1280x720 ; demander un flux 1080p reste une demande.
- La qualité et la latence dépendent du service et de votre connexion.
- Certaines lignes internes peuvent rester en anglais ou en portugais.
- Homebrew uniquement : l'application n'est pas signée par Microsoft et nécessite une
  console acceptant le code non signé.

## Crédits

- Développeur : **DUMA Studio** - Telegram [@Adeem_Dev1](https://t.me/Adeem_Dev1),
  chaîne [DUMAX360](https://t.me/DUMAX360).
- Composants open source : mbedTLS (Apache-2.0), Opus (BSD-3), FFmpeg de XBMC-360
  (LGPL-2.1), cJSON (MIT), polices Inter et Noto Sans Arabic (OFL-1.1), et la lignée
  GPL-3.0 du client xCloud. Voir `THIRD_PARTY`.

## Licence

GPL-3.0 - voir `LICENSE`. Aucune garantie.
