# LudoteX

Bienvenue sur le wiki de **LudoteX**, l'application de **prêt de jeux de
société** pour l'événement annuel d'une association. Ce wiki s'adresse à
toute personne qui utilise, administre ou reprend un jour cette
application — bénévole, membre du bureau, ou développeur — sans qu'il soit
besoin de savoir programmer.

## À quoi sert cette application ?

Une association organise chaque année un événement où plusieurs centaines
de jeux de société sont prêtés au public. Auparavant, ces prêts étaient notés
à la main sur une feuille papier unique, ce qui créait des bouchons aux
heures d'affluence. L'application remplace cette feuille : chaque bénévole, avec son
smartphone, scanne le QR code collé sur la boîte du jeu pour enregistrer un
prêt ou un retour, en quelques secondes.

Le principe de sécurité reste le même qu'avant : la pièce d'identité de la
personne qui emprunte est glissée dans une **pochette numérotée**, et
c'est ce numéro — pas son nom — qui relie le prêt à une personne.
Le prêt ne prévoit donc **aucune donnée personnelle** : ni nom, ni
téléphone, ni e-mail. Les exceptions — le planning des bénévoles, les
pseudos et gagnants de tournoi, et quelques champs libres où l'on pourrait taper un nom —
sont détaillées dans la page [RGPD](Rgpd).

Autour de ce cœur, plusieurs modules complémentaires ont été ajoutés :
un système de **tournois** (inscription en ligne, suivi des scores), un
**programme** pour les animations et ateliers hors tournoi, un
**planning des bénévoles** (qui fait quoi, sur quel créneau) et un
**écran de salle** à projeter pendant l'événement.

## À qui s'adresse ce wiki ?

- **Le grand public** vient consulter le catalogue des jeux ou s'inscrire à
  un tournoi, sans rien avoir à installer.
- **Les bénévoles** activent un accès une fois par an (un simple lien) pour
  scanner les jeux et enregistrer les prêts/retours.
- **Le bureau** gère le catalogue, les tournois, le programme, le planning
  et les rendez-vous depuis un espace protégé par son mot de passe.
- **L'administrateur** a en plus le jeton d'accès, les sauvegardes, les
  réglages de l'application et les effacements définitifs, avec son propre
  mot de passe.
- **La personne qui reprend le code** (développeuse, développeur, ou IA)
  trouvera dans [Contribuer](Contribuer) et [Déploiement](Deploiement)
  de quoi s'installer et poursuivre le travail.

## Par où commencer ?

Cherchez ce que vous voulez faire, pas le nom du module qui le fait :

| Je veux… | Aller à |
|---|---|
| prêter ou rendre un jeu | [Guide bénévole](Guide-Benevole) |
| scanner un jeu quand le QR ou la caméra résiste | [Module Prêt](Module-Pret) |
| préparer, animer ou clore une édition dans l'ordre | [Avant, pendant, après](Avant-pendant-apres) |
| régler un problème tout de suite | [FAQ](FAQ) |
| continuer quand le wifi ou le site lâche | [Si le site ne répond plus](Si-le-site-ne-repond-plus) |
| comprendre un mot du produit | [Glossaire](Glossaire) |
| activer l'accès des bénévoles ou changer le lien | [Accès et jeton](Acces-et-Token) |
| gérer la ludothèque et l'événement avec le mot de passe du bureau | [Guide bureau](Guide-Bureau) |
| importer le catalogue ou imprimer des étiquettes | [Guide administrateur](Guide-Admin) |
| comprendre ce qui s'est passé (qui a fait quoi, quand) | [Journal d'activité](Journal-Activite) |
| organiser un tournoi et suivre les scores | [Module Tournois](Module-Tournois) |
| saisir une animation, un atelier ou un temps fort | [Module Programme](Module-Programme) |
| répartir les bénévoles sur les créneaux | [Module Planning bénévole](Module-Planning) |
| signaler qu'une boîte est abîmée ou incomplète | [Module Prêt](Module-Pret) |
| savoir ce qu'il y a à réparer ou à racheter | [Guide bénévole](Guide-Benevole) (carnet de maintenance) · [Guide administrateur](Guide-Admin) |
| retrouver un jeu sorti et son numéro de pochette | [Jeux sortis](Jeux-Sortis) |
| savoir où ranger les boîtes | [Module Rangement](Module-Rangement) |
| saisir les numéros gagnants de la tombola et remettre les lots | [Module Tombola](Module-Tombola) |
| annoncer nos soirées et rendez-vous réguliers hors événement | [Module Rendez-vous](Module-Rendez-vous) |
| projeter un tableau de bord dans la salle | [Module Écran de salle](Module-Ecran-Salle) |
| consulter et exporter les statistiques | [Module Statistiques](Module-Statistiques) |
| m'entraîner sans toucher aux vraies données | [Mode formation](Mode-Formation) |
| savoir ce qui est stocké (ou non) | [RGPD](Rgpd) |
| installer ou reprendre l'application | [Déploiement](Deploiement) · [Contribuer](Contribuer) |

## Sommaire par module

### Prise en main
- [Guide bénévole](Guide-Benevole) — le mode d'emploi du jour J : activer
  son accès, scanner un jeu, gérer un prêt ou un retour.
- [Guide bureau](Guide-Bureau) — pour le bureau : se connecter avec son
  mot de passe, ce qu'il peut faire, ce qui reste à l'administrateur.
- [Guide administrateur](Guide-Admin) — tableau de bord, import du
  catalogue, étiquettes, jeton, nom et date de l'événement, clôture ; le
  mode d'emploi de chaque écran, pour le bureau comme pour l'administrateur.
- [Avant, pendant, après](Avant-pendant-apres) — dans quel ordre préparer,
  animer et clore une édition, côté bureau.
- [FAQ](FAQ) — les questions les plus fréquentes.
- [Si le site ne répond plus](Si-le-site-ne-repond-plus) — continuer sur
  papier pendant une coupure, puis tout rattraper.
- [Glossaire](Glossaire) — les mots du produit, définis une bonne fois.

### Les modules de l'application
- [Module Prêt](Module-Pret) — catalogue, scan, prêt/retour, pochettes,
  re-prêt.
- [Module Tournois](Module-Tournois) — créer un tournoi, inscription
  publique, les quatre modes de scoring, saisie des résultats.
- [Module Programme](Module-Programme) — animations, ateliers, initiations
  et temps forts, et sur sa page publique les tournois aussi ; import depuis
  un tableur, grille par lieu.
- [Module Planning bénévole](Module-Planning) — collecte des
  disponibilités, préremplissage automatique, publication.
- [Module Rangement](Module-Rangement) — où ranger chaque boîte, à
  l'événement comme au local de l'association.
- [Module Écran de salle](Module-Ecran-Salle) — le tableau de bord à
  projeter pendant l'événement.
- [Module Statistiques](Module-Statistiques) — ce qu'on peut consulter et
  exporter après (ou pendant) l'événement.
- [Module Tombola](Module-Tombola) — numéros gagnants en attente, sur
  l'écran de salle, la page de la tombola et l'accueil ; remise des lots,
  tirage de secours, statistiques.
- [Module Rendez-vous](Module-Rendez-vous) — les soirées et rendez-vous
  réguliers hors événement : lieux, dates créées à l'avance, déplacer,
  annuler, page publique et agenda.

### Accès et réglages
- [Accès et jeton](Acces-et-Token) — la page à lire pour comprendre qui
  peut voir quoi, et comment distribuer les accès.
- [Journal d'activité](Journal-Activite) — l'historique de qui a fait quoi,
  et quand, pour comprendre ce qui s'est passé en cas de doute.
- [Fonctionnalités (visibilité des modules)](Fonctionnalites) — rendre un
  module visible, réservé aux bénévoles, accessible en coulisse, ou
  totalement désactivé.
- [Mode formation](Mode-Formation) — s'entraîner sur une copie de
  l'application, sans toucher aux vraies données.
- [RGPD](Rgpd) — ce que l'application stocke, et surtout ce qu'elle ne
  stocke pas.

### Déploiement et code
- [Déploiement](Deploiement) — installer l'application sur un serveur,
  pas à pas.
- [Contribuer](Contribuer) — stack technique, structure du dépôt, lancer
  en local, lancer les tests, workflow git.

## Le dépôt

Le code source de la brique de prêt vit dans le dépôt
[`Dramac/LudoteX`](https://github.com/Dramac/LudoteX), publié sous
licence GNU GPLv3. Ce wiki en est la version lisible par un humain non
développeur ; la documentation technique de référence reste dans le dossier
`docs/` du dépôt (`docs/specification.md`,
`docs/conception-tournois.md`, `docs/conception-planning.md`).
