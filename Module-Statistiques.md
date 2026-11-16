# Module Statistiques

La page `/stats` rassemble tous les chiffres tirés de l'historique des
prêts, consultable à tout moment (pas seulement après l'événement). Elle
est **réservée aux bénévoles** tant que le bureau ne l'a pas ouverte à
tous : voir [Qui voit cette page](#qui-voit-cette-page).

## Qui voit cette page

Par défaut, seuls les **bénévoles** (accès activé sur le téléphone) et les
personnes **connectées à l'administration** voient la page, ses exports et
l'entrée **Statistiques** du menu et du bas de page. Un visiteur qui tape
l'adresse arrive sur une page « Accès réservé aux bénévoles ».

Les statistiques ne contiennent aucune donnée personnelle. Le bureau peut
donc choisir de les montrer à tout le monde :

1. Ouvrir l'administration, puis **Fonctionnalités**.
2. Sur la ligne **Statistiques**, cocher **Visible par tous**.
3. Presser **Enregistrer**.

Pour les réserver de nouveau aux bénévoles, cocher **Bénévoles uniquement**
de la même façon. Voir [Fonctionnalités](Fonctionnalites).

## Ce qu'on y trouve

- Le **nombre total de prêts** effectués et le nombre de **prêts en cours**.
- Le nombre de **titres différents** ayant été prêtés.
- La **durée moyenne** d'un prêt (calculée uniquement sur les prêts déjà
  terminés, sans les retours non scannés).
- Un **palmarès des jeux les plus prêtés**, et un **palmarès des jeux les
  moins prêtés** — ce second palmarès inclut volontairement les jeux
  **jamais empruntés** (à zéro), pour ne pas les rendre invisibles.
  Deux façons de compter sont proposées : par titre (toutes les boîtes d'un
  même jeu additionnées) ou par exemplaire (pour ne pas avantager
  mécaniquement les jeux présents en plusieurs boîtes).
- **Le comptoir heure par heure** : les prêts et les retours de chaque
  heure, et le nombre de jeux dehors au même moment (voir
  [plus bas](#le-comptoir-heure-par-heure)). Son pic est repris en tête de
  page, dans la case **jeux dehors au pic**, avec son heure (« dim.
  15 h »).
- Une **liste détaillée** de chaque prêt, avec sa durée.
- Le nombre de **retours non scannés** (voir plus bas).
- Le nombre d'**erreurs de prêt** (voir juste en dessous).

Les jeux sortis pour un **tournoi** (voir [Module Tournois](Module-Tournois))
sont **exclus de toutes ces statistiques** : ce ne sont pas des prêts au
public.

## Les erreurs de prêt

Un jeu rendu **moins d'une minute** après avoir été prêté n'a pas vraiment
été emprunté : le bénévole a scanné la mauvaise boîte, ou le visiteur s'est
ravisé pendant qu'on lui prenait sa pièce d'identité. L'application le
détecte toute seule et compte ces cas à part, sous le libellé **erreurs de
prêt**.

Ces prêts n'entrent alors dans **aucun** des autres chiffres : ni le total,
ni le palmarès du jeu concerné, ni la durée moyenne — qu'un prêt de dix
secondes tirerait vers le bas —, ni le comptoir heure par heure, ni la liste détaillée,
ni les exports. Rien n'est effacé pour autant : le compteur reste là pour
dire combien de fois c'est arrivé.

Côté comptoir, le bénévole n'a **rien de particulier à faire** : il rend la
pièce d'identité comme d'habitude, à la pochette indiquée. Une simple ligne
sous le numéro le prévient que ce prêt ne sera pas compté.

Le même raisonnement s'applique à **Rendre et prêter un nouveau jeu sans
retour PI** : si la boîte rapportée venait juste d'être scannée, c'est
qu'elle avait été scannée par erreur, et elle sort des statistiques. Le jeu
qui repart, lui, est un prêt tout à fait ordinaire.

## Les retours non scannés

Quand un retour n'a pas été scanné, le prêt reste ouvert jusqu'à ce que
quelqu'un s'en aperçoive : un bénévole presse **Le re-prêter**, ou
**« Pochette vide, je continue »** pendant un transfert. L'application ne
sait pas quand le jeu est réellement revenu — peut-être une heure plus tôt,
peut-être la veille.

Ces prêts sont de **vrais prêts** : ils comptent dans le total, le palmarès,
le nombre de titres prêtés et les prêts du comptoir heure par heure. Mais
leur durée est inconnue :
ils sont **exclus de la durée moyenne**, qu'ils fausseraient. La page les
compte à part, sous le libellé **retours non scannés**, et la liste
détaillée les affiche avec **non scanné** dans la colonne « Retour » et
**inconnue** dans la colonne « Durée ». Les exports Excel et PDF disent la
même chose.

Les prêts enregistrés avant l'apparition de ce compteur ne sont pas
reclassés : rien ne permet, après coup, de les distinguer d'un prêt long.

## Le comptoir heure par heure

Cette section sert à préparer le comptoir de la prochaine édition : **quand
ouvrir une file réservée aux retours**, et **combien de bénévoles** placer au
comptoir à chaque créneau. Elle porte sur la période choisie dans le menu
**Période**.

Elle montre deux graphiques, puis un tableau :

- **Prêts et retours, heure par heure** : pour chaque heure, une barre
  **pleine** pour les prêts et une barre **hachurée** pour les retours. Les
  deux plus fortes heures de retours portent leur nombre.
- **Jeux dehors à la fin de chaque heure** : une courbe du nombre de jeux
  prêtés et pas encore rendus. Le plus haut point porte la mention « … au
  pic ».
- **Les chiffres heure par heure** : le tableau des mêmes chiffres, à
  déplier, avec les colonnes **Heure**, **Prêts**, **Retours** et **Jeux
  dehors à la fin de l'heure**.

En passant la souris sur une barre ou sur un point, une bulle donne le
chiffre exact (« sam. 19 h : 55 retours »). Sur téléphone, les graphiques
sont plus larges que l'écran : les faire glisser du doigt vers la gauche.
Au clavier, la touche Tab sélectionne un graphique, puis les flèches le
font défiler.

### Comment lire « jeux dehors »

Ce sont les jeux qui étaient chez les visiteurs **à la fin de l'heure** :
sortis avant, pas encore rendus. Ceux sortis avant le début de la période
choisie comptent aussi, s'ils étaient encore dehors. Une courbe haute veut
dire beaucoup de pièces d'identité en pochette et peu de jeux sur les
étagères ; une barre de retours haute juste après, une file au comptoir.

### Ce qui n'est pas un retour

- **Un retour non scanné** : l'application ne sait pas quand le jeu est
  revenu, seulement quand quelqu'un s'en est aperçu, parfois des heures plus
  tard. Il n'est donc compté comme retour à aucune heure. Il reste compté
  « dehors » jusqu'à ce qu'on s'en aperçoive : la courbe peut être un peu
  trop haute.
- **Un jeu rendu à la clôture** : en fin d'événement, **Clôturer tous les
  prêts** referme d'un coup tous les prêts encore ouverts, à la même
  seconde. Compter ces jeux comme des retours ferait un faux pic à l'heure
  de la clôture. L'application les reconnaît et les écarte ; une phrase sous
  les graphiques le dit, par exemple « 28 jeux rendus à la clôture ne sont
  pas comptés comme retours ». Ils restent comptés dehors jusqu'à la
  clôture.
- Les sorties pour un **tournoi** et les **erreurs de prêt** ne sont
  comptées nulle part.

### Les heures montrées

Chaque journée va de sa première à sa dernière heure de prêts ou de
retours. Une heure creuse au milieu de la journée est montrée, à zéro ; la
nuit ne l'est pas. Une soirée qui finit après minuit reste sur sa journée
(une journée commence à 6 h). Le jour du passage à l'heure d'hiver, les deux
« 2 h » sont distinctes (« 2 h » et « 2 h bis »).

Si plusieurs heures font jeu égal au pic, c'est **la première** qui est
retenue.

## Les jeux sortis en ce moment

La liste des boîtes dehors à l'instant, avec leur numéro de pochette, n'est
plus sur cette page : elle a sa propre page, **Jeux sortis**, réservée aux
bénévoles. Voir [Jeux sortis](Jeux-Sortis).

Pour un bénévole ou un administrateur, un lien **Jeux sortis** figure en haut
de la page des statistiques, sous le titre. Un visiteur ne le voit pas, et
**aucun numéro de pochette n'apparaît sur la page des statistiques**, pour
personne : il indique où se trouve une pièce d'identité. La liste détaillée
des prêts ne l'affiche pas non plus : elle porte sur des prêts déjà
terminés, dont le numéro a été effacé (voir [Module Prêt](Module-Pret)).

## La tombola

Si le module Tombola est utilisé (voir [Module Tombola](Module-Tombola)), une
section **Tombola** s'ajoute à la page dès qu'un tirage a eu lieu dans la
période choisie :

- les **numéros tirés**, les **lots remis**, les numéros **encore
  affichés** et les **non réclamés** à la clôture ;
- le **délai médian de remise** : le temps entre l'affichage d'un numéro et
  la remise de son lot. La moitié des gagnants est venue plus vite, l'autre
  moitié plus tard. Seuls les lots **remis** comptent : un numéro non
  réclamé n'y entre jamais ;
- les **erreurs de saisie**, comptées à part et hors de tous les autres
  chiffres ;
- un tableau **Par tirage** (heure, « à la main » ou « par l'application »,
  numéros, remis, délai médian) et un tableau **Par mode de tirage** ; un
  tableau **Par session de tombola** s'y ajoute quand la période couvre
  deux tombolas (deux années, par exemple).

Un numéro compte dans la période de **son tirage**, même si son lot a été
remis plus tard. La section n'apparaît pas si le module est désactivé, ni
pour un visiteur quand il est réservé aux bénévoles ou à lien masqué.

## Choisir la période

En haut de la page, le menu **Période** choisit les jours que montrent les
chiffres, les palmarès, le comptoir heure par heure, la tombola, le détail des prêts et
les deux exports :

- **chaque édition** de l'événement, la plus récente en premier, par
  exemple « Festival du jeu 2026 — 14 et 15 novembre ». Les éditions se
  créent dans l'administration, écran **Gestion de l'événement** (voir
  [Guide administrateur](Guide-Admin)) ;
- **Toute la période** : tous les prêts depuis le début ;
- **Autre période…** : deux dates et heures au choix, en heure locale —
  utile par exemple pour isoler une seule journée.

Choisir une ligne, puis appuyer sur **Afficher**. Pour **Autre période…**,
le volet du même nom s'ouvre : saisir **Début** et **Fin**, puis
**Appliquer**. Ce volet peut aussi s'ouvrir directement, en touchant
**Autre période…** sous le menu.

Une édition compte ses jours **en entier** : un prêt de 23 h 30 le dernier
soir est dedans. En arrivant sur la page sans rien choisir, vous voyez la
**dernière édition commencée** ; s'il n'y en a aucune, toute la période.
La période affichée est rappelée en haut de la page, ligne « Période ».

```mermaid
flowchart LR
    A[Ouvrir les statistiques] --> B{Une édition a commencé ?}
    B -- oui --> C[La dernière édition]
    B -- non --> D[Toute la période]
    C --> E[Menu Période : une autre édition, Toute la période, Autre période…]
    D --> E
```

## Exports Excel et PDF

Depuis la page statistiques, deux exports sont disponibles, qui portent la
période choisie — le nom de l'édition et ses jours y sont écrits en tête :

- **Excel** (`.xlsx`) — l'ensemble complet des données, avec une feuille
  **Heure par heure** (les mêmes lignes et colonnes que le tableau « Les
  chiffres heure par heure », et la phrase sur les jeux rendus à la clôture
  s'il y en a) et une feuille **Tombola** quand la section Tombola existe.
- **PDF** — avec des sections cochables (synthèse, palmarès des plus
  prêtés, palmarès des moins prêtés, **Tombola** quand elle existe, détail
  ligne par ligne — cette dernière section étant décochée par défaut pour
  garder un document compact).

## Adresses alternatives

Les adresses `/stat`, `/statistique` et `/statistiques` redirigent
automatiquement vers `/stats`, filtres compris — pratique si on ne se
souvient plus de l'orthographe exacte.

## Si ça ne marche pas

- **Un visiteur tombe sur « Accès réservé aux bénévoles »** : c'est le
  réglage par défaut, la page est réservée aux bénévoles. Un bénévole
  active son accès avec le lien distribué par l'association (voir
  [Accès et jeton](Acces-et-Token)). Pour la montrer à tout le monde, voir
  [Qui voit cette page](#qui-voit-cette-page).
- **Les statistiques sont restées visibles par tous après la mise à jour** :
  si la page **Fonctionnalités** avait déjà été enregistrée une fois, le
  réglage **Visible par tous** a été gardé tel quel. Le changer sur la ligne
  **Statistiques**, puis **Enregistrer**.
- **La liste des jeux sortis n'est plus en bas de la page** : elle a
  déménagé sur la page [Jeux sortis](Jeux-Sortis), entrée **Jeux sortis** du
  menu bénévole. Une ancienne recherche enregistrée en favori y mène
  d'elle-même.
- **« Aucun prêt sur la période » alors que la journée a été chargée** :
  regarder la ligne « Période » en haut de la page. Si c'est une édition,
  ses **jours** sont sans doute faux (une année ou un mois de travers) : les
  corriger dans **Gestion de l'événement**, ou choisir **Toute la période**
  dans le menu. Si c'est **Autre période…**, vérifier **Début** et **Fin**
  (heure locale, France), ou utiliser le lien **Réinitialiser**.
- **Une édition manque dans le menu Période** : elle n'a pas été créée, ou
  elle a été supprimée. La créer dans **Gestion de l'événement** ; les prêts
  de ces jours-là n'ont pas disparu, ils réapparaissent aussitôt.
- **« Cette édition n'existe pas ou a été supprimée »** : un ancien lien ou
  un favori désignait une édition qui n'existe plus. La page montre toute la
  période ; choisir une autre édition dans le menu.
- **En ouvrant la page, ce n'est pas l'édition attendue** : la page montre
  la dernière édition **commencée**. Une édition dont le premier jour n'est
  pas encore arrivé n'est jamais choisie d'office, mais elle reste dans le
  menu.
- **Un chiffre paraît trop bas** : les erreurs de prêt (jeu rendu en moins
  d'une minute) sont comptées à part et sortent de tous les autres chiffres,
  et les retours non scannés ne comptent pas dans la durée moyenne — voir
  les deux sections ci-dessus.
- **Le PDF n'a pas le détail ligne par ligne** : la section **Détail des
  prêts** est décochée par défaut. Cocher les sections voulues avant de
  presser **Télécharger le PDF**. L'export Excel, lui, contient tout.
- **Pas de section Tombola, ni de case Tombola dans l'export PDF** : aucun
  tirage n'a eu lieu dans la période choisie, ou le module Tombola n'est pas
  visible pour vous (voir [Fonctionnalités](Fonctionnalites)).
- **Le délai médian de la tombola affiche « — »** : aucun lot n'a encore été
  remis dans la période. Un délai de moins d'une minute s'affiche « 0 min ».
- **Le numéro de pochette n'apparaît pas** : c'est voulu, pour tout le
  monde, sur cette page. Il se lit sur la page [Jeux sortis](Jeux-Sortis),
  réservée aux bénévoles.
- **Le comptoir heure par heure dit « Aucun prêt ni retour sur la
  période. »** : la période choisie est vide (édition à venir, jours mal
  saisis). Voir le point « Aucun prêt sur la période » ci-dessus.
- **Au lieu des graphiques, une phrase invite à choisir une édition** : la
  période couvre plus d'une semaine d'activité, par exemple **Toute la
  période** sur plusieurs années. Les graphiques ne seraient plus qu'une
  forêt de barres. Choisir une édition dans le menu **Période** ; l'export
  Excel, feuille **Heure par heure**, garde toutes les heures.
- **Une seule barre géante, ou une courbe qui tombe d'un coup** : regarder
  la ligne « Période ». Sur **Autre période…** très large, ou si la clôture
  n'a pas été reconnue (une clôture qui ne refermait qu'un seul jeu compte
  comme un retour ordinaire), choisir l'édition dans le menu.
- **La courbe des jeux dehors ne revient pas à zéro le soir** : des jeux
  sont restés dehors la nuit, ou des retours n'ont pas été scannés (ils
  restent dehors jusqu'à ce qu'on s'en aperçoive). Les jeux rendus à la
  clôture, eux, restent dehors jusqu'à la clôture.
- **L'entrée Statistiques n'est pas dans le menu** : pour un visiteur,
  c'est le réglage par défaut (« Bénévoles uniquement »). Le bureau peut
  aussi l'avoir réglée en « Accessible, lien masqué » ou « Désactivé » —
  voir [Fonctionnalités](Fonctionnalites).

## Voir aussi

- [Guide administrateur](Guide-Admin) pour la clôture de fin
  d'événement, qui referme tous les prêts en cours d'un coup.
- [Fonctionnalités](Fonctionnalites) pour rendre cette page visible par
  tous, ou la masquer.
