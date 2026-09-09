# RGPD — vie privée et données personnelles

> Les points ci-dessous donnent un cadre général pour comprendre les choix
> faits dans l'application. Ils ne remplacent pas un avis juridique
> qualifié en cas de doute sur une obligation précise.

## Le principe fondateur : zéro donnée personnelle dans le prêt

Le cœur de l'application — le [module Prêt](Module-Pret) — a été conçu
dès le départ pour **ne stocker aucune donnée personnelle**. La personne qui
emprunte un jeu dépose sa pièce d'identité dans une **pochette numérotée**
au comptoir ; seul ce numéro est enregistré dans l'application, jamais un
nom, une adresse ou un contact. La pièce d'identité reste physiquement au
comptoir et n'est jamais photographiée ni recopiée.

Concrètement, dans la base de données du module Prêt : aucune colonne
« nom », « email » ou « téléphone » n'existe. Un prêt est représenté
uniquement par l'identifiant de la boîte physique, un numéro de pochette,
et deux horodatages (sortie et retour). Le numéro de pochette lui-même n'est
conservé que **pendant** le prêt : il est effacé au retour, ainsi qu'à la
clôture de fin d'événement. Un export ou une sauvegarde réalisés après
l'événement ne contiennent donc plus aucun numéro. Cette propriété place le module de
prêt **hors du champ d'application du RGPD**, et c'est une caractéristique
que toute évolution future du projet s'efforce de préserver.

### Le seul champ où une donnée personnelle peut entrer

Il y en a un, et un seul dans tout le module Prêt : le **détail libre** d'un
signalement d'état de boîte (« ⚠️ Signaler un problème », voir
[Module Prêt](Module-Pret)). Rien n'empêche techniquement un bénévole d'y
écrire « cassé par le garçon en pull rouge de la table 3 ».

Trois protections, aucune facultative :

1. La consigne **« Décrivez la boîte, jamais une personne. »** est affichée
   **sous le champ lui-même**, à l'endroit exact où l'on tape — pas
   seulement dans ce guide.
2. Ce texte **n'entre jamais dans le [journal d'activité](Journal-Activite)**,
   qui n'en garde que la catégorie choisie.
3. Ce texte **n'est jamais public** : ni sur le catalogue, ni sur la fiche
   d'un jeu, ni sur l'écran de salle. Il n'est lisible que des bénévoles
   ayant activé leur accès et du bureau.

#### Qui voit cette liste, exactement

- **Les bénévoles ayant activé leur accès** : sur la fiche de la boîte
  scannée, et — depuis l'ouverture du carnet de maintenance à l'équipe —
  dans la liste d'ensemble (**Carnet**, dans leur menu). Ce ne sont pas de
  nouveaux lecteurs : ce sont eux qui écrivent ces textes et les voient déjà
  au comptoir. Ce qui change, c'est qu'ils les voient réunis.
- **Le bureau**, dans l'administration.
- **Personne d'autre.** L'adresse du carnet refuse tout visiteur sans accès
  activé, quel que soit le réglage de visibilité du module — et l'état
  « visible par tous » ne lui est d'ailleurs pas proposé.

**Les exports** — le fichier Excel et la liste imprimable, seules formes sous
lesquelles ces textes quittent l'application — **restent réservés au bureau**,
derrière le mot de passe administrateur. C'est une décision : sortir un
fichier, c'est le faire circuler, et cela ne se décide pas au comptoir.

La propriété « zéro donnée personnelle » du module Prêt est donc
**maintenue** — ce n'est pas une rupture assumée comme celle du module
Planning. Elle repose ici sur une consigne d'usage plutôt que sur une
impossibilité technique : c'est le bureau qui, en relisant le carnet de
maintenance, veille à ce qu'aucune phrase ne désigne quelqu'un.

## Les appareils bénévoles : un identifiant, pas une identité

Quand un bénévole ouvre son lien d'activation, ou qu'un administrateur se
connecte, l'application dépose sur l'appareil **six caractères tirés au
hasard** (par exemple `3F1A9C`) et les conserve dans la base du prêt, avec
la date d'activation et la date de fin de validité.

Ce que cette liste permet : savoir **combien** de téléphones ont activé
l'accès, et depuis quand. Ce qu'elle ne permet pas : savoir **qui** les
tient. L'identifiant est tiré au hasard, n'est rattaché à aucun nom, aucun
numéro de téléphone et aucune adresse internet, et ne peut être recoupé
avec rien d'autre dans l'application. La phrase « zéro donnée personnelle »
du module Prêt reste donc vraie.

Trois précisions honnêtes :

- **Aucun identifiant n'est déposé pour le public.** Une personne qui
  consulte le catalogue ou s'inscrit à un tournoi ne reçoit rien. Seules les
  personnes qui *écrivent* (bénévoles, administrateurs) en reçoivent un.
- **Ce registre est conservé et sauvegardé**, contrairement au numéro de
  pochette qui, lui, est effacé au retour. Les lignes de **plus d'un an**
  sont supprimées automatiquement à la clôture de fin d'événement.
- **Le libellé est le seul endroit où une donnée personnelle pourrait
  entrer.** L'administration peut nommer un appareil pour s'y retrouver :
  ce libellé doit désigner un **poste** (« comptoir 2 »), jamais une
  personne. Y écrire un prénom ferait entrer volontairement un nom dans une
  base qui n'en contient aucun — voir
  [Accès et jeton](Acces-et-Token).

## Le module Tournois : un compromis minimal

Le [module Tournois](Module-Tournois) demande, à l'inscription, un
**pseudo** (pas nécessairement un vrai nom) — **aucune adresse e-mail
n'est demandée**. Seuls le pseudo et un **code de désinscription** aléatoire
sont **stockés**, affiché une seule fois à l'écran au moment de
l'inscription.

Une nuance à connaître : si un participant choisit d'écrire son vrai nom
comme pseudo, cette information redevient nominative de fait, par son
propre choix.

## Le module Planning bénévole : une rupture assumée

C'est le seul module de l'application qui **stocke réellement des données
personnelles** : nom (ou pseudo) du bénévole, un moyen de contact,
ses disponibilités et préférences déclarées, et ses affectations. C'est une
**rupture délibérée** avec le principe de zéro donnée personnelle qui
gouverne le reste de l'application — mais elle reste nécessaire : on ne
peut pas organiser une équipe de bénévoles sans savoir qui est qui et
comment les recontacter, un besoin que le bureau couvrait déjà auparavant
avec un tableur Excel classique.

Pour limiter les conséquences de cette rupture :

- ces données vivent dans une **base de données séparée**, cloisonnée de
  celle des prêts et de celle des tournois — aucune jointure, aucun export
  croisé entre les trois ;
- la finalité est **unique et limitée** : organiser l'affectation des
  bénévoles pour une édition de l'événement ;
- une **purge complète** des données (noms, disponibilités, affectations)
  est disponible depuis l'espace administrateur, à utiliser une fois
  l'événement passé ;
- une courte note d'information accompagne le formulaire de collecte, pour
  que chaque bénévole sache ce qui est enregistré et pour quelle durée.

## Le journal d'activité : l'action, jamais la personne

Le [journal d'activité](Journal-Activite) enregistre, côté serveur, les
gestes d'administration et les actions sur les prêts, les tournois, le
programme et le planning — mais uniquement **ce qui a été fait**, jamais
**qui l'a fait nominativement** ni **quel secret y était attaché**. Il ne
contient jamais : le numéro de pochette, un pseudo de tournoi, un nom
d'équipe, un nom de bénévole du planning, un code personnel (désinscription,
modification), le jeton bénévole, le mot de passe administrateur, ni aucune
adresse internet. Seul l'identifiant d'appareil (voir plus haut) permet de
distinguer deux appareils entre eux, sans jamais les nommer.

## Résumé par module

| Module | Donnée personnelle stockée ? |
|---|---|
| [Prêt](Module-Pret) (catalogue, scan, prêt/retour) | **Aucune** — seul un numéro de pochette relie un prêt à une pièce d'identité, jamais enregistrée ; ce numéro est effacé dès le prêt terminé |
| Appareils bénévoles ([Accès et jeton](Acces-et-Token)) | **Aucune** — six caractères tirés au hasard, rattachés à aucun nom ; purgés au bout d'un an |
| [Tournois](Module-Tournois) | Un pseudo (au choix du participant) ; aucun e-mail n'est demandé |
| [Planning bénévole](Module-Planning) | Oui — nom, contact, disponibilités, affectations, dans une base séparée et purgeable |
| [Statistiques](Module-Statistiques) | Aucune — agrégats calculés sur l'historique anonyme des prêts |
| [Écran de salle](Module-Ecran-Salle) | Aucune — le numéro de pochette n'y est jamais affiché |
| [Journal d'activité](Journal-Activite) | Aucune — l'action et son objet (nom de jeu, de tournoi…), jamais un pseudo, un nom de bénévole ou un secret |
| Carnet de maintenance (signalements) | Aucune **si la consigne est suivie** — le détail libre décrit la boîte, jamais une personne ; c'est le seul champ de saisie libre du module Prêt (voir plus haut). Lisible des bénévoles et du bureau ; exports réservés au bureau |

## Ce que l'application ne fait jamais

- Aucun compte utilisateur individuel côté prêt (voir
  [Accès et jeton](Acces-et-Token) pour comprendre le système retenu à
  la place).
- Aucune donnée de navigation ou de recherche du catalogue n'est
  enregistrée.
- Aucun croisement de données entre les trois bases (prêt, tournois,
  planning), qui restent physiquement séparées.

## Voir aussi

- [Accès et jeton](Acces-et-Token) pour le système de sécurité côté
  bénévoles, qui ne repose pas non plus sur des données personnelles.
- [Module Planning bénévole](Module-Planning) pour le détail du seul
  module concerné par une véritable collecte de données personnelles.
- [Journal d'activité](Journal-Activite) pour le détail de ce qui y est
  enregistré, module par module.
