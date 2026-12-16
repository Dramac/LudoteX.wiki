# Glossaire

Les quelques mots qui reviennent partout dans LudoteX, définis une bonne fois.
Chaque entrée dit ce que le mot désigne, le mot à **ne pas** employer à sa
place quand il y a un risque de confusion, et la page où le sujet est détaillé.

Les mots sont classés par ordre alphabétique.

---

### Administrateur

La personne connectée avec le **mot de passe administrateur**. Elle a tout
ce qu'a le bureau, plus ce qui engage l'application entière : la sécurité
(mots de passe, lien d'activation), les sauvegardes, les réglages, la
clôture de fin d'événement et tous les effacements définitifs.

Voir aussi : [Accès et jeton](Acces-et-Token), [Guide administrateur](Guide-Admin).

### Base de données

L'endroit où l'application range tout ce qu'elle mémorise : le catalogue des
jeux, les prêts en cours, les tournois, le planning. Vous n'y touchez jamais
directement — vous passez toujours par les écrans. LudoteX en tient trois
séparées : une pour les prêts, une pour les tournois, une pour le planning.

*Dans le guide, on dit plutôt* : « les données de l'application ».

Voir aussi : [RGPD](Rgpd), [Guide administrateur](Guide-Admin).

### Bureau

Les membres de l'association qui préparent et pilotent l'événement. Dans
l'application, c'est aussi un niveau d'accès : avec le **mot de passe du
bureau**, on tient la gestion courante (jeux, événement, programme,
planning, rendez-vous) sans les gestes réservés à l'administrateur.

Voir aussi : [Accès et jeton](Acces-et-Token), [Guide administrateur](Guide-Admin).

### Carnet de maintenance

L'ensemble des **signalements** ouverts sur les boîtes, réuni en une seule
liste : ce qu'il y a à réparer, à racheter ou à retirer. Les bénévoles le
consultent depuis l'entrée **Carnet** de leur menu (`/maintenance`) ; le
bureau depuis l'administration, où lui seul dispose de l'export Excel, de la
liste imprimable et du réglage des catégories.

Voir aussi : [Guide bénévole](Guide-Benevole), [Guide administrateur](Guide-Admin).

### Code de la boîte

Le **numéro écrit sur l'étiquette**, en gros dans le cadre du bas, et encodé
dans son QR code : `042`, `E018`… C'est ce code qu'on tape dans la **saisie
manuelle** du scanner quand le QR ne se lit pas. Il désigne une boîte et une
seule — deux exemplaires du même jeu ont deux codes différents.

À la saisie, les zéros du début et les majuscules n'ont pas d'importance :
taper `42` retrouve `042`. C'est le code de l'étiquette qui reste affiché
partout ailleurs.

*À dire simplement* : « le numéro de la boîte ».

Voir aussi : [Guide bénévole](Guide-Benevole), [Module Prêt](Module-Pret).

### Cookie

Une petite information que votre téléphone retient tout seul après avoir ouvert
le lien d'activation, pour ne pas vous redemander l'accès à chaque jeu scanné.
Chez les bénévoles, ce souvenir dure **plus d'un an** et se renouvelle à
chaque fois que le téléphone sert : un appareil utilisé ne l'oublie pas.
L'administrateur peut de toute façon fermer l'accès à tout moment (voir
[Accès et jeton](Acces-et-Token)).

*À dire simplement* : « le téléphone s'en souvient ».

Voir aussi : [Accès et jeton](Acces-et-Token).

### Emplacement

Dans le module Rangement uniquement : la **place d'une boîte de jeu**, soit un
texte libre saisi pendant l'événement (« Table 4 »), soit un nom choisi dans la
liste des places fixes du local (« Étagère 2 »).

*Ne pas confondre avec* la **pochette** (le casier à pièces d'identité) ni le
**lieu** d'un tournoi : ce sont trois choses distinctes. Le mot « emplacement »
est réservé au rangement.

Voir aussi : [Module Rangement](Module-Rangement).

### Erreur de prêt

Un jeu **rendu moins d'une minute après avoir été prêté** : mauvaise boîte
scannée, ou visiteur qui se ravise au comptoir. L'application le reconnaît
toute seule et ne le compte dans **aucune** statistique — il est simplement
dénombré à part, sur la page des statistiques.

*Ne pas confondre avec* un prêt très court mais réel (un jeu essayé sur
place et rapporté au bout d'un quart d'heure), qui reste un prêt ordinaire.

Voir aussi : [Module Statistiques](Module-Statistiques).

### Événement (son nom)

Le **nom de l'édition en cours** — « Festival du Jeu 2026 » —, saisi une fois
par le bureau depuis **Nom, date, éditions**, dans l'administration. Il est rappelé aux visiteurs
sur la page d'accueil, le programme et les tournois, et il **titre l'écran de
salle**.

*Ne pas confondre avec* le **nom de l'association**, qui figure dans le
bandeau et le pied de page de tout le site : celui-là se règle depuis
**Identité** et ne change pas d'une année sur l'autre, là où le nom de
l'événement change à chaque édition.

Tant qu'il n'est pas renseigné, il n'apparaît nulle part : aucune page
n'affiche de mention d'un nom manquant.

Voir aussi : [Guide administrateur](Guide-Admin),
[Écran de salle](Module-Ecran-Salle).

### Exemplaire

Une **boîte physique** précise, celle qui porte un QR code. Deux boîtes du même
jeu sont deux exemplaires différents, chacun avec son propre code. C'est
l'exemplaire qu'on prête, qu'on rend et qu'on range.

*Ne pas confondre avec* le **titre** (le jeu en général).

Voir aussi : [Module Prêt](Module-Pret).

### Instance

Une copie de l'application qui tourne pour de bon. Il peut y en avoir deux : la
vraie (la production) et celle d'entraînement (le mode formation). Chacune a ses
propres données, sans jamais mélanger l'une avec l'autre.

Voir aussi : [Mode formation](Mode-Formation).

### Jeton

Le **lien d'activation** que le bureau envoie aux bénévoles une fois par an.
L'ouvrir sur son téléphone déverrouille les écrans de prêt et de scan. Le mot
technique est « jeton » ; à l'écran et dans ce guide, on parle de **lien
d'activation**.

*À dire plutôt* : « lien d'activation ».

Voir aussi : [Accès et jeton](Acces-et-Token).

### Journal d'activité

L'historique en lecture seule de qui a fait quoi, et quand : connexions,
changements de réglages, prêts, retours, actions sur les tournois et le
planning. Il ne montre que l'**action**, jamais le numéro de pochette, un
pseudo, un code personnel ou un mot de passe.

Voir aussi : [Journal d'activité](Journal-Activite).

### Lieu

L'endroit **où se tient un tournoi ou un élément du programme** (la table, le
stand) — le champ **Lieu** de la fiche —, ou **où se tient un rendez-vous** hors
événement (un bar, une médiathèque, une école). Le sens est le même ; les deux
ne se croisent sur aucun écran.

En administration, la liste **Lieux et tables** nomme les zones de la
salle où se tiennent tournois et activités du programme, chacune avec son
**Nombre de tables** : combien de jeux peuvent s'y jouer en même temps.

*Ne pas confondre avec* l'**emplacement** d'une boîte ni la **pochette**. Un
lieu de rendez-vous peut être **relié** à un emplacement : celui où sont
rangés ses jeux sur place.

Voir aussi : [Module Tournois](Module-Tournois), [Module Rendez-vous](Module-Rendez-vous).

### Menu

La liste des pages de l'application. Sur téléphone, c'est une **barre en bas
de l'écran** : trois cases pour les gestes fréquents (bénévole : **Scanner**,
**Catalogue**, **Programme** ; public : **Catalogue**, **Programme** quand
une édition approche, **Rendez-vous** si l'association en propose) et
**Plus**, qui ouvre les autres entrées rangées par thème (une seule entrée
prend directement la place de **Plus**). **Programme** ouvre la grille par
lieu. Sur ordinateur, le menu est en haut de la page : plus d'entrées
directement visibles (bénévole : **Scanner**, **Catalogue**, **Jeux sortis**,
**Carnet**, **Tournois**, **Annonce en salle** ; public : **Catalogue**,
**Programme**, **Tournois**, **Tombola**, **Nos rendez-vous**), et **Plus**,
qui ouvre les autres rangées par thème. Une entrée n'apparaît que si son
module est visible pour vous ; pour le public, **Programme** ne s'affiche en
plus que s'il reste une séance à venir (voir
[Fonctionnalités](Fonctionnalites)). **À propos** n'est pas au menu : il est au
pied de chaque page.

Voir aussi : [Guide bénévole](Guide-Benevole).

### Migration

Une mise à niveau automatique des données quand l'application évolue et a besoin
de mémoriser quelque chose de nouveau. Elle se fait toute seule au démarrage :
vous n'avez rien à faire, et rien n'est perdu.

Voir aussi : [Déploiement](Deploiement).

### Mode formation

Une **copie d'entraînement** de l'application, sur une adresse séparée, avec des
données bidon. On peut y prêter, rendre, créer des tournois pour apprendre —
sans aucun effet sur les vraies données. Un bandeau orange et un filigrane
« FORMATION » traversent chaque page pour qu'on ne s'y trompe pas.

Voir aussi : [Mode formation](Mode-Formation).

### Palmarès

La page publique (`/palmares`) des **gagnants** de tournoi de l'édition en cours : un
pseudo ou un nom d'équipe par tournoi, enregistré par un bénévole, effacé par un bénévole
ou purgé par l'administrateur.

Voir aussi : [Module Tournois](Module-Tournois), [RGPD](Rgpd).

### Pochette

Le **casier numéroté** dans lequel on glisse la pièce d'identité de l'emprunteur
pendant un prêt. C'est ce **numéro** — jamais un nom — qui relie une boîte à la
personne qui l'a prise. Au retour, la pochette se libère et son numéro peut
resservir : l'application attribue le plus petit numéro libre, sans limite
haute. Seule exception : un **transfert** (la personne rend un jeu et en
reprend un autre aussitôt) garde le même numéro, puisque la pièce
d'identité ne quitte jamais sa pochette — qu'on le commence par le jeu rendu
(**Rendre et prêter un nouveau jeu sans retour PI**) ou par le jeu emporté
(**Échanger contre un jeu rendu**).

*Ne pas confondre avec* l'**emplacement** de rangement ni le **lieu** d'un
tournoi. Par sécurité, le numéro n'apparaît jamais sur un écran public.

Voir aussi : [Module Prêt](Module-Pret), [RGPD](Rgpd).

### Programme (élément de)

Une animation, un atelier, une initiation, un temps fort ou une intervention
d'association partenaire — bref, tout ce qui se passe pendant l'événement
**hors tournoi**. Comme un tournoi, un élément de programme passe par les
états brouillon/publié, mais peut en plus être **annulé** puis réinstauré.

Voir aussi : [Module Programme](Module-Programme).

### Rendez-vous, rendez-vous régulier

Un **rendez-vous** est une date précise où l'association se retrouve hors de
l'événement annuel ; son type est **Soirée**, **Intervention** ou
**Événement extérieur**. Un **rendez-vous régulier** est ce qui revient
(« chaque mardi », « le 1er jeudi du mois ») : il crée ses rendez-vous trois
mois à l'avance, que le bureau retouche un à un.

*Ne pas dire* « événement » pour un rendez-vous : le mot désigne l'événement
annuel.

Voir aussi : [Module Rendez-vous](Module-Rendez-vous).

### Signalement

Le constat qu'une boîte a un problème — pièce manquante, règle disparue,
boîte abîmée — noté par un bénévole depuis l'écran de prêt/retour. Un
signalement porte une **catégorie** (réglable par le bureau) et,
facultativement, un détail écrit à la main.

Il est **ouvert** tant que personne ne l'a marqué traité — un bénévole depuis
la fiche de la boîte ou depuis le carnet, le bureau depuis l'administration.
Tant qu'il l'est, la boîte affiche un bandeau d'alerte à chaque scan, sans
jamais empêcher son prêt. Marquer traité est **définitif** : il n'existe pas
de « Rouvrir », on signale de nouveau si le problème revient.

L'ensemble des signalements forme le **carnet de maintenance**.

Voir aussi : [Carnet de maintenance](#carnet-de-maintenance),
[Module Prêt](Module-Pret), [Guide administrateur](Guide-Admin).

### Sortie pour un tournoi, pour une démo

Une boîte sortie du prêt **sans pièce d'identité ni pochette** : pour une
table de tournoi (**Sortir pour un tournoi**), ou pour qu'un bénévole montre
le jeu à une table (**Sortir pour une démo**). Elle compte comme « sortie »
partout dans l'application, mais **jamais** dans les statistiques de prêt :
la page des statistiques en donne seulement le nombre, à part, une phrase
pour les tournois et une pour les démos. Elle se rend avec **Rendre**.

*Ne pas confondre avec* un **prêt** au public, qui demande une pièce
d'identité et une pochette.

Voir aussi : [Module Prêt](Module-Pret), [Pochette](#pochette).

### Sortie de valise

Le départ d'une **valise** (un emplacement de rangement) avec ses jeux, pour
un ou plusieurs rendez-vous hors événement, jusqu'à son retour contrôlé. Son
contenu est figé au départ ; au retour, chaque jeu est **Revenu**,
**Manquant** ou **Retrouvé**.

*Ne pas confondre avec* un jeu **sorti** au comptoir : une boîte partie en
valise n'a ni prêt ni pochette, et l'écran de prêt l'ignore.

Voir aussi : [Module Rendez-vous](Module-Rendez-vous).

### Titre

Le **jeu en général**, indépendamment du nombre de boîtes possédées (« Catan »
comme titre, même si l'association en a trois boîtes). Les statistiques comptent
par titre ; les prêts, eux, portent sur un exemplaire.

*Ne pas confondre avec* l'**exemplaire** (une boîte précise).

Voir aussi : [Module Prêt](Module-Pret), [Module Statistiques](Module-Statistiques).

### Tournoi (ses états)

Un tournoi a six états :

- **Brouillon** — en préparation, invisible du public.
- **Annoncé** — visible, sans inscription en ligne ; les noms des inscrits
  reportés d'une liste papier ne se voient pas.
- **Inscriptions ouvertes** — visible, les joueurs peuvent s'inscrire.
- **En cours** — le tournoi est lancé, on saisit les résultats. Le mode de
  scoring est choisi à ce moment et ne change plus.
- **Terminé** — le classement est figé, consultable par tous.
- **Annulé** — il ne se tiendra pas : sa page le dit, sans les noms des inscrits.
  Rien n'est effacé, et il peut être rétabli.

Voir aussi : [Module Tournois](Module-Tournois).

---

## Voir aussi

- [Accès et jeton](Acces-et-Token) — qui voit quoi, et comment distribuer les accès.
- [RGPD](Rgpd) — ce que l'application stocke, et surtout ce qu'elle ne stocke pas.
- [Accueil du wiki](Home)
