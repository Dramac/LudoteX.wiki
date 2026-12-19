# Module Rendez-vous

En dehors de l'événement, beaucoup d'associations se retrouvent
régulièrement pour jouer : une soirée chaque mardi dans un bar, un rendez-vous
le premier jeudi du mois à la médiathèque, une intervention dans une école.
Ce module permet au bureau de **préparer et d'annoncer** ces rendez-vous, de
**compter qui vient**, de **noter les jeux qui ont servi**, de **suivre une
valise** de son départ à son retour, d'en tirer un **bilan**, et de
**préparer ses publications** (une image et un texte à partager), et au
public de les retrouver sur la page **Nos rendez-vous**, ou dans son propre
agenda.

**Aucun jeu n'y est prêté** : les jeux rangés sur place sont joués sur place.
**Aucune donnée personnelle** n'y est gardée.

Les exemples de cette page sont fictifs : « Le Bar du Coin », « La
Médiathèque », « école des Tilleuls », « Armoire du bar », « valise 2 ».

## Les mots du module

- un **lieu** : l'endroit où se tient un rendez-vous (un bar, une
  médiathèque, une école) ;
- un **rendez-vous régulier** : ce qui revient, avec son lieu, son horaire et
  sa règle — « chaque mardi », « le 1er jeudi du mois », « le dernier
  vendredi du mois » ;
- un **rendez-vous** : une date précise. Il a un type : **Soirée**,
  **Intervention** ou **Événement extérieur**.

Le rendez-vous régulier **propose** des dates ; chaque rendez-vous se
retouche ensuite à la main, sans toucher aux autres.

```mermaid
flowchart LR
    R["Rendez-vous régulier<br/>« chaque mardi, 20h – 23h »"] -->|"crée tout seul,<br/>3 mois à l'avance"| V["Rendez-vous<br/>mardi 1er, mardi 8, mardi 15…"]
    V --> D["Déplacer<br/>(date, heures, lieu)"]
    V --> A["Annuler<br/>(reste affiché, barré)"]
    A --> T["Rétablir"]
    R -->|"Autres actions › Archiver…<br/>(page de confirmation)"| X["Rendez-vous à venir retirés<br/>(sauf les retouchés)"]
    P["Ajouter un rendez-vous<br/>(ponctuel)"] --> V
```

## Activer le module

*Réservé à l'administrateur.*

Le module est **désactivé** tant que l'administrateur ne l'a pas activé : une
association sans rendez-vous ne voit rien changer. Le bureau peut tout
préparer avant que l'administrateur l'ouvre au public.

1. Se connecter à l'administration, ouvrir **Fonctionnalités**.
2. Sur la ligne **Nos rendez-vous**, cocher **Visible par tous**.
3. **Enregistrer**.

Le lien apparaît alors dans le menu du public, toute l'année, qu'un
rendez-vous soit annoncé ou non (la page dit alors qu'aucun n'est annoncé
pour le moment) : **Rendez-vous** dans la barre en bas de l'écran, **Nos
rendez-vous** dans le menu du haut sur ordinateur. Voir
[Fonctionnalités](Fonctionnalites) pour les quatre états de la barre. Les écrans du
bureau, eux, restent toujours ouverts à l'administration.

## Préparer les rendez-vous (bureau)

Tout se fait depuis l'administration, thème **Rendez-vous** (le deuxième,
juste sous **Jeux et boîtes**). Deux de ses entrées servent aux rendez-vous
eux-mêmes (les autres, **Valises**, **Communication** et **Bilan des
rendez-vous**, sont décrites plus bas) :

- **Calendrier des rendez-vous** : pour **consulter** les rendez-vous et en
  retoucher un (**Gérer**), et pour compter pendant une soirée (le compteur
  est tout en haut) ;
- **Créer des rendez-vous** : pour créer un **rendez-vous régulier** (le
  bouton est tout en haut), **ajouter un rendez-vous** ponctuel, et gérer
  les **lieux**.

Sur un téléphone, ces entrées sont sur le tableau de bord de
l'administration ; chaque page mène aussi à l'autre (lien **Créer des
rendez-vous** en bas du calendrier, lien **Calendrier des rendez-vous** en
haut de la page de création). Seule l'administration peut écrire ici.

```mermaid
flowchart LR
    A["Administration<br/>thème Rendez-vous"] --> C["Calendrier des rendez-vous<br/>En ce moment, filtres,<br/>un repli par lieu"]
    A --> K["Créer des rendez-vous<br/>réguliers, ponctuel, lieux"]
    C -->|Gérer| F["Fiche d'un rendez-vous<br/>déplacer, annuler, supprimer"]
    K --> R["Créer un rendez-vous régulier"]
    K --> P["Ajouter un rendez-vous"]
    K --> L["Gérer les lieux"]
```

### 1. Les lieux

1. Sur **Créer des rendez-vous**, tout en bas, appuyer sur **Gérer les
   lieux**.
2. Dans **Ajouter un lieu**, remplir **Nom du lieu**, éventuellement
   **Adresse (publiée, facultative)**, et choisir dans **Jeux rangés sur
   place (emplacement)** l'emplacement où sont rangés les jeux de ce lieu
   (voir [Module Rangement](Module-Rangement)), ou **Aucun**.
3. Appuyer sur **Ajouter le lieu**.

Le nom et l'adresse sont **publiés** sur la page des rendez-vous. Chaque
lieu a sa carte, dans la liste **Lieux** :

- les flèches ▲ ▼ changent l'ordre de la liste ;
- **Modifier** ouvre ses champs : les corriger, puis **Enregistrer** ;
- dans ce même **Modifier**, en dernier, **Archiver** retire le lieu des
  menus, tout de suite : les rendez-vous qui le portent le gardent.
  **Réactiver**, au même endroit, le remet.

### 2. Les rendez-vous réguliers

1. Sur **Créer des rendez-vous**, appuyer sur **Créer un rendez-vous
   régulier**, tout en haut de la page (le bouton apparaît dès qu'un lieu
   existe).
2. Remplir **Nom (publié)**, choisir le **Lieu**, le **Type**, l'**Heure de
   début** et l'**Heure de fin**. Une heure de fin plus tôt que le début veut
   dire le lendemain : une soirée de 21h à 1h reste la soirée du jour où
   elle commence. Les heures se choisissent dans une liste, **au quart
   d'heure** (20h, 20h15, 20h30…), qui s'ouvre sur l'heure déjà
   choisie.
3. Dans **Quand**, choisir **Chaque semaine** ou **Un jour du mois**, puis
   le **Jour de la semaine** et, pour un jour du mois, **Lequel dans le
   mois** : 1er, 2e, 3e, 4e ou dernier. (Le « 5e jeudi » n'existe pas tous
   les mois : utilisez **dernier**.)
4. Laisser cochée **Annoncer publiquement** pour que les rendez-vous
   paraissent sur la page publique.
5. Appuyer sur **Créer le rendez-vous régulier**.

Les rendez-vous des **trois prochains mois** sont créés aussitôt, puis au
fil des jours, sans rien faire. Vous revenez sur **Créer des rendez-vous**,
où une phrase le confirme ; les rendez-vous créés sont dans le
**Calendrier des rendez-vous**.

**Modifier** un rendez-vous régulier (règle, horaire, lieu, type, annonce)
recrée ses rendez-vous à venir, **sauf ceux que vous avez déjà retouchés**.
Les rendez-vous passés et celui du jour ne bougent pas.

Pour **archiver** un rendez-vous régulier (il ne crée plus de rendez-vous) :

1. Sur **Créer des rendez-vous**, dans la liste **Rendez-vous réguliers**,
   sur sa ligne, ouvrir **Autres actions**, puis appuyer sur **Archiver…**.
2. La page qui s'ouvre dit combien de rendez-vous à venir seront retirés,
   lesquels restent (ceux que vous avez retouchés, celui du jour, les passés)
   et si certains portent un emplacement ajouté ou une valise prévue.
3. Cocher **Je confirme vouloir archiver « … »**, puis appuyer sur le bouton
   rouge **Archiver le rendez-vous régulier**. **Annuler** ramène à la liste
   sans rien changer.

Un rendez-vous régulier archivé garde sur sa ligne le bouton **Réactiver** :
il recrée ses rendez-vous des trois prochains mois, mais **pas** les
emplacements ajoutés ni les valises prévues de ceux qui avaient été
retirés. Pour un seul soir, annulez plutôt ce rendez-vous (ci-dessous).

### 3. Retrouver un rendez-vous : le calendrier

Le **Calendrier des rendez-vous** montre, sous **En ce moment** (le
rendez-vous en cours et son compteur, voir plus bas), **un bloc par lieu**,
replié : son nom, le nombre de rendez-vous et la date du prochain. Appuyer
sur le nom d'un lieu l'ouvre : ses rendez-vous, mois par mois, chacun avec sa
date, ses heures et ses mentions (**Annulé**, **Non annoncé**, **Déplacé**,
**Ponctuel**). Quand il n'y a qu'un lieu, ou que vous avez choisi un lieu ou
lancé une recherche, les blocs sont déjà ouverts. Un lieu archivé qui a
encore des rendez-vous garde son bloc, marqué **Lieu archivé**.

Pour trouver vite :

- **Période :** **À venir** (au départ : tous les rendez-vous à venir) ou
  **Passés** (du plus récent au plus ancien ; chacun dit combien de
  présents il a eus, ou **Pas encore compté**) ;
- **Lieu :** et **Type :** : un tap sur une valeur ne garde qu'elle ;
  **Tous**, en tête de la ligne, la retire (ces lignes n'apparaissent que
  s'il y a au moins deux lieux, ou deux types, à choisir) ;
- **Rechercher un rendez-vous** : taper un bout du nom du rendez-vous ou du
  lieu, puis **Chercher**. Ni les majuscules ni les accents ne comptent
  (« enigme » trouve « Soirée Énigmes »).

Chaque valeur est une pastille ; celle qui est choisie est pleine et
cochée ✓. Une recherche lancée s'affiche sous **Filtres actifs :** ; sa
croix la retire, **Tout effacer** remet tous les filtres à zéro.

### 4. Retoucher un rendez-vous

Dans le **Calendrier des rendez-vous**, ouvrir le lieu, puis appuyer sur
**Gérer** sous le rendez-vous. La fiche du
rendez-vous commence par un sommaire ; dans l'ordre : **Fréquentation**, les
jeux, les emplacements, **Valises**, **Publier**, **Déplacer ou modifier**,
**Annuler** (ou **Rétablir**), et en dernier, dans le cadre rouge **Actions
définitives**, la suppression.

- **Déplacer ou modifier** : changer la **Date**, les heures (au quart
  d'heure), le **Lieu**, le **Type** ou **Annoncer publiquement**, puis
  **Enregistrer**. Une heure enregistrée avant le passage au quart d'heure
  (20h10, par exemple) reste proposée et choisie : elle est gardée telle
  quelle si vous ne la changez pas. Un
  rendez-vous déplacé ne revient jamais à sa date d'origine : si votre
  rendez-vous du 1er jeudi glisse au 2e jeudi ce mois-ci, rien ne
  réapparaît au 1er jeudi. La page publique dit « Déplacé : il était prévu
  le… ».
- **Annuler le rendez-vous** : écrire un **Motif** court si vous le voulez
  (il est publié — jamais le nom d'une personne), puis appuyer sur le
  bouton. Le rendez-vous reste affiché sur la page publique, barré, avec la
  mention **Annulé** et son motif, jusqu'à sa date : le public venu pour
  rien est le pire cas.
- **Rétablir le rendez-vous** : annule l'annulation.
- **Supprimer le rendez-vous**, tout en bas dans **Actions définitives** :
  cocher la case de confirmation, puis appuyer sur le bouton rouge.
  Définitif, et proposé seulement pour un rendez-vous ajouté à la main, ou
  un rendez-vous à venir. Pour prévenir le public, annulez plutôt. Vous
  revenez au **Calendrier des rendez-vous**.

### 5. Ajouter un rendez-vous ponctuel

Une intervention dans une école, un événement d'une autre structure, une
soirée en plus :

1. Sur **Créer des rendez-vous**, section **Ajouter un rendez-vous**,
   appuyer sur **Ajouter un rendez-vous**.
2. Remplir la **Date**, les heures (au quart d'heure), le **Lieu**, le
   **Type**, et si besoin un **Intitulé (publié, facultatif)**.
3. Cocher **Annoncer publiquement** seulement s'il doit paraître sur la page
   publique (une intervention en classe, en général, non).
4. Appuyer sur **Ajouter le rendez-vous** : sa fiche s'ouvre.

Les rendez-vous d'avant aujourd'hui restent consultables : dans le
**Calendrier des rendez-vous**, **Période :** **Passés**.

## Compter qui vient (bureau)

On compte **des personnes, jamais des noms** : deux chiffres par
rendez-vous, **Présents** et **Dont première venue** (les personnes qui
viennent pour la première fois — une idée de la fidélité, sans rien savoir
de personne). Une première venue compte aussi comme présent.

Un rendez-vous jamais compté reste **Pas encore compté** : ce n'est pas
« 0 présent », et le bilan ne le prend jamais pour 0.

### Pendant le rendez-vous : le compteur

1. Sur le téléphone, toucher **Rendez-vous** dans le menu (ou **Nos
   rendez-vous**, sous **Plus**). Connecté comme bureau, le rendez-vous en
   cours est tout en haut, sous **En ce moment**, avec son compteur. Le
   même compteur est aussi en tête du **Calendrier des rendez-vous**.
2. À chaque arrivée, appuyer sur **+ 1 présent** ; pour quelqu'un qui vient
   pour la première fois, sur **+ 1 première venue** (il compte aussi comme
   présent).
3. Un appui de trop ? **− 1 présent** ou **− 1 première venue** défait le
   « + » de sa ligne.

Après chaque appui, la page revient au même endroit, et une phrase sous les
boutons redit le chiffre (« Un présent de plus. 7 présents, dont 2 premières
venues. »). Les boutons ne bougent pas : on peut compter les arrivées à la
suite, sans regarder. À plusieurs, sur plusieurs téléphones, chacun compte :
rien ne s'écrase.

Un rendez-vous paraît **En ce moment** d'**une heure avant** son début à
**trois heures après** sa fin. En dehors, la page **Nos rendez-vous**
affiche **Pour le bureau** et un lien **Gérer les rendez-vous**, et son
compteur reste sur sa fiche (**Gérer**, bloc **Fréquentation**), à partir
du jour du rendez-vous. Les visiteurs ne voient ni le compteur ni ces
liens.

### Après le rendez-vous : saisir le total

Pour un groupe arrivé d'un coup, une soirée comptée sur papier, le
lendemain ou pour corriger :

1. Ouvrir le rendez-vous (**Gérer**, ou **Saisir le total** sous le
   compteur).
2. Dans **Saisir le total**, remplir **Présents** et **Dont première
   venue** (vide : aucune première venue).
3. Appuyer sur **Enregistrer**.

Le total **remplace** ce que le compteur avait atteint. Pour revenir à
« pas encore compté » (un comptage fait sur le mauvais rendez-vous), **vider
les deux champs** puis **Enregistrer**.

```mermaid
flowchart LR
    N["Pas encore compté"] -->|"+ 1 présent<br/>ou total saisi"| C["Compté<br/>7 présents, dont 2 premières venues"]
    C -->|"+ / − ou nouveau total"| C
    C -->|"les deux champs vidés"| N
```

## Les jeux d'un rendez-vous (bureau)

Chaque lieu a ses jeux sur place : sur l'écran **Lieux**, le lieu est relié à
un **emplacement de rangement** (par exemple « Armoire du bar »). Les jeux
d'un rendez-vous sont ceux de **ses emplacements** : celui du lieu, plus
ceux que vous ajoutez (une valise qu'on apporte ce soir-là).

```mermaid
flowchart LR
    L["Emplacement du lieu<br/>« Armoire du bar »"] --> J["Jeux disponibles<br/>au rendez-vous"]
    V["Emplacement ajouté<br/>« Valise 1 »"] --> J
    J --> S["Au scan :<br/>« Joué ce soir »"]
    J --> F["En fin de rendez-vous :<br/>la liste à cocher"]
    S --> B["Bilan des jeux"]
    F --> B
```

### Les jeux disponibles

Sur la fiche d'un rendez-vous (**Gérer**), bloc **Jeux disponibles** :

- l'emplacement du lieu est rappelé (« l'emplacement du lieu ») ; il se
  change sur l'écran **Lieux** et vaut alors pour tous les rendez-vous de ce
  lieu ;
- **Ajouter un emplacement** : choisir dans le menu, puis **Ajouter** ;
- **Retirer** enlève un emplacement ajouté (les jeux déjà notés restent).

Le public voit aussi les jeux d'un lieu : au catalogue, la ligne **Jeux
rangés à :** propose chaque lieu non archivé relié à un emplacement, et ne
montre que les jeux rangés à l'emplacement **du lieu** (pas les
emplacements ajoutés à un rendez-vous). Le nom de l'emplacement n'y est
jamais écrit. Voir [Module Prêt](Module-Pret). Sur la page **Nos
rendez-vous**, chaque rendez-vous mène à ces jeux par **Voir les jeux**, et
montre la liste de ses jeux, valises comprises, s'il en a 20 au plus (voir
[Ce que voit le public](#ce-que-voit-le-public)).

### Pendant le rendez-vous : « Joué ce soir »

Connecté à l'administration, scannez une boîte avec le **Scanner** de
LudoteX. Pendant un rendez-vous en cours (d'une heure avant le début à trois
heures après la fin), l'écran du jeu propose **Joué ce soir** à la place des
boutons de prêt — **Joué aujourd'hui** pour un rendez-vous qui commence
avant 17h.

1. Appuyer sur **Joué ce soir**.
2. Vous revenez au scanner, prêt pour la boîte suivante, avec la phrase
   « « Catan » noté comme joué ce soir. »
3. Une erreur ? **Annuler cette note**, juste sous la phrase.

Bon à savoir :

- scanner deux fois la même boîte ne la compte qu'une fois : on note
  **quels** jeux ont servi, pas le nombre de parties ;
- une boîte rangée ailleurs est notée quand même. La phrase ajoute « Ce jeu
  n'est pas rangé à ce lieu. » et propose **Le ranger à « Armoire du
  bar »** si elle doit y rester ;
- deux rendez-vous en même temps : un bouton par rendez-vous, choisissez le
  vôtre ;
- pour prêter quand même, **Prêt et retour** ouvre l'écran habituel ;
- avec l'appareil photo du téléphone, le QR ouvre la fiche du jeu : le même
  bouton **Joué ce soir** y est, en haut.

Un bénévole qui n'a que l'accès bénévole ne voit **rien** de tout cela : son
écran de prêt reste le même.

### En fin de rendez-vous : la liste à cocher

Sur la fiche du rendez-vous, bloc **Jeux joués** : les jeux de chaque
emplacement, une case par boîte, déjà cochée si elle a été notée au scan ;
puis les jeux **Notés hors de ses emplacements**.

1. Cocher les jeux qui ont servi, décocher une erreur.
2. **Enregistrer**. La phrase dit combien de jeux ont été ajoutés ou
   retirés.

La liste se remplit le jour même ou plus tard, pas avant le rendez-vous. Une
boîte retirée du catalogue n'y paraît plus ; ses notes passées restent.

## Les valises (bureau)

Pour une intervention ou un événement extérieur, une valise part avec ses
jeux. Une valise, c'est un **emplacement de rangement** comme un autre
(« valise 2 ») : ses jeux y sont rangés par le **Rangement**. Ce ne sont
**pas des prêts** : au comptoir, ces jeux ne sont pas « sortis ».

En bas du **Calendrier des rendez-vous**, lien **Valises** (aussi dans
l'administration, thème **Rendez-vous**) : les sorties **En cours**, puis
les **Passées**.

```mermaid
flowchart LR
    R["Ranger les jeux<br/>dans « valise 2 »"] --> P["Faire partir une valise<br/>(contenu figé)"]
    P --> I["Imprimer la liste<br/>(dans la valise)"]
    P --> C["Contrôler le retour<br/>(scanner chaque boîte)"]
    C --> T["Terminer le retour"]
    T --> M["Manquants :<br/>Retrouvé ou Signaler"]
```

### Faire partir une valise

1. Ranger d'abord les jeux dans la valise (mode rangement du scanner, ou
   **Ranger les jeux** dans **Rangement**).
2. Dans **Valises**, bloc **Faire partir une valise** : choisir la
   **Valise** (le menu dit combien de jeux elle porte), la **Date de
   départ** (la veille, si elle part la veille) et les **Rendez-vous
   concernés** — un ou plusieurs, ou aucun. Depuis la fiche d'un rendez-vous,
   **Faire partir une valise pour ce rendez-vous** le coche d'avance.
3. Appuyer sur **Faire partir une valise**. La phrase dit combien de jeux
   partent.

Le contenu est **figé** : la liste dit ce qui était dans la valise ce
jour-là, même si vous rangez autrement ensuite. La valise s'ajoute aussi aux
**Jeux disponibles** de chaque rendez-vous coché.

**Imprimer la liste** donne une page à glisser dans la valise : à l'école,
il n'y a souvent ni wifi ni réseau. Une case par jeu, à cocher au retour à
la main.

Une erreur au départ ? **Corriger** change la date et les rendez-vous, puis
**Enregistrer**. Pour reprendre le contenu, la sortie s'annule tant
qu'aucun jeu n'a été contrôlé, puis la valise repart :

1. Tout en bas de la fiche de la sortie, dans le cadre rouge **Actions
   définitives**, cocher **Je confirme l'annulation de cette sortie**.
2. Appuyer sur le bouton rouge **Annuler la sortie**. La sortie disparaît
   avec sa liste ; la valise peut repartir.

La fiche d'une sortie se lit de haut en bas : ce qu'il reste à faire
(**Manquants**), le **Contenu au départ**, **Corriger**, **Rouvrir le
contrôle** pour un retour terminé, puis les **Actions définitives**.

### Contrôler le retour

Sur la fiche de la sortie, **Contrôler le retour** ouvre un écran avec son
propre scanner.

1. Scanner chaque boîte qui sort de la valise : elle est notée **Revenu**,
   et la caméra attend la suivante. L'écran dit où vous en êtes (« 6 sur 8
   revenus ») et ce qui reste.
2. Quand tout est passé, **Terminer le retour**. Ce qui n'a pas été scanné
   est noté **Manquant** ; la phrase au-dessus du bouton le rappelle avant.

Bon à savoir :

- une boîte scannée deux fois ne compte qu'une fois ;
- une boîte qui n'était pas dans la valise au départ est signalée, rien
  n'est noté ; **La ranger dans la valise** l'y range si elle doit y rester ;
- sans caméra : taper le code de la boîte puis **Noter revenu**, ou cocher
  les jeux dans **Sans caméra : cocher les jeux revenus** puis
  **Enregistrer** ;
- un retour terminé par erreur : sur la fiche de la sortie, **Rouvrir le
  contrôle**, tant qu'aucun manquant n'a été signalé.

### Les manquants

Sur la fiche de la sortie, bloc **Manquants**, chaque jeu manquant a ses
issues :

- **Retrouvé** : il est revenu après coup, même des jours plus tard ;
- **Signaler** : choisir une catégorie, puis **Signaler**. Une entrée part
  dans le carnet de maintenance, avec une phrase écrite par l'application
  (« Manquant au retour de « valise 2 », sortie du 29 novembre 2026. ») ;
- **Toujours manquant** : rien à faire, il reste noté manquant, ici et au
  bilan.

## Annoncer un rendez-vous (bureau)

LudoteX **prépare** de quoi annoncer vos rendez-vous sur un réseau social et
dans votre lettre d'information : une image à vos couleurs et à votre logo,
et le texte qui va avec. **Il ne publie rien et n'envoie aucun e-mail** :
c'est vous qui publiez, avec votre téléphone ou votre outil habituel.

### Un rendez-vous

Sur la fiche d'un rendez-vous, section **Publier** :

1. **Copier le texte** : le texte de la publication (le rendez-vous, sa date
   en toutes lettres, ses heures, son lieu et l'adresse de la page **Nos
   rendez-vous**). Vous pouvez le retoucher dans la zone avant de copier ;
   rien de ce que vous y tapez n'est enregistré.
2. **Partager l'image** : choisir le format, **Carré (publication)** ou
   **Vertical (story)**, puis toucher **Partager l'image**. Le téléphone
   propose ses applications ; choisissez celle du réseau social. Sur un
   ordinateur, le bouton s'appelle **Télécharger l'image** : l'image arrive
   dans vos téléchargements.
3. **Coller le texte** dans la publication.

Le texte ne part pas avec l'image : les réseaux sociaux l'ignorent. C'est
pourquoi on le copie d'abord.

Sous l'image, le **Texte alternatif de l'image** décrit l'image aux
personnes qui ne la voient pas : copiez-le dans le champ « Texte
alternatif » de la publication si le réseau social en propose un.

Selon le rendez-vous, la section change :

- **pas annoncé publiquement** : pas d'image ni de texte. Le bouton
  **Annoncer publiquement** l'annonce en un geste, puis le kit apparaît ;
- **annulé** : pas d'image (elle se lirait comme une annonce), mais un
  **Texte de l'annulation** à copier, pour prévenir celles et ceux qui
  comptaient venir ;
- **passé** : rien à annoncer.

### Le programme du mois

Dans l'administration, thème **Rendez-vous**, entrée **Communication**
(aussi en bas du **Calendrier des rendez-vous** et de la section
**Publier** d'une fiche). Choisir le mois (le mois en cours ou le
suivant) : la page reprend les mêmes trois gestes pour tous les rendez-vous
annoncés publiquement du mois, à partir d'aujourd'hui. Les rendez-vous
annulés ou non annoncés n'y sont pas, et la page dit combien.

Quand le mois est chargé, le programme se découpe en **plusieurs images**
(au-delà de quatre rendez-vous en carré, de sept en vertical), pour rester
lisible sur un téléphone : publiez-les ensemble.

### Pour la lettre

En bas de la page **Communication**, la section **Pour la lettre** donne, à
copier : le programme du mois avec ses liens, le **Lien de la page « Nos
rendez-vous »** et le **Lien d'abonnement à l'agenda** (ajouté à l'agenda
d'un téléphone, il garde tous vos rendez-vous publics à jour). L'image du
programme se télécharge au-dessus et s'insère dans la lettre comme une
autre.

## Le bilan des rendez-vous (bureau)

En bas du **Calendrier des rendez-vous**, lien **Bilan des rendez-vous** (aussi dans
l'administration, thème **Rendez-vous**). Il est séparé des
**Statistiques**, qui restent celles de l'événement. C'est une page faite
pour un ordinateur : sur un téléphone, elle reste lisible, et ses tableaux
et son graphique se font défiler de côté avec le doigt.

1. Choisir la **Période** : un raccourci (**12 derniers mois**, **Année**
   en cours ou précédente, **Saison** de septembre à août), ou deux dates
   **Du** et **Au** puis **Afficher**.
2. Lire la **Synthèse** : les présents, les rendez-vous comptés, la moyenne
   par rendez-vous compté, les premières venues et leur part.
3. Plus bas : **Présents par mois** (la tendance, en graphique puis en
   tableau), **Par lieu**, **Par rendez-vous régulier** et **Par type**.

Ce qu'il faut savoir pour un dossier :

- seuls les rendez-vous **comptés** entrent dans les totaux et les
  moyennes. Ceux qui ne le sont pas encore sont listés en tête, avec
  **Compter** : complétez-les avant d'exporter ;
- les rendez-vous **annulés** sont à part, hors bilan ;
- un rendez-vous **déplacé** compte pour le lieu où il s'est réellement
  tenu, et pour son rendez-vous régulier.

**Télécharger le bilan (PDF)** donne une page à joindre à un dossier ;
**Tout en Excel** donne tous les tableaux et la liste des rendez-vous de la
période.

En bas du bilan, la section **Jeux** : **Les plus joués** (le nombre de
rendez-vous où chaque jeu a servi, et la dernière fois) et, par emplacement,
les jeux **Jamais joués** sur la période. Elle ne compte que les
rendez-vous où au moins un jeu a été noté : un rendez-vous où personne n'a
rien noté ne dit pas qu'aucun jeu n'a servi. L'Excel en porte deux feuilles,
**Jeux les plus joués** et **Jeux jamais joués** ; le PDF n'en parle pas.

Encore en dessous, la section **Valises** : sur la période (jour de
départ), les sorties, les jeux partis, revenus, manquants et retrouvés après
coup, puis les **Manquants non retrouvés**. L'Excel en porte une feuille,
**Valises** ; le PDF n'en parle pas.

Sur la fiche d'un jeu (administration, **Jeux**), le bloc **Prêts et
rendez-vous** met côte à côte ses prêts à l'événement et le nombre de
rendez-vous où il a été joué.

## Ce que voit le public

La page **Nos rendez-vous** (`/rendez-vous`) montre les rendez-vous à venir
**annoncés publiquement**, mois par mois, comme la vue « planning » d'un
agenda. Chaque rendez-vous est une carte : à gauche, la date d'un coup d'œil
(« jeu. 17 déc. ») ; à droite, le nom, le type et les heures, le nom du lieu
et, en dessous, son adresse en petit, précédée d'une épingle 📍. Appuyer sur
l'adresse ouvre la carte (Google Maps, ou l'application de carte du
téléphone) sur ce lieu ; un lieu sans adresse n'a pas de lien. Sur un ordinateur, les cartes d'un
mois se rangent côte à côte, sur deux ou trois colonnes ; sur un téléphone,
l'une sous l'autre. Un rendez-vous non annoncé n'y paraît pas ; un
rendez-vous annulé reste affiché, barré, avec la mention **Annulé** et son
motif ; un rendez-vous déplacé dit la date où il était prévu.

- **S'abonner à l'agenda**, dans la carte **Recevoir nos rendez-vous dans
  votre agenda** en bas de la page (le lien **S'abonner à l'agenda** sous le
  titre y mène) : ajoute tous les rendez-vous à l'agenda du
  téléphone ou de l'ordinateur, qui se met à jour tout seul. Un rendez-vous
  déplacé change de date ; un rendez-vous annulé y est retiré ou marqué
  annulé, selon l'agenda. L'abonnement prend toujours **tous** les
  rendez-vous, quel que soit le filtre choisi sur la page.
- **Ajouter à mon agenda**, sous chaque rendez-vous : ajoute celui-là seul.

### Sur la page d'accueil

La page d'accueil montre aussi les **Prochains rendez-vous** : les trois
premiers de la page **Nos rendez-vous**, annulés compris (barrés, avec la
mention **Annulé**), sous la même forme, sans la liste de leurs jeux. Le lien
**Voir tous les rendez-vous** ouvre la page complète. Sur un ordinateur, ils
sont dans la colonne de droite. Le bloc n'apparaît pas :

- quand le module **Nos rendez-vous** n'est pas visible par ce visiteur (en
  **Accessible, lien masqué**, le public ne le voit pas, les bénévoles si) ;
- quand aucun rendez-vous n'est annoncé ;
- **les jours de l'événement** : l'accueil est alors à l'événement.

### Choisir un lieu ou un type

En haut de la page, la ligne **Lieu :** propose, en pastilles, **Tous** puis
chaque lieu qui a au moins un rendez-vous à venir : appuyer sur un lieu pour
ne garder que ses rendez-vous, sur **Tous** pour les revoir tous. La ligne
**Type :** fait de même avec **Soirée**, **Intervention** et **Événement
extérieur**. Une ligne n'apparaît que si elle offre au moins deux choix :
avec un seul lieu, il n'y a rien à choisir.

Le choix en cours est la pastille pleine, cochée ✓ ; au départ, c'est
**Tous**. L'adresse de la page filtrée peut se partager telle quelle.

### Les jeux d'un rendez-vous

Sous un rendez-vous qui a des jeux (voir [Les jeux d'un rendez-vous
(bureau)](#les-jeux-dun-rendez-vous-bureau)) :

- **Voir les jeux** ouvre le catalogue sur les jeux rangés à ce lieu (la
  ligne **Jeux rangés à :** du catalogue, déjà choisie), avec leur
  disponibilité ;
- s'il y a **20 jeux au plus**, leur liste est aussi là, repliée : appuyer
  sur **Les 14 jeux sur place** (par exemple) pour la déplier. Un même jeu
  en deux boîtes ne compte qu'une fois ; chaque nom mène à la fiche du jeu.
  Au-delà de 20 jeux, le lien seul.

Une **valise ajoutée** à un rendez-vous compte avec les jeux du lieu dans la
liste repliée. Le catalogue, lui, ne montre que les jeux rangés au lieu :
le lien le dit alors, par exemple « Voir les jeux (plus 3 jeux apportés pour
ce rendez-vous) ». Un rendez-vous annulé ne montre aucun jeu.

Le public ne voit jamais le **nom d'un emplacement** (« Armoire du bar »,
« valise 2 »), ni **aucun chiffre de fréquentation**, ni les jeux joués,
ni sur la page ni dans l'agenda.

## Si ça ne marche pas

- **« Module indisponible » sur la page publique** : le module est
  désactivé. L'activer dans **Fonctionnalités** (voir plus haut).
- **Rendez-vous n'apparaît pas dans le menu du public** : le module n'est
  pas **Visible par tous** (**Fonctionnalités**, ligne **Nos rendez-vous**).
- **Pas de Prochains rendez-vous sur la page d'accueil** : même cause, ou
  aucun rendez-vous n'est annoncé, ou c'est un jour de l'événement (le bloc
  revient le lendemain). Si un rendez-vous régulier attendu manque, ouvrir
  la page **Nos rendez-vous** : elle prépare les rendez-vous des trois
  prochains mois, que l'accueil se contente de lire ; il y paraît ensuite.
- **Un rendez-vous manque sur la page publique** : il n'est pas annoncé
  publiquement, ou il est passé. Cocher **Annoncer publiquement** sur sa
  fiche.
- **Pas de compteur sur Nos rendez-vous** : vous n'êtes pas connecté
  comme bureau sur ce téléphone (toucher **Connexion du bureau**, tout en
  bas de la page), ou aucun rendez-vous n'est en cours (la carte dit alors
  **Pour le bureau**).
- **Je ne trouve plus où créer un rendez-vous régulier** : il est sur la
  page **Créer des rendez-vous** (thème **Rendez-vous**), tout en haut.
  Le calendrier ne sert plus qu'à consulter.
- **Je ne trouve plus « Hors événement » ni « Programme du mois »** : le
  thème s'appelle **Rendez-vous**, juste sous **Jeux et boîtes**, et le
  programme du mois se prépare depuis son entrée **Communication**.
- **Le bouton « Créer un rendez-vous régulier » n'apparaît pas** : aucun
  lieu n'est encore créé, ou tous sont archivés. Sur **Créer des
  rendez-vous**, appuyer sur **Gérer les lieux** et en ajouter un.
- **Je ne trouve plus les rendez-vous passés** : dans le **Calendrier des
  rendez-vous**, choisir **Période :** **Passés**. Un ancien favori vers la
  page des rendez-vous passés mène au même endroit.
- **Le calendrier ne montre pas le rendez-vous que je cherche** : ouvrir le
  bloc de son lieu (appuyer sur le nom du lieu) ; vérifier la **Période**
  (**À venir** ou **Passés**), les pastilles cochées des lignes **Lieu :**
  et **Type :** (appuyer sur **Tous** pour retirer un choix) et la
  recherche.
- **« Aucun rendez-vous à venir ne correspond à ces filtres »** (ou
  « passé ») dans le calendrier : la phrase dit quels filtres sont posés ;
  appuyer sur **Retirer le filtre …** sous la phrase, ou sur **Tous** dans
  la ligne du filtre.
- **L'heure voulue n'est pas dans la liste** : les heures vont de quart
  d'heure en quart d'heure ; choisir la plus proche. Une heure déjà
  enregistrée hors quart d'heure reste proposée pour ce rendez-vous.
- **« Rien n'a été enregistré : corrigez les champs signalés. »** : une date
  ou une heure illisible, ou un lieu archivé entre-temps. La phrase sous le
  champ dit quoi corriger ; ce que vous aviez tapé est resté dans le
  formulaire.
- **Un rendez-vous n'apparaît pas sur la page publique** : vérifier qu'il est
  coché **Annoncer publiquement**, et qu'il n'est pas passé.
- **Pas de « Voir les jeux » ni de liste sous un rendez-vous** : son lieu
  n'est relié à aucun emplacement, ou l'emplacement ne contient aucun jeu
  (ou le rendez-vous est annulé). Dans **Créer des rendez-vous**, ouvrir
  **Gérer les lieux**, **Modifier** le lieu et choisir son emplacement dans
  **Jeux rangés sur place (emplacement)** ; puis
  ranger les jeux à cet emplacement (voir [Module Rangement](Module-Rangement)).
- **La liste des jeux est là, mais pas « Voir les jeux »** : le module est
  réglé sur **Accessible, lien masqué** dans **Fonctionnalités**. La page
  reste ouverte à qui connaît son adresse, mais le catalogue ne propose le
  choix d'un lieu qu'aux bénévoles : le lien est donc masqué aux visiteurs,
  qui gardent la liste repliée (ou le nombre de jeux, au-delà de 20). Pour
  le montrer à tous, choisir **Visible par tous**. Même chose quand le lieu
  est archivé : la liste reste, le lien disparaît.
- **« Aucun rendez-vous à venir ne correspond à ces filtres. »** : le lieu
  et le type choisis n'ont aucun rendez-vous en commun. Appuyer sur
  **Retirer le filtre …** sous la phrase, ou sur **Tous** dans la ligne
  **Lieu :** ou **Type :**.
- **Je ne trouve pas le bouton « S'abonner à l'agenda »** : il est en bas de
  la page **Nos rendez-vous**, après la liste ; le lien **S'abonner à
  l'agenda** sous le titre y mène.
- **L'adresse ouvre le mauvais endroit sur la carte** : la carte cherche
  « nom du lieu, adresse » telle que le bureau l'a écrite. Corriger
  l'adresse dans **Gérer les lieux** (**Modifier** le lieu) : numéro, rue,
  code postal et ville suffisent. Sans adresse, le lieu n'a pas de lien.
- **Les lignes « Lieu : » ou « Type : » n'apparaissent pas** : il n'y a
  qu'un seul lieu (ou un seul type) parmi les rendez-vous à venir ; il n'y a
  rien à choisir.
- **La ligne « Jeux rangés à : » n'apparaît pas au catalogue** : le module
  est désactivé, ou aucun lieu non archivé n'est relié à un emplacement.
  Dans **Créer des rendez-vous**, ouvrir **Gérer les lieux**, **Modifier** le
  lieu et choisir son emplacement dans
  **Jeux rangés sur place (emplacement)**.
- **On me redemande le mot de passe en pleine soirée** : la connexion à
  l'administration dure 8 heures et se perd quand le serveur redémarre.
  Après le mot de passe, vous revenez sur la page que vous aviez ouverte.
  Avec le **mot de passe du bureau**, le téléphone reste connecté d'un jour
  sur l'autre, et toutes les pages des rendez-vous lui sont ouvertes.
- **« Cochez la case pour confirmer l'archivage : rien n'a été archivé. »** :
  la case de la page d'archivage n'était pas cochée. La cocher, puis
  appuyer de nouveau sur **Archiver le rendez-vous régulier**.
- **« Cochez la case pour confirmer la suppression. »** : sur la fiche, la
  case de **Supprimer le rendez-vous** n'était pas cochée ; rien n'a été
  supprimé. La cocher, puis appuyer de nouveau sur le bouton.
- **Je ne trouve plus Archiver sur un lieu ou un rendez-vous régulier** :
  pour un lieu, il est dans **Modifier** ; pour un rendez-vous régulier,
  dans **Autres actions**.
- **Un rendez-vous régulier archivé par erreur** : appuyer sur **Réactiver**
  sur sa ligne. Ses rendez-vous à venir reviennent ; les emplacements ajoutés
  et les valises prévues de ces soirs sont à refaire.
- **Un rendez-vous supprimé par erreur** : il n'y a pas de corbeille. Le
  recréer avec **Ajouter un rendez-vous**. S'il était compté, son total part
  avec lui (la confirmation le dit) : le ressaisir dans **Saisir le total**.
- **Le rendez-vous de ce soir n'apparaît pas sous « En ce moment »** : il
  n'y paraît qu'à partir d'une heure avant son début, et pas s'il est
  annulé. Vérifiez sa date et ses heures (**Gérer**) ; vous pouvez aussi
  compter depuis sa fiche, bloc **Fréquentation**.
- **« Le compteur s'ouvre le jour du rendez-vous »** : le rendez-vous est à
  venir. Si sa date est fausse, corrigez-la dans **Déplacer ou modifier**.
- **Un chiffre est faux** : **− 1 présent** ou **− 1 première venue**
  défait un appui ; pour tout reprendre, **Saisir le total** (le total
  remplace le compteur). « Rien à retirer » veut dire que le chiffre est déjà
  à 0.
- **« Les premières venues font partie des présents »** : il y a plus de
  premières venues que de présents. Corrigez l'un des deux nombres ; ce que
  vous aviez tapé est resté dans le formulaire.
- **Un rendez-vous annulé a eu lieu finalement** : sur sa fiche, bloc
  **Fréquentation**, appuyer sur **Rétablir le rendez-vous**, puis compter.
  Tant qu'il est annulé, il n'entre pas dans le bilan.
- **Le bilan annonce des rendez-vous « pas encore comptés »** : ouvrez-les
  avec **Compter** et saisissez leur total. Un rendez-vous où personne n'est
  venu se saisit **0**, pas en laissant vide.
- **Le bouton « Joué ce soir » n'apparaît pas** : il faut être connecté à
  l'administration **sur ce téléphone**, et qu'un rendez-vous soit en cours
  (d'une heure avant son début à trois heures après sa fin, et pas annulé).
  Vérifiez la date et les heures du rendez-vous (**Gérer**). Après coup,
  cochez le jeu dans la liste **Jeux joués** de sa fiche.
- **Un jeu manque à la liste à cocher** : il n'est rangé dans aucun
  emplacement du rendez-vous. Ajoutez son emplacement dans **Jeux
  disponibles**, ou scannez la boîte pendant le rendez-vous puis **Le ranger
  à …**. Une boîte retirée du catalogue n'y paraît plus.
- **Le scan range la boîte au lieu de la noter** : le mode rangement est
  actif sur ce téléphone (bandeau bleu en haut). Appuyer sur **Quitter**,
  puis scanner de nouveau.
- **« Ce rendez-vous n'a pas encore eu lieu : la liste s'ouvre le jour
  même. »** : le rendez-vous est à venir. Si sa date est fausse, corrigez-la
  dans **Déplacer ou modifier**.

- **La valise n'apparaît pas dans le menu « Valise »** : elle est déjà
  partie (sa sortie est **En cours** : contrôlez son retour), ou son
  emplacement est archivé (le réactiver dans **Rangement**). Une valise
  marquée « vide » n'a aucun jeu rangé : rangez-les d'abord.
- **« … est vide : aucune boîte du parc n'y est rangée »** : aucun jeu
  n'est rangé dans cette valise. Rangez-les (mode rangement du scanner),
  puis faites-la partir.
- **Un jeu en trop au retour** (« n'était pas dans la valise au départ ») :
  rien n'est noté. S'il doit rester dans la valise, **La ranger dans la
  valise** ; sinon, rangez-le à sa place habituelle.
- **Le scan n'avance pas** : la caméra est refusée ou le QR est illisible.
  Tapez le code de la boîte puis **Noter revenu**, ou cochez les jeux dans
  **Sans caméra : cocher les jeux revenus**. L'appareil photo du téléphone
  ne sert pas ici : il ouvre la fiche du jeu, pas le contrôle.
- **Un manquant retrouvé après coup** : sur la fiche de la sortie, bloc
  **Manquants**, **Retrouvé**. S'il a déjà été signalé, refermez aussi son
  entrée du carnet (**Marquer traité**).
- **« Cochez la case pour confirmer l'annulation de la sortie. »** : la
  case de **Actions définitives** n'était pas cochée ; rien n'a été
  annulé. Cochez-la, puis **Annuler la sortie** de nouveau.
- **« Le contrôle du retour est commencé : la sortie ne s'annule plus. »** :
  un jeu a déjà été noté revenu. Terminez le retour ; corrigez la date ou
  les rendez-vous dans **Corriger**.
- **« Un manquant a déjà été signalé au carnet : le contrôle ne se rouvre
  plus. »** : notez **Retrouvé** les jeux revenus depuis.

- **« Partager l'image » ne propose pas le réseau social** : son
  application n'est pas installée sur le téléphone, ou elle n'accepte pas
  les images partagées. Touchez **Télécharger l'image** (ou, si le bouton
  dit **Partager l'image**, choisissez « Enregistrer l'image »), puis
  publiez-la depuis l'application, en choisissant l'image dans vos photos.
- **Le texte n'apparaît pas dans la publication** : c'est normal, le réseau
  social ne reprend pas le texte d'un partage. Touchez d'abord **Copier le
  texte**, puis collez-le dans la publication (appui long, « Coller »).
- **« Copier le texte » ne copie pas** : le navigateur a refusé ; la phrase
  le dit et le texte est déjà sélectionné. Appuyez longuement dessus, puis
  choisissez « Copier ».
- **Un nom long est coupé sur l'image** (points de suspension) : l'image
  garde une taille de texte lisible et coupe ce qui dépasse. Raccourcissez
  l'intitulé ou le nom du lieu, ou essayez le format **Vertical (story)**,
  plus haut. Le texte à copier, lui, est toujours complet.
- **Un émoji de l'intitulé n'est pas sur l'image** : l'image ne sait pas
  les dessiner et les retire ; le texte à copier les garde.
- **L'image ne porte pas de logo** : aucun logo n'est déposé. Déposez-le
  dans **Identité** (voir le [Guide administrateur](Guide-Admin)).

## Voir aussi

- [Guide administrateur](Guide-Admin)
- [Fonctionnalités](Fonctionnalites)
- [Module Rangement](Module-Rangement) — les emplacements reliés aux lieux,
  le mode rangement pendant un rendez-vous, et ranger les jeux d'une valise.
- [RGPD](Rgpd)
