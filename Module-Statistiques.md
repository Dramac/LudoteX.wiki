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
- Un **histogramme des prêts par heure**, pour visualiser les pics
  d'affluence.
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
secondes tirerait vers le bas —, ni l'histogramme, ni la liste détaillée,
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
le nombre de titres prêtés et l'histogramme. Mais leur durée est inconnue :
ils sont **exclus de la durée moyenne**, qu'ils fausseraient. La page les
compte à part, sous le libellé **retours non scannés**, et la liste
détaillée les affiche avec **non scanné** dans la colonne « Retour » et
**inconnue** dans la colonne « Durée ». Les exports Excel et PDF disent la
même chose.

Les prêts enregistrés avant l'apparition de ce compteur ne sont pas
reclassés : rien ne permet, après coup, de les distinguer d'un prêt long.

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
  tableau **Par édition** s'y ajoute quand la période couvre deux tombolas
  (deux années, par exemple).

Un numéro compte dans la période de **son tirage**, même si son lot a été
remis plus tard. La section n'apparaît pas si le module est désactivé, ni
pour un visiteur quand il est réservé aux bénévoles ou à lien masqué.

## Filtrer par période

Un filtre permet de restreindre l'affichage (et les exports) à une période
précise, en heure locale — utile par exemple pour isoler les statistiques
d'une seule journée d'un événement qui s'étend sur deux jours.

## Exports Excel et PDF

Depuis la page statistiques, deux exports sont disponibles, qui respectent
le filtre de période en cours :

- **Excel** (`.xlsx`) — l'ensemble complet des données, avec une feuille
  **Tombola** quand la section Tombola existe.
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
- **« Aucun prêt sur la période » alors que la journée a été chargée** : le
  filtre de période est resté actif (la période choisie figure en haut de la
  page, ligne « Période »). Utiliser le lien **Réinitialiser**, à côté du
  bouton **Appliquer**, pour revenir à « toutes périodes ». Les heures se saisissent
  en heure locale (France).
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
- **Le numéro de pochette n'apparaît pas** : c'est voulu pour un visiteur.
  Il n'apparaît que pour une personne dont l'accès bénévole est activé ou
  qui est connectée à l'administration — voir [Accès et jeton](Acces-et-Token).
- **L'entrée Statistiques n'est pas dans le menu** : pour un visiteur,
  c'est le réglage par défaut (« Bénévoles uniquement »). Le bureau peut
  aussi l'avoir réglée en « Accessible, lien masqué » ou « Désactivé » —
  voir [Fonctionnalités](Fonctionnalites).

## Voir aussi

- [Guide administrateur](Guide-Admin) pour la clôture de fin
  d'événement, qui referme tous les prêts en cours d'un coup.
- [Fonctionnalités](Fonctionnalites) pour rendre cette page visible par
  tous, ou la masquer.
