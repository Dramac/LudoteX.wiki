# Module Tournois

Ce module permet de créer et gérer des tournois pendant l'événement :
inscription en ligne du public, suivi des participants et des scores, et
saisie des résultats par les bénévoles. Il fonctionne avec sa **propre base
de données**, séparée de celle des prêts, mais partage le même jeton
bénévole et le même mot de passe administrateur — un seul lien à
distribuer, un seul mot de passe à retenir.

## Cycle de vie d'un tournoi

```mermaid
stateDiagram-v2
    [*] --> Brouillon
    Brouillon: Brouillon
    Brouillon: Invisible du public, on prépare
    Inscriptions: Inscriptions ouvertes
    Inscriptions: Visible, les joueurs s'inscrivent
    Lance: Lancé
    Lance: Mode de scoring choisi, on saisit les résultats
    Termine: Terminé
    Termine: Classement figé, consultable

    Brouillon --> Inscriptions: Ouvrir les inscriptions
    Inscriptions --> Brouillon: Refermer
    Inscriptions --> Lance: Lancer (choix du mode)
    Lance --> Termine: Clore le tournoi
    Inscriptions --> Termine: Clore sans lancer
    Termine --> [*]
```

Le choix du mode de scoring se fait **au lancement**, pas à la création — et
il ne se change plus après. C'est le seul point de non-retour du module.

Un tournoi passe par quatre états, dans cet ordre :

1. **Brouillon** — le tournoi est créé mais pas encore visible pour
   s'inscrire ; on peut encore tout modifier tranquillement.
2. **Inscriptions ouvertes** — le public peut s'inscrire en ligne (si cette
   option a été activée) et le tournoi apparaît sur la page publique.
3. **Lancé** — un bénévole a choisi le mode de scoring (voir plus bas) et
   démarré le tournoi ; les appariements ou premiers scores sont générés.
4. **Terminé** — le tournoi est clos.

Le **mode de scoring se choisit au lancement**, pas à la création : cela
laisse la liberté de décider comment se déroulera le tournoi une fois qu'on
sait combien de personnes se sont inscrites.

Un bénévole peut aussi **ouvrir en un clic** tous les tournois programmés le
jour même (bouton « Ouvrir tous les tournois du jour » sur la liste des
tournois) — pratique le matin de l'événement plutôt que de les ouvrir un par
un.

Un tournoi peut être **dupliqué** pour reprogrammer le même jeu à un autre
horaire (nouvelle session repartant en brouillon, sans les inscrits ni les
résultats précédents) : voir plus bas.

## Créer, modifier, dupliquer un tournoi

Tournois et éléments du programme se saisissent sur **une seule fiche**,
courte. Ce qui fait un tournoi, c'est la case **C'est un tournoi**.

```mermaid
flowchart TD
    N["+ Nouveau tournoi<br/>(liste des tournois)"] --> F["La fiche<br/>case « C'est un tournoi » cochée"]
    F -->|"Créer le tournoi"| B["Tournoi en brouillon<br/>la fiche dit début et fin réels"]
    B -->|"Gérer le tournoi"| G["Écran de gestion"]
    G -->|"Modifier les infos"| F2["La même fiche, pré-remplie"]
    G -->|"Dupliquer à un autre horaire"| D["Nouveau début<br/>(déjà proposé)"]
    D -->|"Dupliquer"| D
    G -->|"Ouvrir les inscriptions"| I["Visible du public"]
```

### Créer

1. Ouvrir **Tournois**, puis toucher **+ Nouveau tournoi**. La fiche
   s'ouvre, titrée **Nouveau tournoi**, case **C'est un tournoi** cochée.
2. Remplir au moins le **Jeu**. Le **Titre** est facultatif : sans lui, le
   nom du jeu sert de titre partout (utile pour « Coupe des familles »,
   « Grand défi du dimanche » ou un tournoi qui mêle plusieurs jeux). Inutile
   d'écrire « Tournoi » ni le mode de scoring dans le titre.
3. Le reste est facultatif, groupé dans l'ordre d'un téléphone :
   - **Quoi** : **Type**, **Format** (**1 contre 1**, **Équipes**,
     **Chacun pour soi**, **Initiation**), **Description** ;
   - **Quand, où** : **Jour et heure de début**, **Fin** (une heure ; plus
     tôt que le début, c'est le lendemain : 22:00 → 01:30), **Lieu** (la
     liste des lieux de la salle est proposée, un autre texte est accepté) ;
   - **Pour qui, combien** : **Joueurs max** (vide = illimité ; c'est aussi
     la limite des inscriptions), **Boîtes** (exemplaires du jeu à prévoir),
     **Âge**, **Publics** ;
   - **Tournoi** : sous **Options du tournoi**, **Inscription en ligne** et
     **Membres par équipe**.
4. Toucher **Créer le tournoi**. La fiche se rouvre avec un message vert qui
   donne le début et la fin réels (« Du samedi 28 novembre à 22:00 au
   dimanche 29 novembre à 01:30 »), un lien **Gérer le tournoi** et un lien
   **Dupliquer**.

Le tournoi est créé en **brouillon** : il n'apparaît au public qu'une fois
ses inscriptions ouvertes (**Ouvrir les inscriptions**, sur l'écran de
gestion).

La **Fin** ne sert pas qu'à l'affichage : la durée qu'elle donne décide du
moment où l'écran de salle demande aux visiteurs de rapporter les boîtes du
jeu (deux fois la durée avant le début — voir
[Module Écran de salle](Module-Ecran-Salle)). Un tournoi sans fin renseignée
déclenche ce rappel au dernier moment seulement.

### Modifier

Sur l'écran de gestion du tournoi, toucher **Modifier les infos** : la même
fiche s'ouvre, pré-remplie, titrée **Modifier le tournoi**. Changer ce qu'il
faut, puis **Enregistrer**. Sous **Fin**, la fiche rappelle la fin
enregistrée, avec son jour.

Décocher **C'est un tournoi** en fait un élément du programme — seulement
s'il n'a **aucun inscrit** (voir « Si ça ne marche pas »). Un élément du
programme devient tournoi en cochant la case sur sa propre fiche (voir
[Module Programme](Module-Programme)).

### Dupliquer : plusieurs séances à la suite

Pour un jeu proposé quatre fois dans la journée :

1. Sur l'écran de gestion, toucher **Dupliquer à un autre horaire**.
2. La page ne demande que le **Nouveau début**, déjà rempli avec l'heure qui
   suit la séance (début + durée). Le corriger si besoin, puis toucher
   **Dupliquer**.
3. La copie est créée en **brouillon**, sans inscrit ; la page se rouvre
   aussitôt avec le début suivant déjà rempli et un lien **Ouvrir la copie**.
   Toucher encore **Dupliquer** pour la séance d'après.

Tout est repris (jeu, titre, durée, lieu, boîtes, joueurs max, options),
sauf les inscrits, les résultats et le mode de scoring, qui se choisit au
lancement de chaque séance.

## Qui peut inscrire : les visiteurs, ou les bénévoles

Par défaut, un visiteur s'inscrit lui-même en ligne depuis la page d'un
tournoi. Le bureau peut réserver cette action aux bénévoles, depuis
**Gestion de l'événement** (voir [Guide administrateur](Guide-Admin)) — utile
quand on préfère tout enregistrer au comptoir, en vérifiant qui est là.

Dans ce cas, la page d'un tournoi **reste publique et complète** : horaire,
lieu, nombre de places, classement en cours et bouton **📅 Ajouter à mon
agenda** sont toujours là. Seul le bouton **S'inscrire** cède la place à
« Inscriptions auprès d'un bénévole, sur place. » Un bénévole connecté, lui,
voit le formulaire comme d'habitude et inscrit les gens à leur place.

La **désinscription par code** reste ouverte à tout le monde dans les deux
cas : quelqu'un inscrit au comptoir peut se désister seul.

## Inscription publique et vie privée

À l'inscription, un participant choisit un **pseudo** (ou, pour un tournoi
par équipes, un nom d'équipe). **Aucune adresse e-mail n'est demandée** —
l'application enregistre uniquement le pseudo et un **code de
désinscription** généré aléatoirement.

Ce code est **affiché directement à l'écran**, juste après l'inscription,
avec un bouton **Copier le code** pour le mettre de côté en un tap. Pour se
désinscrire, il suffit d'ouvrir le lien de désinscription et de saisir ce
code — aucun compte, aucun mot de passe à retenir.

Conséquence assumée de ce choix minimal : le code n'étant montré qu'une
seule fois, il n'est pas possible de le renvoyer en cas de perte, ni
d'envoyer un rappel avant le début du tournoi. Un bénévole peut toujours
retirer une inscription à la main depuis l'écran de gestion, ce qui permet
à la personne de se réinscrire. Voir [RGPD](Rgpd) pour le détail complet.

## Tournois par équipes

Sur la fiche du tournoi, choisir le **Format** **Équipes**, puis indiquer,
sous **Options du tournoi**, les **Membres par équipe**. Le formulaire d'inscription demande alors
un **nom d'équipe** et la liste de ses membres — il faut les renseigner tous
pour que l'inscription soit acceptée.

Le principe à retenir : **une équipe compte comme un participant**. Les
appariements, les classements et les quatre modes de scoring fonctionnent
donc exactement de la même façon que pour un tournoi individuel. Un seul
code de désinscription est remis, et il vaut pour toute l'équipe.

Côté public, seul le **nom d'équipe** apparaît (matchs, classement) : la
liste des membres n'est visible que des bénévoles, depuis l'écran de
gestion.

## Les quatre modes de scoring

Au lancement d'un tournoi, un bénévole choisit l'un des quatre modes
suivants. Les seuils indiqués sont ceux réellement appliqués par
l'application (en dessous, elle refuse le lancement) :

```mermaid
flowchart TD
    S{"Les joueurs<br/>s'affrontent-ils<br/>deux à deux ?"}
    S -->|"Non, chacun fait<br/>son score"| HS["HIGH SCORE<br/>1 participant minimum<br/>Ex. : record au flipper"]
    S -->|"Oui"| E{"Faut-il<br/>un seul vainqueur,<br/>vite ?"}
    E -->|"Oui, les perdants<br/>sont éliminés"| EL["ÉLIMINATION DIRECTE<br/>2 participants minimum<br/>Ex. : finale de fin de journée"]
    E -->|"Non, tout le monde<br/>joue jusqu'au bout"| R{"Tout le monde<br/>peut-il affronter<br/>tout le monde ?"}
    R -->|"Oui, peu de joueurs<br/>et du temps"| RR["ROUND ROBIN<br/>3 participants minimum<br/>Toutes les rondes<br/>générées d'un coup"]
    R -->|"Non, trop de joueurs"| RS["RONDE SUISSE<br/>2 participants minimum<br/>Nombre de rondes à choisir"]
```

Les **tournois par équipes** ne sont pas un cinquième mode : une équipe
compte comme un participant, les quatre modes ci-dessus s'appliquent à
l'identique (voir plus haut).

### High score
Le plus simple : chaque participant cumule un score, saisi par un bénévole
au fil du tournoi. Le classement se fait par score décroissant. En cas
d'égalité, les participants partagent le même rang (classement dit
« sportif » : 1, 2, 2, 4…).

### Ronde suisse
Adapté aux tournois avec plusieurs manches et un nombre de participants qui
ne se prête pas à un arbre à élimination directe. À chaque ronde, les
participants sont appariés selon leur classement du moment, en évitant
autant que possible de faire rejouer deux fois les deux mêmes adversaires.
Si le nombre de participants est impair, l'un d'eux reçoit un « bye »
(victoire automatique) — en priorité celui qui n'en a pas encore eu. Le
nombre de rondes est fixé au lancement.

### Round robin (championnat)
Chaque participant affronte **tous les autres une fois**. Adapté aux petits
effectifs (4 à 8 participants environ) : le nombre de rencontres grimpe vite
au-delà. Contrairement à la ronde suisse, **toutes les rondes sont générées
dès le lancement** — il n'y a donc pas de « ronde suivante » à demander, et
il faut au moins trois participants. Si leur nombre est impair, chacun a
exactement un tour de repos. Le barème est celui de la ronde suisse
(victoire 1 point, match nul 0,5), et la saisie se fait sur le même écran de
rondes. La page publique affiche, en plus du classement, un **tableau des
confrontations** croisant tous les participants.

### Élimination directe
Un arbre classique : chaque perdant est éliminé, chaque vainqueur avance au
tour suivant, jusqu'à la finale. Si le nombre de participants n'est pas une
puissance de 2 (4, 8, 16…), certains reçoivent un « bye » au premier tour,
réparti équitablement selon l'ordre d'inscription.

## Option « best of 3 » (BO3)

Activable au lancement pour les trois modes qui reposent sur des rencontres
— ronde suisse, round robin et élimination directe (elle n'a pas de sens en
high score, où l'on saisit des points). Chaque rencontre se joue alors en
plusieurs manches, et la saisie se fait en nombre de manches gagnées de
chaque côté plutôt qu'en simple « qui a gagné ». Le score en manches (par
exemple « 2-1 ») apparaît sur la page de suivi public.

## Écrans bénévole

- **Créer, modifier, dupliquer un tournoi** : la fiche courte, décrite
  plus haut (**Modifier les infos**, **Dupliquer à un autre horaire**).

![Liste des inscrits d'un tournoi, sur son écran de gestion](images/module-tournois-gerer-inscriptions.png)

- **Participants** (ou **Équipes**, pour un tournoi par équipes) : ajout
  ou retrait manuel, en plus des
  inscriptions faites par le public lui-même.
- **Lancer le tournoi** : choix du mode de scoring (et de l'option BO3).
- **Saisir les résultats**, sur l'écran correspondant au mode : la grille
  de scores pour le high score, les rondes pour la ronde suisse **et le
  round robin** (elles partagent le même écran), l'arbre pour l'élimination
  directe.
- **Supprimer un tournoi** : protégé par une **double confirmation**, pour
  éviter une suppression accidentelle.

## Écrans publics

![Page publique d'un tournoi en cours, avec son classement](images/module-tournois-public-classement.png)

- **Liste des tournois** (`/tournois`) : à venir, en cours, terminés.
- **Page d'un tournoi** : informations pratiques, liste des participants (ou
  classement une fois le tournoi lancé), bouton d'inscription si des places
  restent disponibles.
- **Ajouter à mon agenda** : un bouton permet de télécharger l'événement au
  format standard (`.ics`), compatible avec la plupart des applications de
  calendrier, sans transmettre aucune donnée personnelle.
- **Page d'aide dédiée** (`/tournoi/aide`) : explique le cycle de vie d'un
  tournoi, l'inscription, et les quatre modes, pour le public comme pour les
  bénévoles.

## Tournoi ou élément de programme ?

Les deux se saisissent sur la même fiche et apparaissent côte à côte sur la
page d'accueil et sur l'écran de salle. Le choix tient à une case, **C'est
un tournoi**, et à une seule question : **y a-t-il des inscriptions et un
classement ?**

- **Oui** → c'est un **tournoi** : inscription publique, participants,
  modes de scoring, résultats.
- **Non** → c'est un **élément de programme** : une animation, un atelier,
  une initiation, un temps fort, une intervention de partenaire. On annonce
  un créneau, un lieu et un public visé, sans rien à gérer ensuite. Voir
  [Module Programme](Module-Programme).

En cas d'hésitation (une initiation où l'on peut réserver sa place, par
exemple), le tournoi est le seul des deux à savoir gérer des inscriptions.

## Suivi dans le journal d'activité

Création, modification, suppression, changements d'état, lancement (avec le
mode choisi), saisie de résultats, ajout et retrait manuel d'un participant,
ouverture groupée des tournois du jour : chacun de ces gestes bénévole
laisse une ligne dans le [journal d'activité](Journal-Activite), avec le nom
du tournoi. **Jamais un pseudo ni un nom d'équipe** : cette information ne
vit que dans le module tournois lui-même.

## Si ça ne marche pas

- **La fiche ne s'enregistre pas** : un message orange en haut dit « Rien
  n'est enregistré », et un autre, sous le champ en cause (le curseur y est
  déjà), dit quoi faire. Ce que vous aviez tapé est resté. Les messages
  possibles :
  - « Indiquez au moins le nom du jeu. Pour une animation sans jeu, un titre
    est obligatoire. » : remplir **Jeu** ou **Titre** ;
  - « La fin est à la même heure que le début » : corriger la **Fin**, ou la
    vider ;
  - « Début illisible » ou « Fin illisible » : choisir le jour et l'heure dans
    le calendrier du téléphone ;
  - « Indiquez d'abord le jour et l'heure de début, puis la fin » ;
  - « Joueurs max », « Boîtes » ou « Membres par équipe » : « un nombre
    entier, 1 ou plus » ; vider la case si vous ne savez pas ;
  - « Des membres par équipe sont indiqués, mais le format n'est pas
    Équipes » : choisir le **Format** **Équipes**, ou vider **Membres par
    équipe**.
- **La fin affichée tombe le lendemain** : une **Fin** plus tôt que le début
  se comprend le lendemain (22:00 → 01:30). Si c'était une erreur de saisie,
  corriger la **Fin** et **Enregistrer**.
- **« C'est un tournoi » ne se décoche pas** : le message « Ce tournoi a
  1 inscrit : il reste un tournoi, la case est recochée » apparaît. Un
  tournoi qui a des inscrits (ou des rencontres) reste un tournoi. Toucher
  **Gérer le tournoi**, retirer les inscrits, puis revenir décocher la case.
  Pour garder seulement vos autres changements, toucher **Enregistrer**.
- **Un élément du programme devenu tournoi a disparu du programme public** :
  c'est voulu, la fiche l'annonce avant d'enregistrer. Un tournoi n'apparaît
  au public qu'une fois ses inscriptions ouvertes : toucher **Ouvrir les
  inscriptions** dans le message vert de la fiche, ou sur l'écran de gestion.

- **Presser Lancer ne lance pas le tournoi** : la page de gestion se recharge
  avec un **message orange** en haut qui dit pourquoi, par exemple « Une ronde
  suisse demande au moins 2 participants : ajoutez-en, ou choisissez un autre
  mode. » Les messages possibles :
  - « Un round robin demande au moins 3 participants : ajoutez-en, ou
    choisissez un autre mode. »
  - « Une élimination directe demande au moins 2 participants : ajoutez-en, ou
    choisissez un autre mode. »
  - « Une ronde suisse demande un nombre de rondes d'au moins 1 : renseignez-le,
    puis pressez Lancer. »
  - « Aucun participant : ajoutez-en au moins un avant de lancer le tournoi. »
  - « Choisissez un mode de scoring dans la liste, puis pressez Lancer. »
  - « Ce tournoi ne peut pas être lancé dans son état actuel : il l'est
    peut-être déjà, ou ses inscriptions ne sont pas ouvertes. Vérifiez son état
    en haut de la page. »

  Pour les participants qui manquent, les ajouter (section **Participants**, ou
  **Équipes**), puis relancer — ou choisir un autre mode (le high score accepte
  un seul participant).
- **Le formulaire de lancement est absent** : sans aucun participant, la page
  écrit seulement « Ajoutez au moins un participant pour pouvoir lancer. » ;
  et le bloc **Lancer le tournoi** n'existe que tant que le tournoi est en
  **inscriptions** — un tournoi en brouillon doit d'abord passer par
  **Ouvrir les inscriptions**.
- **Le mauvais mode a été choisi** : le mode se choisit au lancement, **une
  seule fois**, et aucun bouton ne le change ensuite. Le tournoi lancé reste
  tel quel ; pour repartir proprement, le **dupliquer** (voir plus haut) puis
  lancer la copie avec le bon mode.
- **Un tournoi n'apparaît pas sur le site public** : il est en brouillon ou
  les inscriptions ne sont pas ouvertes — vérifier l'état dans **État du
  tournoi** — ou le module Tournois est réglé sur « Bénévoles uniquement »
  (voir [Fonctionnalités](Fonctionnalites)).

## Voir aussi

- [Module Programme](Module-Programme) pour tout ce qui se passe **sans**
  inscription ni score.
- [Accès et jeton](Acces-et-Token) pour comprendre qui peut créer/gérer
  un tournoi.
- [Fonctionnalités](Fonctionnalites) pour rendre le module tournois
  visible uniquement aux bénévoles (par exemple hors période d'événement).
- [RGPD](Rgpd) pour le détail des données liées à l'inscription.
- [Journal d'activité](Journal-Activite) pour l'historique des actions
  bénévole sur les tournois.
