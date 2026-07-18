# RGPD — vie privée et données personnelles

> Les points ci-dessous donnent un cadre général pour comprendre les choix
> faits dans l'application. Ils ne remplacent pas un avis juridique
> qualifié en cas de doute sur une obligation précise.

## Le principe fondateur : zéro donnée personnelle dans le prêt

Le cœur de l'application — le [module Prêt](Module-Pret.md) — a été conçu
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

## Le module Tournois : un compromis minimal

Le [module Tournois](Module-Tournois.md) demande, à l'inscription, un
**pseudo** (pas nécessairement un vrai nom) et, en option, une adresse
e-mail. Seuls le pseudo et un **code de désinscription** aléatoire sont
**stockés**. L'adresse e-mail, si elle est renseignée, ne sert qu'à
l'instant de l'inscription pour envoyer ce code, puis n'est **pas
conservée**.

Deux nuances à connaître :

- si le prestataire d'envoi d'e-mails garde ses propres journaux
  techniques, l'adresse y transite malgré tout un instant, en dehors de la
  base de l'application ;
- si un participant choisit d'écrire son vrai nom comme pseudo, cette
  information redevient nominative de fait, par son propre choix.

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

## Résumé par module

| Module | Donnée personnelle stockée ? |
|---|---|
| [Prêt](Module-Pret.md) (catalogue, scan, prêt/retour) | **Aucune** — seul un numéro de pochette relie un prêt à une pièce d'identité, jamais enregistrée ; ce numéro est effacé dès le prêt terminé |
| [Tournois](Module-Tournois.md) | Un pseudo (au choix du participant) ; l'e-mail n'est jamais conservé |
| [Planning bénévole](Module-Planning.md) | Oui — nom, contact, disponibilités, affectations, dans une base séparée et purgeable |
| [Statistiques](Module-Statistiques.md) | Aucune — agrégats calculés sur l'historique anonyme des prêts |
| [Écran de salle](Module-Ecran-Salle.md) | Aucune — le numéro de pochette n'y est jamais affiché |

## Ce que l'application ne fait jamais

- Aucun compte utilisateur individuel côté prêt (voir
  [Accès et jeton](Acces-et-Token.md) pour comprendre le système retenu à
  la place).
- Aucune donnée de navigation ou de recherche du catalogue n'est
  enregistrée.
- Aucun croisement de données entre les trois bases (prêt, tournois,
  planning), qui restent physiquement séparées.

## Voir aussi

- [Accès et jeton](Acces-et-Token.md) pour le système de sécurité côté
  bénévoles, qui ne repose pas non plus sur des données personnelles.
- [Module Planning bénévole](Module-Planning.md) pour le détail du seul
  module concerné par une véritable collecte de données personnelles.
