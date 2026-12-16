# Module Statistiques

La page `/stats` rassemble tous les chiffres tirés de l'historique des
prêts, consultable à tout moment (pas seulement après l'événement). Elle
est **réservée aux bénévoles** tant que l'administrateur ne l'a pas ouverte à
tous : voir [Qui voit cette page](#qui-voit-cette-page).

## Qui voit cette page

Par défaut, seuls les **bénévoles** (accès activé sur le téléphone) et les
personnes **connectées à l'administration** voient la page, ses exports et
l'entrée **Statistiques** du menu. Un visiteur qui tape
l'adresse arrive sur une page « Accès réservé aux bénévoles ».

Les statistiques ne contiennent aucune donnée personnelle. L'administrateur
peut donc choisir de les montrer à tout le monde :

1. Ouvrir l'administration, puis **Fonctionnalités**.
2. Sur la ligne **Statistiques**, cocher **Visible par tous**.
3. Presser **Enregistrer**.

Pour les réserver de nouveau aux bénévoles, cocher **Bénévoles uniquement**
de la même façon. Voir [Fonctionnalités](Fonctionnalites).

## Ce qu'on y trouve

![Page des statistiques : les quatre chiffres et le sommaire](images/module-statistiques-chiffres.png)

**En tête de page**, quatre chiffres pour la période choisie :

- **prêts** : le nombre total de prêts au public ;
- **jeux différents prêtés** : combien de jeux du catalogue sont sortis au
  moins une fois, sur le nombre de jeux du catalogue (« 241 / 674 ») ;
- **jeux dehors au pic** : le plus grand nombre de jeux dehors en même
  temps, avec son heure (« sam. 21h ») — voir
  [le comptoir heure par heure](#le-comptoir-heure-par-heure) ;
- **durée moyenne** d'un prêt : calculée uniquement sur les prêts rendus
  au comptoir. Les retours non scannés et les jeux rendus à la clôture de
  fin d'événement n'y entrent pas, car leur durée n'est pas celle d'une
  partie. La définition s'affiche quand on laisse le doigt ou la souris sur
  le chiffre.

Juste dessous, un **sommaire** : un lien par section de la page. Une section
absente (une tombola sans tirage, par exemple) n'a pas de lien. Les liens
**Tombola**, **Tournois et programme** et **Détail des prêts** ouvrent le
volet replié correspondant.

Puis les sections, dans cet ordre :

- **Le comptoir heure par heure** : les prêts et les retours de chaque
  heure, et le nombre de jeux dehors au même moment (voir
  [plus bas](#le-comptoir-heure-par-heure)).
- **Pour les achats** : les jeux dont toutes les boîtes étaient dehors en
  même temps, le palmarès des jeux les plus prêtés et le nombre de jeux
  jamais sortis (voir [plus bas](#pour-les-achats)).
- **Ce qui plaît** : les genres de jeux que le public emprunte le plus, par
  catégorie, par nombre de joueurs et par âge, et la durée d'un prêt
  comparée à celle écrite sur la boîte (voir [plus bas](#ce-qui-plaît)).
- **Organisation**, pour les seuls bénévoles : les **erreurs de prêt**, les
  **retours non scannés**, les **prêts encore ouverts**, les signalements du
  carnet, et repliés dessous la tombola, les tournois et le programme, et la
  **liste détaillée** de chaque prêt (voir [plus bas](#organisation)).

Les jeux sortis pour un **tournoi** (voir [Module Tournois](Module-Tournois))
sont **exclus de toutes ces statistiques** : ce ne sont pas des prêts au
public. Ils sont comptés à part, dans **Organisation**.

## Les erreurs de prêt

Un jeu rendu **moins d'une minute** après avoir été prêté n'a pas vraiment
été emprunté : le bénévole a scanné la mauvaise boîte, ou le visiteur s'est
ravisé pendant qu'on lui prenait sa pièce d'identité. L'application le
détecte toute seule et compte ces cas à part, sous le libellé **erreurs de
prêt**, dans la section [Organisation](#organisation).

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
le nombre de jeux différents prêtés et les prêts du comptoir heure par heure. Mais
leur durée est inconnue :
ils sont **exclus de la durée moyenne**, qu'ils fausseraient. La page les
compte à part, sous le libellé **retours non scannés** de la section
[Organisation](#organisation), et la liste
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
chiffre exact (« sam. 19h : 55 retours »). Sur téléphone, les graphiques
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
- Les sorties pour un **tournoi** ou une **démo** et les **erreurs de
  prêt** ne sont comptées nulle part.

### Les heures montrées

Chaque journée va de sa première à sa dernière heure de prêts ou de
retours. Une heure creuse au milieu de la journée est montrée, à zéro ; la
nuit ne l'est pas. Une soirée qui finit après minuit reste sur sa journée
(une journée commence à 6h). Le jour du passage à l'heure d'hiver, les deux
« 2h » sont distinctes (« 2h » et « 2h bis »).

Si plusieurs heures font jeu égal au pic, c'est **la première** qui est
retenue.

## Pour les achats

Cette section aide le bureau à décider **quoi racheter**, **quoi mettre en
avant** et **quoi retirer du catalogue**. Elle porte sur la période choisie
dans le menu **Période** : choisir l'édition qui vient de se terminer.

Elle a quatre parties.

### Les jeux dont toutes les boîtes étaient dehors

Deux tableaux, car un jeu qui n'a qu'une boîte n'en dit pas autant qu'un
jeu qui en a plusieurs.

- **Jeux à plusieurs boîtes, toutes dehors en même temps** : colonnes
  **Jeu**, **Boîtes**, **Toutes dehors** et **La plus longue fois**. Toutes
  les boîtes du jeu étaient prêtées en même temps : c'est le signe le plus
  net qu'**une boîte de plus** servirait.
- **Jeux à une seule boîte, souvent prêtés** : colonnes **Jeu**, **Prêts**,
  **Dehors** et **La plus longue fois**. Pour un jeu à une seule boîte,
  « dehors » veut seulement dire « prêté » : un seul long prêt ne dit pas
  qu'il en faudrait une deuxième. Le tableau ne garde donc que les jeux
  **prêtés au moins 3 fois** sur la période ; une phrase dessous dit
  combien d'autres ont été écartés.

Dans les deux tableaux : le temps total pendant lequel aucune boîte n'était
disponible, et la plus longue de ces périodes, avec son heure de début et
de fin (« 2h31 sam. 15h54 → 18h25 »). Le jeu dehors le plus longtemps est
en tête. La page montre les **20 premiers** de chaque tableau ; l'export
Excel les donne tous, feuille **Tous sortis**.

#### Comment lire « toutes dehors »

Pendant ces durées, plus aucune boîte du jeu n'était disponible au
comptoir. Cela ne veut **pas** dire qu'un visiteur l'a demandé et est
reparti sans : l'application ne sait pas qui a cherché quoi. Pour décider
d'un achat, regarder aussi le palmarès juste en dessous.

Ce qui est compté :

- **Seules les heures d'ouverture** : chaque journée, de la première à la
  dernière heure de prêts ou de retours, comme le comptoir heure par heure.
  La nuit ne compte pas.
- Une boîte est dehors de son prêt à son retour, et **au plus jusqu'à la
  fermeture du jour de son prêt**. Une boîte encore dehors le soir est
  presque toujours un retour qu'on n'a pas scanné : on ne sait pas quand
  elle est revenue, elle n'est donc pas comptée le lendemain. Les jeux
  rendus à la clôture suivent la même règle.
- Un **retour non scanné** laisse la boîte dehors jusqu'à ce qu'on s'en
  aperçoive, le même jour : la durée peut être un peu trop longue.
- Les sorties pour un **tournoi** ou une **démo** ne comptent pas : ce
  n'est pas le public qui choisit ces jeux, et leur absence est voulue. Un
  jeu à deux boîtes, l'une en tournoi (ou en démo) et l'autre prêtée, n'est
  donc pas « tous sortis ». Les **erreurs de prêt** ne comptent pas non plus.
- Le **nombre de boîtes** est celui des boîtes **au catalogue pendant la
  période** : une boîte retirée depuis (perdue, donnée…) y compte encore,
  le bilan d'une édition passée ne bouge donc pas ; une boîte retirée avant
  la période n'y compte plus. L'application ne garde pas, en revanche, la
  date d'achat de chaque boîte : un jeu dont une boîte a été ajoutée depuis
  l'édition peut ne jamais paraître « tous sortis ».
- Un jeu dont toutes les boîtes ont été dehors **moins de 15 minutes en
  tout** n'est pas montré : ce n'est pas un signe qu'il en manque. Une
  phrase sous les tableaux dit combien de jeux ont été écartés ainsi.

### Les plus prêtés

Le classement des jeux les plus empruntés, jusqu'à **50 jeux**. Les **10
premiers** sont visibles ; **Voir la suite du classement** déplie les
suivants. Deux façons de compter, au choix sur la ligne **Classement** :
**par total** (toutes les boîtes d'un même jeu additionnées) ou **par
exemplaire** (pour ne pas avantager mécaniquement les jeux présents en
plusieurs boîtes). Changer de façon de compter garde la période choisie.

Deux jeux à égalité portent **le même rang**, avec la mention « ex
aequo » ; le suivant prend le rang de sa place (1, 2, 2, 4). À égalité, les
jeux sont rangés par ordre alphabétique. Un jeu jamais prêté n'est pas
dans ce classement : il est parmi les jamais sortis.

### Les jeux jamais sortis

Une seule ligne donne le **nombre de jeux jamais prêtés au public** sur la
période, par exemple « 355 jeux ne sont jamais sortis au public, période :
Festival du jeu 2026, … ». La liste est dans l'export Excel, feuille
**Jamais sortis** : le lien **Télécharger l'Excel** de cette ligne le
télécharge, pour la même période.

Cette feuille donne, pour chaque jeu, de quoi **retrouver la boîte** et
décider de la garder : **Jeu**, **Référence**, **Boîtes**, **Catégories**,
**Date d'achat**, **Emplacement au local**, **Emplacement à l'événement**
(plusieurs emplacements séparés par « / » quand le jeu a plusieurs
boîtes), **Sorti en tournoi seulement** et **Sorti en démo seulement**
(« oui » pour un jeu sorti uniquement pour un tournoi, ou pour une démo :
il compte parmi les jamais sortis au public).

Le chiffre dépend beaucoup de la période : sur **Toute la période**,
presque tout est déjà sorti une fois ; sur une édition qui n'a pas encore
eu lieu, rien ne l'est. La phrase rappelle toujours la période.

L'ancien **palmarès des moins prêtés** a quitté la page : son bas n'était
fait que de jeux à zéro. Il a aussi quitté le bilan PDF.

## Ce qui plaît

Cette section dit **quels genres de jeux le public emprunte**, pour
orienter les achats et choisir les jeux à mettre en avant sur les tables.
Elle porte sur la période choisie dans le menu **Période**.

Elle a quatre tableaux : **Par catégorie**, **Par nombre de joueurs**,
**Par âge conseillé**, et **Durée sur la boîte et durée du prêt**.

### Pourquoi « prêts par jeu » et pas le nombre de prêts

Les trois premiers tableaux ont trois colonnes : **Jeux** (combien de jeux
du catalogue sont dans le groupe, prêtés ou non), **Prêts** (combien de
prêts au public ils ont eus sur la période), et **Prêts par jeu** (les
prêts divisés par les jeux). C'est cette dernière colonne qui classe, et
la barre sous chaque nom la montre.

Le nombre de prêts seul tromperait : il dit surtout **combien de jeux** le
groupe contient. Une catégorie de 187 jeux qui a eu 189 prêts a un prêt par
jeu ; une catégorie de 6 jeux qui en a eu 24 en a quatre. La seconde plaît
bien davantage, même si la première a plus de prêts.

Quelques règles à connaître :

- **Un jeu qui a plusieurs catégories compte dans chacune.** Le total des
  prêts des catégories dépasse donc le nombre de prêts de la période.
- **Une catégorie de moins de 5 jeux n'est pas classée** : avec deux jeux,
  un seul jeu très prêté suffirait à la mettre en tête. Elle rejoint la
  ligne **Autres catégories**, avec les catégories qui suivent les dix
  premières. Toutes les catégories, petites comprises, sont dans l'export
  Excel, feuille **Ce qui plaît**.
- **Non renseigné** réunit les jeux auxquels manque l'information. Il
  n'est jamais classé. Pour les catégories, une phrase sous le tableau dit
  combien de prêts lui échappent, par exemple « 181 prêts sur 1143, soit
  16 %, portent sur des jeux sans catégorie et échappent à ce tableau » :
  c'est le signe qu'il faut **compléter le catalogue** (voir
  [Avant, pendant, après](Avant-pendant-apres#après-lévénement-les-jours-suivants)).
- **Les groupes de joueurs se chevauchent** : un jeu de 2 à 6 joueurs
  compte dans **Se joue à 2**, **Se joue à 3 ou 4** et **Se joue à 5 et
  plus**. **Se joue à 2 seulement** réunit les jeux pour deux joueurs
  exactement. Un jeu dont on ne connaît qu'un nombre (« 4 ») se joue à ce
  nombre-là.
- **Les tranches d'âge ne se chevauchent pas** : moins de 6 ans, 6 et 7
  ans, 8 et 9 ans, 10 et 11 ans, 12 et 13 ans, 14 ans et plus. Une tranche
  de moins de 5 jeux garde sa ligne, mais sans barre : trop peu de jeux
  pour comparer.
- Catégories, nombre de joueurs, âge et durée sont **ceux du catalogue
  d'aujourd'hui** : une catégorie corrigée après l'édition change les
  chiffres de cette édition.

### Durée sur la boîte et durée du prêt

Le dernier tableau range les prêts selon la durée écrite sur la boîte
(**15 min ou moins**, **16 à 30 min**, **31 à 60 min**, **Plus de 60
min**), et donne pour chaque tranche **Sur la boîte** (la durée annoncée)
et **Durée du prêt** (le temps réel entre le prêt et le retour). La ligne
**Toutes durées** donne l'ensemble.

- Ce sont des **médianes** : la moitié des prêts a duré moins, l'autre
  moitié plus. Quelques jeux gardés plusieurs heures ne les déplacent pas,
  alors qu'ils tireraient une moyenne vers le haut.
- **La durée du prêt dépasse presque toujours celle de la boîte** : elle
  comprend l'explication des règles, et les parties rejouées.
- **Ne sont mesurés que les prêts rendus et scannés le jour même.** Un
  retour non scanné, un jeu encore dehors, un jeu rendu par la clôture de
  fin d'événement ou rendu le lendemain n'ont pas de vraie durée : ils sont
  écartés, et une phrase sous le tableau en dit le nombre.

## Organisation

Cette section sert à relire le travail au comptoir et l'état des boîtes,
pour préparer la prochaine édition. Elle n'est **montrée qu'aux
bénévoles** (accès activé, ou administration connectée), **même quand
l'administrateur a ouvert la page à tous** : elle parle du travail des bénévoles et
des boîtes abîmées. Un visiteur ne la voit pas, ni son lien dans le
sommaire.

Elle commence par trois chiffres :

- **erreurs de prêt** et **retours non scannés**, chacun suivi de sa
  définition (voir [Les erreurs de prêt](#les-erreurs-de-prêt) et
  [Les retours non scannés](#les-retours-non-scannés)) ;
- **prêts encore ouverts** : les prêts de la période qui n'ont pas été
  rendus.

Juste en dessous, une phrase donne le nombre de **sorties « démo »** du
prêt (« Sorties « démo » du prêt : 3. »), même à 0 : les boîtes qu'un
bénévole a sorties pour les montrer à une table. Elles sont comptées à
part et n'entrent dans aucun autre chiffre de la page. Cette phrase
s'affiche **toujours**, que le module Tournois soit visible ou non : une
démo ne dépend pas des tournois.

### Ce que veut dire « prêts encore ouverts »

Pendant l'événement, ce sont simplement les jeux dehors. **Après
l'événement**, un nombre qui n'est pas zéro veut dire que **la clôture de
fin d'événement n'a pas été faite** : des prêts restent ouverts, et des
boîtes paraissent toujours sorties. Quand la période choisie est terminée,
la page le dit en toutes lettres :

> La période est terminée, mais 2 prêts sont encore ouverts : la clôture
> de fin d'événement n'a pas été faite. Elle les ferme sans rien perdre de
> l'historique.

- Une personne **connectée à l'administration** voit dessous le lien
  **Faire la clôture dans l'administration**, qui mène au cadre **Actions
  définitives** du tableau de bord. La clôture se fait là, avec le bouton
  **Clôturer tous les prêts…** puis sa page de confirmation : la page des
  statistiques n'a aucun bouton d'action.
- Un bénévole voit à la place : « Pour la faire, demandez à l'administrateur. »

Une fois la clôture faite, la page affiche « Aucun prêt de la période n'est
encore ouvert. » Voir [Avant, pendant, après](Avant-pendant-apres).

### Signalements du carnet

Les signalements faits au [carnet de maintenance](Guide-Benevole#8-consulter-le-carnet-de-maintenance)
pendant la période, en nombres seulement, par catégorie : colonnes
**Catégorie**, **Signalés**, **Traités**, **À traiter**. Les signalements
sans catégorie sont sur la ligne **Non classé**, toujours en dernier. Un
signalement compte dans la période où il a été **fait**, qu'il ait été
traité depuis ou non.

La page ne montre **jamais** le texte d'un signalement ni la boîte
concernée : le détail reste dans le carnet. Le lien **Ouvrir le carnet de
maintenance** y mène, quand le carnet est activé.

### Les volets repliés

Trois volets, fermés au départ ; un appui sur le titre les ouvre :

- **Tombola** : voir [plus bas](#la-tombola).
- **Tournois et programme** : le nombre de tournois de la période par état
  (**Brouillon**, **Annoncé** s'il y en a, **Inscriptions ouvertes**, **En cours**, **Terminé**),
  le nombre de joueurs et d'équipes inscrits, le nombre de **sorties
  « tournoi »** du prêt (module Tournois visible seulement), et le nombre
  d'animations publiées au programme. Les sorties « démo » ne sont pas
  ici, mais avec les prêts encore ouverts, plus haut.
  Un tournoi compte à la date où il a lieu ; un tournoi **sans date** n'est
  pas compté, et la page le dit (« 2 tournois sans date ne sont pas
  comptés. »). **Aucun pseudo, aucun nom d'équipe** n'apparaît : des nombres
  seulement. Le volet est absent quand les modules Tournois et Programme
  sont désactivés.
- **Détail des prêts**, avec le nombre de lignes : chaque prêt de la
  période, avec sa sortie, son retour et sa durée.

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

Si le module Tombola est utilisé (voir [Module Tombola](Module-Tombola)), un
volet **Tombola** s'ajoute à la section [Organisation](#organisation) dès
qu'un tirage a eu lieu dans la période choisie :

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
remis plus tard. Le volet n'apparaît pas si le module est désactivé, ni
pour un visiteur : comme toute la section Organisation, il est réservé aux
bénévoles.

## Choisir la période

En haut de la page, le menu **Période** choisit les jours que montrent les
chiffres, le comptoir heure par heure, la section « Pour les achats », la
tombola, le détail des prêts et les deux exports :

- **chaque édition** de l'événement, la plus récente en premier, par
  exemple « Festival du jeu 2026 — 14 et 15 novembre ». Les éditions se
  créent dans l'administration, écran **Nom, date, éditions** (voir
  [Guide administrateur](Guide-Admin)) ;
- **Toute la période** : tous les prêts depuis le début ;
- **Autre période…** : deux dates et heures au choix, en heure locale —
  utile par exemple pour isoler une seule journée.

Choisir une ligne, puis appuyer sur **Afficher**. Pour **Autre période…**,
le volet du même nom s'ouvre : saisir **Début** et **Fin**, puis
**Appliquer**. Ce volet peut aussi s'ouvrir directement, en touchant
**Autre période…** sous le menu.

Une édition compte ses jours **en entier** : un prêt de 23h30 le dernier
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

## Bilan et exports

La dernière section de la page, **Bilan et exports**, sert à emporter les
chiffres hors de l'application. Tout ce qu'elle produit porte la période
choisie dans le menu **Période** : le nom de l'édition et ses jours y sont
écrits en tête.

### Télécharger le bilan de l'édition

Le bilan est un document PDF de quelques pages, à joindre à un compte rendu
de conseil d'administration ou à une demande de subvention.

1. Choisir l'édition dans le menu **Période**, puis appuyer sur **Afficher**.
2. Descendre jusqu'à **Bilan et exports**.
3. Appuyer sur **Télécharger le bilan de l'édition (PDF)**.

Quand la période n'est pas une édition (**Toute la période**, **Autre
période…**), le bouton s'appelle **Télécharger le bilan (PDF)** et le titre
du document dit la période.

Le bilan reprend les sections de la page, dans le même ordre et avec les
mêmes chiffres :

- la **synthèse** : les quatre chiffres de tête ;
- **le comptoir heure par heure** : le pic des jeux dehors, les deux heures
  où l'on a rendu le plus de jeux, et le graphique des prêts (barres
  pleines) et des retours (barres hachurées), lisible imprimé en noir et
  blanc ;
- **pour les achats** : les dix premiers jeux de chacune des deux listes
  « toutes dehors », les 15 plus prêtés et le **nombre** de jeux jamais
  sortis (leur liste est dans l'Excel) ;
- **ce qui plaît** : les tableaux par catégorie, par nombre de joueurs, par
  âge, et celui des durées ;
- pour un **bénévole** seulement : la section **Organisation**, avec les
  tournois et le programme, et la **Tombola** si elle a eu lieu.

Pour une édition comme celle de 2026, le bilan tient en trois pages, et
une de plus avec l'Organisation.

### Tout en Excel

Le lien **Tout en Excel** télécharge un classeur (`.xlsx`) avec toutes les
lignes, sans la coupe de la page, en feuilles dans l'ordre de la page :
**Synthèse** ; **Heure par heure** (les mêmes lignes et colonnes que le
tableau « Les chiffres heure par heure ») ; **Plus prêtés** (les 50
premiers, avec leur rang) ; **Tous sortis** (les deux tableaux en entier,
avec le nombre de prêts et l'heure de début et de fin de la plus longue
fois) ; **Jamais sortis** (voir [plus haut](#les-jeux-jamais-sortis)) ;
**Ce qui plaît** (toutes les catégories, la colonne **Moins de 5 jeux**
marquant celles que la page ne classe pas) ; **Sans catégorie** (les jeux à
compléter, les plus prêtés d'abord). Un bénévole a en plus les feuilles
**Organisation** (des nombres seulement), **Tombola** quand elle a eu lieu,
et **Détail** (un prêt par ligne).

### PDF à la carte

Pour un document plus court, ou pour y ajouter la liste de tous les prêts :

1. Ouvrir le volet **PDF à la carte**.
2. Cocher les sections voulues. Toutes sont cochées, sauf **Détail des
   prêts**, qui peut faire des dizaines de pages.
3. Appuyer sur **Télécharger le PDF**.

Une case n'apparaît que si la section existe pour vous : **Organisation**
et **Détail des prêts** pour un bénévole, **Tombola** pour un bénévole et
seulement si un tirage a eu lieu dans la période. Si aucune case n'est
cochée, vous recevez le bilan complet.

### Qui voit quoi

Quand l'administrateur a ouvert la page à tous, un visiteur peut télécharger le
bilan et l'Excel, mais **sans rien de ce qui est réservé aux bénévoles** :
ni la section Organisation (erreurs de prêt, retours non scannés, prêts
encore ouverts, signalements du carnet, tournois et programme), ni les
chiffres de la tombola, ni la liste détaillée des prêts. La liste publique
des numéros gagnants reste la page [Tombola](Module-Tombola).

Aucun export ne contient de numéro de pochette, de texte de signalement ni
de pseudo de tournoi : seulement des nombres.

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
  corriger dans **Nom, date, éditions** (administration), ou choisir **Toute la période**
  dans le menu. Si c'est **Autre période…**, vérifier **Début** et **Fin**
  (heure locale, France), ou utiliser le lien **Réinitialiser**.
- **Une édition manque dans le menu Période** : elle n'a pas été créée, ou
  elle a été supprimée. La créer dans **Nom, date, éditions** (administration) ; les prêts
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
- **La durée moyenne a baissé depuis la dernière mise à jour** : les jeux
  rendus à la clôture de fin d'événement n'y comptent plus. Ils restaient
  « dehors » jusqu'au soir ou au lendemain et allongeaient la moyenne ; le
  nombre de prêts, lui, n'a pas changé.
- **« Non renseigné » est très gros dans Ce qui plaît** : beaucoup de jeux
  n'ont pas de catégorie (ou pas de nombre de joueurs, d'âge, de durée). Ce
  n'est pas une panne : l'information manque au catalogue. Télécharger
  l'Excel, feuille **Sans catégorie**, et compléter les jeux les plus
  prêtés d'abord (voir [Corriger la fiche d'un jeu](Guide-Admin#corriger-la-fiche-dun-jeu)).
  Les chiffres se mettent à jour aussitôt, même pour une édition passée.
- **Une catégorie attendue n'apparaît pas dans Par catégorie** : elle a
  moins de 5 jeux, ou elle n'est pas dans les dix premières. Elle est
  comptée dans **Autres catégories** ; sa ligne est dans l'export Excel,
  feuille **Ce qui plaît**.
- **« Aucun prêt rendu le jour même sur la période : rien à mesurer. »** :
  les prêts de la période n'ont pas été scannés au retour, ou ont tous été
  rendus par la clôture. Les trois autres tableaux restent justes.
- **Le bilan n'a pas le détail ligne par ligne** : la section **Détail des
  prêts** est décochée par défaut. Ouvrir **PDF à la carte**, cocher
  **Détail des prêts**, puis presser **Télécharger le PDF**. La feuille
  **Détail** de **Tout en Excel** contient aussi chaque prêt.
- **Le bilan n'a pas de section Organisation** (et pas de case
  **Organisation** ni **Détail des prêts** dans **PDF à la carte**) : vous
  n'êtes pas reconnu comme bénévole sur cet appareil. Activer l'accès
  bénévole avec le lien distribué par l'association (voir
  [Accès et jeton](Acces-et-Token)), ou se connecter à l'administration,
  puis télécharger de nouveau. Même chose pour les feuilles
  **Organisation**, **Tombola** et **Détail** de l'Excel.
- **Le bilan n'a pas de graphique du comptoir, seulement une phrase** : la
  période couvre plus d'une semaine d'activité (par exemple **Toute la
  période**). Choisir l'édition dans le menu **Période**, appuyer sur
  **Afficher**, puis télécharger de nouveau.
- **Le bilan dit « Bilan — toutes périodes » au lieu du nom de l'édition** :
  le menu **Période** n'était pas sur l'édition. La choisir, appuyer sur
  **Afficher**, puis télécharger de nouveau. Si l'édition n'existe pas
  encore, la créer dans **Nom, date, éditions** (administration).
- **Pas de volet Tombola, ni de case Tombola dans PDF à la carte** : aucun
  tirage n'a eu lieu dans la période choisie, le module Tombola n'est pas
  visible pour vous (voir [Fonctionnalités](Fonctionnalites)), ou vous
  n'êtes pas reconnu comme bénévole sur cet appareil.
- **Pas de section Organisation** (ni de lien **Organisation** dans le
  sommaire) : vous n'êtes pas reconnu comme bénévole sur cet appareil. La
  page est ouverte à tous, mais cette section reste réservée aux bénévoles.
  Activer l'accès bénévole avec le lien distribué par l'association (voir
  [Accès et jeton](Acces-et-Token)), ou se connecter à l'administration.
- **Pas de volet Tournois et programme** : les modules Tournois et
  Programme sont désactivés (voir [Fonctionnalités](Fonctionnalites)).
- **« Les tournois et le programme n'ont pas pu être calculés »** : la
  base des tournois est absente ou abîmée sur le serveur. Le reste de la
  page est juste. Prévenir la personne qui s'occupe du serveur.
- **« La période est terminée, mais … prêts sont encore ouverts »** : la
  clôture de fin d'événement n'a pas été faite. La faire depuis le tableau
  de bord, cadre **Actions définitives**, puis télécharger le bilan (voir [Ce que veut dire « prêts encore ouverts »](#ce-que-veut-dire-prêts-encore-ouverts)).
- **La liste détaillée des prêts a disparu** : elle est repliée dans le
  volet **Détail des prêts**, en bas de la section Organisation. Un appui
  sur le titre l'ouvre.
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
- **« Aucun jeu à plusieurs boîtes n'a eu toutes ses boîtes dehors en même
  temps sur la période. »** : sur une petite période, ou avec beaucoup de
  boîtes par jeu, c'est possible. Vérifier d'abord la ligne « Période ». Si une phrase
  dit que des jeux ont été écartés, ils ont eu toutes leurs boîtes dehors
  moins de 15 minutes en tout.
- **Un jeu qu'on sait très demandé n'apparaît pas dans « toutes
  dehors »** : une boîte de ce jeu a peut-être été ajoutée depuis
  l'édition (les boîtes ajoutées depuis comptent aussi), ou une boîte
  restait sur l'étagère, ou en tournoi ; ou le total est sous les 15
  minutes ; ou, pour un jeu à une seule boîte, il a été prêté moins de 3
  fois. Regarder aussi **Les plus prêtés**, qui compte les prêts.
- **Un jeu reste « toutes dehors » des heures alors que la boîte était sur
  l'étagère** : son retour n'a pas été scanné. La boîte compte dehors
  jusqu'à ce qu'on s'en aperçoive, et au plus jusqu'à la fermeture du jour.
- **La ligne des jamais sortis n'a pas de lien** : tous les jeux sont
  sortis au moins une fois sur la période, ou le catalogue est vide.
- **Il manque des jeux dans Les plus prêtés** : seuls les 10 premiers sont
  visibles ; presser **Voir la suite du classement**. Le classement
  s'arrête à 50 jeux ; ceux qui ne sont jamais sortis sont dans la feuille
  **Jamais sortis** de l'export Excel.
- **L'entrée Statistiques n'est pas dans le menu** : pour un visiteur,
  c'est le réglage par défaut (« Bénévoles uniquement »). L'administrateur
  peut aussi l'avoir réglée en « Accessible, lien masqué » ou « Désactivé » —
  voir [Fonctionnalités](Fonctionnalites).

## Voir aussi

- [Guide administrateur](Guide-Admin) pour la clôture de fin
  d'événement, qui referme tous les prêts en cours d'un coup.
- [Fonctionnalités](Fonctionnalites) pour rendre cette page visible par
  tous, ou la masquer.
