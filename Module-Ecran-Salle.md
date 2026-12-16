# Module Écran de salle

Un tableau de bord conçu pour être **projeté sur un écran ou une TV**
pendant l'événement, à l'adresse `/live`. Il donne un panorama en temps réel
de ce qui se passe, sans qu'aucune action n'y soit possible : c'est un
écran d'affichage, pas un outil de travail.

## Ce qu'affiche l'écran

![Écran de salle avec une annonce dans le bandeau](images/module-ecran-salle-annonce.png)

L'écran est pensé pour un téléviseur 16/9 ou 16/10 lu à distance. Sous le titre et
l'heure, une **bande** porte les annonces ; dessous, **trois colonnes** :

```mermaid
flowchart LR
    subgraph G["À gauche"]
        A["Aujourd'hui"]
    end
    subgraph M["Au milieu"]
        B["Tombola"] --- C["Derniers gagnants"]
    end
    subgraph D["À droite"]
        E["Chiffres"] --- F["Prêts & retours"]
    end
    G ~~~ M ~~~ D
```

**Aujourd'hui** — le programme de la journée, tournois (🏆) et animations mêlés, dans
l'ordre des heures.

- Ce qui a lieu est **en tête**, marqué **en cours** : une séance commencée d'après son
  heure et sa durée (une heure si elle n'en a pas), ou un tournoi **lancé**, même en
  avance ou en retard. Un tournoi lancé que personne ne **termine** quitte l'écran **une
  heure après sa fin prévue**.
- Ce qui commence dans les **deux heures** montre aussi son lieu et, pour un tournoi, ses
  places : « 4 places », **complet**, **annoncé** (inscriptions pas ouvertes) ou
  **inscriptions ouvertes** (sans nombre de places fixé). La prochaine séance est mise en
  avant, avec son délai (« dans 12 min »).
- Une séance **finie**, un tournoi **terminé** ou dont le **gagnant** est saisi quitte la liste.
- Une séance **annulée** reste affichée, barrée et marquée « annulé », dans les deux heures
  qui précèdent son début : des visiteurs l'attendent.
- Une séance d'après minuit appartient à la soirée : à une heure du matin, l'écran montre
  encore la veille, jusqu'à 6h.
- Quand tout ne tient pas, la liste se coupe en **pages** qui se suivent toutes les dix
  secondes ; « page 1/2 » dit où l'on en est, et ce qui a lieu reste en tête de chaque page.

**Tombola** — les numéros gagnants dont le lot n'a pas encore été remis, un tirage à la
fois, en très grand (« tirage de 15h02 »), avec un repère « 2/3 » quand il y a plusieurs
tirages : ils défilent toutes les douze secondes. Un nouveau tirage passe devant tout de
suite, marqué **Nouveau** pendant 5 minutes. Moins il reste de numéros, plus ils sont
grands. Voir [Module Tombola](Module-Tombola).

**Derniers gagnants** — les gagnants des tournois **enregistrés dans la journée**, le plus
récent d'abord : le tournoi et le pseudo ou le nom d'équipe. Voir « Les gagnants en salle »,
plus bas.

**Les chiffres** — le nombre de jeux **sortis** et **disponibles**.

**Prêts & retours** — les derniers mouvements, autant que la colonne en tient : le mot qui
dit le geste (**prêt**, **tournoi**, **démo** en orange, **retour** en vert), le nom du jeu
et l'heure.

Les colonnes s'adaptent d'elles-mêmes : un panneau sans rien à montrer laisse
sa place aux autres, plutôt que d'afficher un cadre vide. Seule exception : tant que la
tombola est affichée, **Derniers gagnants** reste dessous, même vide.

Quand la liste des gagnants est plus longue que la place disponible, elle se termine par
**« et 3 autres… »** : l'écran ne fait jamais disparaître des éléments sans le dire.

La page se rafraîchit toute seule environ toutes les 10 secondes, sans
jamais recharger entièrement l'écran (pas de clignotement gênant sur un
projecteur).

## Les gagnants en salle

Quand un bénévole enregistre le gagnant d'un tournoi (voir
[Module Tournois](Module-Tournois#enregistrer-le-gagnant)), il n'a **rien de plus à faire**
pour l'écran de salle :

- le nom rejoint le panneau **Derniers gagnants** jusqu'à 6h le lendemain matin ;
- pendant **15 minutes**, une **bande verte** l'annonce (« 🏆 Azul : victoire pour Les
  Wagonnets. Bravo ! »). Elle passe à son tour, après les annonces, 8 secondes à chaque
  fois. Plusieurs gagnants passent l'un après l'autre. Le rappel de tournoi passe devant.

**Corriger** une faute dans le nom ne relance pas la bande ; choisir un **autre inscrit** la
relance. Pour annoncer une autre personne écrite à la main : **Effacer le gagnant**, puis le
saisir de nouveau.

**C'est un nom, projeté en grand devant tout le monde** : demander à la personne si elle est
d'accord avant de l'enregistrer. Pour le retirer de l'écran : **Effacer le gagnant**, annuler
le tournoi ou le remettre en brouillon, ou retirer l'inscrit. Le nom disparaît au
rafraîchissement suivant, en une dizaine de secondes. Voir [RGPD](Rgpd).

Aucun nom n'est projeté quand le module **Tournois** est réglé sur **Bénévoles uniquement**
ou **Désactivé** : le palmarès n'est alors pas public, l'écran de salle non plus. En
**Accessible, lien masqué**, le palmarès se lit à son adresse, et l'écran montre les noms.

## Accès public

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
saisi dans `/admin` → **Nom, date, éditions** (voir
[Guide administrateur](Guide-Admin)) — par exemple « Festival du Jeu 2026 ».
Tant qu'aucun nom n'est renseigné, c'est le **nom de l'association** qui
s'affiche.

Il n'y a **rien à saisir sur la page « Écran de salle »** pour cela : elle se
contente de rappeler le titre en vigueur, avec un lien pour aller le changer
au bon endroit. Le nom de l'événement se règle une fois et sert partout — en
salle, mais aussi sur la page d'accueil, le programme et les tournois.

## La page « Écran de salle » de l'administration

Tout se règle depuis `/admin` → **Écran de salle**. La page commence par ce
qui sert le jour même : **Ajouter une annonce**, puis la liste **Affichées
en salle**, avec un bouton **Effacer** par annonce. Dessous, la carte
**Réglages de l'écran** range trois réglages qu'on touche rarement le jour
même, chacun replié sur une ligne qui dit déjà où il en est :

| Réglage | Ce que dit la ligne repliée |
|---|---|
| **Panneaux affichés** | le nombre de cases cochées, par exemple « 6 sur 6 » |
| **Annonce par les bénévoles** | « oui » ou « non » |
| **Alerte avant un tournoi** | « éteinte », ou ses deux bornes, par exemple « 15 à 90 min » |

Toucher la ligne pour ouvrir le réglage, la toucher de nouveau pour le
refermer. Après **Enregistrer**, le réglage que vous venez d'envoyer
reste ouvert, avec le message en haut de la page. Un réglage qui demande
votre attention s'ouvre de lui-même : une saisie de l'alerte refusée, ou un
panneau coché qu'un module empêche d'afficher.

## Choisir les panneaux affichés

Sur la page « Écran de salle », sous **Réglages de l'écran**, toucher
**Panneaux affichés** pour ouvrir le réglage. Six cases décident de ce que
montre l'écran projeté :

- **Barre de chiffres (jeux sortis, disponibles)** ;
- **Tournois du jour (dans le panneau Aujourd'hui)** et **Animations du jour (dans le
  panneau Aujourd'hui)** : ces deux cases choisissent ce que la colonne **Aujourd'hui**
  mêle. Les deux décochées, la colonne disparaît ;
- **Panneau Prêts & retours** ;
- **Panneau Tombola (numéros à retirer, seulement s'il y en a)**. Cochée,
  elle n'affiche rien tant qu'il n'y a pas de numéro en attente ;
- **Gagnants des tournois du jour (panneau, et annonce de 15 minutes)**. Décochée, aucun nom
  n'est projeté, ni dans le panneau, ni dans la bande.

Cocher ou décocher les cases, puis appuyer sur **Enregistrer les panneaux**.
Décocher une case retire le panneau de l'écran ; les autres s'élargissent
pour occuper la place. C'est utile pour un week-end sans tournoi, ou si vous
préférez ne pas projeter en continu la liste des jeux empruntés.

Deux points à connaître :

- Ce réglage ne concerne **que l'écran de salle**. Pour retirer une
  fonctionnalité de toute l'application, passez par `/admin` →
  « Fonctionnalités » (voir [Fonctionnalités](Fonctionnalites)).
- Si un module est désactivé dans « Fonctionnalités », ce qu'il montre ne
  s'affiche pas en salle **même si la case est cochée**. Pour les gagnants, il suffit que le
  module Tournois soit réservé aux bénévoles. L'écran de réglage vous le signale, et le
  réglage **Panneaux affichés** reste alors ouvert pour que l'avertissement se voie. C'est
  le cas dès l'installation tant que la tombola reste **Désactivée** : décocher **Panneau
  Tombola** si vous ne vous en servez pas.

Vous pouvez décocher les six cases : l'écran se réduit alors au titre, à
l'horloge et aux annonces. C'est possible, et parfois voulu (un écran
d'annonces à l'entrée), mais l'application vous prévient pour éviter que ce
soit un oubli.

## Afficher des annonces

En haut de la page « Écran de salle », le bloc **Ajouter une annonce**
permet d'afficher un **message ponctuel** en bandeau
sur `/live` — par exemple « Tombola à 15h, stand accueil. » — jusqu'à 200
caractères.

1. Ouvrir `/admin` → **Écran de salle**.
2. Taper le message dans **Texte de l'annonce**.
3. Choisir la **Durée d'affichage (minutes)**.
4. Appuyer sur **Ajouter une annonce**.

Le message « Annonce ajoutée, affichée en salle jusqu'à 15h30. » confirme
l'ajout, et l'annonce apparaît dans la liste **Affichées en salle**, juste
en dessous.

### Plusieurs annonces à la fois : elles défilent

Ajouter une annonce **ne remplace pas** celles qui sont déjà affichées : elle
s'ajoute à elles. Quand il y en a plusieurs, elles **défilent l'une après
l'autre** dans le même bandeau, environ 8 secondes chacune, dans l'ordre où
elles ont été posées. Un repère « 2/4 » dans le coin du bandeau indique
laquelle passe et combien il y en a. Avec une seule annonce, l'écran reste
exactement le même qu'avant : pas de repère, pas de défilement.

```mermaid
flowchart LR
    A["Annonce 1"] -->|8 s| B["Annonce 2"] -->|8 s| C["Annonce 3"] -->|8 s| A
```

Sous la liste, la ligne **Tour complet de l'écran** dit combien de temps il
faut pour que toutes les annonces soient passées une fois (« 24 s » pour
trois annonces). C'est une information, pas une limite : plus il y a
d'annonces, plus chacune attend son tour.

Le bandeau garde la hauteur de la plus longue des annonces : le reste de
l'écran ne bouge pas quand on passe d'une annonce à l'autre.

### Une situation, jamais une personne

L'écran de salle est **public** : n'importe qui peut le lire, dans la salle
comme sur internet. Une annonce décrit donc une situation, **jamais une
personne** — pas de nom ni de prénom. Pour un enfant qui a perdu ses parents,
écrire par exemple « Un enfant attend ses parents à l'accueil » : cela suffit
pour que les parents viennent, sans afficher son nom. La consigne est rappelée
sous le champ.

### Une durée toujours limitée, propre à chaque annonce

Chaque annonce a sa propre **durée d'affichage en minutes**, obligatoire : le
champ est prérempli avec **30 minutes**, et une annonce reste affichée
**12 heures au plus**. Des boutons **15 min**, **30 min**, **1h**, **4h**
et **12h** remplissent ce champ en un tap. Passé ce délai, l'annonce quitte
le bandeau toute seule, sans rien à faire ; les autres continuent de
défiler.

Une durée vide, à zéro ou mal tapée ne bloque jamais l'annonce : elle est
affichée pour 30 minutes, et le message de confirmation le dit. Une durée
de plus de 12 heures est ramenée à 12 heures, et le message le dit aussi.

Un texte vide n'affiche rien : le message « Rien à afficher : le texte est
vide. » le dit, et les annonces déjà affichées ne bougent pas.

### Retirer une annonce

Dans la liste **Affichées en salle**, la plus récente en haut, chaque annonce
porte son texte, l'heure à laquelle elle a été posée, son heure de fin et un
bouton **Effacer**. Un appui suffit, sans confirmation : le message
« Annonce retirée de l'écran : « … ». » rappelle laquelle vient de partir.
Les autres continuent de défiler.

### Une annonce terminée est effacée

Quand sa durée est écoulée, l'annonce n'est pas seulement retirée de
l'écran : **son texte est effacé**. Elle disparaît donc aussi de la liste ;
pour la reposer, il faut la retaper.

La **clôture de fin d'événement** efface toutes les annonces, et aucune n'est
jamais recopiée dans les sauvegardes. Le journal d'activité note qu'une
annonce a été posée et pour combien de temps, ou retirée, **jamais ce
qu'elle disait**.

Si un rappel de tournoi occupe le bandeau à cet instant (voir plus bas),
l'écran de réglage le montre en haut, avec l'heure à laquelle les annonces
reprendront.

### Laisser les bénévoles afficher des annonces

Pendant l'événement, ce sont souvent les bénévoles du stand qui ont
l'information urgente (« Tournoi déplacé en salle B ») et un téléphone en
main. Le bureau peut leur permettre d'afficher eux-mêmes des annonces :

1. Ouvrir `/admin` → **Écran de salle**.
2. Sous **Réglages de l'écran**, toucher **Annonce par les bénévoles** (la
   ligne dit « non ») pour ouvrir le réglage.
3. Cocher **Les bénévoles peuvent afficher une annonce**.
4. Appuyer sur **Enregistrer ce réglage**. La ligne dit désormais « oui ».

Les bénévoles trouvent alors **Annonce en salle** dans leur menu (sur
téléphone, sous **Plus**), juste après **Écran de salle**. Sur un ordinateur
tenu au comptoir, le même formulaire apparaît aussi à droite du scanner (voir
le [Guide bénévole](Guide-Benevole), §2 et §9) ; vous l'y trouvez aussi,
connecté comme bureau, quand la case est cochée. La case est **décochée** tant que le bureau ne l'a pas
cochée : sans ce geste, rien ne change pour eux.

Ce que les bénévoles peuvent faire, et seulement cela : ajouter une annonce
et effacer une annonce. Les panneaux et le rappel de tournoi restent réglés
par le bureau. Ils ont les mêmes limites que vous — 200 caractères, la même
consigne sous le champ — et choisissent la durée parmi **15 min**,
**30 min**, **1h** et **2h**.

**Les annonces des bénévoles s'ajoutent aux vôtres** et défilent avec elles.
**Chacun peut effacer celles des autres** : un bénévole peut retirer une
annonce du bureau, et vous les leurs. Il n'y a ni verrou ni mention de qui
l'a posée sur l'écran. Le journal d'activité indique quel appareil a posé ou
effacé une annonce, **jamais ce qu'elle disait**.

**Décocher la case ne retire aucune annonce**, même posée par un bénévole :
elles restent affichées jusqu'à leur heure de fin. Pour en retirer une tout
de suite, utiliser son bouton **Effacer**, dans la liste.

**Le bloc Tombola de la page Annonce en salle.** Quand le module Tombola est
activé, la page **Annonce en salle** des bénévoles porte, sous la liste des
annonces, un bloc **Tombola** : cinq cases et le bouton **Afficher les
numéros**, pour saisir un tirage sans changer de page, puis les numéros
encore en attente en salle, en lecture seule. On n'y remet aucun lot et on
n'y corrige rien : le lien **Gérer la tombola** mène à la page qui fait tout
(voir [Module Tombola](Module-Tombola)).

Ce bloc **ne dépend pas de la case ci-dessus** : case décochée, la page
explique qu'on ne peut pas poser d'annonce, et montre le bloc Tombola
dessous. L'entrée **Annonce en salle** du menu, en revanche, n'apparaît que
case cochée : sans elle, les bénévoles saisissent les tirages depuis
l'entrée **Tombola**.

## Rappeler de rapporter les jeux avant un tournoi

Un tournoi ne peut pas commencer si les boîtes du jeu concerné sont encore
entre les mains des visiteurs. L'écran de salle peut donc afficher, peu avant
chaque tournoi, un rappel du type :

> « Le tournoi de Catan commence dans 42 minutes — merci de rapporter tous les
> exemplaires au stand de prêt. »

Ce rappel **apparaît et disparaît tout seul** : personne n'a à le déclencher le
jour J, ni à penser à l'enlever. Il s'efface à l'heure de début du tournoi.

### Le régler

Sur la page « Écran de salle », sous **Réglages de l'écran**, toucher
**Alerte avant un tournoi** pour ouvrir le réglage : trois champs, puis
**Enregistrer l'alerte**. Replié, il dit « éteinte » ou ses deux bornes
(« 15 à 90 min »).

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
rappelle les quatre mots acceptés, et **conserve votre texte** dans le réglage,
resté ouvert — il n'y a qu'à corriger et enregistrer à nouveau.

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

Seuls les tournois **annoncés** ou **ouverts aux inscriptions**. Un tournoi encore en
brouillon, déjà lancé ou terminé n'en déclenche pas — plus personne n'a de
boîte à rapporter pour un tournoi qui a commencé.

Un seul rappel est affiché à la fois, celui du tournoi **le plus proche** : un
écran lu de loin porte une consigne, pas deux. Le suivant prend la place dès
que le premier a commencé.

### Il prend la place des annonces

Tant qu'un rappel de tournoi est affiché, il **occupe le bandeau à la place
des annonces** : l'écran de salle ne montre qu'une bande à la fois, pour
rester lisible de loin. Le défilement est mis en pause.

Vos annonces ne sont pas perdues et il n'y a rien à refaire : elles
reprennent leur défilement d'elles-mêmes dès que le rappel s'efface, là où il
s'était arrêté, sauf celles dont la durée s'est écoulée entre-temps. L'écran
d'administration vous le dit : « L'alerte de tournoi occupe le bandeau
jusqu'à 14h30 : les 3 annonces reprendront ensuite, toutes seules. ».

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

- **Après une mise à jour de l'application, l'écran de salle n'a pas changé.** Un téléviseur
  garde la page ouverte avant la mise à jour. La **recharger** (touche F5). En attendant, il
  continue d'afficher les prêts, la tombola et les tournois proches, sans les gagnants ni le
  programme de la journée.
- **Un gagnant ne s'affiche pas.** La case **Gagnants des tournois du jour** est décochée, le
  module Tournois n'est pas ouvert au public, le tournoi est annulé ou en brouillon, il
  appartient à une édition passée, ou le gagnant a été enregistré un autre jour (avant 6h
  compte avec la veille). L'écran de réglage dit les deux premiers cas.
- **La bande verte ne passe pas.** Elle dure 15 minutes après l'enregistrement, passe à son
  tour parmi les annonces, et laisse la place au rappel de tournoi. Corriger un nom ne la
  relance pas.
- **Un nom effacé est encore à l'écran.** Attendre une dizaine de secondes. Si la mention
  **hors ligne** est affichée, l'écran ne reçoit plus rien et garde ce qu'il montrait :
  rétablir le réseau, ou fermer la page.
- **Un tournoi reste « en cours » alors qu'il est fini.** Il a été lancé et pas terminé : il
  quitte l'écran une heure après sa fin prévue. Pour ne pas attendre, le terminer ou
  saisir son gagnant depuis sa page de gestion. Sans date, il n'a pas de fin prévue : il
  faut l'un des deux.
- **Un tournoi qui se joue encore n'est plus à l'écran.** Il a dépassé sa fin prévue de plus
  d'une heure. Allonger sa durée sur sa fiche : il revient. Si son gagnant est déjà saisi, l'effacer.
- **La colonne « Aujourd'hui » n'est pas là.** Rien n'est prévu d'ici la fin de la journée,
  les deux cases sont décochées, ou les deux modules sont désactivés.

- **Le panneau Tombola n'apparaît pas.** Il n'y a aucun numéro en attente,
  la case **Panneau Tombola** est décochée, ou le module Tombola est
  désactivé dans « Fonctionnalités ». Voir [Module Tombola](Module-Tombola).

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
- **Je ne trouve pas les cases des panneaux, la case des bénévoles ou le
  message de l'alerte.** Ils sont repliés sous **Réglages de l'écran**, en bas
  de la page « Écran de salle » : toucher la ligne du réglage pour l'ouvrir.
- **Le réglage Panneaux affichés est toujours ouvert.** Un avertissement est
  en vigueur : une case est cochée alors que son module est désactivé (souvent
  la tombola, désactivée tant que vous ne l'avez pas ouverte), les gagnants
  sont masqués, ou aucune case n'est cochée. Lire la phrase dans le réglage :
  décocher la case, ou changer le module dans « Fonctionnalités ».
- **Un panneau attendu n'apparaît pas.** Soit il est décoché dans `/admin` →
  « Écran de salle », réglage **Panneaux affichés**, soit son module est désactivé dans « Fonctionnalités »
  (le module l'emporte toujours), soit il n'a rien à afficher.
- **Mon annonce a disparu de l'écran.** Trois causes possibles. Soit un
  rappel de tournoi occupe le bandeau : l'écran de salle n'affiche qu'une
  bande à la fois. Ouvrir `/admin` → « Écran de salle » : la page montre le
  rappel et l'heure à laquelle les annonces reprendront, il n'y a rien à
  faire. Soit sa durée d'affichage est écoulée : elle n'est plus dans la
  liste **Affichées en salle**, et il faut la retaper avec une durée plus
  longue. Soit quelqu'un l'a retirée avec **Effacer** : le journal d'activité
  indique quel appareil.
- **Mon annonce n'apparaît que de temps en temps.** Plusieurs annonces
  sont affichées : elles défilent, environ 8 secondes chacune. La ligne
  **Tour complet de l'écran** dit au bout de combien de temps chacune
  revient. Pour qu'une annonce passe plus souvent, effacer celles qui ne
  servent plus.
- **Les annonces ne défilent pas.** Il n'y en a peut-être qu'une : le
  défilement ne commence qu'à partir de deux. Ou un rappel de tournoi est
  affiché : le défilement reprend quand il s'efface. Si l'écran de salle
  était ouvert avant la mise à jour de l'application, le recharger (touche
  F5) : il n'affiche sinon que la dernière annonce posée.
- **« L'écran affiche déjà 50 annonces : effacez-en une avant d'en
  ajouter. »** C'est une sécurité, jamais atteinte en usage normal (50
  annonces mettent près de 7 minutes à défiler). Le texte tapé est resté
  dans le champ : effacer une annonce dans la liste, puis appuyer de nouveau
  sur **Ajouter une annonce**.
- **« Cette annonce n'était plus affichée. »** L'annonce a déjà été retirée,
  par quelqu'un d'autre ou parce que sa durée s'est écoulée, entre le moment
  où la page s'est affichée et l'appui sur **Effacer**. Rien n'a changé ; la
  liste montre ce qui passe réellement.
- **Mon annonce ne reste pas affichée toute la journée.** Une annonce dure
  12 heures au plus, et 30 minutes si la durée n'est pas changée. Choisir
  **4h** ou **12h** avant d'appuyer sur **Ajouter une annonce**.
- **J'ai décoché la case, mais l'annonce d'un bénévole est toujours là.**
  C'est voulu : décocher empêche d'en ajouter une nouvelle, sans retirer
  celles qui passent. Appuyer sur **Effacer** sous l'annonce.
- **Les bénévoles ne trouvent pas « Annonce en salle » dans leur menu.**
  Vérifier que la case **Les bénévoles peuvent afficher une annonce** est
  cochée et enregistrée, et que l'écran de salle n'est pas désactivé dans
  « Fonctionnalités ». Le lien n'apparaît que sur un téléphone où l'accès
  bénévole est activé.
- **Pas de bloc « Tombola » sur la page Annonce en salle.** Le module
  Tombola est désactivé dans « Fonctionnalités ». Le bloc ne dépend pas de
  la case **Les bénévoles peuvent afficher une annonce**.
- **Un numéro tapé dans le bloc « Tombola » est « écarté ».** Le message dit
  pourquoi : pas un numéro entre 1 et 9999, tapé deux fois dans le tirage,
  ou déjà sorti. Les autres numéros sont affichés ; si aucun n'est valable,
  la saisie reste dans les cases. Voir [Module Tombola](Module-Tombola).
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
  devient le texte des annonces.
