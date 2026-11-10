# Module Écran de salle

Un tableau de bord conçu pour être **projeté sur un écran ou une TV**
pendant l'événement, à l'adresse `/live`. Il donne un panorama en temps réel
de ce qui se passe, sans qu'aucune action n'y soit possible : c'est un
écran d'affichage, pas un outil de travail.

## Ce qu'affiche l'écran

L'écran est organisé en deux bandes, pensées pour un téléviseur 16/9 ou
16/10 lu à distance :

- **en haut**, le bandeau d'annonce et les chiffres à gauche, le flux des
  prêts et retours à droite ;
- **en bas**, qui occupe les deux tiers de la hauteur, les tournois à gauche
  et les animations à droite.

Dans le détail :

- Le nombre de jeux **sortis** / **disponibles** / au total, et le nombre de
  **tournois en cours**.
- Les **tournois en cours**, avec leur nom, leur lieu et le nombre de
  joueurs.
- Les **tournois à venir** dans les deux prochaines heures : l'horaire en
  gros à gauche, puis le nom, le lieu et les places — par exemple
  « 4 places libres / 12 », ou **complet**, ou **inscriptions ouvertes**
  pour un tournoi sans nombre de places fixé. Le prochain est mis en avant
  et porte le délai (« dans 12 min »).
- Les **animations à venir** dans les deux prochaines heures (voir
  [Module Programme](Module-Programme)) : ateliers, initiations, temps
  forts, présentés de la même façon. Une animation **annulée** reste
  affichée pendant son créneau, barrée et marquée « annulé » — des visiteurs
  l'attendent, mieux vaut l'annoncer que la faire disparaître sans
  explication.
- Un **flux des derniers mouvements** (prêts et retours), avec le nom du
  jeu, l'heure, et une pastille de couleur : orange pour une sortie, vert
  pour un retour.

Les panneaux s'adaptent d'eux-mêmes : un panneau sans rien à montrer laisse
sa place aux autres, plutôt que d'afficher un cadre vide.

Quand une liste est plus longue que la place disponible, elle se termine par
**« et 3 autres… »** : l'écran ne fait jamais disparaître des éléments sans
le dire. Si cette mention apparaît souvent sur les tournois ou les
animations, c'est le signe qu'il y a beaucoup à annoncer — vous pouvez
libérer de la place en décochant un panneau dont vous n'avez pas besoin
(voir « Choisir les panneaux affichés » plus bas).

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

## Le titre affiché

Le texte affiché en haut de l'écran de salle est le **nom de l'événement**,
saisi dans `/admin` → **Gestion de l'événement** (voir
[Guide administrateur](Guide-Admin)) — par exemple « Festival du Jeu 2026 ».
Tant qu'aucun nom n'est renseigné, c'est le **nom de l'association** qui
s'affiche.

Il n'y a **rien à saisir sur la page « Écran de salle »** pour cela : elle se
contente de rappeler le titre en vigueur, avec un lien pour aller le changer
au bon endroit. Le nom de l'événement se règle une fois et sert partout — en
salle, mais aussi sur la page d'accueil, le programme et les tournois.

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

### Une situation, jamais une personne

L'écran de salle est **public** : n'importe qui peut le lire, dans la salle
comme sur internet. Une annonce décrit donc une situation, **jamais une
personne** — pas de nom ni de prénom. Pour un enfant qui a perdu ses parents,
écrire par exemple « Un enfant attend ses parents à l'accueil » : cela suffit
pour que les parents viennent, sans afficher son nom. La consigne est rappelée
sous le champ.

### Une durée toujours limitée

Toute annonce a une **durée d'affichage en minutes**, obligatoire : le champ
est prérempli avec **30 minutes**, et une annonce reste affichée **12 heures
au plus**. Des boutons **15 min**, **30 min**, **1 h**, **4 h** et **12 h**
remplissent ce champ en un tap. Passé ce délai, le bandeau disparaît tout
seul, sans rien à faire.

Une durée vide, à zéro ou mal tapée ne bloque jamais l'annonce : elle est
affichée pour 30 minutes, et le message de confirmation le dit. Une durée
de plus de 12 heures est ramenée à 12 heures, et le message le dit aussi.

Pour retirer une annonce avant la fin de sa durée, utiliser le bouton
**Effacer l'annonce**.

### Une annonce terminée est effacée

Quand sa durée est écoulée, l'annonce n'est pas seulement retirée de
l'écran : **son texte est effacé**. L'écran de réglage ne la repropose donc
pas ; il indique simplement à quelle heure la précédente a expiré. Pour la
reposer, il faut la retaper.

La **clôture de fin d'événement** efface aussi l'annonce en cours, et elle
n'est jamais recopiée dans les sauvegardes. Le journal d'activité note
qu'une annonce a été posée et pour combien de temps, **jamais ce qu'elle
disait**.

L'écran de réglage affiche un aperçu de ce qui est actuellement visible en
salle, pour vérifier d'un coup d'œil sans avoir à ouvrir `/live` à côté. Si un
rappel de tournoi occupe le bandeau à cet instant (voir plus bas), c'est lui
qui apparaît dans l'aperçu, avec l'heure à laquelle votre annonce reprendra.

### Laisser les bénévoles afficher une annonce

Pendant l'événement, ce sont souvent les bénévoles du stand qui ont
l'information urgente (« Tournoi déplacé en salle B ») et un téléphone en
main. Le bureau peut leur permettre d'afficher eux-mêmes l'annonce :

1. Ouvrir `/admin` → **Écran de salle**.
2. Dans le bloc **Annonce par les bénévoles**, cocher **Les bénévoles peuvent
   afficher une annonce**.
3. Appuyer sur **Enregistrer ce réglage**.

Les bénévoles trouvent alors **Annonce en salle** dans leur menu, juste après
**Écran salle**. La case est **décochée** tant que le bureau ne l'a pas
cochée : sans ce geste, rien ne change pour eux.

Ce que les bénévoles peuvent faire, et seulement cela : poser une annonce,
la remplacer, l'effacer. Les panneaux et le rappel de tournoi restent réglés
par le bureau. Ils ont les mêmes limites que vous — 200 caractères, la même
consigne sous le champ — et choisissent la durée parmi **15 min**,
**30 min**, **1 h** et **2 h**.

**La dernière annonce posée l'emporte**, qu'elle vienne du bureau ou d'un
bénévole : une annonce posée par un bénévole remplace la vôtre, et
inversement. Il n'y a ni verrou ni mention de qui l'a posée sur l'écran ;
chacun voit l'annonce en cours, et son heure de fin, avant de la remplacer.
Le journal d'activité indique quel appareil a posé ou effacé l'annonce,
**jamais ce qu'elle disait**.

**Décocher la case ne retire pas l'annonce en cours**, même si c'est un
bénévole qui l'a posée : elle reste affichée jusqu'à son heure de fin. Pour la
retirer tout de suite, utiliser **Effacer l'annonce**, juste au-dessus.

## Rappeler de rapporter les jeux avant un tournoi

Un tournoi ne peut pas commencer si les boîtes du jeu concerné sont encore
entre les mains des visiteurs. L'écran de salle peut donc afficher, peu avant
chaque tournoi, un rappel du type :

> « Le tournoi de Catan commence dans 42 minutes — merci de rapporter tous les
> exemplaires au stand de prêt. »

Ce rappel **apparaît et disparaît tout seul** : personne n'a à le déclencher le
jour J, ni à penser à l'enlever. Il s'efface à l'heure de début du tournoi.

### Le régler

Tout se passe sur le même écran d'administration, « Écran de salle », dans le
bloc **Alerte avant un tournoi**, avec trois champs.

**Message de l'alerte.** Le texte affiché en salle, 200 caractères maximum.
Quatre mots entre accolades y sont remplacés automatiquement au moment de
l'affichage :

| Mot à écrire | Ce qui s'affiche à la place |
|---|---|
| `{jeu}` | le nom du jeu du tournoi |
| `{minutes}` | le nombre de minutes restantes, recalculé en permanence |
| `{heure}` | l'heure de début du tournoi |
| `{lieu}` | le lieu du tournoi |

Un texte tout prêt est proposé sous le champ : le bouton **Utiliser ce texte**
le recopie en un clic. Rien n'est affiché en salle tant que vous n'avez pas
enregistré vous-même un message — l'application n'en met jamais un à votre
place.

Tout autre mot entre accolades est **refusé à l'enregistrement** : il resterait
affiché tel quel en salle, entre accolades, sans que personne ne comprenne
pourquoi. En cas de faute de frappe, l'écran vous dit lequel pose problème,
rappelle les quatre mots acceptés, et **conserve votre texte** — il n'y a qu'à
corriger et enregistrer à nouveau.

**Afficher au plus tôt / au plus tard.** Le rappel s'affiche *deux fois la
durée du tournoi* avant son début : une heure avant un tournoi de 30 minutes,
deux heures avant un tournoi d'une heure. Ces deux champs encadrent ce calcul —
jamais moins que le premier, jamais plus que le second. Sans y toucher, le
rappel s'affiche entre 15 et 90 minutes à l'avance.

Un tournoi dont la **durée n'est pas renseignée** utilise la borne la plus
courte : mieux vaut prévenir tard que pas du tout.

### Pour l'éteindre

**Videz le champ du message** et enregistrez. Il n'y a pas d'autre
interrupteur : pas de message, pas d'alerte.

### Quels tournois déclenchent une alerte

Seuls les tournois **ouverts aux inscriptions**. Un tournoi encore en
brouillon, déjà lancé ou terminé n'en déclenche pas — plus personne n'a de
boîte à rapporter pour un tournoi qui a commencé.

Un seul rappel est affiché à la fois, celui du tournoi **le plus proche** : un
écran lu de loin porte une consigne, pas deux. Le suivant prend la place dès
que le premier a commencé.

### Elle prend la place de l'annonce

Tant qu'un rappel de tournoi est affiché, il **occupe le bandeau à la place de
l'annonce** : l'écran de salle ne montre qu'une bande à la fois, pour rester
lisible de loin.

Votre annonce n'est pas perdue et il n'y a rien à refaire : elle revient
d'elle-même dès que le rappel s'efface, si sa durée d'affichage n'est pas
écoulée entre-temps. L'écran d'administration vous le dit, avec l'heure à
laquelle elle reprendra.

## Usage pratique le jour J

1. Brancher l'ordinateur relié au projecteur ou à la TV.
2. Ouvrir un navigateur en plein écran sur l'adresse `/live`.
3. Laisser tourner : la page se met à jour toute seule pendant toute la
   durée de l'événement, sans autre intervention.

La page ne comporte **aucun bouton** : c'est voulu, personne ne clique sur
un téléviseur et chaque élément d'interface prend de la place sur
l'affichage. Pour revenir au reste de l'application, taper l'adresse du site
dans la barre du navigateur.

## Si ça ne marche pas

- **L'écran semble figé.** Un point vert clignote à côté de l'heure tant que
  les données arrivent. S'il devient rouge et que la mention « hors ligne »
  apparaît, c'est que la page n'arrive plus à joindre le site : vérifier la
  connexion de l'ordinateur relié à l'écran. L'heure, elle, continue de
  tourner dans tous les cas.
- **Le texte est trop petit ou trop grand.** La taille s'adapte à l'écran :
  mettre le navigateur en **plein écran** (touche F11 sur un PC) donne le
  résultat prévu. Dans une fenêtre réduite, tout est proportionnellement
  plus petit.
- **Les bords sont rognés.** Certains téléviseurs coupent quelques pour cent
  de l'image. L'écran garde une marge pour cela ; si le problème persiste,
  chercher un réglage d'image du téléviseur nommé « Ajusté à l'écran »,
  « Just scan » ou « 1:1 ».
- **Un panneau attendu n'apparaît pas.** Soit il est décoché dans `/admin` →
  « Écran de salle », soit son module est désactivé dans « Fonctionnalités »
  (le module l'emporte toujours), soit il n'a rien à afficher.
- **Mon annonce a disparu de l'écran.** Deux causes possibles. Soit un
  rappel de tournoi l'occupe : l'écran de salle n'affiche qu'une bande à la
  fois. Ouvrir `/admin` → « Écran de salle » : l'aperçu montre ce qui passe
  en ce moment et l'heure à laquelle l'annonce reprendra, il n'y a rien à
  faire. Soit sa durée d'affichage est écoulée : la page indique alors
  « L'annonce précédente a expiré », et il faut la retaper avec une durée
  plus longue.
- **Mon annonce ne reste pas affichée toute la journée.** Une annonce dure
  12 heures au plus, et 30 minutes si la durée n'est pas changée. Choisir
  **4 h** ou **12 h** avant d'enregistrer.
- **Mon annonce a été remplacée par une autre.** Si les bénévoles peuvent
  afficher une annonce, la dernière posée l'emporte. Le journal d'activité
  indique quel appareil l'a posée, pas ce qu'elle disait. Pour que vous seul
  puissiez poser l'annonce, décocher **Les bénévoles peuvent afficher une
  annonce**.
- **J'ai décoché la case, mais l'annonce d'un bénévole est toujours là.**
  C'est voulu : décocher empêche d'en poser une nouvelle, sans retirer celle
  qui passe. Appuyer sur **Effacer l'annonce**.
- **Les bénévoles ne trouvent pas « Annonce en salle » dans leur menu.**
  Vérifier que la case **Les bénévoles peuvent afficher une annonce** est
  cochée et enregistrée, et que l'écran de salle n'est pas désactivé dans
  « Fonctionnalités ». Le lien n'apparaît que sur un téléphone où l'accès
  bénévole est activé.
- **L'application a raccourci ma durée.** Au-delà de 12 heures, la durée est
  ramenée au maximum, et le message de confirmation le signale. Pour une
  information valable plusieurs jours, reposer l'annonce chaque matin.
- **Le rappel de tournoi ne s'affiche pas.** Trois causes possibles : le champ
  du message est vide (c'est l'interrupteur) ; le tournoi n'est pas ouvert aux
  inscriptions ; ou il est encore trop tôt — le rappel n'apparaît qu'à
  l'approche du début, selon la durée du tournoi et les deux bornes réglées.
  Vérifier aussi que la **durée du tournoi** est renseignée, sinon le rappel
  n'apparaît qu'au dernier moment.
- **Le rappel affiche des accolades.** Un mot entre accolades a été enregistré
  avant que la vérification n'existe, ou le nom du jeu du tournoi est vide. Les
  seuls mots remplacés sont `{jeu}`, `{minutes}`, `{heure}` et `{lieu}`.

## Voir aussi

- [Fonctionnalités](Fonctionnalites) pour le détail des quatre états de
  visibilité possibles pour chaque module.
- [RGPD](Rgpd) pour ce que l'écran de salle affiche au public, et ce que
  devient le texte d'une annonce.
