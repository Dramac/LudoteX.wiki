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
    Annonce: Annoncé
    Annonce: Visible, pas d'inscription en ligne
    Inscriptions: Inscriptions ouvertes
    Inscriptions: Visible, les joueurs s'inscrivent
    Lance: En cours
    Lance: Mode de scoring choisi, on saisit les résultats
    Termine: Terminé
    Termine: Classement figé, consultable
    Annule: Annulé
    Annule: Page lisible avec un bandeau, inscrits et scores gardés

    Brouillon --> Annonce: Annoncer au public
    Annonce --> Brouillon: Retirer de l'annonce
    Brouillon --> Inscriptions: Ouvrir les inscriptions
    Annonce --> Inscriptions: Ouvrir les inscriptions
    Inscriptions --> Annonce: Fermer les inscriptions (rester annoncé)
    Inscriptions --> Brouillon: Fermer les inscriptions (brouillon)
    Annonce --> Lance: Lancer (choix du mode)
    Inscriptions --> Lance: Lancer (choix du mode)
    Lance --> Termine: Terminer le tournoi
    Annonce --> Termine: Terminer sans lancer
    Inscriptions --> Termine: Terminer sans lancer
    Annonce --> Annule: Annuler le tournoi
    Inscriptions --> Annule: Annuler le tournoi
    Lance --> Annule: Annuler le tournoi
    Annule --> Annonce: Rétablir (pas encore lancé)
    Annule --> Brouillon: Rétablir en brouillon (pas encore lancé)
    Annule --> Lance: Rétablir (déjà lancé)
    Termine --> [*]
```

Le choix du mode de scoring se fait **au lancement**, pas à la création — et
il ne se change plus après. C'est le seul point de non-retour du module.

Un tournoi a six états :

1. **Brouillon** — le tournoi est créé mais pas encore visible pour
   s'inscrire ; on peut encore tout modifier tranquillement.
2. **Annoncé** — le public voit le tournoi (liste, page, accueil, écran de
   salle, agenda), mais personne ne s'inscrit en ligne. Un bénévole peut y
   reporter les inscrits d'une liste papier : leurs noms ne se voient pas sur
   la page publique, seul leur nombre y figure.
3. **Inscriptions ouvertes** — le public peut s'inscrire en ligne (si cette
   option a été activée) et le tournoi apparaît sur la page publique.
4. **En cours** — un bénévole a choisi le mode de scoring (voir plus bas) et
   démarré le tournoi ; les appariements ou premiers scores sont générés.
5. **Terminé** — le tournoi est clos.
6. **Annulé** — le tournoi ne se tiendra pas. Sa page le dit, plus rien ne s'y
   enregistre, et il peut être rétabli.

Le **mode de scoring se choisit au lancement**, pas à la création : cela
laisse la liberté de décider comment se déroulera le tournoi une fois qu'on
sait combien de personnes se sont inscrites.

### Annuler un tournoi, et le rétablir

Un tournoi **annoncé**, **inscriptions ouvertes** ou **en cours** peut être
annulé. Un brouillon n'en a pas besoin (le public ne le voit pas), un tournoi
terminé a eu lieu.

1. Sur l'écran de gestion, toucher **Annuler le tournoi**.
2. La page de confirmation dit combien de personnes sont inscrites. **LudoteX ne
   les prévient pas** : il n'a aucune adresse. C'est à vous de le faire.
3. Toucher **Oui, annuler le tournoi**, ou **Non, ne rien changer**.

Ce que cela change :

- **Pour le public** : la page du tournoi reste lisible à son adresse, avec le
  bandeau « **Annulé** — ce tournoi ne se tiendra pas ». Les noms des inscrits et
  le classement n'y sont plus, ni le gagnant. Le tournoi quitte la liste des tournois, l'accueil,
  le programme et la grille par lieu ; l'écran de salle le montre barré et marqué
  « annulé » dans les deux heures qui précèdent son début.
- **Pour un inscrit** : il peut toujours se désinscrire avec son code.
- **Pour les bénévoles** : le tournoi est rangé sous **Annulés**, barré, dans la
  liste des tournois. On peut le modifier, le dupliquer, retirer un inscrit ou le
  supprimer. Ni les inscriptions, ni le lancement, ni les scores ne s'enregistrent.

**Rien n'est effacé** : les inscrits, les scores et les rondes sont gardés. Pour
reprendre, toucher **Rétablir le tournoi** :

- s'il n'était pas lancé, il redevient **Annoncé**, inscriptions fermées même si
  elles étaient ouvertes. **Rétablir en brouillon** le rend plutôt invisible du
  public ;
- s'il était lancé, il redevient **En cours** avec ses scores, et les noms des
  inscrits redeviennent visibles sur sa page ;
- s'il avait un gagnant, celui-ci redevient public.

### Enregistrer le gagnant

Un seul gagnant par tournoi : un pseudo ou un nom d'équipe, sans ses membres. **Il est
public** : il s'affiche sur la page du tournoi, au **palmarès**, et le jour même sur
l'**[écran de salle](Module-Ecran-Salle)**, où il est projeté en grand. La saisie tient en un
écran, sans mode de score ni ronde, dès que le tournoi est **annoncé**.

```mermaid
flowchart TD
    G["Écran de gestion<br/>bloc Gagnant"] --> Q{"Le gagnant est-il<br/>dans la liste<br/>des inscrits ?"}
    Q -->|"Oui"| I["Le choisir dans la liste"]
    Q -->|"Non, liste papier"| N["Écrire son pseudo<br/>ou le nom d'équipe"]
    I --> E["Enregistrer le gagnant"]
    N --> E
    E --> P["Page du tournoi,<br/>palmarès, écran de salle"]
```

1. Sur l'écran de gestion, dans **Gagnant**, choisir un **Inscrit** (ou une **Équipe
   inscrite**), **ou** écrire un nom dans **Ou un nom (liste papier)** (**Nom du gagnant**
   quand personne n'est inscrit). La consigne est sous le champ : « Un pseudo ou un nom
   d'équipe, pas de nom complet : il sera public. »
2. Laisser cochée **Terminer aussi le tournoi**, ou la décocher. Terminer un tournoi
   annoncé ne publie pas ses inscrits : seul le gagnant se voit.
3. Toucher **Enregistrer le gagnant**.

- **Tournoi joué dans l'application** : une fois tous les résultats saisis, le premier du
  classement est proposé dans la liste. Rien n'est enregistré tant que vous ne touchez pas
  **Enregistrer le gagnant**. En cas d'ex aequo, rien n'est choisi d'avance.
- **Corriger** : changer le choix ou le nom, puis **Enregistrer le gagnant**. Enregistrer
  sans nom ni inscrit choisi efface le gagnant.
- **Effacer** : toucher **Effacer le gagnant**. Possible même si le tournoi est annulé ou
  redevenu un brouillon.
- **Se désinscrire efface le gagnant choisi dans la liste**, comme être retiré par un
  bénévole. Un nom **écrit** à la main n'est lié à aucune inscription : seul un bénévole
  ou l'administrateur l'efface.
- **Corriger un score ensuite ne change pas le gagnant** : la page de gestion le signale
  s'ils ne disent plus la même chose.

Le gagnant d'un tournoi **annulé** ou redevenu **brouillon** n'est plus montré au public.
L'administrateur efface tous les gagnants d'un coup depuis l'administration (voir
[Guide administrateur](Guide-Admin#gagnants-des-tournois)).

### Inscrire les joueurs au comptoir

Un écran pensé pour un téléphone : un nom, **Inscrire**, le nom suivant. Il s'ouvre par
**Inscrits**, à côté de chaque tournoi de la liste, ou par **Inscrire, corriger, retirer**
sur l'écran de gestion.

```mermaid
flowchart TD
    L["Liste des tournois<br/>Inscrits"] --> E["Taper le pseudo<br/>Inscrire"]
    E -->|"Enregistré"| F["Le nom s'affiche,<br/>le champ est prêt"]
    F --> E
    E -->|"Complet ou<br/>déjà inscrit"| Q["Inscrire quand même<br/>ou corriger le nom"]
    Q --> F
```

1. Lire, sous le titre, les **places restantes** (ou « Sans limite »), puis la phrase qui
   dit si ces noms sont publics.
2. Taper le **Pseudo** (ou le **Nom de l'équipe**). La consigne est sous le champ : « Un
   pseudo, pas de nom complet. » Pour une équipe, ouvrir **Membres (facultatif)** si on les
   connaît : une équipe incomplète est acceptée, et signalée.
3. Toucher **Inscrire**. Le message vert nomme la personne, et le champ attend la suivante.
   La liste, en dessous, commence par le dernier inscrit.

Un brouillon accepte des inscrits : c'est la liste préparée à l'avance, invisible du public.
Une fois le tournoi **en cours** :

| Mode | Ajouter quelqu'un |
| --- | --- |
| High score | possible, la personne rejoint la saisie des scores |
| Ronde suisse | possible tant qu'il reste une ronde à tirer ; la personne joue à partir de la suivante, avec 0 point |
| Round robin, élimination directe | refusé : toutes les rencontres sont tirées, elle n'en jouerait aucune |

**Corriger** un nom mal tapé ne change ni le code de désinscription, ni les rencontres, ni
le gagnant, et efface l'ancien nom. Pour une équipe, **Corriger** complète aussi les membres.

**Retirer** demande une confirmation, qui dit ce qui en dépend. Dans un
tournoi en cours, ses rencontres restent, sans son nom : un résultat déjà saisi ne change
pas, et une rencontre sans résultat est **gagnée par forfait** par son adversaire. Une
désinscription avec le code fait de même.

Un tournoi passé d'**Équipes** à individuel garde les membres déjà saisis : l'écran les
montre, et **Effacer les membres** les supprime en un geste, sans toucher à l'inscription.

Une personne inscrite au comptoir ne reçoit pas de code de désinscription : pour se
désister, elle s'adresse à un bénévole.

### Annoncer sans ouvrir les inscriptions

Quand vous inscrivez les joueurs sur une feuille :

1. Sur l'écran de gestion du tournoi, toucher **Annoncer au public**. Pour tout
   le week-end d'un coup, toucher **Publier le programme** sur la liste des
   tournois (voir [Module Programme](Module-Programme)).
2. Le jour venu, ajouter les joueurs de la feuille (**Inscrire, corriger, retirer**).
3. Choisir le mode de scoring et toucher **Lancer** : il n'est pas nécessaire
   d'ouvrir les inscriptions.

Un tournoi joué entièrement sur papier se clôt avec **Terminer le tournoi** : les
noms reportés restent masqués. **Retirer de l'annonce** le rend au brouillon, et
**Fermer les inscriptions (rester annoncé)** referme les inscriptions en ligne ;
dans les deux cas, les inscrits sont gardés.

Un bénévole peut aussi **ouvrir d'un coup** tous les tournois, en brouillon ou
annoncés, programmés le jour même, la séance de 0h30 comptant pour la veille —
pratique le matin de l'événement plutôt que de les ouvrir un par un :

1. Sur la liste des tournois, toucher **Ouvrir tous les tournois du jour**.
2. Une page liste les tournois concernés, avec leur heure ; un brouillon y est
   marqué « deviendra public ». Relire la liste.
3. Toucher **Ouvrir N tournois**. Seuls les tournois de la liste s'ouvrent : un
   tournoi créé entre-temps reste comme il était. **Annuler** ramène à la liste
   sans rien changer.

Chaque tournoi se referme ensuite depuis son écran de gestion.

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
    G -->|"Annoncer au public"| A["Visible du public,<br/>pas d'inscription en ligne"]
    G -->|"Ouvrir les inscriptions"| I["Visible du public,<br/>inscriptions ouvertes"]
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
     **Membres par équipe** ;
   - **Organisation interne** : sous **Responsables et consigne**, replié,
     **Responsable(s)** (qui s'en occupe) et **Consigne interne** (« rallonge dans la
     réserve »). Voir [Responsables et consigne interne](#responsables-et-consigne-interne).
4. Toucher **Créer le tournoi**. La fiche se rouvre avec un message vert qui
   donne le début et la fin réels (« Du samedi 28 novembre à 22h au
   dimanche 29 novembre à 1h30 »), un lien **Gérer le tournoi** et un lien
   **Dupliquer**.

Le tournoi est créé en **brouillon** : il n'apparaît au public qu'une fois
annoncé (**Annoncer au public**) ou ses inscriptions ouvertes (**Ouvrir les
inscriptions**), sur l'écran de gestion.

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
s'il n'a **aucun inscrit** ni gagnant (voir « Si ça ne marche pas »). Un élément du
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
lancement de chaque séance, le gagnant, et les **responsables** et la **consigne
interne** : l'organisation d'une séance ne vaut pas pour la suivante.

### Responsables et consigne interne

Pour noter **qui s'occupe** d'une séance et **ce qu'il faut savoir** (« clés auprès
du bar », « rallonge dans la réserve »). Réservé aux bénévoles : **le public ne le voit
jamais**, ni sur la page du tournoi, ni sur la grille, ni sur l'écran de salle, ni dans
un agenda.

1. Sur la fiche, ouvrir **Responsables et consigne** (en bas, replié).
2. Remplir **Responsable(s)** : prénoms seulement. La consigne est sous le champ :
   « Prénoms seulement, pour l'organisation. Lu par les bénévoles, jamais affiché au
   public. »
3. Remplir **Consigne interne** : « Lue par les bénévoles, jamais par le public : pas
   de nom complet, pas de numéro de téléphone. »
4. **Enregistrer**. Pour effacer, vider le champ et enregistrer.

Ils se relisent sur l'écran de gestion du tournoi (marqués **(interne)**) et sur la
fiche. Toute personne qui a l'accès bénévole peut les lire : n'y écrivez rien qu'un
autre bénévole ne doive pas savoir. Ce qui les garde et ce qui les efface : voir
[RGPD](Rgpd).

## Sortir les boîtes avant la séance

Avant un tournoi de quatre tables, il faut aller chercher quatre boîtes du jeu
et les sortir « pour un tournoi ». LudoteX vous le **propose** ; vous pouvez
l'ignorer.

### Dire quel jeu, et combien de boîtes

1. Sur la fiche du tournoi, remplir **Boîtes** (le nombre de boîtes, qui est
   aussi le nombre de tables occupées).
2. Sur l'écran de gestion du tournoi, dans **Sortir les boîtes**, toucher
   **Choisir les jeux liés**.
3. Si aucun jeu n'est encore lié, la page montre les jeux du catalogue au nom
   proche du jeu du tournoi. **Rien n'est lié tant que vous ne touchez pas
   Lier.** Sinon, taper le nom et toucher **Chercher**.
4. Toucher **Lier** en face du bon jeu. Un jeu lié par erreur se retire avec
   **Retirer**.

Le jeu lié s'affiche aussi sur la page publique du tournoi, et mène au catalogue.

### Préparer la sortie

Dans les **deux heures** qui précèdent le début, le **scanner** montre en haut
**Boîtes à sortir bientôt** : « Azul, 14h30, Mezzanine : 4 boîtes à sortir —
3 disponibles », et où elles sont rangées si le rangement le sait. Le public ne
le voit jamais, ni l'écran de salle.

```mermaid
flowchart TD
    A["Scanner : « Boîtes à sortir bientôt »"] --> B{"Besoin de sortir les boîtes ?"}
    B -->|"Non"| C["Pas besoin : plus proposé sur ce téléphone"]
    B -->|"Oui"| D["Préparer : le scanner passe en préparation"]
    D --> E["Scanner chaque boîte : 1 / 4, 2 / 4…"]
    E --> F{"Toutes sorties ?"}
    F -->|"Oui"| G["Préparation terminée"]
    F -->|"Pas encore"| E
    E --> H["Arrêter à tout moment"]
```

1. Toucher **Préparer**. Le scanner affiche **Préparation : Azul** et le
   compteur « 0 / 4 boîtes sorties ».
2. Scanner chaque boîte (ou taper son code dans la saisie manuelle et toucher
   **Sortir cette boîte**). Chacune sort **pour un tournoi**, sans pièce
   d'identité ni pochette, hors statistiques. Le compteur avance.
3. À la dernière, l'écran dit « préparation terminée » et le scanner redevient
   normal.

On peut aussi préparer à toute heure depuis l'écran de gestion du tournoi :
**Préparer la sortie des boîtes**.

- **Arrêter** interrompt la préparation ; les boîtes déjà sorties le restent.
  **Préparer** de nouveau reprend au bon compte.
- **Pas besoin** masque la proposition sur **ce téléphone** seulement.
  **Les montrer à nouveau** la fait revenir.
- À deux bénévoles sur la même séance, le compteur est le même pour les deux,
  et une boîte n'est jamais sortie deux fois.
- Au retour, rien ne change : scanner la boîte et toucher **Rendre**.

## Qui peut inscrire : les visiteurs, ou les bénévoles

Par défaut, un visiteur s'inscrit lui-même en ligne depuis la page d'un
tournoi. Le bureau peut réserver cette action aux bénévoles, depuis
**Nom, date, éditions**, dans l'administration (voir [Guide administrateur](Guide-Admin)) — utile
quand on préfère tout enregistrer au comptoir, en vérifiant qui est là.

Dans ce cas, la page d'un tournoi **reste publique et complète** : horaire,
lieu, nombre de places, classement en cours et bouton **📅 Ajouter à mon
agenda** sont toujours là. Seul le bouton **S'inscrire** cède la place à
« Inscriptions auprès d'un bénévole, sur place. » Un bénévole connecté, lui,
voit le formulaire comme d'habitude et inscrit les gens à leur place.

La **désinscription par code** reste ouverte à tout le monde dans les deux
cas, pour qui a reçu un code en s'inscrivant sur la page du tournoi.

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
retirer une inscription à la main depuis l'écran des inscrits, ce qui permet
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
liste des membres n'est visible que des bénévoles, sur l'écran des
inscrits.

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

- **Liste des tournois** (`/tournois`, entrée **Tournois** du menu) : pour un
  bénévole, les tournois **en brouillon** ont leur propre partie,
  **Brouillons**, avec leur nombre, juste après **À venir** ; le public ne
  la voit jamais. Sur ordinateur, la liste, la page d'un tournoi et ses
  écrans de gestion ont un bandeau à gauche, **Tournois et programme**, pour
  passer d'un geste à l'autre : **Nouveau tournoi**, **Programme et
  tournois**, **Publier le programme**, **Ouvrir les tournois du jour**,
  **Grille par lieu**, **Palmarès**, et les deux aides. Le bureau y trouve
  en plus ses outils du programme (**Importer le programme**, **Types de
  séance**, **Publics**, **Lieux et tables**).
- **Créer, modifier, dupliquer un tournoi** : la fiche courte, décrite
  plus haut (**Modifier les infos**, **Dupliquer à un autre horaire**).
- **Sortir les boîtes** : les jeux liés et la préparation de la sortie des
  boîtes, décrits plus haut.

![Écran des inscrits d'un tournoi, sur un téléphone](images/module-tournois-gerer-inscriptions.png)

- **Inscrits** (ou **Équipes inscrites**) : inscrire, corriger, retirer, en plus des
  inscriptions faites par le public lui-même.
- **Lancer le tournoi** : choix du mode de scoring (et de l'option BO3).
- **Saisir les résultats**, sur l'écran correspondant au mode : la grille
  de scores pour le high score, les rondes pour la ronde suisse **et le
  round robin** (elles partagent le même écran), l'arbre pour l'élimination
  directe.
- **Supprimer un tournoi** : en bas de l'écran de gestion, dans la zone
  **Actions définitives**, le lien rouge **Supprimer ce tournoi…** ouvre une page
  de confirmation. Cocher **Je confirme vouloir supprimer ce tournoi.**, puis
  toucher **Supprimer définitivement** : le tournoi, ses inscriptions et ses
  résultats sont effacés, sans retour. Pour le retirer du public sans rien
  perdre, **Annuler le tournoi** (plus haut, avec les gestes d'état) suffit.

## Écrans publics

- La page d'un tournoi montre aussi son **type**, son **format**, les **publics**
  visés et sa **description**, quand ils sont remplis ; jamais le nombre de boîtes.
- Les tournois sont aussi sur la page **Programme** et sur la **Grille par lieu**
  (voir [Module Programme](Module-Programme)).

![Page publique d'un tournoi en cours, avec son classement](images/module-tournois-public-classement.png)

- **Liste des tournois** (`/tournois`) : à venir, en cours, terminés.
- **Palmarès** (`/palmares`, entrée **Palmarès** du menu, groupe **L'événement**, et lien
  **Voir le palmarès** sur la liste des tournois et sur la page d'un tournoi qui a un
  gagnant) : les gagnants de l'édition en cours, par jour et par
  heure (une heure avant 6h compte avec la veille). Il suit la visibilité du module
  Tournois. Ni l'accueil, ni le programme, ni la grille par lieu, ni
  les agendas ne montrent de gagnant.
- **[Écran de salle](Module-Ecran-Salle)** : les gagnants enregistrés dans la journée, et une
  bande verte pendant 15 minutes pour chaque nouveau.
- **Page d'un tournoi** : informations pratiques, nombre d'inscrits, liste des
  participants quand les inscriptions sont ouvertes (ou classement une fois le
  tournoi lancé), bouton d'inscription si des places restent disponibles. Un
  tournoi annoncé y dit si une inscription en ligne est prévue ; aucun nom n'y
  figure.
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

Création, modification, suppression, changements d'état (annonce comprise), lancement (avec le
mode choisi), saisie de résultats, gagnant enregistré ou effacé, jeu lié ou retiré, ajout, correction et retrait d'un inscrit par un bénévole (réussi ou refusé),
ouverture groupée des tournois du jour : chacun de ces gestes bénévole
laisse une ligne dans le [journal d'activité](Journal-Activite), avec le nom
du tournoi. **Jamais un pseudo ni un nom d'équipe** : cette information ne
vit que dans le module tournois lui-même.

## Si ça ne marche pas

- **Un tournoi en brouillon n'est plus dans « À venir »** : il est dans la
  partie **Brouillons**, plus bas sur la liste des tournois. Le public ne le
  voit pas tant qu'il n'est pas annoncé ou ouvert.
- **Connecté avec le mot de passe du bureau, je ne vois pas les
  brouillons** : la liste ne les montre qu'à un appareil activé par le lien
  bénévole. Ouvrir le lien d'activation sur cet appareil.
- **« Ouvrir tous les tournois du jour » dit qu'il n'y a rien à ouvrir** : aucun
  tournoi du jour n'est en brouillon ou annoncé (déjà ouverts, lancés, annulés,
  sans date, ou programmés un autre jour ; avant 6 heures, c'est la veille).
- **« Ouvrir N tournois » en ouvre moins que prévu** : entre-temps, un autre
  bénévole en a ouvert, annulé ou déplacé ; les autres sont ouverts. Le message
  vert dit combien.
- **Supprimer définitivement ne fait rien** : cocher d'abord la case
  **Je confirme vouloir supprimer ce tournoi.**
- **Le scanner ne propose pas de sortir les boîtes** : la proposition ne vient
  que dans les deux heures avant le début, pour un tournoi annoncé ou aux
  inscriptions ouvertes, qui a un nombre de **Boîtes** et un jeu lié. Vérifier
  aussi que personne n'a touché **Pas besoin** sur ce téléphone (« 1 séance
  masquée » : **Les montrer à nouveau**). Sinon, préparer depuis l'écran de
  gestion du tournoi.
- **« … n'est pas un jeu de la séance »** : la boîte scannée est d'un autre jeu.
  **Ne rien faire, scanner la suivante**, ou **La sortir quand même** si vous
  voulez vraiment cette boîte sur la table (elle ne compte pas dans le compteur).
- **« Les 4 boîtes … sont déjà sorties »** : un autre bénévole a fini avant
  vous. **Ne rien faire**, ou **La sortir quand même** pour une table de plus.
- **« … est déjà sorti »** : la boîte est prêtée ou déjà sortie ; rien n'a
  changé. **Ouvrir sa fiche de prêt** si elle aurait dû être rendue.
- **« La préparation s'est arrêtée »** : le tournoi a été annulé ou supprimé
  entre-temps. Rien n'a été sorti de plus.
- **« Pas assez de boîtes libres »** : sortez celles qui sont là ; il en manque
  au catalogue ou elles sont prêtées.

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
  S'il a un gagnant, le message est « Ce tournoi a un gagnant enregistré » : toucher
  **Gérer le tournoi**, puis **Effacer le gagnant**, et revenir décocher la case.
- **« Le gagnant se saisit une fois le tournoi annoncé » (ou « rétabli »)** : toucher
  **Annoncer au public** ou **Rétablir le tournoi**, juste en dessous.
- **« Ce tournoi est annulé » ou « en brouillon » au moment d'enregistrer le gagnant** : un
  autre bénévole vient de changer son état. La saisie est gardée : toucher **Rétablir le
  tournoi et enregistrer** ou **Annoncer au public et enregistrer**. Attention : le tournoi
  redevient public.
- **« Un inscrit est choisi ET un nom est écrit »** : toucher **Garder l'inscrit** ou
  **Garder le nom écrit**.
- **« Cette personne ou cette équipe n'est plus inscrite »** : elle s'est désinscrite entre-temps. En
  choisir une autre, ou écrire un nom.
- **« Rien n'a changé : aucun nom n'était indiqué »** : choisir un inscrit ou écrire un nom.
- **« Le nom est trop long »** : 40 caractères au plus.
- **« Ce tournoi est complet » ou « Ce nom est déjà inscrit »** : rien n'est enregistré
  pour l'instant, la saisie est gardée. **Inscrire quand même** passe outre ; sinon, corriger
  le nom. Majuscules et espaces ne comptent pas : « ada » et « Ada » sont le même nom.
- **Le wifi a traîné, je ne sais pas si l'inscription est passée** : toucher encore
  **Inscrire**, ou recharger la page et regarder la liste. Le même envoi n'inscrit pas deux fois.
- **« Ce formulaire a déjà servi à inscrire quelqu'un, sous un autre nom »** : vous êtes
  revenu en arrière. Si c'est une autre personne, toucher **Inscrire quand même**.
- **« Aucun nom n'est écrit » ou « Le nom est trop long »** : 40 caractères au plus.
- **« Ce tournoi est annulé » en inscrivant** : toucher **Rétablir le tournoi et inscrire**,
  ou **Rétablir le tournoi**. L'écran dit ce qui redevient public.
- **« L'arbre de ce tournoi est déjà tiré », « Toutes les rencontres… », « La dernière
  ronde… »** : la personne ne jouerait pas. Lui proposer une autre séance.
- **« Ce tournoi est terminé »** : on n'y inscrit plus ; **Corriger** et **Retirer** restent
  possibles.
- **« Cette inscription n'existe plus »** : un autre bénévole l'a retirée, ou la personne
  s'est désinscrite.
- **Le clavier du téléphone ne s'ouvre pas tout seul** : toucher le champ.
- **Le gagnant a disparu** : la personne s'est désinscrite, a été retirée, ou l'administrateur
  a purgé les gagnants.
- **Un tournoi manque au palmarès** : il n'a pas de gagnant, il est annulé ou en brouillon,
  ou sa date est d'une édition passée.
- **Le vrai nom de quelqu'un est affiché comme gagnant** : toucher **Effacer le gagnant**.
- **Un élément du programme devenu tournoi n'est plus sur la page Programme** :
  le module Tournois est réservé aux bénévoles, masqué ou désactivé. Sinon, il y
  est toujours, annoncé, comme sur la page **Tournois** et l'accueil.
- **Le message « Ce tournoi est annulé : rien n'a été enregistré »** : un autre
  bénévole l'a annulé. Si c'est une erreur, toucher **Rétablir le tournoi**.
- **Les scores ne s'enregistrent plus, le tournoi vient d'être annulé** : votre
  saisie est restée à l'écran. Toucher **Rétablir le tournoi et enregistrer**, ou
  **Laisser le tournoi annulé**.
- **Après l'avoir rétabli, les inscriptions ne sont plus ouvertes** : c'est voulu.
  Toucher **Ouvrir les inscriptions**.
- **Il n'y a pas de bouton « Annuler le tournoi »** : le tournoi est en brouillon,
  déjà annulé ou terminé.
- **Un tournoi annulé par erreur lors d'un import** : il est sous **Annulés**, dans
  la liste des tournois. Toucher **Gérer**, puis **Rétablir le tournoi** (ou
  **Rétablir en brouillon**). S'il était en brouillon, le public ne l'a pas vu
  annulé, et il redevient un brouillon.
- **Un visiteur ne peut pas s'inscrire à un tournoi annoncé** : c'est voulu.
  Toucher **Ouvrir les inscriptions**, ou l'inscrire par **Inscrits**.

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
    peut-être déjà, ou il est encore en brouillon. Vérifiez son état
    en haut de la page. »

  Pour les participants qui manquent, les ajouter (**Inscrire, corriger,
  retirer**), puis relancer — ou choisir un autre mode (le high score accepte
  un seul participant).
- **Le formulaire de lancement est absent** : sans aucun participant, la page
  écrit seulement « Ajoutez au moins un participant pour pouvoir lancer. » ;
  et le bloc **Lancer le tournoi** n'existe que tant que le tournoi est
  **annoncé** ou en **inscriptions ouvertes** — un tournoi en brouillon doit
  d'abord passer par **Annoncer au public** ou **Ouvrir les inscriptions**.
- **Le mauvais mode a été choisi** : le mode se choisit au lancement, **une
  seule fois**, et aucun bouton ne le change ensuite. Le tournoi lancé reste
  tel quel ; pour repartir proprement, le **dupliquer** (voir plus haut) puis
  lancer la copie avec le bon mode.
- **Un tournoi n'apparaît pas sur le site public** : il est en
  brouillon — toucher **Annoncer au public** sur l'écran de gestion — ou le module Tournois est réglé sur « Bénévoles uniquement »
  (voir [Fonctionnalités](Fonctionnalites)).
- **« Responsable(s) : 200 caractères au plus » ou « Consigne interne : 500
  caractères au plus »** : raccourcir. Rien n'est enregistré, la saisie est gardée.
- **Les responsables ont disparu d'une copie** : c'est voulu, une copie ne les reprend
  pas. Les remplir sur la fiche de la copie.
- **Les responsables ont disparu d'une séance** : l'administrateur a purgé (page
  **Responsables et consignes** de l'administration), ou un import les a vidés (case
  vide dans la trame).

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
