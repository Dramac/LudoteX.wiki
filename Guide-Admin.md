# Guide administrateur

Ce guide couvre tout ce qui se fait depuis l'espace d'administration
(`/admin`), protégé par mot de passe. Il s'adresse aux membres du bureau qui
préparent et pilotent l'événement.

## Se connecter

Ouvrir `/admin` et entrer le mot de passe administrateur. Ce mot de passe
est différent du jeton bénévole (voir
[Accès et jeton](Acces-et-Token.md) pour la différence entre les deux). Une
fois connecté, le tableau de bord regroupe tous les outils d'administration
ainsi que les mêmes raccourcis que le menu bénévole (catalogue, scanner,
statistiques…).

## Importer / exporter le catalogue

Depuis « Base de données » :

- **Importer un CSV** : téléverser un fichier CSV (le même format que celui
  utilisé pour la mise en place initiale) pour créer ou mettre à jour des
  fiches de jeux en une fois. L'import est tolérant : il accepte les
  colonnes qu'il reconnaît et ignore les autres, et peut être relancé
  plusieurs fois sans dupliquer les jeux déjà en base.
- **Exporter** le catalogue complet en CSV ou en Excel, dans un format
  ré-importable tel quel.

## Créer une fiche de jeu

Depuis « Créer un jeu » : remplir le nom, le type (jeu ou extension), la
catégorie, le nombre de joueurs, la durée, l'âge conseillé, l'éditeur,
l'auteur, l'année et un descriptif. Un identifiant d'exemplaire est
attribué automatiquement.

## Étiquettes QR

- **Réimprimer une étiquette abîmée** : depuis la fiche admin d'un jeu,
  chaque exemplaire propose son étiquette individuelle (image PNG), prête à
  réimprimer, rigoureusement identique à l'originale.
- **Imprimer des étiquettes en lot** : depuis « Étiquettes », cocher les
  jeux voulus (avec un filtre par catégorie et un bouton tout/aucun),
  régler la mise en page (marges, nombre de lignes et de colonnes), puis
  générer un PDF prêt à imprimer sur planche A4.

> Rappel important : l'adresse encodée dans chaque QR code dépend du nom de
> domaine choisi (réglage `BASE_URL`). N'imprimer les étiquettes
> **définitives** qu'une fois ce domaine figé — voir
> [Déploiement](Deploiement.md).

## Le jeton bénévole

Depuis « Accès bénévole » (`/admin/jeton`) :

- consulter le lien d'activation en vigueur et sa **date de fin de
  validité** ;
- le **partager** par WhatsApp, e-mail, SMS, ou le copier pour Discord ;
- **réinitialiser** le jeton (génère un nouveau lien et invalide
  immédiatement tous les accès précédemment activés) en choisissant une
  nouvelle date de fin, ou en laissant la durée par défaut d'une semaine.

Voir [Accès et jeton](Acces-et-Token.md) pour tout comprendre de ce
mécanisme avant de le manipuler.

## Le mot de passe administrateur

Depuis « Mot de passe », il est possible de le changer à tout moment (en
confirmant l'ancien).

## La date de l'événement

Depuis « Événement » (`/admin/evenement`) : régler la date de début de
l'événement au format `AAAA-MM-JJ`. Cette date sert notamment à faire
apparaître, sur la page d'accueil publique, la frise des tournois prévus
sur les deux jours de l'événement. La laisser vide masque cette frise.

## L'écran de salle

Depuis « Écran de salle », personnaliser le titre affiché en haut du
[tableau de bord `/live`](Module-Ecran-Salle.md) (par défaut, le nom de
l'association).

## Fonctionnalités (visibilité des modules)

Depuis « Fonctionnalités », régler pour chaque module (Tournois,
Statistiques, Planning, Écran de salle, À propos) l'un des quatre états de
visibilité. Voir le détail complet sur la page
[Fonctionnalités](Fonctionnalites.md).

## Clôture de fin d'événement

Une fois l'événement terminé, le bouton **« Clôturer tous les prêts en
cours »** (section « Fin d'événement » du tableau de bord) referme d'un
coup tous les prêts et sorties encore ouverts, et libère tous les numéros
de pochette. **L'historique n'est jamais supprimé** : les statistiques
restent consultables, y compris rétrospectivement par période.

> Conseil : exporter les statistiques (voir
> [Module Statistiques](Module-Statistiques.md)) **avant** de clôturer, si
> un export figé de l'édition est souhaité.

## Modules Tournois et Planning

La gestion quotidienne de ces deux modules (créer un tournoi, lancer un
préremplissage de planning, etc.) est décrite dans leurs pages dédiées :
[Module Tournois](Module-Tournois.md) et
[Module Planning bénévole](Module-Planning.md). Les deux sont accessibles
directement depuis le tableau de bord admin.

## Voir aussi

- [Accès et jeton](Acces-et-Token.md)
- [Fonctionnalités](Fonctionnalites.md)
- [Déploiement](Deploiement.md) pour la mise en production initiale.
