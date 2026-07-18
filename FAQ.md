# FAQ — Questions fréquentes

## Un jeu n'est pas dans le catalogue

Cela peut arriver pour un jeu récemment ajouté au parc, ou pas encore
importé. Un administrateur peut créer sa fiche à la volée depuis `/admin` →
« Créer un jeu » (voir [Guide administrateur](Guide-Admin.md)), ce qui
génère aussitôt un identifiant et permet d'imprimer son étiquette. Si
plusieurs jeux manquent d'un coup, il est plus rapide de préparer un
fichier CSV et de l'importer en une fois depuis « Base de données ».

## Le QR code ne scanne pas

Quelques pistes, dans l'ordre :

1. Vérifier que le navigateur a bien reçu l'autorisation d'utiliser la
   caméra (certains navigateurs redemandent l'autorisation après une mise
   à jour, ou si elle a été refusée par erreur).
2. Réessayer en approchant ou en éloignant légèrement le téléphone, ou en
   améliorant l'éclairage sur l'étiquette.
3. Si le scanner intégré à l'application ne fonctionne décidément pas sur
   ce téléphone, utiliser l'**appareil photo natif** du téléphone (celui
   utilisé pour prendre des photos) pour scanner le même QR code, puis
   ouvrir le lien qu'il propose.
4. Si l'étiquette elle-même est abîmée ou illisible, un administrateur peut
   la réimprimer à l'identique depuis la fiche admin du jeu (voir
   [Guide administrateur](Guide-Admin.md)).

## J'ai oublié de scanner un retour

Pas de panique : quand le jeu revient réellement au comptoir, scanner la
boîte comme d'habitude. L'écran affichera « déjà sorti » puisque le retour
précédent n'a pas été enregistré ; utiliser alors le bouton
**« Le re-prêter »**, qui clôture automatiquement l'ancien prêt et démarre
un nouveau prêt avec un nouveau numéro de pochette. Voir
[Module Prêt](Module-Pret.md) pour le détail de ce mécanisme.

## Comment réimprimer une étiquette ?

Depuis `/admin` → rechercher le jeu concerné → sa fiche admin propose,
pour chaque exemplaire, une étiquette individuelle prête à imprimer,
strictement identique à l'originale (même QR code, donc aucun risque de
casser un lien déjà collé sur une boîte). Voir
[Guide administrateur](Guide-Admin.md).

## Pourquoi la supervision dit qu'il n'y a aucune sauvegarde ?

Le bloc « Sauvegarde » de la page `/admin/supervision` (voir
[Guide administrateur](Guide-Admin.md)) ne regarde qu'un seul dossier
précis sur le serveur, `data/sauvegardes/` — pas les sauvegardes faites
d'une autre façon. Télécharger un zip complet depuis « Données &
sauvegarde » ne remplit **pas** ce dossier : ce fichier part directement
dans le navigateur, sans être déposé sur le serveur. Seule la
**sauvegarde automatique quotidienne**, réglée une fois sur le serveur
(voir [Déploiement](Deploiement.md)), alimente ce dossier — c'est elle
qu'il faut vérifier si ce bloc reste orange.

## Mon accès bénévole ne fonctionne plus

Le jeton bénévole a une **durée de validité limitée** (une semaine par
défaut) et il est **régénéré chaque année**. Si l'accès ne fonctionne plus
d'une année sur l'autre, ou après la date de fin de validité annoncée,
c'est normal : il faut réactiver l'accès avec le **nouveau lien** transmis
par l'association. Voir [Accès et jeton](Acces-et-Token.md).

## Puis-je m'inscrire à un tournoi sans donner mon e-mail ?

Oui, l'e-mail est **toujours optionnel** à l'inscription à un tournoi. Un
pseudo suffit. L'e-mail, s'il est renseigné, ne sert qu'à recevoir le code
de désinscription au moment de l'inscription — il n'est jamais conservé en
base. Voir [Module Tournois](Module-Tournois.md) et [RGPD](Rgpd.md).

## J'ai perdu mon code de désinscription à un tournoi

Comme l'adresse e-mail n'est pas conservée, il n'est malheureusement pas
possible de renvoyer le code automatiquement. Un bénévole peut retirer
manuellement une inscription depuis l'écran de gestion du tournoi
concerné.

## Comment savoir sur quel poste je suis prévu pendant l'événement ?

Depuis « Mon planning » (module Planning bénévole), avec le code personnel
reçu après avoir répondu au questionnaire de disponibilités. Voir
[Module Planning bénévole](Module-Planning.md).

## Où trouver de l'aide sans quitter l'application ?

Le lien **Aide** du menu, en haut de chaque page, ouvre `/aide` : un sommaire
qui mène à l'explication qui vous concerne — prêter et rendre un jeu,
s'inscrire à un tournoi, déclarer ses disponibilités, ranger les boîtes.

Les administrateurs disposent en plus de `/admin/aide`, accessible par
l'entrée **❓ Aide** du tableau de bord : avant, pendant, après l'événement,
et les rattrapages en cas de problème.

## Voir aussi

- [Guide bénévole](Guide-Benevole.md)
- [Guide administrateur](Guide-Admin.md)
