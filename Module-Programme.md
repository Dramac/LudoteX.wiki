# Module Programme

Ce module recense tout ce qui se passe pendant l'événement **en dehors des
tournois** : animations, ateliers, initiations, temps forts et interventions
d'associations partenaires. Il répond à une question simple, celle d'un
visiteur planté au milieu de la salle : **« qu'est-ce qui commence
maintenant ? »** — sans qu'il ait à savoir si la réponse est un tournoi ou
une animation.

> La saisie d'un élément est **bénévole** (même lien d'activation que pour
> les tournois) ; la liste des **types** (animation, atelier…) se règle en
> administration, dans le groupe « Événement ».

## Cycle de vie d'un élément

```mermaid
stateDiagram-v2
    [*] --> Brouillon
    Brouillon: Brouillon
    Brouillon: En préparation, invisible du public
    Publie: Publié
    Publie: Visible sur /programme, l'accueil et l'écran de salle
    Annule: Annulé
    Annule: N'a finalement pas lieu

    Brouillon --> Publie: Publier
    Publie --> Brouillon: Repasser en brouillon
    Publie --> Annule: Annuler
    Annule --> Brouillon: Repasser en brouillon
    Annule --> Publie: Publier
```

Contrairement aux tournois, un élément annulé n'est pas perdu : sur sa ligne,
**Repasser en brouillon** ou **Publier** le remet en jeu à tout moment.

## Créer et gérer un élément

Depuis le menu (visible une fois l'accès bénévole activé), ouvrir
**Programme**, puis **Gérer le programme**. La liste de gestion regroupe
tous les éléments, brouillons compris, avec leurs actions directement sur
chaque ligne : **Modifier**, changer d'état, **Dupliquer**, **Supprimer**, et
**Page publique** pour vérifier ce que voit le public (un brouillon y affiche
volontairement une page « introuvable »).

Pour créer un élément, toucher **+ Nouvel élément** : la fiche s'ouvre,
titrée **Nouvel élément du programme**. C'est la même fiche que celle d'un
tournoi (voir [Module Tournois](Module-Tournois)), case **C'est un tournoi**
décochée. Seul un **Titre** est obligatoire (ou le **Jeu**, pour une
initiation à un jeu précis : sans titre, le nom du jeu sert de titre). Le
reste est facultatif :

- **Quoi** : **Type**, **Format**, **Description** ;
- **Quand, où** : **Jour et heure de début**, **Fin** (une heure ; plus tôt
  que le début, c'est le lendemain), **Lieu** (la liste des lieux de la salle
  est proposée, un autre texte est accepté) ;
- **Pour qui, combien** : **Joueurs max** (indicatif, sans réservation ni
  liste d'inscrits), **Boîtes** (exemplaires du jeu à prévoir), **Âge**,
  **Publics**.

Toucher **Créer l'élément** : la fiche se rouvre avec un message vert qui
donne le début et la fin réels, et les liens **Retour au programme** et
**Dupliquer**. Sur la liste de gestion, **Modifier** rouvre la même fiche.

Les **Publics** se cochent : cochez **tous** les publics qui conviennent
(par exemple « Enfants 8 ans et plus », « Ados » et « Familles » pour un
atelier ouvert à tous à partir de 8 ans). Le visiteur qui filtre la page
Programme sur un public voit tous les éléments où ce public est coché : un
élément tout public doit donc avoir toutes ses cases cochées. Renseigner le
**début** et la **fin** : la durée en est déduite automatiquement — pas
besoin de la calculer soi-même.

L'élément est toujours créé en **brouillon** : il faut le **publier**
explicitement pour qu'il apparaisse au public.

### En faire un tournoi

Une animation devient un tournoi (inscriptions, scores) en cochant **C'est
un tournoi** sur sa fiche, puis **Enregistrer**. Un élément **publié** qui
devient tournoi **quitte le programme public** jusqu'à l'ouverture de ses
inscriptions : la fiche le dit sous la case avant d'enregistrer, puis
propose le bouton **Ouvrir les inscriptions** dans son message vert.

Dans l'autre sens, décocher la case refait du tournoi un élément du
programme, à condition qu'il n'ait aucun inscrit.

## Lier des jeux à un élément

Une initiation ou un tournoi présente souvent un ou plusieurs jeux de la
ludothèque. Pour les indiquer :

1. Ouvrir l'élément avec **Modifier** (il doit déjà avoir été créé ; si vous
   venez de changer quelque chose, touchez d'abord **Enregistrer**).
2. Toucher **Choisir les jeux liés**.
3. Taper une partie du nom du jeu, puis toucher **Chercher**.
4. Toucher **Lier** en face de chaque jeu concerné. La recherche reste
   affichée : vous pouvez en lier plusieurs à la suite.

Un jeu lié par erreur se retire avec **Retirer**. Sur la page publique de
l'élément, les jeux liés apparaissent sous « Jeux » ; chacun mène au
catalogue, où le visiteur voit les boîtes et si elles sont disponibles.
Renommer un jeu dans le catalogue ne casse rien : le lien suit.

## Filtrer la liste et tout publier d'un coup

![Liste de gestion du programme, avec ses filtres et les boutons Tout publier et Tout dépublier](images/module-programme-gestion.png)

Quand le programme compte plusieurs dizaines d'éléments, ouvrir le bloc
**Filtrer** en haut de la liste de gestion et choisir un **Type**, un
**Lieu**, un **Public** et/ou un **État** (brouillon, publié, annulé), puis toucher
**Filtrer**. Les filtres se combinent ; chaque filtre actif apparaît sous
forme de puce, qu'un tap retire. Ils restent en place après chaque action
(publier, modifier, dupliquer, supprimer) : vous retrouvez la liste comme
vous l'aviez laissée.

Les lieux proposés sont ceux déjà saisis. Deux écritures qui ne diffèrent
que par les majuscules (« Salle du fond », « salle du fond ») sont
regroupées dans le filtre, mais restent écrites telles quelles sur les pages
publiques : corrigez l'élément si vous voulez une seule écriture.

Deux boutons agissent sur **les éléments affichés**, filtres compris :

- **Tout publier** rend visibles du public tous les brouillons affichés ;
- **Tout dépublier** repasse en brouillon tous les éléments publiés
  affichés.

Le chiffre entre parenthèses indique combien d'éléments sont concernés. Une
page de confirmation en donne la liste avant de rien changer. Les éléments
**annulés** ne sont jamais concernés : on ne republie pas par mégarde un
atelier qui n'aura pas lieu. Exemple : filtrer sur le type « Tournoi » puis
toucher **Tout publier** met en ligne tous les tournois d'un coup, sans
toucher au reste du programme.

## Dupliquer un élément

Une animation se rejoue souvent à un autre horaire. Sur la liste de
gestion, **Dupliquer** ouvre une page qui ne demande que le **Nouveau
début**, déjà rempli avec l'heure qui suit la séance (début + durée).
Toucher **Dupliquer** : la copie est créée en **brouillon** (la fin suit,
même durée ; publics et jeux liés sont repris), et la page se rouvre avec le
début suivant déjà rempli et un lien **Ouvrir la copie**. Trois séances à la
suite : trois fois **Dupliquer**.

## Les types, les publics et les lieux (administration)

La liste des types (Animation, Atelier, Initiation, Temps fort, Intervention
partenaire, par défaut) se gère depuis `/admin` → **Types de programme**,
groupe « Événement ». Elle fonctionne comme la liste des emplacements de
rangement : **renommer** se répercute automatiquement sur les éléments
concernés, **archiver** retire un type des nouveaux formulaires sans toucher
aux éléments déjà saisis, et la **suppression définitive** n'est proposée
que si plus aucun élément n'y est rattaché.

La liste des publics (Enfants moins de 8 ans, Enfants 8 ans et plus, Ados,
Adultes, Familles, Joueurs confirmés, par défaut) se gère de la même façon,
depuis `/admin` → **Publics du programme**, avec les mêmes boutons
**Renommer**, **Archiver**, **Réactiver** et **Supprimer**. Les publics que
vous aviez écrits à la main avant cette liste ont été repris
automatiquement : « tout public » est devenu « tous les publics cochés »,
les autres écritures sont devenues des publics de la liste, à renommer ou
archiver si besoin.

La liste des lieux se gère depuis `/admin` → **Lieux du programme**, juste
après les publics. Un lieu est une zone de la salle (une scène, une salle
annexe, un coin enfants…). La liste est vide au départ : vous y saisissez
les lieux de votre salle. Pour chacun, le champ **Nombre de tables** dit
combien de jeux peuvent s'y jouer en même temps ; laissez-le vide si vous ne
savez pas. Pour ajouter un lieu, remplir **Ajouter un lieu** et, si vous le
connaissez, le **Nombre de tables**, puis toucher **Ajouter**. Pour corriger
un lieu, changer son nom ou son nombre de tables sur sa ligne et toucher
**Enregistrer**. **Archiver**, **Réactiver** et **Supprimer** fonctionnent
comme pour les types. La colonne **Utilisé par** dit combien de tournois et
d'éléments du programme se tiennent dans chaque lieu : **Supprimer** n'est
proposé que pour un lieu que plus rien n'utilise.

Quand un tournoi ou un élément est saisi avec un lieu qui porte le nom d'un
lieu de la liste (les majuscules et les espaces en trop ne comptent pas), il
est rattaché à ce lieu : renommer le lieu se répercute sur lui. Un lieu
écrit autrement reste tel qu'il a été tapé.

Sous la liste, la page montre les lieux déjà écrits à la main dans les
tournois et les éléments du programme qui ne figurent pas encore dans la
liste, chacun avec un bouton **Ajouter comme lieu**. Toucher ce bouton crée
le lieu avec ce nom, sans nombre de tables (à compléter ensuite sur sa
ligne), et y rattache les tournois et les éléments qui portaient ce nom.
N'ajoutez que ceux qui désignent bien une zone de la salle.

## Consulter le programme

![Programme du week-end sur téléphone, avec ses filtres](images/module-programme-grille-publique.png)

- **Page `/programme`** : la grille horaire du week-end (éléments publiés
  uniquement), filtrable par **jour**, par **type** et par **public**, avec des puces pour
  retirer un filtre en un tap. Chaque case de la grille est un lien vers la
  page de l'élément.
- **Page d'accueil** : les prochaines animations et tournois qui commencent
  dans l'heure apparaissent ensemble, sans distinction de nature, et sont
  cliquables au même titre.
- **Écran de salle** : une colonne dédiée aux animations, en plus de celle
  des tournois (lecture seule, rien n'y est cliquable — c'est un écran
  projeté).
- **Page d'un élément** (`/programme/<id>`) : intitulé, type, horaire, lieu,
  public visé, jeux liés, jauge indicative et description, avec le bouton **« Ajouter à
  mon agenda »**. Un élément **annulé** reste accessible avec un bandeau
  « Annulé » — une personne qui a le lien ou l'a déjà mis à son agenda
  apprend l'annulation au lieu de tomber sur une page introuvable. Un
  **brouillon**, en revanche, n'y est jamais accessible (page « introuvable »,
  comme un identifiant qui n'existe pas).
- **Ajouter à mon agenda** : depuis la page de l'élément, ajout à l'agenda
  personnel au format standard (`.ics`), sans aucune donnée personnelle
  transmise.

![Bloc Ça commence bientôt de la page d'accueil : les prochains tournois et animations](images/module-programme-accueil-ca-commence-bientot.png)

## Si ça ne marche pas

- **La fiche ne s'enregistre pas** : un message orange dit « Rien n'est
  enregistré », et un autre, sous le champ en cause (le curseur y est déjà),
  dit quoi faire ; ce que vous aviez tapé est resté. La liste des messages
  est dans [Module Tournois](Module-Tournois), « Si ça ne marche pas ».
- **Un élément a disparu du programme après avoir coché « C'est un
  tournoi »** : c'est voulu ; il réapparaît une fois ses inscriptions
  ouvertes (**Ouvrir les inscriptions**, dans le message vert de la fiche ou
  sur l'écran de gestion du tournoi).
- **« C'est un tournoi » ne se décoche pas** : le tournoi a des inscrits ;
  les retirer d'abord depuis **Gérer le tournoi**.

- **Un élément publié n'apparaît pas sur `/programme`** : vérifier qu'une
  **date de l'événement** est bien réglée (`/admin` → « Gestion de
  l'événement ») et que l'élément a bien un **début** renseigné — un
  élément sans date n'apparaît sur aucune des surfaces publiques.
- **Le type choisi n'apparaît plus dans la fiche** : il a probablement
  été archivé depuis l'administration ; les éléments qui l'utilisent déjà
  le conservent, il suffit de le **réactiver** si besoin d'en recréer
  d'autres. Même chose pour un public qui n'apparaît plus dans les cases.
- **Le bouton Supprimer n'apparaît pas sur un lieu** : la colonne **Utilisé
  par** indique qu'un tournoi ou un élément s'y tient encore. Changer leur
  lieu, ou **Archiver** le lieu pour le retirer des nouvelles saisies sans
  toucher à ce qui existe.
- **Un élément tout public n'apparaît pas quand on filtre sur « Familles »**
  : la case « Familles » n'est pas cochée sur cet élément. Ouvrir
  **Modifier** et cocher tous les publics qui conviennent.
- **« ⚠ jeu introuvable » sur une ligne de la liste de gestion** : un jeu lié
  n'existe plus au catalogue, souvent parce que ses boîtes ont été
  rattachées à un autre jeu. Il n'apparaît plus au public. Toucher l'alerte,
  **Retirer** le jeu introuvable, puis lier le bon jeu.
- **Je ne trouve pas un jeu dans la recherche** : la recherche porte sur le
  nom tel qu'il est écrit au catalogue ; essayer un seul mot du nom. Au-delà
  de vingt résultats, seuls les premiers sont affichés : préciser le nom.
- **Le bouton « Tout publier » n'apparaît pas** : aucun brouillon n'est
  affiché avec les filtres en cours. Vérifier les puces de filtre, ou
  toucher **Tout effacer**.
- **« La base était occupée, rien n'a été changé »** : un autre bénévole
  enregistrait au même moment. Rien n'a bougé ; toucher **Réessayer**.
- **Je veux supprimer un type mais le bouton n'apparaît pas** : la
  suppression définitive n'est proposée que si plus aucun élément n'y est
  rattaché — archiver le type en attendant.
- **« Le nombre de tables doit être un nombre entier, 1 ou plus »** : le
  nombre saisi pour un lieu est 0, négatif ou contient autre chose que des
  chiffres. Rien n'a été enregistré, mais ce que vous aviez tapé est resté
  dans le formulaire : corriger le nombre, ou vider la case si vous ne savez
  pas, puis toucher à nouveau **Ajouter** ou **Enregistrer**.
- Pour toute autre question, la page **`/programme/aide`**, accessible
  depuis la liste de gestion, reprend ce mode d'emploi directement dans
  l'application.

## Suivi dans le journal d'activité

Création, modification, suppression et changement d'état d'un élément (une
ligne par élément, y compris avec **Tout publier** et **Tout dépublier**), ainsi
que la création/modification/suppression d'un type, d'un public ou d'un
lieu, laissent une ligne dans le [journal d'activité](Journal-Activite), avec
l'intitulé de l'élément (ou le nom du type, du public ou du lieu) concerné.
Le nombre de tables d'un lieu n'y figure pas.

## Voir aussi

- [Module Tournois](Module-Tournois) — le pendant « avec inscriptions et
  scores » de ce module.
- [Module Écran de salle](Module-Ecran-Salle) — où le programme s'affiche
  aussi, en salle.
- [Fonctionnalités](Fonctionnalites) — pour rendre ce module visible
  uniquement aux bénévoles, ou le désactiver hors période d'événement.
- [RGPD](Rgpd) — aucune donnée personnelle n'est associée à un élément de
  programme.
