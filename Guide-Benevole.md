# Guide bénévole

Le mode d'emploi du jour J, pour toute personne qui vient prêter main forte
pendant l'événement.

Le geste qui se répète toute la journée, en un coup d'œil :

```mermaid
flowchart TD
    A["Le bénévole scanne<br/>le QR de la boîte"] --> B{"Que dit<br/>l'écran ?"}

    B -->|"Disponible"| C["Bouton principal :<br/>PRÊTER"]
    B -->|"Déjà sorti"| D["Trois boutons"]

    C --> C1["L'appli affiche en grand<br/>le n° de pochette"]
    C1 --> C2["Glisser la pièce d'identité<br/>dans la pochette de ce numéro"]

    C --> X["Ou : ÉCHANGER CONTRE UN JEU RENDU<br/>(la personne rapporte aussi un jeu)"]
    X --> X1["Scanner le jeu rapporté<br/>la pochette ne bouge pas"]
    C --> E["Ou : SORTIR POUR UN TOURNOI<br/>(pas de pièce d'identité,<br/>hors statistiques)"]
    C --> M["Ou : SORTIR POUR UNE DÉMO<br/>(montrer le jeu à une table,<br/>même règle que le tournoi)"]

    D -->|"La personne rapporte le jeu"| F["RENDRE"]
    D -->|"Elle repart aussitôt<br/>avec un autre jeu"| T["RENDRE ET PRÊTER<br/>SANS RETOUR PI"]
    D -->|"Le jeu était déjà revenu<br/>sans être scanné"| G["LE RE-PRÊTER"]

    F --> F1["Rendre la pièce d'identité<br/>de la pochette affichée"]
    T --> T1["Scanner le nouveau jeu<br/>la pochette ne bouge pas"]
    G --> G1["L'ancien prêt est clos<br/>et un nouveau démarre"]
    G1 --> C1

    C2 --> H["Scanner le jeu suivant"]
    F1 --> H
    T1 --> H
    X1 --> H
    E --> H
```

Une version courte est aussi disponible **directement dans l'application**,
sur `/aide` — accessible par l'entrée **Aide** du menu (sur téléphone :
**Plus**, en bas de l'écran, puis **Aide**). Cette page sert de sommaire : elle mène en un clic à l'aide du prêt,
des tournois, du programme, du planning ou du rangement, selon ce que vous
cherchez.

## Se déplacer : le menu

Sur téléphone, le menu est une **barre en bas de l'écran**, toujours visible :

- **Scanner**, **Catalogue** et **Programme**, les gestes les plus
  fréquents, en un appui (**Programme** ouvre la grille par lieu, d'où
  **Programme en liste** mène à la liste). Entre deux éditions, une fois la
  dernière séance passée, **Programme** laisse sa case à **Rendez-vous**
  (si l'association publie ses rendez-vous) et passe dans **Plus** ;
- **Plus** ouvre toutes les autres entrées, rangées par thème : **Au
  comptoir** (Jeux sortis, Carnet), **L'événement** (Tournois, Palmarès,
  Écran de salle, Annonce en salle, Tombola),
  **L'équipe** (Planning, Statistiques) et **Infos** (Nos rendez-vous,
  Aide). Le même bouton, devenu **Fermer**, les replie.

La page où vous êtes est marquée d'un trait et d'un fond teinté. Pendant que
vous tapez dans un champ (code d'une boîte, recherche), la barre s'efface
pour laisser la place au clavier ; elle revient dès que vous touchez ailleurs.

Sur ordinateur, il n'y a pas de barre : le menu est en haut de la page. Les
entrées du comptoir y sont directement — **Scanner**, **Catalogue**, **Jeux
sortis**, **Carnet**, **Tournois**, **Annonce en salle** (et **Administration**
pour le bureau connecté) — puis **Plus** ouvre les autres en dessous, rangées
par thème comme sur téléphone. Un clic ailleurs ou la touche **Échap** le
referme. **À propos** est au pied de chaque page.

Sur ordinateur toujours, le **Catalogue**, **Jeux sortis**, le **Carnet** et
**Jeux demandés** ont en plus un bandeau à gauche, **Jeux et boîtes**, pour
passer de l'un à l'autre : **Catalogue**, puis **Au comptoir** (**Jeux
sortis**, **Carnet**, **Noter un jeu demandé**). Le carnet n'y figure que
s'il figure aussi dans le menu.

De même, la liste des **Tournois**, la gestion d'un tournoi et la liste
**Programme et tournois** ont un bandeau à gauche, **Tournois et
programme** : **Tournois**, puis **Préparer** (**Nouveau tournoi**,
**Programme et tournois**, **Publier le programme**), **Pendant
l'événement** (**Ouvrir les tournois du jour**, **Grille par lieu**,
**Palmarès**) et **Aide** (**Aide des tournois**, **Aide du programme**).
Une entrée des tournois n'y figure que si les tournois figurent dans le
menu.

```mermaid
flowchart LR
    B["Barre du bas"] --> S["Scanner"]
    B --> C["Catalogue"]
    B --> P["Programme"]
    B --> Plus["Plus"]
    Plus --> T["Les autres entrées,<br/>rangées par thème"]
```

### Si ça ne marche pas

- **Pas de barre en bas de l'écran** : la fenêtre est large (ordinateur) —
  le menu est alors en haut de la page. Ou un champ de saisie est actif :
  toucher en dehors du champ.
- **Sur ordinateur, une entrée n'est pas en haut** : cliquer sur **Plus**.
- **Pas de bandeau à gauche du catalogue ou des tournois** : la fenêtre est
  trop étroite (élargissez-la), ou votre appareil n'est pas activé (voir le
  §1). Sans activation, ces pages sont celles des visiteurs, sans bandeau.
- **Pas de case Scanner** : votre téléphone n'est pas activé (voir le §1).
- **Une entrée manque dans Plus** : l'administrateur a masqué ou désactivé ce
  module (voir [Fonctionnalités](Fonctionnalites)).

## 1. Activer son accès (une seule fois par édition)

Avant de pouvoir scanner quoi que ce soit, il faut activer son téléphone :

![Écran Scanner un jeu, ouvert juste après le lien d'activation, avec le cadre de la caméra](images/guide-benevole-activation-lien.png)

1. Ouvrir le **lien d'activation** transmis par l'association (envoyé par
   WhatsApp, e-mail ou SMS avant l'événement).
2. C'est tout — le téléphone s'en souvient. Une nouvelle page s'ouvre
   automatiquement sur le scanner.

Cet accès reste valable un certain temps (voir
[Accès et jeton](Acces-et-Token)), généralement toute la durée de
l'événement. Pas besoin de le refaire à chaque prêt.

### Si ça ne marche pas

- **« L'accès bénévole a expiré »** : ce n'est pas votre lien qui est en
  cause, l'accès est fermé pour tout le monde. Prévenez le bureau : dès
  qu'il l'a prolongé, vous reprenez sans rien refaire.
- **« Ce lien d'activation n'est pas valide »** : le lien a été remplacé ou
  mal copié. Demandez le lien actuel au bureau.
- **« Cet écran (prêt / retour, scanner, jeux sortis) est réservé aux bénévoles »**, avec
  l'invitation à ouvrir le lien d'activation, alors que votre téléphone était
  activé : il ne s'en souvient plus (navigation privée, données effacées,
  autre navigateur). Rouvrez le lien d'activation.

## 2. Scanner un jeu

Appuyer sur **Scanner**, première case de la barre en bas de l'écran
(visible une fois l'accès activé ; sur ordinateur, en haut de la page).
Autoriser l'accès à la caméra si le navigateur le demande (une seule fois
par session). Viser le QR code collé sur la boîte du jeu : la page s'ouvre
alors automatiquement sur l'écran de prêt/retour de ce jeu précis.

Tout en bas de cet écran figure l'**identifiant de votre appareil**, six
caractères du genre `3F1A9C`. Il ne sert qu'en cas de dépannage : si
quelqu'un du bureau vous le demande, lisez-le-lui. Il désigne le téléphone,
pas vous — l'application ne sait pas à qui il appartient, et c'est vous
seul qui faites le lien en le donnant.

Si le QR code ne se lit pas — étiquette rayée, mouillée, ou caméra
capricieuse — descendre jusqu'à **Saisie manuelle**, sous la caméra. Taper le
**code de la boîte** dans le champ du même nom, puis presser **Ouvrir la
fiche de prêt**. Ce code est imprimé sur l'étiquette elle-même : c'est le
**grand nombre** du cadre en bas, à gauche du petit code de rangement.

Le champ ouvre un **clavier de chiffres**. Ne pas s'inquiéter des zéros du
début ni des majuscules : taper `42` retrouve la boîte `042`. Si le code de la
boîte contient une lettre, presser **Le code de ma boîte contient une lettre —
afficher le clavier complet**, juste sous le champ : l'écran revient à
l'identique avec les lettres, sans perdre ce qui était déjà tapé.

La fiche qui s'ouvre porte alors un bandeau bleu **« ⌨️ Code tapé au clavier »**
qui nomme la boîte et le jeu : une touche à côté mène à une **autre boîte qui
existe**, et rien d'autre ne le signalerait. Y jeter un œil avant de presser
**Prêter**, et, si ce n'est pas le bon jeu, presser **Ressaisir le code de la
boîte**. Rien n'est enregistré tant qu'aucune action n'a été pressée.

**Au comptoir, sur un ordinateur.** Le scanner fonctionne aussi avec la
webcam d'un ordinateur : présenter l'étiquette de la boîte devant la caméra.
Dans une fenêtre assez large, l'écran se range en trois parties : la caméra
et la **Saisie manuelle** au centre, les **Derniers mouvements** à gauche et
l'**Annonce en salle** à droite (si le bureau l'a ouverte aux bénévoles, voir
le §9). **Derniers mouvements** montre les dix derniers prêts et retours, de
tous les téléphones et ordinateurs, le plus récent en haut : l'heure, ce qui
s'est passé (« Prêté », « Rendu », « Sorti pour un tournoi »…) et le nom du
jeu. Cliquer sur une ligne ouvre l'écran de prêt/retour de cette boîte, par
exemple pour rattraper un retour oublié. Aucun numéro de pochette n'y
figure : l'écran se voit de la file d'attente. La liste est celle du moment
où la page s'est affichée ; elle se met à jour à chaque retour au scanner.

Si la caméra ne fonctionne pas sur un téléphone particulier : utiliser
l'appareil photo natif du téléphone pour scanner le même QR code, puis
ouvrir le lien obtenu. Celui-ci mène à la **fiche publique** du jeu ; y
presser le bouton **« 📷 Prêter / rendre ce jeu »** pour arriver sur l'écran
de prêt/retour. Ce bouton n'apparaît que si l'accès bénévole est activé sur
l'appareil.

## 3. Prêter un jeu

![Écran d'un jeu disponible, avec le bouton Prêter en tête](images/guide-benevole-pret-disponible.png)

Si le jeu scanné est **disponible**, le bouton principal, en vert, est
**Prêter**. En le pressant :

- l'application attribue automatiquement le **plus petit numéro de
  pochette libre** ;
- ce numéro s'affiche en grand à l'écran.

![Écran après un prêt : le numéro de pochette affiché en grand](images/guide-benevole-pret-numero-pochette.png)

Glisser la pièce d'identité de la personne dans la pochette portant ce
numéro, et lui indiquer ce numéro pour la restitution.

Si vous préférez une autre pochette (celle proposée manque, ou vous en
tenez déjà une en main) : presser le bouton **Utiliser une autre pochette**,
juste sous le grand numéro, taper son numéro et presser **Changer**. Si ce numéro
est déjà pris par un autre prêt, l'application le dit et ne change rien.
La pochette d'abord proposée ne sera plus proposée jusqu'à la fin de
l'événement. Si elle est en fait dans la pile, en bon état, presser
**Remettre le n°… en service**, juste sous la phrase qui le dit : votre
prêt garde la pochette choisie, et l'autre sera de nouveau proposée. Les
pochettes écartées se retrouvent aussi en bas de la page **Jeux sortis**.

**La personne rapporte aussi un jeu ?** Si elle vous tend d'abord celui
qu'elle veut emporter, inutile de revenir en arrière : presser **Échanger
contre un jeu rendu**, juste sous **Prêter**, puis scanner le jeu qu'elle
rapporte. Vérifier les deux jeux affichés (« … (rendu) → … (emporté) ») et
presser **Confirmer** : sa pièce d'identité reste dans sa pochette, comme
avec **Rendre et prêter un nouveau jeu sans retour PI** (voir ci-dessous).
Rien n'est enregistré avant **Confirmer**. Si l'écran répond que le jeu
rapporté n'est pas noté sorti, il n'y a pas de pochette à garder : presser
le bouton **Prêter …** qu'il propose. Détail et messages : [Module
Prêt](Module-Pret), « Le visiteur vous tend d'abord le jeu qu'il veut ».

## 4. Rendre un jeu

![Écran d'un jeu déjà sorti, avec ses boutons de transfert et de retour](images/guide-benevole-deja-sorti.png)

Si le jeu scanné est **déjà sorti**, trois boutons apparaissent :

- **Rendre et prêter un nouveau jeu sans retour PI** (le premier, en
  vert) — à utiliser quand la
  personne rapporte un jeu et repart aussitôt avec un autre. La pièce
  d'identité reste dans sa pochette : scanner le nouveau jeu, vérifier les
  deux jeux affichés à l'écran, puis presser **Confirmer**. Rien n'est
  enregistré avant cette confirmation, ce qui laisse le temps de corriger
  un scan de la mauvaise boîte (liens **Rescanner** ou **Annuler**). Le
  résultat affiche le numéro dans la **couleur du site** (ni le vert du
  prêt, ni le bleu du retour), avec la consigne « ne touchez pas à la
  pochette ». Voir [Module Prêt](Module-Pret) pour le détail des trois
  écrans.
- **Rendre** (le deuxième, en orange) — enregistre le retour et rappelle le
  numéro de pochette à restituer à la personne.
- **Le re-prêter** — à utiliser seulement si un retour a été oublié par le
  passé (voir ci-dessous). L'écran demande alors de vérifier que la pochette
  annoncée est bien vide.

## 5. Un retour a été oublié — que faire ?

Si le jeu revient au comptoir alors qu'il apparaît encore comme « sorti »
en base (parce qu'un bénévole a oublié de scanner le retour précédent),
pas d'inquiétude : le bouton **« Le re-prêter »** gère ce cas
automatiquement. Il clôture l'ancien prêt (comme s'il venait d'être rendu),
puis ouvre un nouveau prêt pour la personne qui emprunte maintenant.

Le numéro attribué est **souvent le même qu'avant** : l'application reprend
toujours le plus petit numéro libre, et celui qui vient d'être libéré l'est
la plupart du temps. L'écran demande donc de **vérifier que cette pochette
est bien vide** avant d'y glisser la pièce d'identité. Si la personne
précédente n'est jamais repassée, la sienne peut encore s'y trouver : presser
**« Pochette pas vide — prévenir le bureau »**, sortir cette pièce
d'identité de la pochette et la remettre au bureau.

Vous tenez une autre pochette que celle annoncée ? Le bouton **Utiliser une
autre pochette**, sous le grand numéro, marche comme après un prêt.

**Et si c'est le jeu à emporter qui est marqué « sorti » ?** Cela arrive
pendant un transfert : la personne rapporte un jeu et veut en prendre un
autre dont le retour n'a jamais été scanné. L'écran demande de vérifier la
pochette concernée, puis propose deux boutons :

- **« Pochette vide, je continue »** — le transfert se fait ;
- **« Pochette pas vide — prévenir le bureau »** — rien n'est transféré, le
  bureau est prévenu. Cette fois, **laisser la pièce d'identité dans sa
  pochette** : elle reste rattachée à la boîte. Proposer un autre jeu à la
  personne.

Détail des deux cas : [Module Prêt](Module-Pret), « Une pochette annoncée
vide ne l'est pas ».

## 6. Sortir un jeu pour un tournoi ou une démo

Si un jeu est prélevé pour être utilisé sur une table de tournoi plutôt que
prêté à quelqu'un, utiliser le bouton **« Sortir pour un tournoi »** sur
l'écran du jeu disponible. Aucune pièce d'identité n'est nécessaire dans ce
cas, et ce mouvement n'apparaît pas dans les statistiques de prêt.

![Écran d'un jeu sorti pour une démo, sans numéro de pochette](images/guide-benevole-sortie-demo.png)

Pour **montrer un jeu à une table** (expliquer les règles, animer une
partie de découverte), utiliser de même **« Sortir pour une démo »**, juste
en dessous. Même règle que le tournoi : pas de pièce d'identité, pas de
pochette, hors statistiques. Ne passez plus par « tournoi » pour une démo :
les comptes des tournois en seraient faussés.

Au retour, dans les deux cas, scanner le jeu et presser **Rendre**.

**Plusieurs boîtes pour une même séance** (quatre tables d'Azul) : dans les
deux heures avant le début, le scanner propose **Boîtes à sortir bientôt**.
Toucher **Préparer**, puis scanner les boîtes une à une : chacune sort sans
ouvrir sa fiche, et le compteur avance (« 2 / 4 »). **Arrêter** à tout moment ;
**Pas besoin** si la séance n'en a pas besoin. Détails :
[Sortir les boîtes avant la séance](Module-Tournois#sortir-les-boîtes-avant-la-séance).

Pendant une préparation, un bandeau « 📦 Préparation des boîtes en cours » le
rappelle sur toutes les pages : un scan **ne prête pas**, il sort la boîte pour
la séance. Toucher **Arrêter** avant de reprendre les prêts.

### Si ça ne marche pas

- **Le scanner sort les boîtes au lieu d'ouvrir l'écran de prêt** : une
  préparation est en cours sur ce téléphone. Toucher **Arrêter**, puis rendre
  la boîte sortie par erreur (scanner la boîte, **Rendre**).

- **Vous avez pressé le mauvais des deux boutons** : presser aussitôt
  **Rendre**, puis le bon. La première sortie reste comptée une fois à part
  dans les statistiques, jamais parmi les prêts.
- **« Cet exemplaire était déjà sorti (pochette n°0) »** : la boîte est déjà
  sortie pour un tournoi ou une démo, par un autre bénévole ou par un
  double appui. Rien n'a été dupliqué.

## 7. Signaler qu'une boîte a un problème

Il manque un dé, la règle a disparu, la boîte est déchirée : le signaler
prend trois secondes et évite que le problème soit découvert par le
prochain visiteur, sur sa table.

En bas de l'écran de prêt/retour d'une boîte, presser
**« ⚠️ Signaler un problème »**. Ce lien est disponible **à tout moment**,
même si la boîte n'est ni prêtée ni rendue à cet instant. Choisir une
catégorie (pièce manquante, règle manquante, boîte abîmée…), ajouter
éventuellement un **Détail (facultatif)**, puis presser **« Envoyer le
signalement »**. La catégorie seule suffit si l'on est pressé.

> ⚠️ **Décrivez la boîte, jamais une personne.** « Il manque un dé rouge » :
> oui. « Cassé par le garçon en pull rouge de la table 3 » : non. Ce texte
> reste lisible de toute l'équipe, et le bureau le relira.

À partir de là, chaque fois que cette boîte sera scannée, un bandeau orange
**« ⚠️ Signalements en cours sur cette boîte »** apparaîtra en haut de son
écran, avant toute action — de quoi prévenir la personne à qui on la tend.
Le prêt reste possible : signaler n'interdit jamais de prêter.

Une fois le problème réglé (dé retrouvé, boîte réparée…), vous pouvez
refermer vous-même le signalement : sous sa ligne dans le bandeau, presser le
bouton qui nomme la catégorie, par exemple **« Marquer « Boîte abîmée »
comme traité »**. La boîte cesse aussitôt d'afficher ce signalement.

> ⚠️ Ce geste est **définitif** : il n'existe pas de « Rouvrir ». Si le
> problème n'était pas réglé ou revient, signalez-le de nouveau plutôt que
> d'essayer d'annuler.

Le bureau retrouve aussi tous ces signalements après l'événement pour décider
ce qui est réparé, racheté ou retiré.

## 8. Consulter le carnet de maintenance

Le bandeau ne montre que la boîte que vous tenez. Pour voir **toutes** les
boîtes signalées — ce qu'il y a à réparer, avant même d'aller les chercher —
appuyer sur **Plus**, en bas de l'écran, puis sur **Carnet**.

![Carnet de maintenance sur téléphone : les boîtes signalées, en cartes](images/guide-benevole-carnet-maintenance.png)

La page s'ouvre sur les signalements **à traiter**. Chacun indique le jeu, le
code de la boîte, la catégorie, le détail éventuel, la date, et où retrouver
la boîte (emplacement en salle et au local, quand ils sont renseignés). Sur un
téléphone, chaque signalement se lit comme une fiche, du haut vers le bas.

Deux filtres sont proposés sous **Filtrer** :

- **État** : *à traiter*, *déjà traités*, ou *tous* ;
- **Catégorie** : pièce manquante, boîte abîmée…

Presser **Filtrer** pour appliquer, **Réinitialiser** pour tout revoir.

Quand un problème est réglé, presser **Marquer traité** sous le signalement.
Il disparaît alors de la liste des signalements à traiter, et la boîte cesse
d'afficher son bandeau au comptoir. C'est le même geste que depuis la fiche
de la boîte — et, comme lui, il est **définitif** : pas de « Rouvrir », on
signale de nouveau si le problème revient.

**Ce qu'on n'y trouve pas** : l'export Excel, la liste imprimable et le
réglage des catégories. Ces trois-là sont réservés au bureau, dans
l'administration — le carnet nomme des boîtes abîmées et contient du texte
libre, en faire un fichier qui circule est une décision du bureau.

### Si ça ne marche pas

- **Pas d'entrée « Carnet » sous Plus** : soit votre téléphone n'est pas
  activé (voir le §1), soit l'administrateur a masqué ou désactivé le module.
  Le demander au bureau.
- **« Module indisponible »** : l'administrateur a désactivé le carnet pour cette
  édition. Les signalements continuent d'être enregistrés et le bandeau
  s'affiche toujours sur la fiche des boîtes concernées.
- **Un signalement que vous venez de traiter réapparaît** : quelqu'un a
  probablement signalé le même problème une seconde fois. Marquer traité
  chaque ligne.
- **La liste est vide alors que vous savez qu'il y a des signalements** :
  vérifier les **Filtres actifs** affichés au-dessus de la liste et presser
  **Tout effacer**.

## 9. Afficher une annonce en salle

Une information urgente pour tout le public — « Tournoi déplacé en salle B »,
« Un enfant attend ses parents à l'accueil » — peut passer en bandeau sur
l'écran de la salle, si le bureau l'a permis.

1. Appuyer sur **Plus**, en bas de l'écran, puis sur **Annonce en salle**.
   Sur l'ordinateur du comptoir, le formulaire est aussi à droite du
   scanner : y taper directement l'annonce.
2. Taper le texte dans **Texte de l'annonce** (200 caractères au plus).
3. Choisir la **Durée d'affichage** : **15 min**, **30 min** (choisi
   d'office), **1h** ou **2h**. Passé ce délai, l'annonce disparaît d'elle-même.
4. Appuyer sur **Ajouter une annonce**. Le message « Annonce ajoutée,
   affichée en salle jusqu'à 15h30. » le confirme.

Depuis le scanner, l'écran revient au scanner, le message de confirmation
sous le titre **Annonce en salle**. Pour voir ou effacer les annonces qui
passent, cliquer sur **Voir ou effacer les annonces affichées en salle**.

**Pendant que vous tapez une annonce sur le scanner**, la caméra ne prend
pas la main : si une boîte passe devant elle, sa fiche ne s'ouvre pas, pour
ne pas perdre le texte. La ligne au-dessus de la caméra l'indique. Envoyer
l'annonce (ou vider le champ et cliquer ailleurs), puis présenter la boîte
de nouveau.

Votre annonce **s'ajoute** à celles qui passent déjà : elle ne les remplace
pas. Quand il y en a plusieurs, elles **défilent** à l'écran l'une après
l'autre, quelques secondes chacune.

Sous le formulaire, la liste **Affichées en salle** montre tout ce qui
défile, la plus récente en haut : le texte, l'heure de pose et l'heure de
fin. S'il n'y en a pas, la page indique « Aucune annonce n'est affichée. ».

Pour retirer une annonce avant la fin, appuyer sur **Effacer** sous cette
annonce. N'importe quelle annonce peut être effacée, y compris celle du
bureau ou d'un autre bénévole : vérifier que c'est bien la bonne avant
d'appuyer. Le message « Annonce retirée de l'écran : « … ». » rappelle
laquelle est partie.

**Une situation, jamais une personne.** L'écran de salle est public, dans la
salle comme sur internet. Écrire « Un enfant attend ses parents à
l'accueil », jamais son nom ni son prénom : cela suffit pour que les parents
viennent. La consigne est rappelée sous le champ.

Le journal d'activité garde quel téléphone a posé ou effacé une annonce,
jamais ce qu'elle disait.

**La tombola sur la même page.** Si le bureau a activé la tombola, un bloc
**Tombola** vient sous la liste des annonces : taper les numéros tirés dans
**Numéro 1** à **Numéro 5**, puis appuyer sur **Afficher les numéros**. On
n'y remet aucun lot : pour cela, et pour corriger un numéro, appuyer sur
**Gérer la tombola**. Voir [Module Tombola](Module-Tombola).

### Si ça ne marche pas

- **Pas d'entrée « Annonce en salle » sous Plus** : le bureau n'a pas
  ouvert l'annonce aux bénévoles (c'est son choix, la case est décochée tant
  qu'il ne l'a pas cochée), ou votre téléphone n'est pas activé (voir le §1).
  Le demander au bureau.
- **La page dit « Le bureau n'a pas ouvert l'annonce aux bénévoles »** : le
  bureau a refermé l'annonce depuis que vous avez ouvert la page. Rien n'a
  été affiché ni effacé. Passer par le bureau. Le bloc **Tombola**, s'il
  est là, reste utilisable : il ne dépend pas de ce réglage.
- **Pas de bloc « Tombola » sous les annonces** : l'administrateur n'a pas
  activé la tombola.
- **Un numéro de tombola est « écarté »** : le message, sous le titre
  **Tombola**, dit pourquoi. Les autres numéros sont affichés quand même ; si
  aucun n'est valable, la saisie reste dans les cases pour la corriger.
- **La page dit qu'une alerte de tournoi occupe le bandeau** : avant chaque
  tournoi, un rappel de rapporter les jeux prend la place des annonces. Les
  annonces ne sont pas perdues : elles reprennent d'elles-mêmes à l'heure
  indiquée.
- **Sur l'ordinateur du comptoir, pas de partie « Annonce en salle » à
  droite du scanner** : le bureau n'a pas ouvert l'annonce aux bénévoles, ou
  l'écran de salle est désactivé. Les **Derniers mouvements** et la
  **Saisie manuelle** restent là.
- **Le scanner ne réagit plus à une boîte, et la ligne au-dessus de la
  caméra parle d'une annonce en cours de saisie** : du texte reste dans le
  champ **Texte de l'annonce**, ou le curseur y est encore. Envoyer
  l'annonce, ou vider le champ et cliquer ailleurs.
- **« Rien à afficher : le texte est vide. »** : le champ était vide. Taper
  le texte, puis appuyer de nouveau sur **Ajouter une annonce**.
- **« Cette annonce n'était plus affichée. »** : quelqu'un d'autre l'a
  effacée juste avant vous, ou sa durée venait de s'écouler. Rien n'a changé.
- **« L'écran affiche déjà 50 annonces : effacez-en une avant d'en
  ajouter. »** : c'est une sécurité, qui n'arrive pas en temps normal. Votre
  texte est resté dans le champ (même depuis le scanner, l'écran passe alors
  à la page **Annonce en salle**) : effacer une annonce qui ne sert plus,
  puis appuyer de nouveau sur **Ajouter une annonce**.
- **Mon annonce a disparu de la liste** : sa durée est écoulée, ou quelqu'un
  l'a effacée. La reposer si elle est encore utile.
- **L'annonce doit rester plus de 2 heures** : la reposer à la fin, ou
  demander au bureau, qui peut l'afficher jusqu'à 12 heures.

## 10. Noter un jeu demandé

Un visiteur demande un jeu que nous n'avons pas, ou dont toutes les boîtes
sont dehors ? Notez-le : le bureau s'en sert pour choisir ses prochains
achats.

```mermaid
flowchart TD
    A["Chercher le jeu<br/>dans le Catalogue"] --> B{"La recherche trouve-t-elle<br/>une boîte disponible ?"}
    B -->|"Oui"| C["Prêter le jeu<br/>comme d'habitude"]
    B -->|"Non : aucun jeu,<br/>ou tout est sorti"| D["Noter ce jeu<br/>comme demandé"]
    D --> E["Vérifier le Nom du jeu,<br/>puis Noter la demande"]
```

1. Chercher le jeu dans le **Catalogue**, comme pour le prêter.
2. Si la recherche ne trouve rien (« Aucun jeu ne correspond à ces
   critères. »), ou si chaque jeu trouvé est **tout sorti**, appuyer sur
   **Noter ce jeu comme demandé**, sous la liste.
3. La page **Jeux demandés** s'ouvre, le champ **Nom du jeu** déjà rempli
   avec votre recherche. Corriger le nom s'il le faut. Pendant la frappe, le
   téléphone propose les jeux **déjà demandés** : choisir la bonne
   proposition plutôt que de retaper le nom, pour que les demandes d'un même
   jeu se comptent ensemble.
4. Appuyer sur **Noter la demande**. Le message « Demande notée : Catan,
   2 fois en tout. » le confirme, et le champ se vide pour la demande
   suivante.

Sous le formulaire, **Demandés aujourd'hui** montre les jeux notés depuis ce
matin, avec leur nombre.

**Le nom du jeu seulement.** La consigne est sous le champ : « Le nom du jeu
seulement — jamais celui de la personne qui le demande. » Ni prénom, ni
« pour la dame en rouge » : le bureau n'a besoin que du jeu.

Si le jeu est au catalogue, la page le dit (« Ce jeu est au catalogue
(2 boîtes, 2 dehors) ») et note la demande quand même : une demande pour un
jeu tout sorti intéresse aussi le bureau (faut-il une boîte de plus ?).

Personne d'autre que les bénévoles et le bureau ne voit ces demandes : ni le
catalogue public, ni les statistiques, ni l'écran de salle. Le journal
d'activité garde qu'une demande a été notée, jamais le nom du jeu.

### Si ça ne marche pas

- **Pas de bouton « Noter ce jeu comme demandé » sous la recherche** : une
  boîte au moins est disponible (prêtez-la), ou votre téléphone n'est pas
  activé (voir le §1).
- **« Écrivez le nom du jeu avant d'enregistrer. »** : le champ était vide.
  Taper le nom, puis appuyer de nouveau sur **Noter la demande**.
- **« Ce nom est trop long : 80 caractères au plus. Gardez le nom du jeu
  seulement. »** : le texte est resté dans le champ ; ne garder que le nom du
  jeu.
- **« Cette demande était déjà notée… Rien n'a été ajouté. »** : le bouton a
  été pressé deux fois (ou le wifi a renvoyé la page). La demande n'a compté
  qu'une fois. Si un second visiteur demande le même jeu, appuyer de nouveau
  sur **Noter la demande** : cette fois elle compte.
- **J'ai mal tapé un nom** : pas de souci, le bureau regroupe les graphies
  d'un même jeu après l'événement.

## 11. En cas de problème

L'application est conçue pour ne **jamais bloquer** : si quelque chose ne
correspond pas exactement (par exemple un jeu marqué disponible qui est en
fait sur une table), un message s'affiche avec une action de rattrapage en
un geste. Il n'y a jamais d'erreur brute à gérer seul.

Pour les cas plus précis (jeu absent du catalogue, étiquette abîmée,
souci de scan), voir la [FAQ](FAQ).

**Si le site ne répond plus du tout** — wifi de la salle coupé, ou page « Le
site de prêt ne répond pas pour le moment » — continuer sur la feuille de
secours, puis la rattraper quand le site revient : voir
[Si le site ne répond plus](Si-le-site-ne-repond-plus).

## Autres modules utiles pendant l'événement

- Ouvrir **Jeux sortis**, dans le menu, pour voir les boîtes dehors et
  leur numéro de pochette, les plus anciennes en tête : voir
  [Jeux sortis](Jeux-Sortis).
- Consulter son [planning](Module-Planning) (« Mon planning ») pour
  savoir sur quel poste et quel créneau on est attendu.
- Consulter les [tournois](Module-Tournois) en cours ou à venir, et y
  inscrire les joueurs : **Inscrits**, taper le pseudo, **Inscrire**. Voir
  [Inscrire les joueurs au comptoir](Module-Tournois#inscrire-les-joueurs-au-comptoir).
- Consulter le [programme](Module-Programme) : animations, ateliers et
  temps forts, tournois compris.
- Saisir les numéros gagnants de la tombola et remettre les lots, depuis
  l'entrée **Tombola** du menu, si le bureau a activé ce module : voir
  [Module Tombola](Module-Tombola). Taper le numéro présenté, puis
  **Lot remis** ; une erreur s'annule dans la minute avec **Annuler**. Un
  numéro mal tapé se corrige par **Erreur de saisie**, puis **Remplacer**.
  Les numéros tirés se saisissent aussi depuis la page **Annonce en salle**
  (§9), dans son bloc **Tombola**.

## Voir aussi

- [Accès et jeton](Acces-et-Token) pour comprendre la durée de validité
  de l'accès activé.
- [FAQ](FAQ) pour les questions les plus fréquentes.
