# Module Écran de salle

Un tableau de bord conçu pour être **projeté sur un écran ou une TV**
pendant l'événement, à l'adresse `/live`. Il donne un panorama en temps réel
de ce qui se passe, sans qu'aucune action n'y soit possible : c'est un
écran d'affichage, pas un outil de travail.

## Ce qu'affiche l'écran

- Le nombre de jeux **sortis** / **disponibles** / au total.
- Le nombre de **tournois en cours**, avec leur nom et leur mode de jeu.
- Les **tournois à venir** dans les deux prochaines heures, avec leur
  horaire et le nombre de places restantes.
- Les **animations à venir** dans les deux prochaines heures (voir
  [Module Programme](Module-Programme)) : ateliers, initiations, temps
  forts. Une animation **annulée** reste affichée pendant son créneau, barrée
  et marquée « ANNULÉ » — des visiteurs l'attendent, mieux vaut l'annoncer
  que la faire disparaître sans explication.
- Un **flux des 10 derniers mouvements** (prêts et retours), avec le nom du
  jeu, l'heure, et si c'était un prêt public ou une sortie pour un tournoi.

Les colonnes s'adaptent d'elles-mêmes : une colonne sans rien à montrer
laisse sa place aux autres, plutôt que d'afficher un panneau vide.

La page se rafraîchit toute seule environ toutes les 10 secondes, sans
jamais recharger entièrement l'écran (pas de clignotement gênant sur un
projecteur).

## Accès public, sans donnée personnelle

Cette page est **accessible à tous**, sans jeton bénévole, mais elle est
pensée pour un affichage en salle plutôt que pour une consultation
individuelle. Par sécurité, **le numéro de pochette n'apparaît jamais** sur
cet écran : ce numéro est directement lié à une pièce d'identité déposée au
comptoir, et il n'a rien à faire sur un écran visible par tout le monde.

## L'état « accessible, lien masqué »

Comme les autres modules, l'écran de salle peut être réglé sur l'état
**« Accessible, lien masqué »** depuis
[la page Fonctionnalités](Fonctionnalites) de l'administration. Dans cet
état, l'adresse `/live` continue de fonctionner normalement pour qui la
connaît (l'ordinateur relié au projecteur, par exemple), mais **le lien
n'apparaît pas** dans les menus visibles par le public. C'est l'état
recommandé pour ce module en pratique : on ouvre l'écran de salle sur le
projecteur via son adresse directe, sans polluer la navigation des
visiteurs ordinaires avec un lien qui ne les concerne pas.

## Personnaliser le titre affiché

Le titre affiché en haut de l'écran de salle peut être modifié depuis
`/admin` → « Écran de salle » (voir [Guide administrateur](Guide-Admin)).
Par défaut, c'est le nom de l'association qui s'affiche.

## Choisir les panneaux affichés

Toujours depuis `/admin` → « Écran de salle », quatre cases décident de ce
que montre l'écran projeté :

- **Barre de chiffres** (jeux sortis, disponibles, total) ;
- **Panneau Tournois** (en cours et prochains) ;
- **Panneau Animations** (programme du week-end) ;
- **Panneau Derniers prêts & retours**.

Décocher une case retire le panneau de l'écran ; les autres s'élargissent
pour occuper la place. C'est utile pour un week-end sans tournoi, ou si vous
préférez ne pas projeter en continu la liste des jeux empruntés.

Deux points à connaître :

- Ce réglage ne concerne **que l'écran de salle**. Pour retirer une
  fonctionnalité de toute l'application, passez par `/admin` →
  « Fonctionnalités » (voir [Fonctionnalités](Fonctionnalites)).
- Si un module est désactivé dans « Fonctionnalités », son panneau ne
  s'affiche pas en salle **même si la case est cochée**. L'écran de réglage
  vous le signale.

Vous pouvez décocher les quatre cases : l'écran se réduit alors au titre, à
l'horloge et à l'annonce. C'est possible, et parfois voulu (un écran
d'annonces à l'entrée), mais l'application vous prévient pour éviter que ce
soit un oubli.

## Afficher une annonce

Depuis le même écran d'administration (« Écran de salle »), un second champ
permet d'afficher un **message ponctuel** en bandeau sur `/live` — par
exemple « Tombola à 15 h, stand accueil. » — jusqu'à 200 caractères.

Une **durée d'affichage en minutes** est optionnelle : passé ce délai, le
bandeau disparaît tout seul, sans rien à faire. Des boutons **15 min**,
**30 min**, **1 h** et **illimitée** préremplissent ce champ en un tap.
Laisser le champ de durée vide affiche l'annonce sans limite de temps,
jusqu'à l'effacer à la main avec le bouton **Effacer l'annonce**.

L'écran de réglage affiche un aperçu de ce qui est actuellement visible en
salle, pour vérifier d'un coup d'œil sans avoir à ouvrir `/live` à côté.

## Usage pratique le jour J

1. Brancher l'ordinateur relié au projecteur ou à la TV.
2. Ouvrir un navigateur en plein écran sur l'adresse `/live`.
3. Laisser tourner : la page se met à jour toute seule pendant toute la
   durée de l'événement, sans autre intervention.

## Voir aussi

- [Fonctionnalités](Fonctionnalites) pour le détail des quatre états de
  visibilité possibles pour chaque module.
- [RGPD](Rgpd) pour le principe de zéro donnée personnelle affichée.
