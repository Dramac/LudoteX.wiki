# Module Statistiques

La page `/stats` rassemble tous les chiffres tirés de l'historique des
prêts, publique et consultable à tout moment (pas seulement après
l'événement).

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

## La vue « Jeux actuellement sortis »

Une section dédiée (ancre `#sortis` sur la page stats, accessible aussi
depuis le menu bénévole) montre, en deux blocs séparés, tout ce qui est
sorti à l'instant présent :

1. **Prêtés au public** — avec le nom du jeu, son code, son numéro de
   pochette, et l'heure de sortie ;
2. **En tournoi** — avec le nom du jeu, son code, et l'heure de sortie (pas
   de numéro de pochette, puisqu'aucune pièce d'identité n'est en jeu).

> La page des statistiques est consultable par tout le monde, mais le
> **numéro de pochette n'y apparaît que pour les bénévoles et les
> administrateurs** : il indique où se trouve une pièce d'identité, et n'a
> donc rien à faire sous les yeux d'un visiteur. La liste détaillée des
> prêts, plus bas dans la page, ne l'affiche jamais — elle porte sur des
> prêts déjà terminés, dont le numéro a été effacé (voir
> [Module Prêt](Module-Pret)).

C'est l'écran à consulter en fin d'événement pour relancer les retours
manquants avant de tout clôturer.

**Chercher un jeu sorti.** En tête de la section, le champ **Chercher un jeu
sorti** retrouve une boîte par le nom du jeu ou par son code : taper
quelques lettres (« ecl » trouve « Éclipse », majuscules et accents ne
comptent pas) ou quelques chiffres du code, puis presser **Chercher**. Les
deux blocs, prêts au public et tournois, ne gardent que les boîtes qui
correspondent, et une ligne indique combien ont été trouvées sur le total
des sorties. **Tout afficher** revient à la liste complète. La recherche ne
change rien au reste de la page : totaux, palmarès et exports restent ceux
de la période choisie.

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

- **La recherche dans « Jeux actuellement sortis » affiche « 0 boîte
  trouvée »** : aucune boîte sortie ne porte ce nom ni ce code, le jeu est
  peut-être déjà revenu. Vérifier l'orthographe ou taper moins de lettres,
  ou presser **Tout afficher** pour revoir toute la liste.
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
- **La page n'existe pas dans le menu** : le bureau peut avoir réglé les
  statistiques en « Bénévoles uniquement » ou en « Accessible, lien
  masqué » — voir [Fonctionnalités](Fonctionnalites).

## Voir aussi

- [Guide administrateur](Guide-Admin) pour la clôture de fin
  d'événement, qui referme tous les prêts en cours d'un coup.
- [Fonctionnalités](Fonctionnalites) pour rendre cette page visible
  uniquement aux bénévoles si besoin.
