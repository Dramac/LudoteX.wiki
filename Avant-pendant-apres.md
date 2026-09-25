# Avant, pendant, après

Cette page s'adresse au **bureau** : elle répond à la question « dans quel
ordre je fais les choses », pas « comment je fais chaque chose » (chaque
étape renvoie vers la page qui détaille le geste). Une version plus détaillée
des mêmes étapes, avec les libellés exacts des boutons, existe aussi
**directement dans l'application** sur `/admin/aide`.

```mermaid
flowchart TD
    subgraph AV["AVANT — semaines qui précèdent"]
        A1["Mettre à jour le catalogue<br/>import CSV"] --> A2["Imprimer les étiquettes<br/>des jeux nouveaux"]
        A2 --> A3["Ranger les boîtes<br/>contexte LOCAL"]
        A3 --> A4["Ouvrir la collecte<br/>du planning"]
        A4 --> A5["Créer les tournois<br/>et ouvrir les inscriptions"]
        A5 --> A6["Régler le nom et la date de l'événement"]
        A6 --> A7["Générer le jeton bénévole<br/>et le diffuser"]
    end
    AV --> PE
    subgraph PE["PENDANT — le jour J"]
        B1["Basculer le rangement<br/>en contexte ÉVÉNEMENT"] --> B2["Ouvrir les tournois du jour"]
        B2 --> B3["Projeter l'écran de salle"]
        B3 --> B4["Prêter, rendre, scanner"]
        B4 --> B5["Vérifier la supervision<br/>en passant"]
    end
    PE --> AP
    subgraph AP["APRÈS — les jours suivants"]
        C1["Exporter les statistiques"] --> C2["Clôturer tous les prêts"]
        C2 --> C3["Télécharger une sauvegarde"]
        C3 --> C4["Purger les données du planning<br/>RGPD"]
    end
```

> ⚠️ Deux points d'ordre à respecter scrupuleusement : **exporter les
> statistiques AVANT de clôturer les prêts** (la clôture efface les numéros
> de pochette, ce n'est pas grave pour l'historique mais autant garder une
> copie hors de l'application), et **purger le planning APRÈS** en avoir
> tiré ce dont on a besoin — c'est la seule opération du produit qui détruit
> vraiment des données, et elle est irréversible.

## En bref

- L'application ne pousse aucune de ces étapes automatiquement : c'est le
  bureau qui garde la main sur le rythme, via des boutons explicites plutôt
  que des dates limites.
- Rien n'est bloquant si l'ordre n'est pas respecté à la lettre — sauf les
  deux points signalés ci-dessus (export avant clôture, purge après usage),
  qui font perdre une information une fois l'action passée.
- Chaque étape ci-dessous renvoie vers la page qui explique le geste en
  détail.

## Avant l'événement (semaines qui précèdent)

1. **Mettre à jour le catalogue** : importer le fichier CSV ou Excel des
   jeux depuis `/admin/donnees` (« Données & sauvegarde »). Voir
   [Guide administrateur](Guide-Admin).
2. **Imprimer les étiquettes** des jeux nouvellement ajoutés, depuis
   `/admin/etiquettes`. ⚠️ Le QR contient l'adresse du site : n'imprimer la
   série définitive qu'une fois cette adresse figée. Et **noter cette adresse
   exacte en dehors du site**, dans le gestionnaire de mots de passe de
   l'association : les sauvegardes ne la contiennent pas, et si le serveur
   était perdu, c'est elle qu'il faudrait redonner, sans une lettre de
   différence, pour que les étiquettes déjà collées fonctionnent encore.
3. **Ranger les boîtes en contexte Local** : basculer le rangement sur
   « Local » (`/admin/rangement`) et affecter les emplacements du local de
   l'association — voir [Module Rangement](Module-Rangement).
4. **Ouvrir la collecte du planning** : créer l'édition, la trame de
   postes/créneaux, et partager le lien de collecte aux bénévoles — voir
   [Module Planning bénévole](Module-Planning).
5. **Créer les tournois et ouvrir les inscriptions** — voir
   [Module Tournois](Module-Tournois).
6. **Saisir le programme hors tournois** (animations, ateliers, initiations,
   temps forts, interventions de partenaires) depuis **Programme** →
   **Gérer le programme**, en préparant les éléments en brouillon puis en les
   publiant quand le déroulé est arrêté — voir
   [Module Programme](Module-Programme).
7. **Régler le nom et la date de l'événement** (`/admin` → **Gestion de
   l'événement**) : sans la date, la frise du programme de la page d'accueil
   ne s'affiche pas du tout — c'est l'oubli le plus courant d'une édition à
   l'autre. Le nom (« Festival du Jeu 2026 ») est facultatif : renseigné, il
   est rappelé aux visiteurs sur l'accueil, le programme et les tournois, et
   sert de titre à l'écran de salle.
8. **Écrire le rappel « rapportez les jeux »** (`/admin` → **Écran de
   salle**, bloc *Alerte avant un tournoi*) : une fois pour toutes, avec le
   texte proposé si vous n'avez pas d'idée. Il s'affichera ensuite tout seul
   en salle avant chaque tournoi, sans rien à faire le jour J — voir
   [Module Écran de salle](Module-Ecran-Salle).
9. **Générer le jeton bénévole et le diffuser** : depuis `/admin/jeton`,
   vérifier que sa date de fin de validité couvre bien tout l'événement —
   voir [Accès et jeton](Acces-et-Token).
10. **Imprimer les feuilles de secours** : une par poste de prêt, rangée avec
    les pochettes, pour continuer sur papier si le wifi ou le site lâche — et
    décider qui les rattrapera. Voir [Si le site ne répond plus](Si-le-site-ne-repond-plus).

## Pendant l'événement (le jour J)

1. **Basculer le rangement en contexte Événement** (`/admin/rangement`) : à
   partir de maintenant, le scanner et l'écran de retour lisent et écrivent
   l'emplacement « texte libre » de la salle, pas la liste du local.
2. **Ouvrir tous les tournois du jour** en un clic, depuis `/tournois` — plus
   rapide que de les ouvrir un par un le matin même.
3. **Projeter l'écran de salle** (`/live`) : une fois ouvert, il se met à
   jour tout seul, aucune manipulation nécessaire. Une annonce ponctuelle
   peut y être affichée depuis `/admin/ecran-salle`, pour une durée limitée
   (30 minutes proposées, 12 heures au plus) — elle décrit une situation,
   jamais une personne. Elle laisse temporairement la place aux rappels
   d'avant-tournoi, et revient d'elle-même ensuite.
4. **Prêter, rendre, scanner** — le geste du jour, voir
   [Guide bénévole](Guide-Benevole).
5. **Vérifier la supervision en passant** (`/admin/supervision`, aussi
   affichée à droite du tableau de bord sur ordinateur) : les trois bases
   sont-elles là, reste-t-il de la place sur le disque, à quand remonte la
   dernière sauvegarde, l'accès bénévole est-il encore valable.

## Après l'événement (les jours suivants)

1. **Exporter les statistiques en premier**, depuis `/stats` (Excel ou PDF) —
   à faire **avant** l'étape suivante.
2. **Clôturer tous les prêts en cours** (tableau de bord, section
   « Fin d'événement ») : tous les jeux encore sortis redeviennent
   disponibles, les numéros de pochette sont libérés et **effacés** des
   prêts terminés, et l'annonce de l'écran de salle est effacée
   (l'historique et les statistiques restent intacts).
   Récupérer les dernières pièces d'identité **avant** cette étape.
3. **Télécharger une sauvegarde complète** (`/admin/donnees`) et la mettre à
   l'abri ailleurs que sur le serveur (ordinateur du bureau, disque externe,
   stockage en ligne).
4. **Purger les données du planning** (RGPD), depuis l'écran de gestion de
   l'édition concernée : supprime définitivement bénévoles, souhaits et
   affectations de cette édition. Sans effet sur le catalogue, les prêts ou
   les tournois. À faire une fois qu'on a tiré du planning tout ce dont on a
   besoin — voir [RGPD](Rgpd).
   La sauvegarde mise à l'abri à l'étape 3 contient encore le planning :
   une fois la purge faite, refaire une sauvegarde, la mettre à l'abri à sa
   place et supprimer l'ancienne.

## Si ça ne marche pas

Cette page reste volontairement un sommaire ; le détail des rattrapages
possibles (bénévole bloqué, mauvais fichier importé, mot de passe oublié,
mauvaise sauvegarde restaurée…) est réuni sur `/admin/aide`, section
« En cas de problème », dans l'application. La [FAQ](FAQ) couvre les cas
côté bénévole et visiteur.

Un cas mérite d'être connu **avant** l'événement, parce que l'application ne
peut pas le rattraper seule : le **mot de passe administrateur oublié**.
Aucune récupération par e-mail n'existe. La personne qui s'occupe du serveur
le remplace par une commande dédiée (voir [Déploiement](Deploiement),
« Mot de passe administrateur oublié »), en quelques minutes et sans
redémarrer le site. Sans administration, plus moyen de **prolonger l'accès
bénévole** : vérifiez que quelqu'un du bureau se connecte bien, quelques
jours avant l'événement.

## Voir aussi

- `/admin/aide`, dans l'application, reprend ces mêmes étapes avec le détail
  écran par écran et les libellés exacts des boutons.
- [Guide administrateur](Guide-Admin) pour le tableau de bord dans son
  ensemble.
- [Module Rangement](Module-Rangement), [Module Tournois](Module-Tournois),
  [Module Planning bénévole](Module-Planning) pour le détail de chaque
  module cité ici.
