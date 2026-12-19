# Avant, pendant, après

Cette page s'adresse au **bureau** : elle répond à la question « dans quel
ordre je fais les choses », pas « comment je fais chaque chose » (chaque
étape renvoie vers la page qui détaille le geste). Les étapes qui demandent
le mot de passe administrateur portent la mention (*réservé à
l'administrateur*). Une version plus détaillée
des mêmes étapes, avec les libellés exacts des boutons, existe aussi
**directement dans l'application** sur `/admin/aide`.

```mermaid
flowchart TD
    subgraph AV["AVANT — semaines qui précèdent"]
        A1["Mettre à jour le catalogue<br/>import CSV"] --> A2["Imprimer les étiquettes<br/>des jeux nouveaux"]
        A2 --> A3["Ranger les boîtes<br/>contexte LOCAL"]
        A3 --> A4["Ouvrir la collecte<br/>du planning"]
        A4 --> A5["Créer les tournois,<br/>les annoncer ou ouvrir<br/>les inscriptions"]
        A5 --> A6["Régler le nom et la date de l'événement<br/>et créer l'édition"]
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
        C1["Clôturer tous les prêts"] --> C1b["Libérer les QR éphémères<br/>si des jeux de passage sont partis"]
        C1b --> C2["Télécharger le bilan<br/>de l'édition"]
        C2 --> C3["Télécharger une sauvegarde"]
        C3 --> C4["Purger les données du planning<br/>RGPD"]
    end
```

> ⚠️ Deux points d'ordre à respecter scrupuleusement : **récupérer les
> dernières pièces d'identité AVANT de clôturer les prêts** (la clôture
> efface les numéros de pochette), et **purger le planning APRÈS** en avoir
> tiré ce dont on a besoin — c'est la seule opération du produit qui détruit
> vraiment des données, et elle est irréversible. Le bilan, lui, se
> télécharge **après** la clôture : il est alors complet et définitif.

## En bref

- L'application ne pousse aucune de ces étapes automatiquement : c'est le
  bureau qui garde la main sur le rythme, via des boutons explicites plutôt
  que des dates limites.
- Rien n'est bloquant si l'ordre n'est pas respecté à la lettre — sauf les
  deux points signalés ci-dessus (pièces d'identité avant la clôture, purge
  après usage),
  qui font perdre une information une fois l'action passée.
- Chaque étape ci-dessous renvoie vers la page qui explique le geste en
  détail.

## Avant l'événement (semaines qui précèdent)

1. **Mettre à jour le catalogue** (*réservé à l'administrateur*) : importer le fichier CSV des jeux depuis
   **Catalogue et sauvegardes** (thème « Données » de l'administration).
   L'import n'accepte que le
   CSV : un classeur Excel s'enregistre d'abord au format CSV. ⚠️ Pour un
   jeu déjà connu, une colonne **laissée vide dans le fichier vide aussi la
   fiche** (sauf les colonnes de rangement, de lettres de classement et de
   fiche BoardGameGeek — numéro ou marque « pas sur BGG » —, qui sont
   préservées). Réimportez un fichier complet
   plutôt qu'un fichier partiel. Si des fiches ont été corrigées à l'écran
   depuis, partez d'un **export récent** du catalogue : un fichier plus
   ancien défait ces corrections (le message de fin d'import le signale).
   Voir [Guide administrateur](Guide-Admin).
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
5. **Créer les tournois, les annoncer ou ouvrir les inscriptions** — voir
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
   sert de titre à l'écran de salle. Sur la même page, **créer l'édition**
   de l'année dans la section **Éditions** (le bouton **Créer l'édition à
   partir de l'événement** reprend le nom et le premier jour, il reste à
   vérifier le dernier jour, puis **Enregistrer l'édition**). C'est elle
   qui permet, après l'événement, de retrouver ses statistiques d'un seul
   choix dans le menu **Période**, et de les comparer d'une année sur
   l'autre — sans retaper d'heures.
8. **Écrire le rappel « rapportez les jeux »** (`/admin` → **Écran de
   salle**, sous **Réglages de l'écran**, réglage **Alerte avant un
   tournoi**) : une fois pour toutes, avec le
   texte proposé si vous n'avez pas d'idée. Il s'affichera ensuite tout seul
   en salle avant chaque tournoi, sans rien à faire le jour J — voir
   [Module Écran de salle](Module-Ecran-Salle).
9. **Générer le jeton bénévole et le diffuser** (*réservé à
   l'administrateur*) : depuis `/admin/jeton`,
   **Réinitialiser le jeton…** en bas de page (ou **Créer le jeton…** en
   tête, s'il n'y en a pas encore), confirmer, puis vérifier que sa date de
   fin de validité couvre bien tout l'événement — voir
   [Accès et jeton](Acces-et-Token).
10. **Imprimer les feuilles de secours** : une par poste de prêt, rangée avec
    les pochettes, pour continuer sur papier si le wifi ou le site lâche — et
    décider qui les rattrapera. Voir [Si le site ne répond plus](Si-le-site-ne-repond-plus).
11. **Faire suspendre les mises à jour automatiques du serveur, la veille** :
    le serveur installe **tout seul** les correctifs de sécurité du système,
    et il **redémarre l'application et son portier web** quand l'un d'eux le
    demande — une coupure de quelques secondes, sans prévenir, qui peut
    tomber en pleine affluence. La personne qui s'occupe du serveur met ces
    mises à jour en pause la veille et les remet en route après
    l'événement (voir [Déploiement](Deploiement), « Mises à jour
    automatiques du système »). Ce geste est voulu : ne pas le « nettoyer »
    plus tard.

## Pendant l'événement (le jour J)

1. **Basculer le rangement en contexte Événement** (`/admin/rangement`) : à
   partir de maintenant, le scanner et l'écran de retour lisent et écrivent
   l'emplacement « texte libre » de la salle, pas la liste du local.
2. Si l'inscription se fait en ligne, **ouvrir tous les tournois du jour**
   (brouillons et annoncés) en un clic, depuis `/tournois` — plus
   rapide que de les ouvrir un par un le matin même.
3. **Projeter l'écran de salle** (`/live`) : une fois ouvert, il se met à
   jour tout seul, aucune manipulation nécessaire. S'il était déjà ouvert
   avant une mise à jour de l'application, le recharger. Des annonces ponctuelles
   peuvent y être affichées depuis `/admin/ecran-salle`, chacune pour une
   durée limitée (30 minutes proposées, 12 heures au plus) — elles décrivent
   une situation, jamais une personne. Plusieurs annonces défilent l'une
   après l'autre. Si le bureau a coché **Les bénévoles peuvent afficher une
   annonce**, les bénévoles du stand peuvent aussi en ajouter et en effacer
   depuis leur téléphone (**Annonce en salle**, dans leur menu). Elles
   laissent temporairement la place aux rappels d'avant-tournoi, et
   reprennent d'elles-mêmes ensuite.
4. **Prêter, rendre, scanner** — le geste du jour, voir
   [Guide bénévole](Guide-Benevole).
5. **Vérifier la supervision en passant** (*réservé à l'administrateur* ;
   `/admin/supervision`, résumée
   dans **État du serveur** sur le tableau de bord) : les trois bases
   sont-elles là, reste-t-il de la place sur le disque, à quand remonte la
   dernière sauvegarde, l'accès bénévole est-il encore valable.
6. **Ouvrir `/sante` de temps en temps depuis un téléphone** (l'adresse du
   site suivie de `/sante`, par exemple toutes les heures et chaque matin).
   **Aucune alerte automatique n'existe** : si le site tombe, personne n'est
   prévenu, et le bureau l'apprendrait par un bénévole au comptoir, parfois
   après une longue attente. La page affiche une ligne courte, avec « ok »
   et le numéro de version : c'est que le site répond. Une page d'erreur ou
   rien du tout : prévenir la personne qui s'occupe du serveur et passer aux
   feuilles de secours (voir [Si le site ne répond plus](Si-le-site-ne-repond-plus)).

## Après l'événement (les jours suivants)

Une fois la dernière séance passée, **Programme** quitte de lui-même le menu
du public, et la grille par lieu comme la page du programme annoncent
**Cette édition est terminée.** Si le module **Nos rendez-vous** est visible
par tous, **Rendez-vous** reste dans la barre en bas de l'écran, et prend
aussi chez les bénévoles la case de **Programme**, qui passe dans **Plus**
(voir [Fonctionnalités](Fonctionnalites)). La page d'accueil perd de même
la frise **Programme du week-end** et son bouton **Programme**, et montre à
la place les **Prochains rendez-vous** si le module est visible. Rien à faire.

1. **Clôturer tous les prêts en cours** (*réservé à l'administrateur* ;
   tableau de bord, cadre rouge
   **Actions définitives**, bouton **Clôturer tous les prêts…**, puis la
   page de confirmation : cocher la case et confirmer) : tous les jeux
   encore sortis redeviennent
   disponibles, les numéros de pochette sont libérés et **effacés** des
   prêts terminés, et les annonces de l'écran de salle sont effacées
   (l'historique et les statistiques restent intacts). Si vous avez une
   tombola, elle est terminée en même temps : les numéros dont le lot n'a
   pas été retiré passent en « non réclamés » (voir
   [Module Tombola](Module-Tombola)).
   Récupérer les dernières pièces d'identité **avant** cette étape.
   **Ne pas l'oublier** : sans clôture, les derniers prêts restent ouverts
   et les boîtes paraissent toujours sorties. La section **Organisation**
   de `/stats` le rappelle : pour une édition terminée, elle affiche « La
   période est terminée, mais … prêts sont encore ouverts : la clôture de
   fin d'événement n'a pas été faite. », et, pour une personne connectée à
   l'administration, le lien **Faire la clôture dans l'administration**.
   Une fois la clôture faite, elle affiche « Aucun prêt de la période n'est
   encore ouvert. » (voir
   [Module Statistiques](Module-Statistiques#ce-que-veut-dire-prêts-encore-ouverts)).
2. **Libérer les QR éphémères**, si des jeux de passage ont reçu un QR
   éphémère et sont repartis (écran « Étiquettes », bloc **QR éphémères** ;
   après la clôture, le bloc **À traiter** du tableau de bord le propose
   aussi) : chaque jeu de
   passage quitte le catalogue en gardant ses prêts, et la feuille de QR
   resservira l'an prochain. Les chiffres de l'édition ne changent pas : le
   bilan peut se télécharger avant ou après. Voir
   [Guide Admin](Guide-Admin#libérer-les-qr-éphémères-en-fin-dévénement).
3. **Télécharger le bilan de l'édition** (`/stats`, en bas de la page,
   section **Bilan et exports**) : vérifier que le menu **Période** montre
   bien l'édition qui vient de se terminer, puis appuyer sur **Télécharger
   le bilan de l'édition (PDF)**. C'est le document à joindre au compte
   rendu du bureau ou à une demande de subvention. Le télécharger depuis un
   téléphone où l'accès bénévole est activé, ou connecté à
   l'administration : sinon la section **Organisation** n'y est pas. Le
   lien **Tout en Excel**, juste dessous, garde une copie de toutes les
   lignes hors de l'application. Si l'édition n'a pas été créée avant, il
   n'est pas trop tard : la créer maintenant dans **Gestion de
   l'événement**, ses prêts y apparaissent aussitôt. Voir
   [Module Statistiques](Module-Statistiques#bilan-et-exports).
4. **Télécharger une sauvegarde complète** (*réservé à l'administrateur* ;
   `/admin/donnees`) et la mettre à
   l'abri ailleurs que sur le serveur (ordinateur du bureau, disque externe,
   stockage en ligne).
5. **Purger les données du planning** (RGPD ; *réservé à
   l'administrateur*), depuis l'écran de gestion de
   l'édition concernée : supprime définitivement bénévoles, souhaits et
   affectations de cette édition. Sans effet sur le catalogue, les prêts ou
   les tournois. À faire une fois qu'on a tiré du planning tout ce dont on a
   besoin — voir [RGPD](Rgpd).
   La sauvegarde mise à l'abri à l'étape 4 contient encore le planning :
   une fois la purge faite, refaire une sauvegarde, la mettre à l'abri à sa
   place et supprimer l'ancienne.
6. **Préparer la prochaine édition avec le comptoir heure par heure**
   (`/stats`, section **Le comptoir heure par heure**, l'édition qui vient
   de se terminer choisie dans **Période**) :
   - les heures où la barre **hachurée** des retours dépasse nettement la
     barre pleine des prêts (souvent avant les repas, et en fin de journée)
     sont celles où **ouvrir une file réservée aux retours** ;
   - la courbe **Jeux dehors à la fin de chaque heure** et la somme des
     prêts et des retours d'une heure disent **combien de bénévoles placer au
     comptoir** sur chaque créneau du planning ; le tableau **Les chiffres
     heure par heure** et la feuille **Heure par heure** de l'export Excel
     donnent les chiffres exacts.
   Voir [Module Statistiques](Module-Statistiques#le-comptoir-heure-par-heure).
7. **Préparer les achats et trier le catalogue** (`/stats`, section **Pour
   les achats**, la même édition choisie dans **Période**) :
   - les jeux en tête de **Jeux à plusieurs boîtes, toutes dehors en même
     temps**, puis de **Jeux à une seule boîte, souvent prêtés**, sont les
     candidats à **une boîte de plus** ; croiser avec **Les plus prêtés** ;
   - **Télécharger l'Excel**, feuille **Jamais sortis** : la liste des jeux
     que personne n'a empruntés, avec leur emplacement au local, pour les
     **mettre en avant** à la prochaine édition, ou les **retirer** du
     catalogue ;
   - dans l'administration, **Jeux demandés** : les jeux que les visiteurs
     ont réclamés au comptoir. Fusionner les graphies d'un même jeu,
     **Télécharger la liste (Excel)**, puis **Tout purger…** (*réservé à
     l'administrateur*) une fois la liste exploitée. Voir [Guide Admin](Guide-Admin#jeux-demandés).
   Voir [Module Statistiques](Module-Statistiques#pour-les-achats).
8. **Compléter les catégories manquantes** (`/stats`, section **Ce qui
   plaît**) : la phrase sous **Par catégorie** dit combien de prêts portent
   sur des jeux sans catégorie, et échappent donc au tableau.
   **Télécharger l'Excel**, feuille **Sans catégorie** : c'est la liste de
   travail, les jeux les plus prêtés en tête. Pour chacun, depuis le tableau
   de bord d'administration, **Rechercher un jeu**, l'ouvrir, cocher ses
   catégories dans **Modifier la fiche**, puis **Enregistrer la fiche**
   (voir [Corriger la fiche d'un jeu](Guide-Admin#corriger-la-fiche-dun-jeu)).
   Le tableau se met à jour aussitôt, même pour l'édition passée. Les
   tableaux **Par nombre de joueurs** et **Par âge conseillé** disent ensuite
   quels publics viennent emprunter.
   Voir [Module Statistiques](Module-Statistiques#ce-qui-plaît).
9. **Relire l'organisation** (`/stats`, section **Organisation**, réservée
   aux bénévoles) : le nombre d'**erreurs de prêt** et de **retours non
   scannés** dit où la formation des bénévoles peut porter ; le tableau
   **Signalements du carnet** dit ce qui reste **À traiter** avant la
   prochaine édition (lien **Ouvrir le carnet de maintenance**).
10. **Faire remettre en route les mises à jour automatiques du serveur**,
   suspendues la veille de l'événement (voir [Déploiement](Deploiement)).
   Tant qu'elles restent en pause, le serveur ne reçoit plus aucun
   correctif de sécurité.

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
