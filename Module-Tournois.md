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
résultats précédents).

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

À la création, une case **Tournoi par équipes** permet d'indiquer un
**nombre de membres par équipe**. Le formulaire d'inscription demande alors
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

- **Créer / éditer un tournoi** : **Nom du jeu** (seul champ obligatoire),
  **Titre spécifique du tournoi** (facultatif), date et heure, durée
  approximative, nombre de places, lieu, indication d'âge libre (ex. « 10+ »,
  « tout public »), et si l'inscription en ligne est ouverte.

  La **durée approximative** ne sert pas qu'à l'affichage : c'est elle qui
  détermine à quel moment l'écran de salle demande aux visiteurs de rapporter
  les boîtes du jeu (deux fois la durée avant le début — voir
  [Module Écran de salle](Module-Ecran-Salle)). Un tournoi sans durée
  renseignée déclenche ce rappel au dernier moment seulement.

  Le titre affiché partout est le **nom du jeu**, sauf si un titre spécifique
  est saisi — utile pour « Coupe des familles », « Grand défi du dimanche » ou
  un tournoi qui mêle plusieurs jeux. Inutile d'écrire « Tournoi » ni le mode
  de scoring dans ce titre : les écrans indiquent déjà qu'il s'agit d'un
  tournoi, dans quel état il se trouve et comment il est compté.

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

Les deux se saisissent dans l'application et apparaissent côte à côte sur la
page d'accueil et sur l'écran de salle. Le choix se fait sur une seule
question : **y a-t-il des inscriptions et un classement ?**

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
