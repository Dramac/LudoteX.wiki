# Journal d'activité

Un historique en lecture seule de **qui a fait quoi, et quand** dans
l'application : connexions, changements de réglages, imports, sauvegardes
restaurées. C'est l'outil à ouvrir quand quelque chose paraît anormal et
qu'on veut comprendre ce qui s'est passé, sans avoir à demander à chacun de
se souvenir.

Il se trouve dans `/admin` → « Journal d'activité ».

## À quoi ça sert

Deux moments où ce journal est utile :

- **En cas de doute pendant ou après l'événement** — un jeu marqué comme
  déjà sorti alors que personne ne se souvient l'avoir prêté, une
  réinitialisation d'accès dont on ne sait plus qui l'a demandée, une
  tentative de connexion administrateur ratée qui interroge. Le journal
  répond « quoi, quand, par quel type de visiteur ».
- **Pendant les essais avant l'événement**, pour voir défiler l'activité au
  fil de l'eau et vérifier que tout se comporte comme prévu.

## Comment se lit une ligne

Chaque ligne porte :

- l'**heure** de l'action ;
- **qui** l'a faite — un visiteur, un bénévole, le bureau (connecté avec le
  mot de passe du bureau), ou un administrateur ;
- l'**appareil**, s'il est connu (le même identifiant à six caractères que
  celui décrit dans [Accès et jeton](Acces-et-Token)) ;
- le **module** concerné (administration, catalogue, rangement, écran de
  salle, planning…) ;
- l'**action** elle-même, en clair (« connexion échouée », « annonce
  posée », « import CSV »…) ;
- l'**objet** sur lequel elle a porté, quand il y en a un (le nom du jeu,
  la durée d'une annonce, le nom du fichier importé…) ;
- si l'action a **réussi ou échoué** — un échec est signalé par une
  pastille orange, c'est justement le genre de ligne qu'on vient chercher en
  cas de souci.

## Quelles actions sont enregistrées

Le journal enregistre les gestes d'**administration et de configuration**
(ceux dont l'application ne gardait aucune trace avant ce journal), ceux des
modules **tournois, programme et planning** (dont seul l'état final était
gardé jusque-là, jamais l'historique des changements), et ceux du **prêt**
(en plus des statistiques, qui gardent tout l'historique mais pas le nom du
jeu ni les échecs) :

| Ce qui est enregistré | Exemples de lignes |
|---|---|
| Connexions à l'administration, **réussies et ratées** | « connexion réussie », « connexion échouée » |
| Accès bénévole | « jeton réinitialisé », avec sa nouvelle date de validité |
| Mot de passe administrateur changé | réussite comme échec (ancien mot de passe faux, nouveau trop court, confirmation différente) |
| Mot de passe du bureau | « mot de passe du bureau changé », réussite comme échec (trop court, identique à celui de l'administrateur, confirmation différente), et « mot de passe du bureau retiré » — jamais le mot de passe lui-même |
| Catalogue | « import CSV » avec le nom du fichier, « jeu créé », « exemplaire ajouté » ; « données BGG récupérées » pour un jeu (son nom), ou pour un lot depuis l'écran **Rechercher un jeu** (les **nombres** de fiches récupérées, d'images de boîte copiées et de restantes) — en cas d'échec, la raison (« BoardGameGeek demande d'attendre »…), jamais la clé d'accès ; « recherche sur BoardGameGeek » avec le nom de **votre** jeu, **jamais le nom tapé** dans **Chercher un autre nom** ; « jeu relié » (**C'est ce jeu**), « marqué pas sur BGG » et « marque retirée » ; « boîtes rattachées », avec le nom du jeu qui les reçoit, leur nombre et la référence du jeu supprimé, **jamais le nom tapé** dans **Nom de l'autre jeu** ; « boîte retirée » et « boîte remise en service », avec le code de la boîte et le motif choisi dans la liste (perdue, abîmée, donnée ou vendue, autre) ; « QR éphémère nommé » et « nom corrigé », avec le code (`X03`) et le nom du jeu, **jamais un nom refusé** ; « QR éphémère libéré », avec l'ancien et le nouveau code (« X03 → X03-2026 ») et le nom du jeu |
| Sauvegarde | « sauvegarde restaurée », y compris quand l'archive est refusée ; « sauvegarde téléchargée », avec sa nature (**Sauvegarde complète**, **Sauvegarde de routine**, filet…) et, pour une archive du serveur, son nom — jamais son contenu |
| Fin d'événement | « clôture des prêts », avec le nombre de prêts refermés |
| Modules activés ou désactivés | « Tournois → Désactivé » |
| Rangement | changement de contexte, de visibilité, affectation d'emplacement en lot |
| Écran de salle | « annonce posée », avec sa durée d'affichage, et « annonce effacée » (une ligne par annonce, rien quand l'annonce n'était déjà plus affichée) — **jamais le texte de l'annonce**, qui peut nommer quelqu'un, alors même que le message affiché à l'écran le rappelle. Posée ou effacée par un bénévole, la ligne porte « bénévole » et l'appareil ; « annonce ouverte aux bénévoles » (« ouverte » ou « fermée »), quand le bureau coche ou décoche la case ; « alerte posée », « alerte effacée » pour le rappel avant un tournoi — le message enregistré, et seulement quand il change (ajuster les délais d'affichage n'écrit rien). L'affichage du rappel en salle, lui, n'est jamais enregistré : il se calcule tout seul, ce n'est pas une action de quelqu'un |
| Identité | nom, présentation, adresse de contact, adresse du code source, couleur du site, logo, lien BoardGameGeek sur les fiches publiques (« affiché » ou « masqué ») et image de la boîte sur les fiches publiques (« affichées » ou « masquées »), quand ils changent. Le **contenu** n'est pas enregistré pour la présentation, l'adresse de contact et le logo — seulement « renseigné », « effacé », « déposé » ou « retiré » : une adresse e-mail est une donnée personnelle, et le nom d'un fichier téléversé peut en contenir une |
| Date de l'événement | la nouvelle date, ou « effacée » |
| Inscription aux tournois | « visiteurs » ou « benevoles », quand le réglage change |
| **Tournois** | création, modification, suppression, changement d'état, lancement (avec le mode choisi), saisie de résultats, gagnant enregistré ou effacé, purge des gagnants par l'administrateur (leur nombre), ajout/retrait d'un participant, ouverture groupée des tournois du jour — **jamais un pseudo ni un nom d'équipe**, seulement le nom du tournoi |
| **Programme du week-end** | création, modification, suppression, changement d'état d'un élément ; création/modification/suppression d'un type |
| **Planning** | purge d'une édition (le nom de l'édition, jamais celui d'un bénévole), fermeture du questionnaire, publication, préremplissage, modification manuelle d'une case — **jamais un nom de bénévole**, seulement le poste et le créneau concernés |
| **Prêts** | prêt, retour, re-prêt, sortie pour un tournoi, sortie pour une démo, transfert de pochette — avec le **nom du jeu** (que la table des prêts ne garde pas ; pour un transfert, les **deux** noms de jeux, « Catan → Dixit », mais **jamais le numéro de pochette**, comme partout ailleurs dans le journal), et surtout les **échecs** : « déjà sorti », « déjà disponible », un transfert refusé, un conflit d'accès simultané (« occupé ») — c'est un bénévole qui a vu un message inattendu, exactement ce qu'on cherche après coup |
| **Carnet de maintenance** | signalement créé et signalement marqué traité — avec le nom du jeu et la **catégorie** choisie, **jamais le détail libre** ; un envoi refusé (aucune catégorie cochée, ou catégorie retirée entre-temps) est enregistré lui aussi. Créer, renommer ou supprimer une catégorie laisse également une ligne ; l'archiver, la réactiver ou la déplacer dans la liste, non — ce sont des réglages d'affichage, pas des faits qu'on cherche après coup |
| **Tombola** | « tirage » avec sa façon (à la main ou par l'application) et les numéros affichés ; « lot remis », « remise annulée », « erreur de saisie », avec le numéro ; « numéro remplacé », avec l'ancien et le nouveau (« 87 → 78 »). Un geste sans effet (lot déjà remis, formulaire envoyé deux fois, annulation trop tardive) n'écrit rien. Les **numéros y figurent** : un numéro de billet ne désigne personne, l'application ne sait pas qui le détient (voir [RGPD](Rgpd)) |
| Mode formation | réinitialisation des données de démonstration |

Les **consultations ne sont jamais enregistrées** : personne ne saura qui a
regardé le catalogue, une fiche de jeu ou la page d'un tournoi. Un journal
d'actions ne compte pas les visites.

## Ce qu'il ne contient jamais

Ce journal enregistre l'**action**, jamais la **personne** ni le **secret**.
Il ne contient à aucun moment :

- le **numéro de pochette** — une fois un prêt terminé, ce numéro est
  effacé partout ailleurs dans l'application (voir [RGPD](Rgpd)) ; le
  journal ne le fait pas revivre ;
- les **pseudos** de tournoi, les noms d'équipe, ni les noms de bénévoles
  du planning ;
- les **codes personnels** (désinscription d'un tournoi, modification du
  planning) ;
- le **détail libre d'un signalement** — la phrase tapée par un bénévole au
  comptoir est le seul texte libre de l'application côté prêt, et elle reste
  dans le carnet de maintenance ; le journal n'en garde que la catégorie ;
- le **jeton bénévole** ni le **mot de passe administrateur** ;
- aucune **adresse internet** (IP) — voir [Accès et jeton](Acces-et-Token)
  pour la raison de ce choix, la même que pour l'identifiant d'appareil.

## Filtrer et rechercher

Un panneau « Filtrer » permet de croiser plusieurs critères à la fois :
module, type de visiteur, action, appareil, une période (« depuis »/« jusqu'à »),
et une recherche de mot dans l'objet (par exemple le nom d'un jeu). Chaque
filtre posé apparaît sous forme de pastille, qu'on retire d'un tap sans
perdre les autres. **Retirer les filtres**, dans le panneau, ou **Tout effacer**, à côté
des pastilles, les enlève tous d'un coup : rien n'est effacé du journal.

Sur téléphone, le tableau est plus large que l'écran : il défile de gauche à
droite **dans son cadre**, l'heure restant visible à gauche. Au clavier,
atteindre le cadre avec la touche Tab, puis le faire défiler avec les
flèches.

L'écran ne montre que les **dernières lignes** du fichier — pas tout
l'historique depuis le début. Pour retrouver quelque chose de plus ancien, un
bouton **« Télécharger le fichier brut »** récupère l'historique complet
disponible, à ouvrir avec un tableur ou à transmettre à la personne
référente technique.

## « Dernière activité » dans la liste des appareils

La liste des appareils, sur la page **Accès bénévole**, comporte une colonne
**« Dernière activité »** : elle vient de ce journal, et non d'un suivi
séparé.

Un **tiret** dans cette colonne signifie « rien de récent », et non « cet
appareil n'a jamais servi » : le journal ne garde que les lignes les plus
récentes, et un appareil resté discret depuis un moment en sort simplement.
Voir [Accès et jeton](Acces-et-Token).

## Si ça ne marche pas

**« Aucune activité enregistrée pour l'instant »** — ce message n'est pas
une erreur : soit l'application vient d'être installée ou relancée, soit
aucune action n'a encore eu lieu depuis. Rien à faire, la première action
enregistrée fera apparaître la première ligne.

**Je ne vois aucun prêt alors que la journée a été chargée** — vérifiez le
filtre de module (« pret ») et la période choisie ; le journal ne montre que
les dernières lignes du fichier courant (voir « Filtrer et rechercher »
plus haut). Pour l'historique complet des prêts, quelle que soit son
ancienneté, la référence reste [Module Statistiques](Module-Statistiques).

**Une ligne semble manquante ou incomplète** — ce journal est un
complément, pas la source de vérité : les statistiques de prêt (voir
[Module Statistiques](Module-Statistiques)) et les écrans de gestion des
tournois et du planning restent la référence sur l'état réel des données. Le
journal peut, dans de très rares cas, perdre une ligne écrite au moment
précis d'un redémarrage du serveur — sans conséquence sur les données
elles-mêmes, qui ne dépendent jamais de lui.

## Voir aussi

- [Accès et jeton](Acces-et-Token) — l'identifiant d'appareil affiché dans
  ce journal, et comment il est attribué.
- [RGPD](Rgpd) — pourquoi ce journal ne contient jamais de numéro de
  pochette ni de donnée personnelle.
- [Guide administrateur](Guide-Admin) — les autres écrans de l'espace
  d'administration.
