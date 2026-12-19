# Module Programme

Ce module recense tout ce qui se passe pendant l'événement : animations,
ateliers, initiations, temps forts et interventions d'associations
partenaires, et, sur ses pages publiques, les tournois aussi. Il répond à une question simple, celle d'un
visiteur planté au milieu de la salle : **« qu'est-ce qui commence
maintenant ? »** — sans qu'il ait à savoir si la réponse est un tournoi ou
une animation.

> La saisie d'un élément est **bénévole** (même lien d'activation que pour
> les tournois) ; la liste des **types** (animation, atelier…) se règle en
> administration, dans le thème « L'événement ».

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

Un élément annulé n'est pas perdu : sur sa ligne, sous **Autres actions**,
**Repasser en brouillon** ou **Publier** le remet en jeu à tout moment.
Un tournoi s'annule et se rétablit aussi, sur son écran de gestion (voir
[Module Tournois](Module-Tournois)).

## Créer et gérer un élément

Appuyer sur **Programme** dans la barre en bas de l'écran (sur ordinateur,
dans le menu en haut de la page), puis sur **Gérer le programme** (visible
une fois l'accès bénévole activé). La liste de gestion, titrée **Programme et
tournois**, regroupe tous les éléments, brouillons compris ; son lien **Gérer les
tournois** mène à la liste des tournois. Sur téléphone, chaque élément est une
carte ; sur ordinateur, une ligne de tableau, et la page a un bandeau à
gauche, **Tournois et programme** (voir [Module Tournois](Module-Tournois#écrans-bénévole)).
Une seule action est visible,
**Modifier** ; les autres sont rangées sous **Autres actions**, dans cet ordre :

- **Page publique**, pour vérifier ce que voit le public (absente pour un
  brouillon, que le public ne voit pas) ;
- **Publier** ou **Repasser en brouillon**, selon l'état ;
- **Dupliquer** ;
- **Annuler** (voir plus bas) ;
- **Supprimer…**, en rouge, en dernier.

### Annuler ou supprimer un élément

```mermaid
flowchart TD
    L["Ligne de l'élément"] --> A["Autres actions"]
    A -->|"Annuler"| N["Annulé tout de suite<br/>(barré en salle, bandeau sur sa page)"]
    N -->|"Autres actions › Publier<br/>ou Repasser en brouillon"| L
    A -->|"Supprimer…"| C["Page de confirmation"]
    C -->|"Cocher la case<br/>puis Supprimer définitivement"| X["Élément effacé<br/>(sans retour)"]
    C -->|"Annuler"| L
```

1. Pour un élément qui n'aura pas lieu, toucher **Autres actions**, puis
   **Annuler**. C'est immédiat : sa page publique l'annonce et l'écran de salle
   le montre barré. Un message vert rappelle comment le rétablir : **Autres
   actions**, puis **Publier** ou **Repasser en brouillon**.
2. Pour l'effacer pour de bon (une erreur de saisie, un doublon), toucher
   **Autres actions**, puis **Supprimer…**. Une page de confirmation s'ouvre :
   cocher **Je confirme vouloir supprimer cet élément.**, puis toucher
   **Supprimer définitivement**. Sans la case, rien n'est effacé.

Annuler vaut mieux que supprimer pour un élément déjà annoncé : le visiteur
qui l'avait repéré apprend qu'il n'a pas lieu.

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
  **Publics** ;
- **Organisation interne** : sous **Responsables et consigne**, replié,
  **Responsable(s)** et **Consigne interne**, pour les bénévoles seulement (voir
  [Module Tournois](Module-Tournois#responsables-et-consigne-interne)). La liste de
  gestion les rappelle sous le titre de l'élément ; le public ne les voit jamais.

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
devient tournoi **reste public** : il est annoncé, inscriptions fermées, et se
voit sur la page Programme comme sur la page Tournois. La fiche le dit sous la case avant
d'enregistrer.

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

Un **tournoi** a ses jeux liés de la même façon, depuis son écran de gestion :
voir [Sortir les boîtes avant la séance](Module-Tournois#sortir-les-boîtes-avant-la-séance).

### Sortir les boîtes d'une animation

Si l'élément a un nombre de **Boîtes** et un jeu lié, le scanner propose de les
sortir dans les deux heures avant le début, comme pour un tournoi ; elles
sortent alors **pour une démo**. Sur la page **Choisir les jeux liés**, le bloc
**Sortir les boîtes** permet aussi de **Préparer la sortie des boîtes** à
toute heure. Le geste est décrit dans
[Module Tournois](Module-Tournois#préparer-la-sortie).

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

- **Tout publier** rend visibles du public tous les brouillons affichés de
  l'**édition en cours** ; ceux d'une édition passée restent à publier un par
  un, et l'écran dit combien il en laisse ;
- **Tout dépublier** repasse en brouillon tous les éléments publiés
  affichés.

Le chiffre entre parenthèses indique combien d'éléments sont concernés. Une
page de confirmation en donne la liste avant de rien changer. Les éléments
**annulés** ne sont jamais concernés : on ne republie pas par mégarde un
atelier qui n'aura pas lieu.

Ces deux boutons **ne touchent pas aux tournois** (une activité dont la case
**C'est un tournoi** est cochée), quel que soit le **Type** filtré : le type
n'est qu'une étiquette.

## Publier le programme, tournois compris

Le bouton **Publier le programme** (liste des tournois, et message vert après un
import ; un lien du même nom est sur la liste de gestion) ouvre une page qui
montre tous les brouillons de l'édition en cours :

1. Relire la liste, éléments d'abord, tournois ensuite.
2. Toucher **Publier … séances**. Les éléments sont publiés ; les tournois sont
   **annoncés** : visibles, inscriptions fermées tant que vous ne les ouvrez pas
   (voir [Module Tournois](Module-Tournois)).

Une séance **annulée** n'est jamais concernée, ni une séance d'une **édition
passée** : l'édition en cours commence 30 jours avant l'événement (ou 30 jours
avant aujourd'hui si la date de l'événement manque ou est dépassée depuis plus de
30 jours). Pour revenir en arrière, une par une : **Repasser en brouillon** pour
un élément, **Retirer de l'annonce** pour un tournoi.

## Dupliquer un élément

Une animation se rejoue souvent à un autre horaire. Sur la liste de
gestion, **Dupliquer** ouvre une page qui ne demande que le **Nouveau
début**, déjà rempli avec l'heure qui suit la séance (début + durée).
Toucher **Dupliquer** : la copie est créée en **brouillon** (la fin suit,
même durée ; publics et jeux liés sont repris), et la page se rouvre avec le
début suivant déjà rempli et un lien **Ouvrir la copie**. Trois séances à la
suite : trois fois **Dupliquer**. Les **responsables** et la **consigne interne** ne
sont pas repris.

## Importer le programme depuis un tableur

Le bureau peut préparer tout le week-end (tournois compris) dans un tableur,
puis l'importer d'un coup. C'est réservé à l'administration : `/admin` →
**Importer le programme**, thème « L'événement » (sur ordinateur, l'écran a
le bandeau **Tournois et programme**, où l'entrée est aussi, dans **Outils
du bureau**). Les retouches se font ensuite à la main, par les bénévoles,
comme d'habitude.

```mermaid
flowchart TD
    A[Télécharger la trame] --> B[La remplir ou la corriger<br>dans le tableur]
    B --> C[Déposer le fichier<br>ou coller les lignes]
    C --> D[Lire l'aperçu<br>rien n'est encore importé]
    D -->|lignes à corriger| E[Corriger sur place,<br>ou laisser la ligne de côté]
    E --> D
    D -->|tout est bon| F[Importer]
    F --> G[Publier le programme :<br>éléments publiés, tournois annoncés]
```

1. Régler d'abord la **date de l'événement** (`/admin` → **Gestion de
   l'événement**). C'est elle qui dit à LudoteX quelle est l'édition en cours,
   et la trame proposera les bons jours.
2. Toucher **Télécharger la trame**. Le fichier contient déjà les séances de
   l'édition en cours enregistrées dans LudoteX, une par ligne, et une feuille
   **Mode d'emploi**. L'édition en cours commence 30 jours avant l'événement
   (pour garder un montage ou une avant-première) ; une séance sans date en
   fait partie. Les éditions passées n'y sont pas.
3. Le compléter dans votre tableur :
   - **une ligne par séance** : trois séances du même jeu font trois lignes ;
   - ne pas toucher à la colonne **Réf**. Pour une séance nouvelle, la laisser
     vide ; si vous recopiez une ligne entière, effacer la **Réf** de la copie ;
   - indiquer au moins un **Jeu** ou un **Titre** ;
   - une séance qui commence **après minuit et avant 6 heures** se note sous
     le jour qui précède : **samedi**, **00:30**, c'est dans la nuit de samedi
     à dimanche. Une **Fin** plus tôt que le **Début**, c'est le lendemain ;
   - **Tournoi** : oui ou non. Case vide : les formats **1 contre 1**,
     **Équipes** et **Chacun pour soi** en font un tournoi, **Initiation** non.
     Pour le **Format**, « 1v1 », « 2v2 » ou « FFA » sont compris aussi ;
   - **Inscription en ligne** : pour un tournoi, une case vide veut dire oui ;
   - **Boîtes** : le nombre d'exemplaires, donc de tables occupées ;
   - **Publics** : les noms de la liste, séparés par des virgules ;
   - **Responsable(s)** et **Consigne interne**, les deux dernières colonnes : pour les
     bénévoles, jamais montrés au public. Prénoms seulement. **Une case vidée efface**
     ce qui était enregistré (comme pour la **Description**) ; si vous supprimez la
     colonne entière, rien ne change.

   **Le fichier contient ces prénoms** : ne le faites pas circuler, et supprimez-le une
   fois l'import fait. Les effacer dans LudoteX n'efface pas ce fichier.
4. Enregistrer au format **.xlsx**, puis, sur la même page, choisir le fichier
   et toucher **Voir l'aperçu du fichier**. Autre possibilité : copier les
   lignes dans le tableur, **ligne d'en-têtes comprise**, les coller dans
   **Lignes copiées depuis le tableur** et toucher **Voir l'aperçu des lignes**.
5. Lire l'aperçu, de haut en bas. Rien n'est encore importé.
   - **Lignes à corriger** : le champ en cause est là, avec un message.
     Corriger sur place et toucher **Vérifier à nouveau**, ou cocher **Ne pas
     importer cette ligne**.
   - **Nouveaux** : les séances qui seront créées, avec leur jour réel.
   - **Lignes d'une édition passée** : des lignes d'un ancien fichier dont le
     Jour n'a pas été changé. Elles sont laissées de côté.
   - **Modifiés** : pour chaque séance, l'ancienne et la nouvelle valeur. Pour les
     responsables et la consigne interne, l'aperçu dit seulement **ajouté**,
     **modifié** ou **effacé**, jamais le texte.
   - **Réf en double** : des lignes recopiées avec leur Réf. La première met à
     jour la séance, les suivantes en créent de nouvelles.
   - **Absents du fichier** : les séances de l'édition en cours qui ne sont
     plus dans le fichier. Elles ne changent pas, sauf si vous cochez **Annuler ce
     créneau**. Un import ne supprime jamais rien.
   - **Inchangés** : leur nombre ; toucher **Voir les séances inchangées** pour
     la liste.
   - **Lieux, types et publics inconnus** : un lieu ou un type nouveau est créé
     si vous laissez sa case cochée. Un public inconnu est ignoré.
   - **Lieux trop pleins** : les moments où un lieu a plus de tables occupées
     que son **Nombre de tables**. C'est une information, vous pouvez importer
     quand même.
6. Toucher **Importer**. Un message vert dit ce qui a été créé, modifié et
   annulé.
7. Les séances nouvelles sont en **brouillon**. Toucher **Publier le
   programme** dans le message vert : éléments et tournois d'un coup.

Pour corriger le programme plus tard, recommencer : télécharger la trame (elle
est à jour), la modifier, la redéposer. Seul ce qui change est modifié, et une
séance déjà publiée le reste. Les jeux liés ne sont jamais touchés.

**Réutiliser le fichier de l'an dernier.** Régler d'abord la date du nouvel
événement, puis changer les jours dans le fichier et le déposer. Chaque ligne
devient une séance nouvelle (« Réf d'une édition passée : la séance sera créée,
l'ancienne reste intacte. ») ; les séances de l'an dernier gardent leur date,
leurs inscrits et leurs scores. Une fois l'import fait, **télécharger la trame à
jour** pour la suite : redéposer l'ancien fichier créerait les séances une
seconde fois (l'aperçu le signale).

Si la date de l'événement n'est pas réglée, ou si elle est passée depuis plus de
30 jours, la page et l'aperçu le disent, sans bloquer : une **Réf** de l'an
dernier modifierait alors la séance de l'an dernier. Toucher **Régler la date de
l'événement** avant d'importer.

Quand un bénévole enregistre une séance dans un lieu trop plein, le message
vert de la fiche le dit aussi (**Lieu trop plein**).

## Les types, les publics et les lieux (administration)

La liste des types (Animation, Atelier, Initiation, Temps fort, Intervention
partenaire, par défaut) se gère depuis `/admin` → **Types de séance**, thème « L'événement ». Elle
fonctionne comme toutes les [listes réglables](Guide-Admin#les-listes-réglables)
(même geste pour les emplacements du local) : **renommer** se répercute automatiquement sur les éléments
concernés, **archiver** retire un type des nouveaux formulaires sans toucher
aux éléments déjà saisis, et la **suppression définitive** n'est proposée
que si plus aucun élément n'y est rattaché.

La liste des publics (Enfants moins de 8 ans, Enfants 8 ans et plus, Ados,
Adultes, Familles, Joueurs confirmés, par défaut) se gère de la même façon,
depuis `/admin` → **Publics**, avec les mêmes gestes : **Modifier** sur la
ligne, puis **Renommer**, **Archiver**, **Réactiver** ou **Supprimer…**. Les publics que
vous aviez écrits à la main avant cette liste ont été repris
automatiquement : « tout public » est devenu « tous les publics cochés »,
les autres écritures sont devenues des publics de la liste, à renommer ou
archiver si besoin.

La liste des lieux se gère depuis `/admin` → **Lieux et tables**, juste après
les publics. Un lieu est une zone de la salle (une scène, une salle
annexe, un coin enfants…). La liste est vide au départ : vous y saisissez
les lieux de votre salle. Pour chacun, le champ **Nombre de tables** dit
combien de jeux peuvent s'y jouer en même temps ; laissez-le vide si vous ne
savez pas. Pour ajouter un lieu, dans la carte **Ajouter un lieu**, remplir
**Nom** et, si vous le connaissez, le **Nombre de tables**, puis toucher
**Ajouter**. Pour corriger un lieu, toucher **Modifier** sur sa ligne,
changer son **Nom** ou son **Nombre de tables** et toucher **Enregistrer**.
**Archiver**, **Réactiver** et **Supprimer…** fonctionnent comme pour les
types. **Utilisé par** dit combien de tournois et d'éléments du programme se
tiennent dans chaque lieu : **Supprimer…** n'est proposé que pour un lieu
que plus rien n'utilise.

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

L'entrée **Programme** du menu ouvre la **grille par lieu** ; de là, le lien
**Programme en liste** mène à la page **Programme du week-end**. Pour le
public, l'entrée n'apparaît que s'il reste une animation publiée ou un
tournoi annoncé à venir dans les jours de l'édition. Quand plus rien n'est à
venir, les deux pages restent ouvertes et l'annoncent en tête : **Cette
édition est terminée.** une fois l'édition passée, **Plus rien n'est à venir
au programme de cette édition.** si la dernière séance est finie, ou **Le
programme de cette édition n'est pas encore publié.** avant l'édition. Si le
module **Nos rendez-vous** est visible, le lien **Voir nos rendez-vous**
suit. Le programme de l'édition reste affiché dessous. Les bénévoles gardent
**Programme** dans leur menu.

![Programme du week-end sur téléphone, avec ses filtres](images/module-programme-grille-publique.png)

- **Page `/programme`** : le calendrier du week-end, animations publiées **et
  tournois** annoncés, ouverts, en cours ou terminés. Filtrable par **jour**, par
  **type** et par **public**, avec des puces pour retirer un filtre en un tap.
  Chaque case est un lien vers la page de l'élément ou du tournoi. Une séance
  qui commence **après minuit et avant 6 heures** est rangée sous la veille :
  celle de 0h30 dans la nuit de samedi à dimanche se lit sous samedi.
  - En tête, **En ce moment** montre ce qui a lieu, et **Ensuite** ce qui
    commence dans les deux heures, quels que soient les filtres. Rien ne
    s'affiche quand il ne se passe rien. Recharger la page pour mettre à jour.
- **Grille par lieu** (`/grille`) : entrée **Programme** du menu, bouton
  **Programme** de l'accueil, et lien **Voir la grille par lieu** sur la page
  Programme, la page Tournois et l'accueil. Voir ci-dessous.
- **Page d'accueil** : les prochaines animations et tournois qui commencent
  dans l'heure apparaissent ensemble, sans distinction de nature, et sont
  cliquables au même titre. La frise **Programme du week-end** et le bouton
  **Programme** n'y paraissent que s'il reste une séance publique à venir :
  une fois l'événement passé, ils disparaissent d'eux-mêmes, pour tout le
  monde, bénévoles compris. Sur un ordinateur, la page se range en deux
  colonnes : la présentation à gauche, le programme et ce qui commence
  bientôt à droite.
- **Écran de salle** : le panneau **Aujourd'hui**, qui montre toute la journée,
  animations et tournois mêlés (lecture seule, rien n'y est cliquable — c'est un
  écran projeté).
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

### La grille par lieu

Une partie par jour, une ligne par lieu, les heures de gauche à droite. Toucher
une séance ouvre sa page. Sur téléphone, le nom de chaque lieu est écrit
au-dessus de ses séances ; faire glisser la grille de côté pour voir les
autres heures, le nom reste en place. Sur ordinateur, les lieux sont dans la
colonne de gauche. Les boutons du haut mènent à chaque jour ; dessous,
**Programme en liste** ouvre la page **Programme du week-end**, avec ses
filtres, et **Tournois** la liste des tournois (chacun si son module est
visible).

- Un **tournoi** est plein, une **autre activité** est claire, entourée de
  tirets. C'est aussi écrit sur chaque séance.
- Là où une séance est courte, les heures sont dessinées plus larges pour qu'elle
  reste lisible : se fier aux heures écrites.
- Une séance sans lieu est sous **Lieu à préciser**. Un lieu tapé à la main,
  hors de la liste des lieux (« Scène », par exemple), a sa propre ligne à son
  nom ; les bénévoles y lisent « hors de la liste des lieux ». Une séance de
  plus de douze heures continue sur le jour suivant (« Suite »).
- Tous les jours de l'édition en cours qui ont une séance y sont (un montage la
  veille, par exemple), pas seulement les deux jours de l'événement.

**Les bénévoles voient en plus** : les brouillons (« Brouillon ») et les séances
annulées (barrées, « Annulé »), le nombre de boîtes, les tables occupées sous
chaque lieu (« 3/2 » : trois tables prises pour deux), les **Lieux trop pleins**
et, en bas, les séances **Sans date**. Le public ne voit rien de tout cela.

**Imprimer** : depuis le navigateur, **Imprimer**. Le format A4 paysage est déjà
choisi, un jour par page, sans le menu ; l'impression reste lisible en noir et
blanc. Une impression faite par un bénévole porte les brouillons et les boîtes :
pour une affiche, imprimer depuis un appareil **sans** accès bénévole.

![Bloc Ça commence bientôt de la page d'accueil : les prochains tournois et animations](images/module-programme-accueil-ca-commence-bientot.png)

## Si ça ne marche pas

- **Programme a disparu du menu du public** : aucune animation publiée ni
  aucun tournoi annoncé n'est à venir dans les jours de l'édition, ou la date
  de l'événement n'est pas réglée (**Nom, date, éditions** dans l'administration).
  Publier les séances de la nouvelle édition et régler sa date : l'entrée
  revient d'elle-même. Les bénévoles, eux, la voient toujours.
- **Le programme a disparu de la page d'accueil** (frise et bouton
  **Programme**) : même cause, et cette fois pour tout le monde. Publier les
  séances de la nouvelle édition et régler sa date : ils reviennent d'eux-mêmes.
  Le programme reste joignable par le menu des bénévoles.
- **Je cherche la liste du programme, avec ses filtres** : **Programme** ouvre
  la grille par lieu ; toucher **Programme en liste** en haut de la grille.
- **Pas de lien Programme en liste sur la grille** : le module **Programme**
  n'est pas visible pour vous ; la grille ne montre alors que les tournois.
- **Je ne vois pas Publier, Annuler ou Supprimer… sur une ligne** : ils sont
  rangés sous **Autres actions**. **Annuler** n'est proposé que pour un élément
  publié ; **Publier**, que pour un brouillon ou un annulé.
- **Pas de Page publique sous Autres actions** : l'élément est un brouillon ; le
  public ne le voit pas encore. Le **Publier** d'abord.
- **J'ai annulé un élément par erreur** : **Autres actions**, puis **Publier**
  (ou **Repasser en brouillon**). Rien n'a été perdu.
- **Supprimer définitivement ne fait rien** : cocher d'abord la case
  **Je confirme vouloir supprimer cet élément.**
- **La fiche ne s'enregistre pas** : un message orange dit « Rien n'est
  enregistré », et un autre, sous le champ en cause (le curseur y est déjà),
  dit quoi faire ; ce que vous aviez tapé est resté. La liste des messages
  est dans [Module Tournois](Module-Tournois), « Si ça ne marche pas ».
- **Un élément a quitté la page Programme après avoir coché « C'est un
  tournoi »** : le module Tournois est réservé aux bénévoles, masqué ou désactivé
  (voir [Fonctionnalités](Fonctionnalites)). Sinon, il y est toujours, annoncé.
- **Une séance manque sur la grille par lieu** : elle est en brouillon ou annulée
  (seuls les bénévoles la voient), sans date (en bas de page pour les bénévoles),
  ou plus de 30 jours avant l'événement.
- **Une séance n'est pas sous le bon jour** : avant 6 heures du matin, elle est
  rangée sous la veille.
- **La grille par lieu est vide ou dit « Aucune date d'événement »** : régler la
  **date de l'événement** (`/admin` → **Nom, date, éditions**).
- **Un lieu porte « hors de la liste des lieux »** : il a été tapé à la main.
  Corriger le **Lieu** sur sa fiche, ou **Ajouter comme lieu** (`/admin` →
  **Lieux et tables**) : ses séances le rejoignent, avec le décompte des
  tables si vous en indiquez.
- **La grille imprimée est coupée ou en hauteur** : dans la fenêtre d'impression,
  choisir **Paysage** et le papier **A4** (certains navigateurs ignorent le format
  demandé par la page).
- **« Rien n'est publié : le programme a changé depuis l'affichage »** : une
  séance de la liste a été annulée, déplacée ou déjà publiée entre-temps. La
  liste est à jour : la relire, puis toucher **Publier … séances**.
- **« La base était occupée, rien n'est publié »** : toucher à nouveau
  **Publier … séances**.
- **Une séance manque sur « Publier le programme »** : elle est déjà publiée,
  annulée, ou trop ancienne. Vérifier son jour et la **date de l'événement**.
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
- **Supprimer… n'apparaît pas sur un lieu** : **Utilisé par** indique qu'un
  tournoi ou un élément s'y tient encore (le repli **Modifier** le dit). Changer leur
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
- **Import : le fichier est refusé** : il n'est pas au format **.xlsx** (un
  ancien **.xls**, un **.ods**, un **.csv**, ou un fichier protégé par un mot
  de passe), ou il est trop volumineux. L'ouvrir dans le tableur et
  l'enregistrer au format Excel (.xlsx), ou copier les lignes et les coller.
- **Import : « La première ligne doit porter les en-têtes de la trame »** : il
  manque la colonne nommée dans le message. Repartir de la trame téléchargée,
  ou coller aussi la ligne d'en-têtes.
- **Import : une ligne est à corriger** : le message sous le champ dit quoi
  faire (jour ou heure illisible, format inconnu, nombre, fin égale au début…).
  Corriger et toucher **Vérifier à nouveau**. Pour avancer sans ces lignes,
  toucher **Importer sans les lignes à corriger** : vous les reprendrez dans le
  fichier.
- **Import : une séance tombe le mauvais jour** : avant 6 heures du matin, elle
  se note sous le jour qui précède. L'aperçu montre toujours le jour réel.
- **Import : un lieu est trop plein** : déplacer une séance, changer son lieu,
  ou corriger le **Nombre de tables** du lieu. Ce n'est pas bloquant.
- **Import : une séance est absente du fichier** : elle n'est pas supprimée.
  Si elle ne doit plus avoir lieu, cocher **Annuler ce créneau**. Pas de case ?
  Le motif est écrit sous la séance : elle a des inscrits ou des rencontres
  (un import ne l'annule pas ; pour un tournoi, la phrase dit alors où toucher
  **Annuler le tournoi**, s'il peut l'être), elle est déjà annulée, ou son module est
  désactivé. Aucune case nulle part : la date de l'événement n'est pas réglée.
- **Import : « Ce jour est avant l'édition en cours »** : c'est souvent une
  faute d'année. Corriger le **Jour** et toucher **Vérifier à nouveau**, ou
  cocher **Ne pas importer cette ligne**.
- **Import : « ligne d'une édition passée, laissée de côté »** : la ligne vient
  d'un ancien fichier. Pour en faire une séance nouvelle, changer son **Jour**
  dans le fichier et le déposer à nouveau.
- **Import : « Cette séance est déplacée de plus de 30 jours »** : vérifier que
  c'est voulu. Si la ligne vient du fichier de l'an dernier, régler la date de
  l'événement et recommencer, ou effacer sa **Réf** dans le fichier.
- **Import : « Cette séance a des inscrits ou des rencontres… »** : la ligne
  déplacerait un tournoi de plus de 30 jours avec ses inscrits et ses scores.
  Si elle vient du fichier de l'an dernier, effacer sa **Réf** dans l'aperçu et
  toucher **Vérifier à nouveau** : une séance nouvelle sera créée, l'ancienne
  ne bouge pas. Sinon, corriger le **Jour**. Si le déplacement est voulu,
  changer la date depuis la fiche du tournoi.
- **Import : « la date réglée pour l'événement est passée »** : c'est peut-être
  celle de l'édition précédente. Toucher **Régler la date de l'événement**.
- **Import : « Réf déjà utilisée plus haut »** : la ligne a été recopiée avec
  sa Réf ; elle sera créée comme une séance nouvelle. Si ce n'est pas voulu,
  supprimer la ligne dans le fichier et recommencer.
- **Import : « Réf inconnue »** : la Réf a été changée, ou la séance a été
  supprimée de LudoteX. La ligne sera créée comme une séance nouvelle.
- **Import : « Le programme a changé depuis l'aperçu »** : quelqu'un a modifié
  une séance pendant que vous lisiez. Rien n'est importé : relire l'aperçu mis
  à jour, puis toucher **Importer**.
- **Import : « L'import n'a pas pu s'écrire »** : rien n'est importé et vos
  lignes sont toujours à l'écran. Attendre un instant, puis toucher
  **Importer**.
- Pour toute autre question, la page **`/programme/aide`**, accessible
  depuis la liste de gestion, reprend ce mode d'emploi directement dans
  l'application.
- **Une ligne à corriger dit « Responsable(s) : 200 caractères au plus »** : raccourcir
  la case sur place, puis **Vérifier à nouveau**.
- **Des responsables ont été effacés par un import** : leur case était vide dans le
  fichier. Les remettre dans la trame, ou sur la fiche.

## Suivi dans le journal d'activité

Création, modification, suppression et changement d'état d'un élément (une
ligne par élément, y compris avec **Tout publier** et **Tout dépublier**), ainsi
que la création/modification/suppression d'un type, d'un public ou d'un
lieu, laissent une ligne dans le [journal d'activité](Journal-Activite), avec
l'intitulé de l'élément (ou le nom du type, du public ou du lieu) concerné.
Le nombre de tables d'un lieu n'y figure pas. Un import depuis un tableur
laisse une seule ligne, avec des nombres (séances créées, modifiées, annulées,
lieux et types ajoutés) : ni titre, ni lieu, ni nom de fichier.

## Voir aussi

- [Module Tournois](Module-Tournois) — le pendant « avec inscriptions et
  scores » de ce module.
- [Module Écran de salle](Module-Ecran-Salle) — où le programme s'affiche
  aussi, en salle.
- [Fonctionnalités](Fonctionnalites) — pour rendre ce module visible
  uniquement aux bénévoles, ou le désactiver hors période d'événement.
- [RGPD](Rgpd) — aucune donnée personnelle n'est associée à un élément de
  programme.
