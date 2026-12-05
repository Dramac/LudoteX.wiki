# Module Rangement

Ce module aide à savoir **où ranger chaque boîte**, à l'événement comme au
local de l'association hors événement. Il s'adresse aux bénévoles (qui
équipent les boîtes et consultent l'emplacement au retour d'un prêt) et au
bureau (qui règle le contexte et gère la liste des emplacements).

> Ce module ne touche **jamais** à la logique de prêt : renseigner ou non un
> emplacement n'a aucun effet sur le fait qu'une boîte soit disponible ou
> sortie.

Les deux contextes possibles, et ce qui les distingue :

```mermaid
flowchart LR
    R{"Contexte actif<br/>un seul réglage,<br/>pour tout le monde"}
    R -->|"ÉVÉNEMENT"| EV["Texte libre par boîte<br/>Ex. : Table 4, Stand B<br/>Change à chaque édition"]
    R -->|"LOCAL"| LO["Choix dans une liste<br/>d'emplacements fixes<br/>Ex. : Étagère 2 — bac C<br/>Stable toute l'année"]
    EV --> N["Les deux valeurs sont conservées<br/>en parallèle : changer de contexte<br/>n'efface jamais l'autre"]
    LO --> N
```

## En bref

- Un seul **réglage de contexte**, commun à toute l'application : soit
  **Événement** (texte libre), soit **Local** (liste d'emplacements gérée en
  admin). Le mode Local sert hors festival, pour le rangement à l'année.
- Le geste principal pour équiper plusieurs centaines de boîtes est le **mode rangement au
  scanner** : on choisit un emplacement une fois, puis chaque scan range la
  boîte suivante.
- Au retour d'un prêt, l'emplacement à ranger s'affiche automatiquement, en
  plus du numéro de pochette.
- La visibilité de l'emplacement sur le catalogue public est réglable
  (personne, bénévoles, ou tout le monde).
- Aucune donnée personnelle n'est concernée : un nom d'étagère n'en est pas
  une.

## Régler le contexte actif

![Écran Rangement : le contexte actif et la liste des emplacements](images/module-rangement-admin-contextes.png)

Depuis `/admin` → **Rangement**, un administrateur bascule le contexte entre
**Événement** et **Local**. Ce réglage est unique pour toute l'application :
il détermine lequel des deux emplacements les écrans lisent et modifient à
un instant donné. Passer d'un contexte à l'autre **ne fait disparaître
aucune donnée** : les deux valeurs restent enregistrées en parallèle sur
chaque boîte.

En pratique : contexte **Événement** pendant le festival (une nouvelle
salle chaque année, donc du texte libre), contexte **Local** le reste de
l'année (des emplacements fixes, choisis dans une liste).

## Ranger une boîte au scanner (mode rangement)

Sur `/scanner`, un bouton **« 🗄️ Activer le mode rangement »** déplie un
petit formulaire : un champ texte libre en contexte Événement, ou un menu
déroulant des emplacements actifs en contexte Local. Une fois validé :

1. Un **bandeau bleu** apparaît en haut de **toutes** les pages, tant que le
   mode reste actif : « 🗄️ Mode rangement — *emplacement choisi* », avec un
   bouton **Quitter**. Pour **changer** d'emplacement sans quitter le mode,
   ouvrir **Scanner** : le cadre « Rangement en cours vers … » porte un
   repli **Changer d'emplacement**.
2. Chaque scan range la boîte suivante à l'emplacement choisi, au lieu
   d'ouvrir l'écran de prêt — confirmation affichée, caméra prête pour la
   suivante.
3. La **saisie manuelle de secours** (si le QR est illisible) range aussi la
   boîte au lieu d'enregistrer un prêt, tant que le mode est actif. Le bouton
   y devient **Ranger cette boîte**. Elle tolère les mêmes écarts de frappe
   qu'ailleurs — zéros du début, majuscules — et propose la même bascule vers
   le clavier complet pour les codes à lettre.

Pour sortir du mode et reprendre le scan normal (prêts/retours) : le bouton
**Quitter** du bandeau, accessible depuis n'importe quelle page.

Un seul mode à la fois : activer le mode rangement arrête une **préparation de
la sortie des boîtes** en cours, et **Préparer** arrête le mode rangement (voir
[Sortir les boîtes avant la séance](Module-Tournois#sortir-les-boîtes-avant-la-séance)).

### Pendant un rendez-vous hors événement

Pendant un rendez-vous en cours (voir [Module Rendez-vous](Module-Rendez-vous)),
le mode rangement range au **local**, même si le contexte actif est
Événement : le menu propose les emplacements du local, ceux du rendez-vous
en tête (« Ce rendez-vous »), par exemple « Armoire du bar ».

Si le mode avait été activé avant le rendez-vous (avec un texte libre), ou
pendant le rendez-vous puis gardé après, le bandeau dit **Mode rangement en
pause** et rien n'est rangé : **choisir un emplacement**, ou **Quitter**.

## Au retour d'un prêt

Quand un jeu est rendu, un second bloc **« 🗄️ Où ranger le jeu »** apparaît
sous le numéro de pochette, avec l'emplacement du contexte actif — sans
rien à faire de spécial. Si aucun emplacement n'est renseigné pour cette
boîte, rien ne s'affiche (pas de mention « non renseigné »). Ce même bloc
apparaît aussi à l'issue d'un **transfert de pochette** (voir
[Module Prêt](Module-Pret)) : il porte alors sur la boîte **rendue**, pas
sur celle nouvellement prêtée.

## Équiper ou réaffecter plusieurs boîtes d'un coup

La page **« Ranger les jeux »** (`/admin/rangement/ranger`) liste les jeux
du catalogue (un jeu = une ligne, ex. « Catan — 3 boîtes »), avec les mêmes
filtres que le catalogue public (nom, catégorie, âge, joueurs). La catégorie
se choisit ici dans un menu, une seule à la fois : la liste garde les jeux
qui la portent, parmi d'autres (« Cartes » trouve aussi les jeux « Cartes,
Ambiance »). Un bandeau
en tête rappelle le **contexte actif**. Par défaut, seuls les jeux pas
encore rangés apparaissent ; un interrupteur permet d'afficher aussi ceux
déjà rangés.

Pour choisir des jeux, cochez-les un par un : sur un ordinateur, la case ou
le nom du jeu ; sur un téléphone, chaque jeu est une carte, et toucher la
carte entière coche sa case (elle se colore). **Tout cocher (page)** et
**Tout décocher** agissent sur la page affichée ; le compteur dit combien de
jeux sont cochés. Les pages suivantes s'ouvrent par **Suivant →**, et
**← Retour au rangement**, en bas, ramène à la page **Rangement**.

Après avoir saisi un emplacement, deux boutons permettent de l'appliquer :
**« Appliquer à X jeux »** (tout le résultat filtré, même sur plusieurs
pages) ou **« Appliquer aux jeux cochés »** (seulement la sélection de la
page). Par défaut, l'opération **écrase** les emplacements déjà saisis (le
bouton l'annonce toujours en toutes lettres) ; une case **« ne pas écraser
les emplacements déjà saisis »** permet de ne combler que les trous. Un
emplacement laissé vide est refusé en lot — pour retirer un emplacement
d'une boîte précise, il faut passer par sa fiche (voir plus bas).

## Corriger une boîte précise

Depuis la fiche admin d'un jeu, chaque exemplaire a ses deux champs
d'emplacement (Événement et Local), modifiables indépendamment à tout
moment — y compris pour retirer un emplacement (menu « — aucun — » en
contexte Local).

## Visibilité sur le catalogue public

Un réglage à trois niveaux (`/admin` → **Rangement**) décide qui voit
l'emplacement sur le catalogue et la fiche publique d'un jeu : **tous les
visiteurs**, **bénévoles uniquement** (réglage par défaut) ou
**administrateurs uniquement**. Ce réglage ne concerne que ces deux écrans
publics : l'écran de retour bénévole, lui, affiche toujours l'emplacement,
quel que soit ce réglage.

## Gérer la liste des emplacements locaux

Toujours depuis `/admin` → **Rangement**, cartes **Ajouter un emplacement**
et **Emplacements locaux** : ajouter un emplacement, le renommer (répercuté
automatiquement sur toutes les boîtes qui le pointent), le réordonner avec
▲ ▼, l'**archiver** (il disparaît des menus de saisie mais les boîtes qui le
pointent gardent leur valeur, marquée « archivé », et peuvent être
réaffectées), ou le **supprimer définitivement** — proposé uniquement si
plus aucune boîte ne le pointe, et refusé s'il porte encore un lieu de
rendez-vous ou une valise. Renommer, archiver et supprimer passent par
**Modifier** sur la ligne ; la suppression demande de cocher une case sur
une page de confirmation. Le détail est dans le guide administrateur,
[Les listes réglables](Guide-Admin#les-listes-réglables).

## Import et export CSV

Les colonnes d'emplacement (Événement et Local) font partie de l'export du
catalogue et peuvent être remplies dans le fichier avant réimport :

- une **case laissée vide n'efface jamais** un emplacement déjà enregistré ;
- un nom d'emplacement local qui n'existe pas encore dans la liste est
  **créé automatiquement**, et le compte-rendu de l'import le signale.

## Si ça ne marche pas

- **Le bandeau du mode rangement reste affiché alors que je veux prêter** :
  appuyer sur **Quitter** dans le bandeau, depuis n'importe quelle page.
- **« Mode rangement en pause »** : un rendez-vous a commencé ou s'est
  terminé depuis que vous avez choisi l'emplacement. Appuyer sur **choisir
  un emplacement** dans le bandeau et en choisir un dans le menu, ou
  **Quitter**.
- **« Choix non reçu : rien n'a été modifié »** : le bouton choisi n'est pas
  arrivé jusqu'au site. Cocher à nouveau les jeux si besoin, saisir
  l'emplacement et toucher le bouton voulu.
- **Un scan en mode rangement ne fait rien de visible** : vérifier
  l'emplacement affiché dans le bandeau — s'il est vide ou incorrect,
  ouvrir **Scanner** et utiliser **Changer d'emplacement** avant de
  reprendre le scan.
- **Un code tapé en saisie manuelle n'est pas reconnu** : le champ garde ce
  qui a été tapé. Vérifier qu'il s'agit du **grand nombre** du cadre du bas de
  l'étiquette, et non du petit code de rangement à côté. Les zéros du début et
  les majuscules, eux, n'ont pas d'importance.
- **« Cette catégorie n'existe plus (un import a pu la retirer
  entre-temps) : rien n'a été modifié. »** : la catégorie du filtre a
  disparu entre l'affichage de la page et le clic, le plus souvent parce
  qu'un import l'a retirée de tous les jeux. Rien n'a été rangé, et surtout
  pas tout le catalogue. Choisir de nouveau la catégorie dans le menu,
  **Filtrer**, puis appliquer.
- **« Suppression refusée : des boîtes y sont rangées, ou un lieu, un
  rendez-vous ou une sortie de valise le porte encore. Archivez-le
  plutôt. »** : toucher **Modifier** sur sa ligne, puis **Archiver**.
- **Tout cocher (page) ne fait rien** : le navigateur n'exécute pas les
  scripts de la page. Cocher les jeux un par un, ou utiliser **Appliquer à
  X jeux**, qui vise tout le résultat filtré sans rien cocher.
- **Les jeux cochés ont disparu après Suivant →** : une case cochée ne vaut
  que pour sa page. Appliquer l'emplacement page par page, ou filtrer pour
  que les jeux voulus tiennent sur une page.
- **Un emplacement ne s'affiche pas au retour d'un prêt** : c'est normal si
  aucune valeur n'a encore été saisie pour cette boîte — direction la page
  **Ranger les jeux** ou la fiche admin pour la compléter.
- **Un import CSV n'a pas mis à jour un emplacement** : une case vide dans
  le fichier n'efface jamais une valeur déjà en base — c'est voulu, pour
  qu'un réimport partiel ne détruise rien par mégarde.
- Pour toute autre question, la page **`/rangement/aide`**, accessible
  depuis `/admin/rangement`, reprend ce mode d'emploi directement dans
  l'application.

## Voir aussi

- [Guide administrateur](Guide-Admin) pour la marche à suivre complète des
  écrans d'administration.
- [Fonctionnalités](Fonctionnalites) pour la visibilité des autres modules.
- [RGPD](Rgpd) — un nom d'emplacement n'est pas une donnée personnelle.
