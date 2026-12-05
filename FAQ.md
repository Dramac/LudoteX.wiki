# FAQ — Questions fréquentes

## Un jeu n'est pas dans le catalogue

Cela peut arriver pour un jeu récemment ajouté au parc, ou pas encore
importé. Un administrateur peut créer sa fiche à la volée depuis `/admin` →
« Créer un jeu » (voir [Guide administrateur](Guide-Admin)), ce qui
génère aussitôt un identifiant et permet d'imprimer son étiquette. Si
plusieurs jeux manquent d'un coup, il est plus rapide de préparer un
fichier CSV et de l'importer en une fois depuis **Catalogue et sauvegardes**
(thème « Données » de l'administration).

## Une fiche de jeu contient une erreur

Un administrateur la corrige directement : administration → **Rechercher un
jeu** → ouvrir le jeu → **Modifier la fiche** → **Enregistrer la fiche**. Les
QR codes déjà collés restent valables, même si le nom change. Si la
correction touche à ce qui est imprimé, la fiche propose de réimprimer les
étiquettes. Détail dans le [Guide administrateur](Guide-Admin).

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
4. Taper le **code de la boîte** dans la section **Saisie manuelle**, sous la
   caméra du scanner. Ce code est le grand nombre imprimé dans le cadre du bas
   de l'étiquette. Les zéros du début et les majuscules n'ont pas
   d'importance : `42` retrouve `042`. Si le code contient une lettre, presser
   **Le code de ma boîte contient une lettre — afficher le clavier complet**.
   La fiche qui s'ouvre porte un bandeau bleu nommant la boîte et le jeu :
   le lire avant d'agir, car une touche à côté mène à une autre boîte qui
   existe. **Ressaisir le code de la boîte** ramène au scanner.
5. Si l'étiquette elle-même est abîmée ou illisible, un administrateur peut
   la réimprimer à l'identique depuis la fiche admin du jeu (voir
   [Guide administrateur](Guide-Admin)).

## J'ai oublié de scanner un retour

Pas de panique : quand le jeu revient réellement au comptoir, scanner la
boîte comme d'habitude. L'écran affichera « déjà sorti » puisque le retour
précédent n'a pas été enregistré ; utiliser alors le bouton
**« Le re-prêter »**, qui clôture automatiquement l'ancien prêt et démarre
un nouveau prêt avec un nouveau numéro de pochette. Si la pochette qu'on vous
demande de vérifier contient encore une pièce d'identité, presser
**« Pochette pas vide — prévenir le bureau »**. Voir
[Module Prêt](Module-Pret) pour le détail de ce mécanisme. Dans les
statistiques, ce prêt compte, mais pas sa durée : voir
[Module Statistiques](Module-Statistiques).

## Une personne rend un jeu et en reprend un autre tout de suite — faut-il lui rendre sa pièce d'identité ?

Non, ce n'est plus nécessaire : sur l'écran du jeu qu'elle rapporte, presser
le premier bouton, en vert, **« Rendre et prêter un nouveau jeu sans retour PI »**.
Un écran caméra s'ouvre pour scanner le nouveau jeu, un écran de
confirmation affiche les deux jeux avant tout enregistrement, puis le
résultat rappelle, avec un numéro qui n'est ni vert ni bleu, que la pièce
d'identité reste en place — elle
n'a jamais besoin de sortir de sa pochette. Voir
[Module Prêt](Module-Pret) pour le déroulé complet.

Si elle vous tend d'abord le jeu qu'elle **veut**, l'écran dit
« Disponible » : presser **Échanger contre un jeu rendu**, sous **Prêter**,
puis scanner le jeu qu'elle rapporte. Le résultat est le même.

## Comment réimprimer une étiquette ?

Depuis `/admin` → rechercher le jeu concerné → sa fiche admin propose,
pour chaque exemplaire, une étiquette individuelle prête à imprimer,
strictement identique à l'originale (même QR code, donc aucun risque de
casser un lien déjà collé sur une boîte). Voir
[Guide administrateur](Guide-Admin).

## Pourquoi la supervision signale-t-elle la sauvegarde ?

Le bloc « Sauvegarde » de la page `/admin/supervision` (voir
[Guide administrateur](Guide-Admin)) ne regarde que la **sauvegarde de
routine**, celle que le serveur fait seul deux fois par jour, à 3h et à
15h (heure du serveur). Il passe en « Attention » quand il n'en trouve
aucune, ou quand la dernière a plus de 14 heures : un passage a été manqué.

Deux choses ne comptent **pas** : un filet de sécurité (posé avant une mise
à jour ou avant une restauration), qui sert à revenir en arrière, et un
zip téléchargé depuis « Catalogue et sauvegardes », qui part directement dans
le navigateur sans être déposé sur le serveur. Si ce bloc reste en
« Attention », c'est la sauvegarde automatique qu'il faut
faire vérifier (voir [Déploiement](Deploiement)).

## Comment récupérer la sauvegarde faite avant une restauration ?

Depuis **Catalogue et sauvegardes**, section « Archives du serveur » :
**Télécharger** la ligne **Filet avant restauration** la plus récente, puis
la restaurer depuis la même page, dans **Actions définitives** :
choisir le fichier, cocher la case **Je remplace toutes les données par
cette sauvegarde**, puis **Restaurer**. Ce filet est effacé du serveur au bout de
30 jours. Voir [Guide administrateur](Guide-Admin), « Récupérer une archive
du serveur ».

## Mon accès bénévole ne fonctionne plus

Tout dépend du message affiché :

- **« L'accès bénévole a expiré »** : la date de fin de validité est passée,
  pour tous les téléphones à la fois. Votre lien n'est pas en cause et il
  est inutile d'en chercher un autre : **prévenez le bureau**, qui peut
  prolonger l'accès sans changer le lien. Vous reprenez ensuite sans rien
  refaire.
- **« Ce lien d'activation n'est pas valide »** : ce lien a été remplacé.
  C'est le cas d'une année sur l'autre, le jeton étant **régénéré chaque
  année**. Demandez le lien actuel au bureau.
- **« Cet écran (prêt / retour, scanner, jeux sortis) est réservé aux bénévoles »**, avec
  l'invitation à ouvrir le lien d'activation, alors que vous aviez activé votre
  téléphone : il ne s'en souvient plus (données du navigateur effacées,
  navigation privée, autre navigateur). Rouvrez le lien d'activation.

Voir [Accès et jeton](Acces-et-Token).

## Dois-je donner mon e-mail pour m'inscrire à un tournoi ?

Non : **aucune adresse e-mail n'est demandée**, un pseudo (ou un nom
d'équipe) suffit. Juste après l'inscription, un **code de désinscription**
s'affiche à l'écran — un bouton **Copier le code** permet de le mettre de
côté en un tap. C'est ce code, et lui seul, qui permet de se désinscrire
ensuite. Voir [Module Tournois](Module-Tournois) et [RGPD](Rgpd).

## J'ai perdu mon code de désinscription à un tournoi

Le code n'est affiché qu'une seule fois, à l'inscription : il n'est
malheureusement pas possible de le retrouver automatiquement après coup.
Un bénévole peut retirer manuellement une inscription depuis l'écran de
gestion du tournoi concerné, ce qui permet de se réinscrire.

## Comment savoir sur quel poste je suis prévu pendant l'événement ?

Depuis « Mon planning » (module Planning bénévole), avec le code personnel
reçu après avoir répondu au questionnaire de disponibilités. Voir
[Module Planning bénévole](Module-Planning).

## Le wifi a coupé (ou le site ne répond plus) en plein prêt

Ne pas appuyer encore et encore. Continuer sur la feuille de secours : pour
chaque geste, le code de la boîte, « prêt » ou « retour », et le numéro de la
pochette. Quand le site revient, une personne recopie la feuille dans
l'application, dans l'ordre, avant tout nouveau prêt. Le détail, dont ce qu'il
faut faire quand le numéro affiché diffère de celui de la feuille :
[Si le site ne répond plus](Si-le-site-ne-repond-plus).

## Où trouver de l'aide sans quitter l'application ?

L'entrée **Aide** du menu ouvre `/aide` (sur téléphone : **Plus**, en bas
de l'écran, puis **Aide** ; sur ordinateur, en haut de la page) : un sommaire
qui mène à l'explication qui vous concerne — prêter et rendre un jeu,
s'inscrire à un tournoi, déclarer ses disponibilités, ranger les boîtes.

Les administrateurs disposent en plus de `/admin/aide`, accessible par
l'entrée **❓ Aide** de l'administration (thème « Réglages ») : avant,
pendant, après l'événement,
et les rattrapages en cas de problème.

## Voir aussi

- [Guide bénévole](Guide-Benevole)
- [Guide administrateur](Guide-Admin)
