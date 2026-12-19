# Accès et jeton

Cette page explique **qui peut voir quoi**, et **qui peut agir**, dans
l'application. C'est une lecture utile pour comprendre le système avant de
distribuer un accès ou de le renouveler.

Le schéma ci-dessous résume les quatre niveaux et ce que chacun débloque.

```mermaid
flowchart LR
    V["👤 Visiteur<br/>rien à activer"] --> VP["Catalogue<br/>Fiches de jeux<br/>Tournois : inscription<br/>Planning publié"]

    B["🙋 Bénévole<br/>a ouvert le lien d'activation"] --> VP
    B --> BP["Scanner<br/>Prêter / Rendre<br/>Statistiques<br/>Mode rangement<br/>Gérer les tournois<br/>N° de pochette visibles"]

    R["🗂️ Bureau<br/>mot de passe du bureau"] --> VP
    R --> BP
    R --> RP["Fiches de jeux, étiquettes QR<br/>Événement, programme<br/>Planning : ajustement<br/>Rendez-vous<br/>Jeton : prolonger"]

    A["🔑 Administrateur<br/>mot de passe administrateur"] --> VP
    A --> BP
    A --> RP
    A --> AP["Catalogue : import / export<br/>Sauvegarde<br/>Jeton : réinitialiser<br/>Réglages<br/>Purges"]
```

Les accès sont **indépendants** : le bureau ou un administrateur connecté
peut tout faire sans avoir activé le lien bénévole ; un bénévole n'obtient jamais
l'administration en activant son lien.

## Pourquoi pas de comptes individuels ?

La plupart des applications demandent à chaque personne de créer un
compte avec un identifiant et un mot de passe personnel. Ce n'est pas le
choix fait ici, volontairement.

L'association fait confiance à ses bénévoles : la distinction utile n'est
pas « qui es-tu, précisément », mais seulement **« es-tu un visiteur, ou un
bénévole actif ce jour-là »**. Un système de comptes individuels
apporterait de la complexité (créer un compte à chaque bénévole, gérer les
mots de passe oubliés, les révoquer un par un…) sans bénéfice réel pour ce
besoin. Le choix retenu est donc un **secret partagé** entre tous les
bénévoles d'une même édition, distribué une fois par an et changé l'année
suivante.

## Les quatre niveaux d'accès

### 1. Visiteur (public)
Personne n'a besoin de rien activer pour : consulter le catalogue des
jeux, voir la fiche d'un exemplaire, voir la liste des tournois et s'y
inscrire, ou regarder l'écran de salle. C'est de la pure consultation, sans
aucune action possible qui modifierait quoi que ce soit. Les statistiques
sont réservées aux bénévoles, sauf si l'administrateur les a rendues visibles par
tous (voir [Module Statistiques](Module-Statistiques)).

### 2. Bénévole (jeton)
Un bénévole qui a **activé son accès** (voir plus bas) peut, en plus de
tout ce que voit un visiteur : scanner les jeux, enregistrer des prêts et
des retours, consulter les statistiques, gérer les tournois et le planning
bénévole. C'est ce niveau
d'accès qui est protégé par le **jeton**.

### 3. Bureau (mot de passe du bureau)
Un cran au-dessus du bénévole : la personne connectée sur `/admin` avec le
**mot de passe du bureau**, s'il a été défini, tient la gestion courante —
fiches de jeux et étiquettes, nom et date de l'événement, programme,
planning, rendez-vous — et peut **prolonger** l'accès bénévole. Son
téléphone reste connecté d'un jour sur l'autre. La liste exacte est dans le
[guide administrateur](Guide-Admin), « Ce que le bureau peut ouvrir ».

### 4. Administrateur (mot de passe administrateur)
En plus de tout ce que fait le bureau, la personne connectée avec le **mot
de passe administrateur** importe le catalogue et gère les sauvegardes,
réinitialise le jeton bénévole, règle l'identité et active ou désactive des
modules entiers, clôture l'événement et efface définitivement (toutes les
purges). C'est aussi elle qui pose le mot de passe du bureau.

Le bureau comme l'administrateur ont **automatiquement** accès aux écrans
bénévole (prêt, scanner…) sans avoir besoin d'activer le jeton en plus.

### Savoir sous quel niveau on est
Sur ordinateur, votre niveau d'accès s'affiche en petit, en haut à droite du
bandeau : **Bénévole**, **Bureau** ou **Administrateur** (le plus élevé quand
plusieurs sont ouverts sur le même poste). Un visiteur n'a rien d'affiché.
Sur téléphone et tablette, cette mention n'apparaît pas.

## La différence entre le jeton et le mot de passe

Ce sont deux mécanismes différents, à ne pas confondre :

| | **Jeton bénévole** | **Mot de passe administrateur** |
|---|---|---|
| Sert à | Autoriser les écrans de prêt, scan, gestion des tournois/planning | Ouvrir l'espace `/admin` |
| Forme | Une longue chaîne aléatoire (43 caractères), pas destinée à être mémorisée | Un mot de passe classique, choisi et mémorisable |
| Comment on l'obtient | En ouvrant un **lien d'activation** une fois (le téléphone s'en souvient ensuite) | En le tapant à chaque connexion sur `/admin` |
| Qui l'utilise | Tous les bénévoles de l'édition en cours | Une poignée de personnes du bureau |
| Durée de vie | Limitée dans le temps (voir plus bas) | Pas de limite automatique, changeable à volonté |

Le jeton n'est pas un mot de passe « humain » : il est trop long et trop
aléatoire pour être deviné ou trouvé par tâtonnement, contrairement à un
mot de passe court. En contrepartie, il n'a pas besoin d'être mémorisé :
c'est un simple lien à ouvrir une fois.

## Distribuer le lien d'activation

Depuis `/admin` → « Accès bénévole » (voir aussi le
[Guide administrateur](Guide-Admin)), un administrateur peut :

- consulter le **lien d'activation** en vigueur (de la forme
  `https://.../acces?jeton=...`) ;
- le **partager** directement par WhatsApp, e-mail ou SMS (des boutons
  pré-remplissent le message), ou le copier pour Discord ;
- le diffuser sur le canal de communication habituel des bénévoles.

Chaque bénévole n'a qu'à **ouvrir ce lien une fois**, depuis son téléphone :
l'appareil s'en souvient ensuite (un petit fichier déposé dans le
navigateur), et redirige automatiquement vers le scanner.

## Durée de validité et expiration

Un jeton est toujours associé à une **date de fin de validité**, réglable
au moment de sa création ou de sa réinitialisation. **Sans date choisie, la
durée par défaut est d'une semaine** — largement suffisant pour couvrir un
week-end d'événement, sans laisser l'accès ouvert indéfiniment après coup.

Une date **déjà passée** ou **illisible** est refusée à la réinitialisation,
avec un message sur la page de confirmation, la date saisie gardée : l'ancien
lien reste alors valable, rien n'a changé. Seul un
champ **laissé vide** donne la semaine par défaut.

Il y a une nuance importante à connaître :

- **Aucun jeton configuré** (cas rare, essentiellement en développement) →
  accès **ouvert** à tout le monde, sans restriction. Un avertissement
  s'affiche au démarrage de l'application dans ce cas.
- **Un jeton configuré mais dont la date est dépassée** → accès **fermé**,
  pour tous les téléphones à la fois, y compris ceux qui l'avaient déjà
  activé. L'expiration referme l'accès, elle ne l'ouvre jamais.

### Être prévenu avant la date

**Trois jours avant** la date de fin de validité, une ligne **Accès
bénévole** apparaît dans le bloc **À traiter**, en tête du tableau de bord
de l'administration, avec le bouton **Prolonger** ; un message « Attention »
le dit aussi dans la supervision et sur « Accès bénévole ». Il reste affiché
jusqu'à ce que la date soit repoussée.

### Prolonger sans changer le lien

Pour repousser la date de fin de validité, depuis `/admin` → « Accès
bénévole » :

1. Dans **Prolonger sans changer le lien**, remplir **Nouvelle date de fin
   de validité**.
2. Appuyer sur **Prolonger sans changer le lien**.

Le lien d'activation **ne change pas** : rien à rediffuser. Les téléphones
déjà activés **continuent sans rien refaire** — y compris quand la date
était déjà dépassée : dès la prolongation, ils retrouvent leur accès.

Une date déjà passée est refusée, avec un message ; rien n'est alors
modifié.

> **Ne pas confondre avec « Réinitialiser le jeton ».** La réinitialisation
> fabrique un lien entièrement nouveau et coupe **tous** les téléphones, qui
> doivent chacun ouvrir le nouveau lien. C'est le geste pour **retirer**
> l'accès (lien qui a fuité, rotation annuelle), pas pour réparer une date
> dépassée.

```mermaid
flowchart TD
    Q{"Que voulez-vous faire ?"}
    Q -->|"Repousser la date,<br/>garder les mêmes bénévoles"| P["Prolonger sans changer le lien<br/>même lien, personne n'a rien à refaire"]
    Q -->|"Retirer l'accès<br/>(lien qui a fuité, nouvelle année)"| R["Réinitialiser le jeton…<br/>nouveau lien à rediffuser à tous"]
```

### Réinitialiser le jeton

Ce geste coupe tous les téléphones : il est rangé tout en bas de « Accès
bénévole », dans l'encadré rouge **Actions définitives**, et demande une
confirmation sur une page à lui.

1. En bas de « Accès bénévole », toucher **Réinitialiser le jeton…**.
2. Sur la page qui s'ouvre, choisir si besoin une date dans **Valable
   jusqu'au (facultatif)** (vide : une semaine), puis cocher **Je confirme
   vouloir réinitialiser le jeton et déconnecter tous les téléphones**.
3. Toucher le bouton rouge **Réinitialiser le jeton**. Vous revenez sur
   « Accès bénévole », avec le nouveau lien à rediffuser.

![Page de confirmation de la réinitialisation du jeton : ce qui va se passer, date facultative, case à cocher, bouton rouge, Annuler](images/acces-et-token-reinitialiser.png)

**Annuler** ramène à « Accès bénévole » sans rien changer. L'encadré
**Quand faut-il réinitialiser ?**, juste au-dessus du bouton, rappelle les
cas où il ne faut pas le faire.

```mermaid
flowchart LR
    A["Réinitialiser le jeton…<br/>(Actions définitives)"] --> B["Page de confirmation<br/>date facultative, case à cocher"]
    B --> C["Réinitialiser le jeton<br/>(bouton rouge)"]
    C --> D["Nouveau lien à rediffuser"]
    B --> E["Annuler : rien ne change"]
```

**Premier jeton.** Quand aucun jeton n'existe encore, la page « Accès
bénévole » affiche en tête **Créer le jeton…** ; la page de confirmation
s'appelle alors **Créer le jeton**, avec un bouton vert, puisque personne
n'est encore connecté.

### Ce que voit le bureau

Connecté avec le mot de passe du bureau, « Accès bénévole » ne montre que
le lien d'activation, ses boutons de partage (**Copier le lien**,
WhatsApp, e-mail, SMS, Discord), la date de fin de validité et
**Prolonger sans changer le lien**. La liste des appareils, leurs libellés
et **Réinitialiser le jeton…** restent à l'administrateur. En cas de fuite
du lien, prévenir l'administrateur : lui seul peut le réinitialiser.

## Rotation annuelle

Chaque année, avant un nouvel événement, il faut **régénérer le jeton**
depuis `/admin` → « Accès bénévole », par **Réinitialiser le jeton…** (voir
plus haut). Cela crée un nouveau jeton aléatoire
et **invalide immédiatement tous les anciens accès activés** — y compris
ceux des téléphones qui avaient gardé le jeton de l'année précédente. C'est
le mécanisme de sécurité principal : un ancien bénévole qui ne participe
plus perd son accès automatiquement, sans qu'il faille le révoquer un par
un.

## La liste des appareils

Sur la même page `/admin` → « Accès bénévole », sous le lien d'activation
et la prolongation, figure la liste des **appareils** qui s'en sont servis. Chacun y est
désigné par six caractères tirés au hasard, du genre `3F1A9C`.

En haut de la liste, un compteur : **« 12 appareils bénévoles actifs »**.
C'est l'information la plus utile le jour de l'événement — elle dit combien
de téléphones ont réellement ouvert le lien, ce qu'aucun autre écran ne
savait indiquer jusqu'ici.

### Un appareil peut être à la fois bénévole et administration

Le téléphone d'un membre du bureau qui a d'abord ouvert le lien d'activation
bénévole, puis s'est connecté en administration, apparaît avec **les deux
badges** dans la colonne « Rôle » : `Bénévole` et `Administration`. C'est le
même appareil, avec ses deux accès actifs en même temps — il compte alors
dans le total des « appareils bénévoles actifs » ci-dessus, en plus d'être
connecté à l'administration.

Un appareil connecté avec le **mot de passe du bureau** (voir le
[guide administrateur](Guide-Admin), « Le mot de passe du bureau ») porte
de même le badge `Bureau`, seul ou à côté des autres.

### La colonne « Dernière activité »

Chaque ligne indique quand cet appareil a servi pour la dernière fois. Cette
date est lue dans le [journal d'activité](Journal-Activite), qui ne conserve
que les lignes les plus récentes.

Un **tiret** dans cette colonne veut donc dire **« rien de récent »**, et
non « cet appareil n'a jamais servi ». Deux situations donnent le même
tiret : un appareil qui a activé l'accès sans rien faire depuis, et un
appareil actif il y a longtemps, dont les lignes sont sorties de la fenêtre
conservée. L'application ne peut pas les distinguer, et préfère ne rien
affirmer plutôt que d'affirmer à tort.

### Ce que cet identifiant dit — et ne dit pas

Il dit **« c'est le même téléphone »**. Il ne dit jamais **« c'est le
téléphone de Marie »** : il est tiré au hasard au moment de l'activation et
n'est rattaché à rien — ni à un nom, ni à un numéro, ni à une adresse
internet. L'application est incapable de faire ce rapprochement, et c'est
voulu (voir [RGPD](Rgpd)).

Le seul moyen de savoir à qui appartient un appareil est de **le lui
demander** : chaque bénévole peut lire son propre identifiant en bas de son
écran **Scanner un jeu**. C'est une démarche volontaire, de personne à
personne.

### Nommer un appareil

Le champ **Libellé** permet d'écrire à côté d'un identifiant ce qu'il
désigne, pour s'y retrouver d'un coup d'œil : « comptoir 2 », « accueil »,
« table tournois ». Taper le libellé, puis toucher **Enregistrer** sur la
même ligne. Sur téléphone, chaque appareil est une carte, le champ et son
bouton en bas.

> ⚠️ Ce libellé désigne un **poste**, jamais une **personne**. Écrire
> « téléphone de Marie » ferait entrer un nom dans une base qui n'en
> contient aucun, et défairait en une frappe le raisonnement décrit dans la
> page [RGPD](Rgpd). Les appareils sont partagés et l'application n'a pas
> besoin de savoir qui les tient.

### Appareils périmés

Sous la liste, un volet repliable regroupe les appareils qui ne peuvent
plus rien enregistrer, avec la raison :

| Mention | Ce qui s'est passé |
|---|---|
| **Validité dépassée** | La date de fin de validité du jeton est passée pour cet appareil |
| **Jeton renouvelé depuis** | Le jeton a été réinitialisé : cet appareil a été activé avec l'ancien |
| **Session fermée** | Poste d'administration dont la session est terminée (déconnexion, ou redémarrage de l'application), ou poste du bureau déconnecté (déconnexion, ou mot de passe du bureau changé ou retiré) |

Ce qui le fait redevenir actif dépend de la mention :

- **Validité dépassée** : prolonger le jeton (voir « Prolonger sans changer
  le lien » plus haut). L'appareil reprend sans que la personne ait rien à
  refaire. Rouvrir le lien, en revanche, **ne sert à rien** tant que la date
  n'est pas repoussée.
- **Jeton renouvelé depuis** : la personne ouvre le lien d'activation
  **actuel**, celui affiché sur « Accès bénévole ».
- **Session fermée** : se reconnecter à l'administration (avec le mot de
  passe administrateur, ou celui du bureau pour un poste du bureau).

### Pourquoi on ne peut pas couper un seul appareil

C'est la limite à connaître : **il n'existe aucun bouton pour retirer
l'accès à un appareil en particulier**, et ce n'est pas un oubli.

Tous les bénévoles partagent le même jeton. L'application vérifie
simplement que le téléphone présente **le jeton en vigueur** — elle ne
tient pas de liste d'autorisations individuelles, donc il n'y a rien à
retirer à quelqu'un en particulier.

Le seul geste possible est de **réinitialiser le jeton**, ce qui
déconnecte **tous** les téléphones d'un coup : chacun devra rouvrir le
nouveau lien. C'est brutal, mais c'est le seul levier réel — et c'est aussi
exactement ce que fait la rotation annuelle.

Si vous voulez seulement dépanner **une** personne, ne réinitialisez pas :
renvoyez-lui le lien d'activation existant, il lui suffit de l'ouvrir.

## Limitation de débit

Pour se protéger contre une tentative de deviner le jeton ou le mot de
passe par essais répétés, l'application limite le nombre de tentatives de
connexion autorisées par minute et par adresse internet — une protection
« ceinture et bretelles » en complément du jeton lui-même, qui est déjà
suffisamment long pour ne pas être devinable.

Les deux portes ont chacune **leur propre compteur** :

- l'**activation bénévole** reste généreuse, pour que la vague du matin
  passe sans encombre, même quand tous les téléphones de la salle sortent
  par la même connexion internet ;
- la **connexion à l'administration** est plus stricte (10 essais par
  minute). Les activations des bénévoles ne l'épuisent jamais : le bureau
  peut toujours se connecter. Au-delà, l'écran indique combien de secondes
  attendre.

Ce compteur repart à zéro quand le serveur redémarre : c'est un frein, pas
un verrou.

## En résumé

- Pas de comptes individuels : seulement deux secrets partagés (jeton +
  mot de passe), à la mesure de la confiance faite aux bénévoles.
- Le jeton se **distribue par lien**, se **renouvelle chaque année**, et
  **expire tout seul** au bout d'une semaine par défaut — l'administration
  prévient trois jours avant, et la date se **prolonge sans changer le
  lien**.
- La liste des appareils dit **combien** de téléphones sont actifs, jamais
  **qui** les tient — et on ne peut pas en couper un seul.
- Le mot de passe administrateur reste entre les mains d'un nombre
  restreint de personnes du bureau.

## Si ça ne marche pas

- **Une bénévole voit « L'accès bénévole a expiré »** (en ouvrant son lien
  ou en scannant) : son lien n'est pas en cause, la date de fin de validité
  est passée pour tout le monde. Depuis « Accès bénévole », utiliser
  **Prolonger sans changer le lien**. Les téléphones déjà activés reprennent
  seuls ; les autres ouvrent le même lien qu'avant. Ne pas réinitialiser :
  il faudrait rediffuser un nouveau lien à toute l'équipe.
- **Tout fonctionne sur le téléphone du bureau, mais pas sur ceux des
  bénévoles** : le bureau ou l'administrateur connecté passe toujours, même quand
  l'accès bénévole a expiré. Regarder la date sur « Accès bénévole » ou dans
  la supervision, pas le comportement de son propre téléphone.
- **Un seul téléphone ne peut plus scanner, les autres oui** : ce téléphone
  a perdu son accès (données du navigateur effacées, navigation privée,
  autre navigateur). La personne rouvre simplement le lien d'activation
  actuel. Ne pas réinitialiser pour une seule personne.
- **Une bénévole voit « Ce lien d'activation n'est pas valide »** : elle
  ouvre un ancien lien, qui a été remplacé par une réinitialisation (ou un
  lien mal copié). Lui renvoyer le lien affiché sur « Accès bénévole ».
- **« Prolonger sans changer le lien » refuse la date** : la date choisie
  est déjà passée, ou le champ est vide. Choisir une date à venir.
- **La page de confirmation refuse la date** (« déjà passée » ou
  « illisible ») : le jeton n'a pas changé, l'ancien lien marche toujours.
  La date saisie est restée dans le champ : choisir une date à venir dans le
  calendrier, ou vider le champ pour une semaine, recocher la case et
  toucher de nouveau **Réinitialiser le jeton**.
- **« Cochez la case pour confirmer la réinitialisation : le jeton n'a pas
  changé. »** : la case de confirmation n'était pas cochée. La cocher, puis
  toucher de nouveau le bouton.
- **« Aucun jeton n'est actif : il n'y a rien à prolonger »** : il n'existe
  pas encore de lien. Utiliser **Créer le jeton…**, en tête de « Accès
  bénévole ».
- **« Demandez à l'administrateur de créer le jeton. »** : vous êtes
  connecté avec le mot de passe du bureau et aucun lien n'existe encore ;
  seul l'administrateur peut le créer.

## Voir aussi

- [Guide administrateur](Guide-Admin) pour la marche à suivre concrète
  (prolonger ou réinitialiser le jeton, changer le mot de passe).
- [Fonctionnalités](Fonctionnalites) pour combiner ce système d'accès
  avec la visibilité de chaque module.
