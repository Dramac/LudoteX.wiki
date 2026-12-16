# RGPD — vie privée et données personnelles

> Cette page **décrit** ce que l'application garde, qui peut le lire, combien
> de temps, et ce qui l'efface. Elle ne dit pas quelles obligations en
> découlent pour votre association (registre, information des personnes,
> durées de conservation) : cela relève de **votre** appréciation, et d'un
> avis juridique qualifié en cas de doute.

## Le principe : aucune donnée personnelle dans le modèle de données du prêt

Le cœur de l'application — le [module Prêt](Module-Pret) — a été conçu dès
le départ pour **ne prévoir aucune donnée personnelle**. La personne qui
emprunte un jeu dépose sa pièce d'identité dans une **pochette numérotée**
au comptoir ; seul ce numéro est enregistré, jamais un nom, une adresse ou
un contact. La pièce d'identité reste physiquement au comptoir et n'est
jamais photographiée ni recopiée.

Dans la base du prêt, aucune colonne « nom », « e-mail » ou « téléphone »
n'existe. Un prêt, c'est l'identifiant de la boîte, un numéro de pochette et
deux heures (sortie et retour).

**Le numéro de pochette ne vit que le temps du prêt** : il est effacé au
retour, et à la clôture de fin d'événement pour les prêts encore ouverts.
Deux nuances à connaître :

- une sauvegarde faite **pendant** l'événement contient les numéros des
  prêts en cours à ce moment-là. Celles du serveur disparaissent d'elles-mêmes
  en une trentaine de jours (voir [Les sauvegardes](#les-sauvegardes--tout-pendant-un-mois)) ;
- une sauvegarde faite **après** la clôture n'en contient plus aucun.

Cette propriété tient au **modèle de données**, pas à la bonne volonté de
chacun. Mais un modèle de données ne peut pas empêcher quelqu'un de taper un
nom dans un champ de texte libre. D'où la liste qui suit.

## Les portes d'entrée : où l'on peut taper un nom

> **Qui efface : l'administrateur seul.** Si le bureau a son propre mot de
> passe (voir le [guide administrateur](Guide-Admin), « Le mot de passe du
> bureau »), il **consulte et corrige** le planning bénévole, les gagnants,
> les responsables et consignes et les jeux demandés, mais **ne purge
> rien** : toutes les purges, le journal d'activité et les libellés
> d'appareils restent à la personne connectée avec le mot de passe
> administrateur.

Voici, champ par champ, les endroits où une personne tape un texte de son
choix qui peut désigner quelqu'un. Cette liste est **la seule référence** :
les autres pages du guide y renvoient.

| Champ | Qui écrit | Qui lit | Combien de temps | Ce qui l'efface |
|---|---|---|---|---|
| **Détail d'un signalement** (carnet de maintenance) | les bénévoles ayant activé leur accès | les bénévoles ayant activé leur accès, le bureau ; exports réservés au bureau | **sans limite** | rien, aujourd'hui : un signalement ne se supprime pas |
| **Libellé d'un appareil** (Accès et jeton) | l'administrateur | l'administrateur | tant que l'appareil figure au registre | l'administrateur, en vidant le champ ; la clôture de fin d'événement, pour un appareil inactif depuis plus d'un an |
| **Nom d'un jeu éphémère** (QR éphémère nommé au comptoir) | les bénévoles ayant activé leur accès | **tout le monde** (catalogue, fiche du jeu) ; le journal d'activité, pour l'administrateur | tant que le jeu existe : **la libération du QR en fin d'événement ne l'efface pas** | **Corriger le nom**, sur l'écran de prêt de la boîte : par un bénévole tant que la boîte n'a jamais été prêtée, ensuite par le bureau connecté en administrateur ; après la libération du QR, le bureau, sur la fiche du jeu en administration |
| **Nom d'un jeu demandé** (jeux demandés au comptoir) | les bénévoles ayant activé leur accès | les bénévoles ayant activé leur accès, le bureau ; export réservé au bureau ; **jamais public**, jamais au journal d'activité | jusqu'à la purge par l'administrateur ; la clôture de fin d'événement ne les efface pas | **Tout purger** (administrateur), **Supprimer** (bureau), **Fusionner** pour le nom tapé ; la réinitialisation du site de formation ; les sauvegardes antérieures, à leur rotation |
| **Annonces de l'écran de salle** | le bureau et, si le bureau l'a permis, les bénévoles ayant activé leur accès | **tout le monde** (écran de salle) | chacune 30 minutes par défaut, **12 heures au plus** | la fin de sa durée, son bouton **Effacer**, la clôture, la réinitialisation du site de formation |
| **Pseudo ou nom d'équipe, et pseudos des membres** (tournois) | le public ou un bénévole, à l'inscription | **tout le monde** pour le pseudo ou le nom d'équipe, dès que les inscriptions sont ouvertes, puis une fois le tournoi lancé, jamais tant qu'il est en brouillon, annoncé ou annulé ; les bénévoles pour les membres | jusqu'à la suppression du tournoi | la personne, avec son code de désinscription (celle qu'un bénévole a inscrite n'en reçoit pas : elle s'adresse à lui) ; un bénévole (**Corriger**, **Retirer**, **Effacer les membres**) ; la suppression du tournoi |
| **Gagnant d'un tournoi** (pseudo ou nom d'équipe) | les bénévoles ayant activé leur accès, même pour une personne qui ne s'est pas inscrite | **tout le monde** : page du tournoi, palmarès et, le jour de son enregistrement, **écran de salle** (projeté en grand), jamais tant qu'il est en brouillon ou annulé ; jamais au journal d'activité | **sans limite**, jusqu'à ce que quelqu'un l'efface ; la clôture de fin d'événement ne l'efface pas | un bénévole (**Effacer le gagnant**, ou corriger), la purge par l'administrateur (**Gagnants des tournois**), la suppression du tournoi, la réinitialisation du site de formation ; **s'il a été choisi dans la liste des inscrits**, aussi sa désinscription ou son retrait ; les sauvegardes antérieures, à leur rotation |
| **Responsable(s) d'une séance** (tournoi ou élément du programme) | les bénévoles ayant activé leur accès (fiche), le bureau (trame de l'import) | les bénévoles ayant activé leur accès (fiche, gestion du tournoi, gestion du programme), le bureau ; **jamais public**, jamais sur l'écran de salle, la grille ni dans un agenda ; jamais au journal d'activité | jusqu'à ce que quelqu'un l'efface ; la clôture de fin d'événement ne l'efface pas | un bénévole (vider le champ), un import (case vide), la purge par l'administrateur (**Responsables et consignes**), la suppression de la séance, la réinitialisation du site de formation ; **pas** une trame déjà téléchargée ; les sauvegardes antérieures, à leur rotation |
| **Consigne interne d'une séance** | idem | idem | idem | idem |
| **Nom, contact, note** (questionnaire du planning) | chaque bénévole, pour lui-même | le bureau ; **tout le monde** pour le nom, une fois le planning publié | jusqu'à la purge | la purge de l'édition par l'administrateur |

Chaque ligne est détaillée plus bas. Pour toutes, **les sauvegardes
gardent une copie** le temps de leur propre durée de vie.

### Ce qui n'est pas une porte

D'autres champs acceptent du texte libre, mais pour une autre raison :

- **Les textes que le bureau publie** : présentation et adresse de contact
  de l'association, nom de l'événement, fiches des jeux (auteur, éditeur,
  descriptif — et la copie des données BoardGameGeek, qui ne garde que le
  nom du jeu, ses nombres et ses auteurs, imprimés sur la boîte), programme (intitulé, description, lieu ; le public visé se choisit dans une liste),
  tournois (titre, emplacement), message du rappel avant un tournoi, et les
  rendez-vous hors événement (nom et adresse d'un lieu, nom d'un rendez-vous
  régulier, intitulé, motif d'une annulation — la consigne sous ce champ
  rappelle de ne jamais y nommer quelqu'un). Ils
  sont faits pour être lus du public ; y écrire un nom — celui d'un
  animateur, une adresse de contact personnelle — est une **publication**
  que le bureau décide en connaissance de cause. L'adresse de contact n'entre
  pas dans le journal d'activité.
- **La fréquentation des rendez-vous** hors événement n'a aucun champ de
  texte : deux nombres par rendez-vous, les présents et les premières
  venues. Aucune liste de présents, aucune carte de fidélité : on sait
  combien de personnes sont venues, jamais qui. Voir
  [Module Rendez-vous](Module-Rendez-vous).
- **La tombola** n'a aucun champ de texte : on y tape des numéros de
  billet, de 1 à 9999, et l'application ne garde que ces numéros et des
  heures (tirage, remise). Elle ne sait pas qui détient quel billet, ne note
  jamais le nom d'un gagnant ni ce qu'il a gagné. Un numéro ne désigne donc
  personne : c'est pourquoi il peut figurer au journal d'activité. Voir
  [Module Tombola](Module-Tombola).
- **Les noms d'objets** : emplacements de rangement, catégories de
  signalement, types d'élément de programme, postes et créneaux du planning.
  Ils désignent une étagère, une panne, un atelier, un poste.
- **La case « Chercher un autre nom »** (fiche d'un jeu, administration) :
  le nom tapé part à BoardGameGeek le temps d'une recherche, et n'est gardé
  nulle part — ni en base, ni dans le journal d'activité, ni dans l'adresse
  de la page. La consigne sous la case demande de n'y taper qu'un nom de jeu.

### L'image d'une boîte

La fiche d'un jeu relié à BoardGameGeek montre, dans l'administration, la
petite image de sa boîte ; et sur la fiche publique aussi, si le bureau a
coché **Afficher l'image de la boîte sur les fiches publiques** (décochée au
départ). C'est le **serveur du site** qui la copie chez BoardGameGeek, quand
le bureau récupère les données, et qui la garde : en ouvrant une fiche, le
navigateur du visiteur, du bénévole ou de la personne du bureau la demande
au site, pas à BoardGameGeek. **Aucun visiteur ne se connecte à
BoardGameGeek en ouvrant une fiche** ; seul le serveur parle à BoardGameGeek.

Une exception : **« Chercher sur BGG »** montre l'image de chaque jeu proposé,
avant qu'il soit relié. Celle-là, c'est le **navigateur** de la personne du
bureau qui la demande à BoardGameGeek. BoardGameGeek voit alors passer
l'adresse internet de cet ordinateur, comme pour toute page web visitée —
mais pas l'adresse de la page du site, ni rien de ce qu'elle contient.

Aucun visiteur des pages publiques ni aucun bénévole n'est concerné par
cette exception : aucune image venue d'un autre site n'est chargée sur les
pages publiques. Une image de BoardGameGeek montre presque toujours une
boîte ; il arrive, rarement, qu'elle montre des joueurs autour d'une table.
Si cela gêne, le bureau décoche la case : plus aucune image n'est montrée au
public, et elles restent visibles dans l'administration seulement.

## Le carnet de maintenance : décrire la boîte

Rien n'empêche un bénévole d'écrire, dans le **Détail (facultatif)** d'un
signalement, « cassé par le garçon en pull rouge de la table 3 ». Trois
protections, aucune facultative :

1. La consigne **« Décrivez la boîte, jamais une personne. »** est affichée
   **sous le champ lui-même**, à l'endroit exact où l'on tape.
2. Ce texte **n'entre jamais dans le [journal d'activité](Journal-Activite)**,
   qui n'en garde que la catégorie choisie.
3. Ce texte **n'est jamais public** : ni sur le catalogue, ni sur la fiche
   d'un jeu, ni sur l'écran de salle.

Le signalement **« Pochette pas vide »**, que l'application envoie quand un
bénévole trouve une pièce d'identité dans une pochette annoncée vide, n'ouvre
pas de nouvelle porte : son texte est écrit d'avance, il ne nomme personne et
ne porte pas le numéro de la pochette. Le bénévole n'a rien à taper.

**Qui le lit.** Les bénévoles ayant activé leur accès, sur la fiche de la
boîte et dans la liste d'ensemble (**Carnet**, dans leur menu) ; le bureau,
dans l'administration ; personne d'autre — l'adresse du carnet refuse tout
visiteur sans accès activé, et l'état « visible par tous » ne lui est pas
proposé. **Les exports** (Excel et liste imprimable) restent réservés au
bureau : sortir un fichier, c'est le faire circuler.

**Combien de temps.** Un signalement n'a **aucune durée de conservation** :
marquer traité le retire de la liste des signalements ouverts, pas de la
base, et la clôture de fin d'événement n'y touche pas. C'est voulu — un
carnet de maintenance sans mémoire ne sert à rien — mais cela veut dire
qu'une phrase qui désigne quelqu'un reste lisible **tant que personne ne
s'en aperçoit**. C'est au bureau, en relisant le carnet, d'y veiller.

## Les appareils bénévoles : un identifiant, pas une identité

Quand un bénévole ouvre son lien d'activation, ou qu'un administrateur se
connecte, l'application dépose sur l'appareil **six caractères tirés au
hasard** (par exemple `3F1A9C`) et les conserve dans la base du prêt, avec
la date d'activation et la date de fin de validité.

Ce registre permet de savoir **combien** de téléphones ont activé l'accès,
et depuis quand ; il ne permet pas de savoir **qui** les tient.
L'identifiant n'est rattaché à aucun nom, aucun numéro de téléphone, aucune
adresse internet.

- **Aucun identifiant n'est déposé pour le public.** Consulter le catalogue
  ou s'inscrire à un tournoi ne dépose rien.
- **Ce registre est conservé et sauvegardé.** Les lignes de **plus d'un an**
  sont supprimées à la clôture de fin d'événement.
- **Le libellé est une porte.** L'administration peut nommer un appareil
  pour s'y retrouver : ce libellé doit désigner un **poste** (« comptoir
  2 »), jamais une personne. La consigne est sous le champ — voir
  [Accès et jeton](Acces-et-Token).

## L'écran de salle : des annonces qui ne durent pas

Le bureau peut afficher des annonces libres sur l'écran de salle, qui est
**public** — et, s'il coche **Les bénévoles peuvent afficher une annonce**,
les bénévoles ayant activé leur accès le peuvent aussi, depuis leur
téléphone. La case est décochée tant que le bureau ne l'a pas cochée.

**Aucune donnée nouvelle n'entre dans l'application**, mais la porte
s'élargit : beaucoup plus de personnes peuvent taper dans ce champ, dans
l'urgence, et **plusieurs annonces peuvent être affichées en même temps** —
elles défilent l'une après l'autre. Il y a donc plusieurs textes libres
publics à la fois, et plus de place pour un nom. La même consigne figure sous le champ des deux côtés.
L'application demande de décrire une situation, jamais une personne, mais
**elle ne peut pas empêcher qu'on y tape un nom**. Le journal d'activité
indique quel appareil a posé ou effacé une annonce, **jamais son texte** ;
rien, en base, ne dit qui l'a posée. En contrepartie, **chacun peut effacer
n'importe quelle annonce** : un bénévole qui voit passer un nom peut la
retirer aussitôt, sans attendre le bureau. Pour que rien ne dure :

- chaque annonce s'affiche **12 heures au plus**, 30 minutes si l'on ne
  change rien ;
- son texte est **effacé** une fois sa durée écoulée — au plus tard lors du
  passage suivant de la sauvegarde automatique du serveur, soit dans les
  12 heures ; sur le site de formation, qui n'a pas de sauvegarde
  automatique, au prochain redémarrage, ajout d'une annonce ou
  réinitialisation ;
- toutes sont effacées à la **clôture de fin d'événement** et à la
  **réinitialisation du site de formation** ;
- décocher la case des bénévoles **n'en efface aucune** : les annonces en
  cours restent jusqu'à leur heure de fin, ou jusqu'à leur bouton
  **Effacer** ;
- il n'est **jamais** écrit dans le journal d'activité, ni dans aucune
  sauvegarde.

Pendant sa durée d'affichage, une annonce est servie à quiconque ouvre
l'écran de salle : c'est sa raison d'être. Détail dans
[Écran de salle](Module-Ecran-Salle).

L'écran de salle projette aussi **le nom des gagnants des tournois du jour** (voir plus
bas). Le reste (jeux sortis, programme, tombola, prêts) n'affiche ni nom de personne ni
numéro de pochette.

## Le module Tournois : un pseudo

À l'inscription, le [module Tournois](Module-Tournois) demande un
**pseudo** — pas nécessairement un vrai nom — et, pour un tournoi par
équipes, un nom d'équipe et les pseudos de ses membres. **Aucune adresse
e-mail n'est demandée.** Un **code de désinscription** tiré au hasard est
affiché une seule fois, à l'écran.

- Le pseudo, ou le nom d'équipe, est **public** : il s'affiche sur la page du
  tournoi dès que les **inscriptions sont ouvertes** (liste des participants),
  puis une fois le tournoi lancé (rencontres, classement). Tant que le tournoi
  est en **brouillon**, **annoncé** ou **annulé**, ou s'il est terminé sans avoir été lancé,
  la page n'affiche que le **nombre** d'inscrits : les noms d'une liste papier
  reportés par un bénévole ne s'y lisent pas. Les pseudos des membres d'une
  équipe ne sont lisibles que des bénévoles, sur l'écran des inscrits.
- **Annuler** un tournoi n'efface aucune inscription : les noms quittent la page
  publique et restent sur l'écran des inscrits. Chacun peut toujours retirer la
  sienne avec son code. **Rétablir** un tournoi déjà lancé remet les noms en
  public ; un tournoi pas encore lancé revient annoncé, noms masqués.
- Une exception : **le gagnant**, public dès qu'il est enregistré (voir plus bas).
- Ils restent **jusqu'à la suppression du tournoi** ; la clôture de fin
  d'événement n'y touche pas. Une personne peut retirer son inscription
  avec son code.
- Si quelqu'un choisit son vrai nom comme pseudo, l'information redevient
  nominative de fait, par son propre choix.

### Le gagnant : un nom publié, même sans inscription

Un bénévole peut enregistrer **un seul** gagnant par tournoi, sans les membres d'une
équipe. Ce nom est **public**, sur la page du tournoi et sur le **palmarès**
(`/palmares`), y compris quand la liste des inscrits ne l'est pas (tournoi annoncé, ou
terminé sans avoir été lancé). La consigne est sous le champ : « Un pseudo ou un nom
d'équipe, pas de nom complet : il sera public. » **LudoteX ne peut pas empêcher qu'on y
tape un vrai nom**, ni vérifier que la personne est d'accord : c'est au bénévole de le lui
demander.

**Il est aussi projeté en salle**, sur l'[écran de salle](Module-Ecran-Salle) :

- dans une bande verte, **15 minutes** après son enregistrement, à son tour parmi les
  annonces ;
- dans le panneau **Derniers gagnants**, **jusqu'à 6h le lendemain matin**. Seuls ceux
  enregistrés dans la journée y sont, jamais ceux d'une édition passée ;
- **jamais** si le module Tournois est réservé aux bénévoles ou désactivé, si le bureau a
  décoché **Gagnants des tournois du jour**, ou si le tournoi est annulé ou en brouillon ;
- tout ce qui l'efface, et tout ce qui masque le tournoi, le retire de l'écran **au
  rafraîchissement suivant**, en une dizaine de secondes. Un écran **hors ligne** garde ce
  qu'il montrait jusqu'à ce qu'il retrouve le réseau ou qu'on ferme la page.

LudoteX garde l'heure de l'enregistrement du gagnant, pour savoir quand l'annoncer : elle ne
désigne personne.

Deux façons de l'enregistrer, qui ne s'effacent pas pareil :

- **choisi dans la liste des inscrits** : son nom n'est pas recopié. Se désinscrire avec
  son code, ou être retiré par un bénévole, retire aussi le gagnant. Une autre personne du
  même pseudo qui se désinscrit n'y change rien ;
- **écrit à la main** (liste papier) : aucun code ne l'efface, même si la personne est
  aussi inscrite. Il faut demander à un bénévole ou au bureau.

Ce qui l'efface pour de bon, jusque dans le fichier de la base : **Effacer le gagnant** ou
le corriger, la désinscription ou le retrait (gagnant choisi dans la liste), la suppression
du tournoi, la purge par l'administrateur, la réinitialisation du site de formation. Si quelqu'un
lit la base au même instant, une trace peut rester dans son fichier de travail jusqu'au
geste suivant du même genre, ou jusqu'à ce que plus rien ne tienne la base ouverte.

**Les limites, à connaître :**

- **Purger les gagnants n'efface ni les inscriptions ni les scores** : un pseudo inscrit
  reste là où la liste des participants ou le classement se lit.
- **Sortir du palmarès n'est pas être effacé** : les gagnants des éditions passées n'y sont
  plus, mais la page de chaque tournoi public les montre jusqu'à la purge.
- **Annuler le tournoi, ou le rendre au brouillon, masque le gagnant sans l'effacer** : le
  rétablir ou l'annoncer de nouveau le remet en public.
- **Les sauvegardes** faites avant l'effacement le gardent jusqu'à leur rotation, et une
  sauvegarde **téléchargée** tant que vous la gardez. Restaurer l'une d'elles le ramène.
  Celles faites après ne le contiennent plus.
- **Les copies** : le palmarès, l'écran de salle, et la page d'un tournoi qui a un gagnant, demandent aux
  moteurs de recherche de ne pas les indexer et aux navigateurs de ne pas les garder. Ce
  n'est qu'une demande : une photo, une copie ou un moteur qui l'ignore échappent à
  LudoteX.

### Les responsables et la consigne interne d'une séance : des prénoms, entre bénévoles

Chaque tournoi et chaque élément du programme peut porter un **Responsable(s)** (qui s'en
occupe) et une **Consigne interne** (« clés auprès du bar »). Ce sont des **noms de
bénévoles**, une seconde liste à côté du [planning](Module-Planning), **sans aucun lien**
avec lui : rien n'est proposé dans le champ, aucune liste de bénévoles, aucune
autocomplétion. Ce choix a été fait par l'association en connaissance de ses limites.

Sous chaque champ, la consigne : « Prénoms seulement, pour l'organisation. Lu par les
bénévoles, jamais affiché au public. » et « Lue par les bénévoles, jamais par le public :
pas de nom complet, pas de numéro de téléphone. »

**Qui les lit** : les bénévoles ayant activé leur accès, sur la fiche de la séance, l'écran
de gestion du tournoi et la liste de gestion du programme ; le bureau, dans la trame qu'il
télécharge. **Jamais** le public : ni la page d'un tournoi ou d'un élément, ni le programme,
ni la grille par lieu (même pour un bénévole : elle se projette et s'imprime), ni l'écran
de salle, ni un agenda, ni le palmarès, ni les statistiques. Jamais le journal d'activité.

**Ce qui les efface** pour de bon, jusque dans le fichier de la base : un bénévole qui vide
le champ, un import dont la case est vide, la **purge** par l'administrateur (page **Responsables
et consignes** de l'administration, par édition), la suppression de la séance, la
réinitialisation du site de formation. **Dupliquer** une séance ne les recopie pas.

**Les limites, à connaître :**

- **Toute personne qui a l'accès bénévole les lit.** Le lien bénévole circule : n'y écrivez
  rien qu'un autre bénévole ne doive pas savoir.
- **La trame téléchargée les contient.** La purge ne l'atteint pas : supprimez-la une fois
  l'import fait, et ne la faites pas circuler.
- **Les sauvegardes** faites avant l'effacement les gardent jusqu'à leur rotation, une
  sauvegarde **téléchargée** tant que vous la gardez ; restaurer l'une d'elles les ramène.
  Celles faites après ne les contiennent plus.
- **La clôture de fin d'événement ne les efface pas** : elle rappelle combien de séances en
  portent encore.

## Le module Planning bénévole : des données personnelles, assumées

C'est le module qui **stocke réellement des données personnelles** : nom (ou
pseudo) du bénévole, un moyen de contact facultatif, une note libre, ses
disponibilités et préférences, et ses affectations. C'est une **rupture
délibérée** avec le principe du prêt : on ne peut pas organiser une équipe
sans savoir qui est qui et comment se recontacter — un besoin que le bureau
couvrait déjà avec un tableur.

Ce que l'application fait pour en limiter la portée :

- ces données vivent dans une **base séparée**, sans lien avec celle des
  prêts ni celle des tournois — aucune jointure, aucun export croisé ;
- la finalité est **unique** : organiser les bénévoles d'une édition ;
- une note sous le questionnaire dit à chaque bénévole à quoi servent ses
  réponses, qui les efface et combien de temps les sauvegardes les gardent.

Ce qu'il faut savoir :

- **Une fois le planning publié, les noms des bénévoles affectés sont
  visibles de quiconque ouvre la page du planning** — tout le monde, sauf si
  le module est réglé sur « bénévoles » dans **Visibilité des
  fonctionnalités**.
- **Le bureau consulte et ajuste le planning ; l'effacement est un geste
  de l'administrateur**, pas un automatisme : le lien
  **🗑️ Purger cet événement…**, que seul l'administrateur voit,, en bas de l'écran de gestion de l'édition,
  mène à une page qui dit combien de réponses et d'affectations partent ;
  après avoir coché la case, **Purger définitivement** efface l'édition et
  tout ce qui s'y rattache. Tant que ce n'est pas confirmé, les données
  restent.
- **Il n'existe pas de bouton pour retirer un seul bénévole** : si quelqu'un
  demande à être effacé avant la fin, seule la purge de l'édition entière le
  fait.
- **La purge ne touche pas les sauvegardes déjà faites** : voir la section
  suivante.
- **Si quelqu'un lit la base à l'instant de la purge**, une trace peut rester
  dans son fichier de travail jusqu'à ce que plus rien ne tienne la base ouverte.

## Les sauvegardes : tout, pendant un mois

Une sauvegarde — automatique ou téléchargée — contient **les trois bases**,
planning compris : les noms et contacts des bénévoles y figurent, et, si elle
est faite pendant l'événement, les numéros de pochette des prêts en cours.

- **Les sauvegardes du serveur** sont faites deux fois par jour, et avant
  chaque mise à jour ou restauration. Chacune disparaît d'elle-même en **une
  trentaine de jours**. Une donnée effacée de l'application (purge du
  planning, numéro de pochette rendu) reste donc lisible dans les
  sauvegardes faites avant son effacement, pendant ce temps-là — puis plus
  nulle part sur le serveur. Les sauvegardes faites **après** l'effacement
  ne la contiennent plus. C'est la sauvegarde automatique elle-même qui fait
  ce ménage : sur un serveur où elle ne tourne pas (le site de formation,
  par exemple), les sauvegardes déjà faites ne s'effacent pas d'elles-mêmes.
- **Une sauvegarde téléchargée** (bouton **Télécharger la sauvegarde
  complète (.zip)**, ou une archive du serveur) n'est touchée par **aucune
  rotation** : elle garde tout, aussi longtemps que vous la gardez. Rangez-la
  comme un document confidentiel, et supprimez-la quand elle ne sert plus.
  Si vous en avez mis une à l'abri avant de purger le planning, refaites-en
  une après la purge et supprimez l'ancienne.
- **Chaque téléchargement est inscrit au journal d'activité**, avec l'heure
  et la sauvegarde concernée : c'est la seule trace possible d'un fichier
  sorti du serveur.
- Aucune annonce de l'écran de salle n'entre dans une sauvegarde.
- **Les jeux demandés** y entrent, comme le planning : une restauration les
  ramène. Les purger ne les retire que des sauvegardes faites **après** ;
  celles d'avant les gardent jusqu'à leur effacement automatique.
- **Les pseudos des tournois et les gagnants** y entrent aussi, et une restauration les
  ramène de la même façon. De même pour les **responsables et consignes internes** des
  séances.

## Les jeux éphémères : le nom du jeu, jamais celui de son propriétaire

Un jeu arrivé sans étiquette reçoit un QR éphémère, et le premier bénévole
qui le scanne **tape le nom du jeu** (voir [Module Prêt](Module-Pret), « Un
QR éphémère pas encore nommé »). C'est un champ libre, tapé par n'importe
quel bénévole : quelqu'un pourrait y écrire « Le jeu de Paul ». La consigne,
sous le champ, le dit : « Le nom du jeu seulement — jamais le nom de la
personne qui l'a apporté. » Il n'existe aucun champ « apporté par ».

Ce nom devient celui d'un jeu du catalogue : il est **public**, comme tous
les noms de jeux, et le journal d'activité le garde, comme pour tout prêt.
Un nom refusé (vide, trop long) n'y entre jamais. Si un nom de personne a
été tapé, le bureau le corrige avec **Corriger le nom**, sur l'écran de prêt
de la boîte ; le journal, lui, le garde jusqu'à sa rotation.

**Libérer le QR en fin d'événement n'efface pas ce nom.** La boîte quitte
le catalogue public, mais le jeu reste en base avec son nom, attaché à ses
prêts et aux statistiques ; la page de la boîte sous son nouveau code
(`X01-2026`, qu'aucun QR ne porte) le montre encore à qui en tape
l'adresse. Un nom de personne se corrige donc **avant** la libération
(**Corriger le nom**), ou après, sur la fiche du jeu en administration
(champ **Nom du jeu**).

## Les jeux demandés : le jeu, jamais la personne qui le demande

Quand un visiteur demande un jeu que nous n'avons pas, ou dont toutes les
boîtes sont dehors, un bénévole **tape le nom du jeu** (voir
[Guide bénévole](Guide-Benevole), « Noter un jeu demandé »). C'est un champ
libre : quelqu'un pourrait y écrire « Catan pour Mme Untel ». Cinq
protections :

1. La consigne **« Le nom du jeu seulement — jamais celui de la personne qui
   le demande. »** est affichée sous le champ, qui ne prend que 80
   caractères. Il n'existe aucun champ « pour qui », et l'application ne
   garde ni le bénévole ni le téléphone qui a noté la demande : seulement le
   nom tapé et l'heure.
2. **Jamais public** : seuls les bénévoles ayant activé leur accès et le
   bureau les voient. Ni le catalogue, ni les statistiques, ni l'écran de
   salle n'en montrent rien, pas même un nombre ; un visiteur ne voit pas le
   bouton **Noter ce jeu comme demandé**.
3. **Jamais au journal d'activité** : il garde qu'une demande a été notée,
   fusionnée ou purgée, et combien, jamais le nom.
4. **Le bureau relit et fusionne ; l'administrateur purge.** **Fusionner**
   remplace le nom tapé par le nom choisi ; **Supprimer** (bureau) et
   **Tout purger** (administrateur seul) effacent pour de bon, jusque dans
   le fichier de la base.
5. Le nom ne passe jamais par l'adresse d'une page : il n'entre donc pas
   non plus dans le journal technique du serveur web (la recherche faite au
   catalogue avant, elle, y est, comme toute recherche).

**Combien de temps.** Jusqu'à la purge par l'administrateur : la clôture de fin
d'événement ne les efface pas, car c'est après l'événement qu'elles servent.
Les sauvegardes les contiennent, comme le planning (voir
[Les sauvegardes](#les-sauvegardes--tout-pendant-un-mois)). La
réinitialisation du site de formation les efface.

## Le journal d'activité : l'action, jamais la personne

Le [journal d'activité](Journal-Activite) enregistre, côté serveur, les
gestes d'administration et les actions sur les prêts, les tournois, le
programme et le planning — **ce qui a été fait**, jamais **qui l'a fait
nominativement** ni **quel secret y était attaché**. Il ne contient jamais :
le numéro de pochette, un pseudo de tournoi, le nom d'un gagnant, un nom d'équipe, un nom de
bénévole du planning, le responsable ou la consigne interne d'une séance, le texte d'un signalement ou d'une annonce, un code
personnel, le jeton bénévole, le mot de passe administrateur ou celui du
bureau, ni aucune
adresse internet. Seul l'identifiant d'appareil distingue deux appareils,
sans les nommer.

Une précision : pour un import du catalogue ou une restauration, le journal
garde **le nom du fichier** tel qu'il s'appelait sur l'ordinateur du bureau.
Évitez d'y mettre un nom de personne.

## Le serveur web : un journal technique d'une quinzaine de jours

L'application n'enregistre ni les pages consultées ni les recherches du
catalogue. **Le serveur web qui la sert, lui, tient son propre journal
technique** : pour chaque visite, l'adresse IP du visiteur, l'heure et
l'adresse demandée — **recherche du catalogue comprise**, puisque le mot
cherché fait partie de l'adresse. Le lien d'activation bénévole et les
adresses du questionnaire du planning y sont inscrits sans leur partie
secrète ; un lien de désinscription à un tournoi qui porte son code, lui, y
figure en entier.

Avec la configuration par défaut du serveur, ce journal change de fichier
chaque jour et garde **quatorze jours d'archives**, en plus du jour en cours :
une quinzaine de jours de visites, un peu plus sur un site peu fréquenté (un
jour sans aucune visite ne compte pas). Il n'est lisible que de la personne
qui administre le serveur.

## Ce que l'application ne fait jamais

- Aucun compte utilisateur individuel côté prêt (voir
  [Accès et jeton](Acces-et-Token) pour le système retenu à la place).
- Aucun croisement de données entre les trois bases (prêt, tournois,
  planning), qui restent physiquement séparées.
- Aucune mesure d'audience, aucun traceur publicitaire, aucun appel à un
  service extérieur depuis les pages.

## Résumé par module

| Module | Donnée personnelle stockée ? |
|---|---|
| [Prêt](Module-Pret) (catalogue, scan, prêt/retour) | **Aucune dans le modèle de données** — un numéro de pochette, effacé au retour ; le nom d'un jeu éphémère est une porte, publique |
| Jeux demandés | Aucune **si la consigne est suivie** — le nom tapé est une porte, lisible des bénévoles et du bureau, jamais public, jamais au journal, jusqu'à la purge par l'administrateur |
| Carnet de maintenance | Aucune **si la consigne est suivie** — le détail libre est une porte, lisible des bénévoles et du bureau, conservé sans limite |
| Appareils bénévoles ([Accès et jeton](Acces-et-Token)) | Aucune — six caractères tirés au hasard ; le libellé est une porte ; purgés au bout d'un an |
| [Écran de salle](Module-Ecran-Salle) | Le nom des gagnants du jour, projeté si le palmarès est public. Rien d'autre **si la consigne est suivie** — les annonces sont une porte, publique, plusieurs à la fois, 12 heures au plus chacune, jamais archivées |
| [Tournois](Module-Tournois) | Un pseudo, public, au choix du participant ; aucun e-mail. Le gagnant est une porte, **publique**, tapée par un bénévole, jusqu'à ce qu'on l'efface. Les responsables et la consigne interne d'une séance sont deux portes, lues des seuls bénévoles et du bureau, jusqu'à la purge |
| [Programme](Module-Programme) | Les responsables et la consigne interne d'une séance : deux portes, lues des seuls bénévoles et du bureau, présentes dans la trame téléchargée, jusqu'à la purge. Le reste est publié par le bureau |
| [Planning bénévole](Module-Planning) | **Oui** — nom, contact, disponibilités, affectations, dans une base séparée, jusqu'à la purge |
| [Statistiques](Module-Statistiques) | Aucune — agrégats calculés sur l'historique des prêts ; réservées aux bénévoles, sauf si le bureau les montre à tous. La section Organisation, toujours réservée aux bénévoles, compte les signalements et les inscrits aux tournois sans jamais montrer un texte de signalement ni un pseudo |
| [Journal d'activité](Journal-Activite) | Aucune — l'action et son objet (nom de jeu, de tournoi…), jamais un pseudo, un nom de bénévole ou un secret |
| Sauvegardes | Tout ce qui précède, planning compris ; une trentaine de jours sur le serveur, sans limite pour une copie téléchargée |
| Serveur web | Adresse IP et adresse demandée, une quinzaine de jours |

## Voir aussi

- [Accès et jeton](Acces-et-Token) pour le système de sécurité côté
  bénévoles, qui ne repose pas non plus sur des données personnelles.
- [Module Planning bénévole](Module-Planning) pour le détail du module qui
  collecte des données personnelles.
- [Journal d'activité](Journal-Activite) pour le détail de ce qui y est
  enregistré, module par module.
