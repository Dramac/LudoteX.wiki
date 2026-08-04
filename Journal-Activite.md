# Journal d'activité

Un historique en lecture seule de **qui a fait quoi, et quand** dans
l'application : connexions, changements de réglages, imports, prêts et
retours, actions sur les tournois et le planning. C'est l'outil à ouvrir
quand quelque chose paraît anormal et qu'on veut comprendre ce qui s'est
passé, sans avoir à demander à chacun de se souvenir.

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

## Ce que vous y trouverez

Chaque ligne porte :

- l'**heure** de l'action ;
- **qui** l'a faite — un visiteur, un bénévole, ou un administrateur ;
- l'**appareil**, s'il est connu (le même identifiant à six caractères que
  celui décrit dans [Accès et jeton](Acces-et-Token)) ;
- le **module** concerné (prêt, tournois, planning, administration…) ;
- l'**action** elle-même, en clair (« retour », « tournoi créé »,
  « connexion échouée »…) ;
- l'**objet** sur lequel elle a porté, quand il y en a un (le nom du jeu, du
  tournoi…) ;
- si l'action a **réussi ou échoué** — un échec (« déjà sorti »,
  « occupé »…) est signalé par une pastille orange, c'est justement le genre
  de ligne qu'on vient chercher en cas de souci.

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
- le **jeton bénévole** ni le **mot de passe administrateur** ;
- aucune **adresse internet** (IP) — voir [Accès et jeton](Acces-et-Token)
  pour la raison de ce choix, la même que pour l'identifiant d'appareil.

## Filtrer et rechercher

Un panneau « Filtrer » permet de croiser plusieurs critères à la fois :
module, type de visiteur, action, appareil, une période (« depuis »/« jusqu'à »),
et une recherche de mot dans l'objet (par exemple le nom d'un jeu). Chaque
filtre posé apparaît sous forme de pastille, qu'on retire d'un tap sans
perdre les autres.

L'écran ne montre que les **dernières lignes** du fichier — pas tout
l'historique depuis le début. Pour retrouver quelque chose de plus ancien, un
bouton **« Télécharger le fichier brut »** récupère l'historique complet
disponible, à ouvrir avec un tableur ou à transmettre à la personne
référente technique.

## Si ça ne marche pas

**« Aucune activité enregistrée pour l'instant »** — ce message n'est pas
une erreur : soit l'application vient d'être installée ou relancée, soit
aucune action n'a encore eu lieu depuis. Rien à faire, la première action
enregistrée fera apparaître la première ligne.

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
