# Module Prêt

C'est le cœur historique de l'application : le remplacement de la feuille
papier utilisée pour noter les prêts de jeux pendant l'événement.

Le même QR code ne mène pas toujours au même endroit — cela dépend du
téléphone qui le scanne :

```mermaid
flowchart TD
    Q["QR code collé<br/>sur la boîte"] --> U["Ouvre la fiche<br/>publique du jeu"]
    U --> T{"Ce téléphone a-t-il<br/>activé l'accès bénévole ?"}
    T -->|"Non"| P["Fiche en lecture seule :<br/>caractéristiques, disponibilité.<br/>Aucun bouton."]
    T -->|"Oui, via le scanner"| E["Écran de prêt / retour<br/>avec les boutons d'action"]
```

C'est en passant par le **scanner de l'application** que le bénévole arrive
directement sur l'écran d'action. L'appareil photo natif du téléphone, lui,
ouvre toujours la fiche publique — d'où l'impression que « le QR ne marche
pas » : sur un appareil où l'accès bénévole est déjà activé, un bouton
**« 📷 Prêter / rendre ce jeu »** apparaît alors sur cette fiche pour
continuer jusqu'à l'écran de prêt.

## Le catalogue public

![Catalogue public filtré sur quatre joueurs et les jeux disponibles](images/module-pret-catalogue-filtres.png)

Accessible à tout le monde, sans rien activer, sur `/catalogue`. On y trouve
la liste de tous les jeux, avec pour chacun :

- son nom et sa catégorie ;
- sa **disponibilité** : combien d'exemplaires sont disponibles sur le
  total (ex. « 2 / 3 dispo »), ou « tout sorti ».

Le nombre de joueurs, la durée et l'âge conseillé figurent sur la fiche du
jeu, qui s'ouvre en touchant son nom. Sur un téléphone, les jeux s'affichent
l'un sous l'autre ; sur un ordinateur, sur plusieurs colonnes, à lire ligne
par ligne.

Pour un bénévole activé (et pour le bureau), sur ordinateur, le catalogue
porte en plus un bandeau à gauche, **Jeux et boîtes** : **Catalogue**,
**Jeux sortis**, **Carnet** et **Noter un jeu demandé** ; le bureau y
trouve aussi ses outils (**Rechercher un jeu**, **Étiquettes**,
**Rangement**…). Sur téléphone, où ce bandeau n'existe pas, le bureau
trouve ces mêmes **Outils du bureau** en tuiles tout en bas du catalogue,
sous la liste des jeux. Un visiteur voit le catalogue sans bandeau, et un
bénévole n'a pas ces tuiles.

Un panneau de recherche permet de filtrer par nom, catégorie, âge ou nombre
de joueurs. Les catégories se cochent dans le bloc **Catégories**, autant
qu'on veut : la liste ne garde alors que les jeux qui portent **toutes** les
catégories cochées (cocher « Cartes » et « Ambiance » montre les jeux de
cartes d'ambiance, pas tous les jeux de cartes et tous les jeux d'ambiance).
Le bloc dit combien de cases sont cochées, par exemple **Catégories (2)**.
Après **Filtrer**, chaque catégorie cochée apparaît en pastille sous le
panneau : toucher sa pastille la retire, sans toucher aux autres. Une case
**« Afficher uniquement les jeux disponibles »**
permet de ne voir que ce qu'on peut emprunter tout de suite — pratique le
jour de l'événement, quand une bonne partie des jeux est déjà sortie.

**Pour voir les jeux d'un lieu de rendez-vous** (la soirée où vous allez, par
exemple) : sous le titre du catalogue, la ligne **Jeux rangés à :** propose
**Tous** puis une pastille par lieu. Toucher le nom du lieu : la liste ne
garde que les jeux rangés à ce lieu, et la disponibilité affichée (« 1 / 1
dispo ») ne compte que les boîtes de ce lieu. Le lieu choisi devient une
pastille pleine, cochée ✓, et il est rappelé sous **Filtres actifs :** ;
toucher **Tous**, ou la croix de ce rappel, retire le lieu sans toucher aux
autres filtres. Le même choix existe dans le panneau, liste
**Lieu**. Quand le bureau a créé plus de huit lieux, la ligne devient une
liste : choisir le lieu, puis **Afficher**. Cette ligne n'apparaît que si
le bureau utilise les rendez-vous (voir [Module Rendez-vous](Module-Rendez-vous)).

L'application n'enregistre aucune de ces recherches ; le serveur web, lui,
les garde une quinzaine de jours dans son journal technique (voir
[RGPD](Rgpd)). Le catalogue est consultable
toute l'année, pas seulement pendant l'événement.

## La fiche d'un exemplaire

![Fiche publique d'un jeu vue par un visiteur, sans bouton d'action](images/module-pret-fiche-visiteur.png)

Chaque boîte physique a sa propre fiche, à l'adresse `/jeu/<identifiant>`.
C'est cette adresse qui est encodée dans le QR code collé sur la boîte. La
fiche est en lecture seule pour le public : elle montre les caractéristiques
du jeu et sa disponibilité, sans aucun bouton d'action. En bas de la fiche,
**Voir les autres jeux** propose un lien par catégorie du jeu (« Cartes ·
Ambiance »), qui ouvre le catalogue filtré sur cette catégorie. Quand le jeu
est tout sorti, la phrase devient **Voir les jeux disponibles** et les liens
ne montrent que ce qu'on peut emprunter tout de suite.

Si l'administrateur l'a choisi, la fiche montre aussi **l'image de la boîte**, avec
la mention « Image : BoardGameGeek » en dessous, juste avant les
caractéristiques. Pour un bénévole, elle vient **après** le bouton
**📷 Prêter / rendre ce jeu**, qui reste à sa place habituelle. Un jeu sans
image n'a ni cadre vide ni message.

**Les boîtes de ce jeu (bénévoles).** Sur un téléphone où l'accès bénévole
est activé, la fiche liste, sous le bouton **📷 Prêter / rendre ce jeu**,
chaque boîte du jeu avec son code et son état : « disponible », « sortie
depuis 1h15 (à 14h03) », « en tournoi depuis… » ou « en démo depuis… ». La boîte dont on
vient d'ouvrir la fiche est marquée « (cette boîte) ». Pratique pour
retrouver un exemplaire qui n'est pas revenu depuis longtemps. Le numéro
de pochette n'y figure jamais : la fiche est la page que l'on montre au
visiteur. Le public, lui, ne voit pas cette liste.

## Le scanner (bénévoles)

Sur `/scanner`, un bénévole ayant activé son accès peut utiliser l'appareil
photo de son téléphone directement dans la page (pas besoin d'ouvrir une
application séparée). Dès qu'un QR code est reconnu, la page s'ouvre
automatiquement sur l'écran de prêt/retour du jeu correspondant. Un bouton
« Scanner le jeu suivant » permet d'enchaîner les scans sans revenir en
arrière.

Avant une séance qui a besoin de plusieurs boîtes, le scanner propose en haut
de les sortir d'un coup (**Boîtes à sortir bientôt**, **Préparer**,
**Pas besoin**) : voir
[Sortir les boîtes avant la séance](Module-Tournois#sortir-les-boîtes-avant-la-séance).

Si la caméra ne fonctionne pas sur un téléphone particulier, l'appareil
photo natif du téléphone (qui sait aussi lire les QR codes) reste une
solution de secours : il suffit d'ouvrir le lien obtenu.

Quand c'est le **QR lui-même** qui ne se lit pas — étiquette rayée, mouillée,
recouverte de ruban adhésif — la section **Saisie manuelle**, sous la caméra,
attend le **code de la boîte**. Ce code est imprimé sur l'étiquette : c'est le
**grand nombre** du cadre en bas, à gauche du petit code de rangement — deux
fois plus haut que lui, c'est ce qui permet de ne pas les confondre. Le
recopier, puis presser **Ouvrir la fiche de prêt**.

Le champ ouvre un **clavier de chiffres**, celui qui convient à la très grande
majorité des boîtes. Inutile de se battre avec les zéros du début ni avec les
majuscules : taper `42` retrouve la boîte `042`, et `e18` retrouve `E018`. Le
code affiché ensuite reste celui de l'étiquette.

Pour les rares boîtes dont le code contient une lettre, presser **Le code de ma
boîte contient une lettre — afficher le clavier complet**, sous le champ.
L'écran revient à l'identique, lettres disponibles, sans rien perdre de ce qui
était déjà tapé. **Revenir au pavé numérique pour saisir le code** fait le
chemin inverse.

### Vérifier la boîte avant d'agir

Un code tapé au clavier peut tomber sur une **autre boîte qui existe** : une
touche à côté, et `042` devient `043`. L'écran qui s'ouvre est alors
parfaitement normal, avec un nom de jeu plausible — rien ne signale l'erreur.
Un QR scanné, lui, ne se trompe jamais de code.

C'est pourquoi l'écran de prêt ouvert **par une saisie au clavier** porte un
bandeau bleu en tête :

> ⌨️ **Code tapé au clavier** — vérifiez la boîte que vous avez en main :
> **042** — **Dixit**.
>
> Ressaisir le code de la boîte

Le code affiché est celui de l'**étiquette**, pas celui qui vient d'être tapé :
c'est bien lui qu'il faut comparer avec la boîte en main. Après une frappe
tolérante, les deux diffèrent — on tape `42`, la boîte porte `042`.

Si ce n'est pas le bon jeu, presser **Ressaisir le code de la boîte** : le
scanner se rouvre, prêt pour un nouveau code. Le champ n'est pas prérempli, et
c'est voulu — le code précédent est justement celui qu'on veut changer.

Ce bandeau **ne bloque rien** : aucun bouton n'est masqué, aucune confirmation
supplémentaire n'est demandée. **Prêter** reste là où il a toujours été, et il
n'y a rien à presser pour faire disparaître le bandeau — il s'efface de
lui-même dès qu'une action est enregistrée. Il n'apparaît pas non plus après un
scan de QR, ni en mode rangement, ni pendant un transfert de pochette, qui ont
chacun leur propre confirmation.

Quand une boîte porte à la fois ce bandeau et celui des signalements, le
bandeau bleu passe **en premier** : savoir qu'on tient la bonne boîte vient
avant la lecture de ses avertissements.

## L'écran de prêt / retour

C'est l'écran central, ouvert après un scan (ou en tapant directement
`/pret/<identifiant>`, réservé aux bénévoles). Il **pré-sélectionne
toujours l'action la plus probable**, pour aller vite :

### Le jeu est disponible
L'action principale, en premier et en vert : **Prêter**. L'application attribue
automatiquement le plus petit numéro de pochette libre et l'affiche en
grand à l'écran (« Pochette n°7 »). Le bénévole glisse la pièce d'identité
de l'emprunteur dans la pochette portant ce numéro. Un seul geste suffit.

Trois actions secondaires suivent, en blanc :

- **Échanger contre un jeu rendu** (sous-titré « sa pièce d'identité reste
  dans sa pochette ») — le visiteur rapporte aussi un jeu : voir « Le
  visiteur vous tend d'abord le jeu qu'il veut », plus bas. Le presser par
  erreur ne coûte rien : il ouvre un écran de scan et n'enregistre rien.
- **Sortir pour un tournoi**, puis **Sortir pour une démo** — voir
  « Sortir un jeu pour un tournoi ou une démo ».

**Prendre une autre pochette que celle proposée.** Si la pochette annoncée
est introuvable ou abîmée, ou si vous en avez déjà une autre en main :
juste sous le grand numéro, presser le bouton **Utiliser une autre
pochette**, taper
le numéro de la pochette choisie, puis presser **Changer**. Le grand numéro
affiche alors la pochette choisie. Celle d'abord proposée **n'est plus
proposée jusqu'à la fin de l'événement** : si vous l'avez écartée, c'est
sans doute qu'elle manque ou qu'elle est abîmée.

**Remettre en service une pochette écartée à tort.** Si la pochette
d'abord proposée est en fait dans la pile, en bon état (vous avez
simplement pris celle du dessus), presser **Remettre le n°… en service**,
juste sous la phrase qui annonce le changement. Le grand numéro ne bouge
pas : le prêt garde la pochette que vous avez choisie. La phrase « La
pochette n°… sera de nouveau proposée. » confirme. Plus tard, les pochettes
écartées se retrouvent en bas de la page [Jeux sortis](Jeux-Sortis), chacune
avec son bouton **Remettre en service**. On peut aussi la reprendre en la
choisissant à la main lors d'un prochain prêt. La clôture de fin
d'événement remet toutes les pochettes en service. Ce bouton n'apparaît qu'aussitôt après le
prêt ou après **Le re-prêter** ; jamais après un transfert ni un échange,
où la pochette ne change pas.

### Le jeu est déjà sorti
Trois actions sont proposées :

- **Rendre et prêter un nouveau jeu sans retour PI** (en premier, bouton
  vert, sous-titré « la pièce d'identité reste dans la pochette n°… ») —
  pour la personne qui rapporte un jeu et repart aussitôt avec un autre.
  Voir la section ci-dessous. Presser ce bouton par erreur ne coûte rien :
  il ouvre un écran de scan et n'enregistre rien.
- **Rendre** (en second, bouton orange) — enregistre le retour et
  libère le numéro de pochette affiché. Si le jeu vient d'être prêté (moins
  d'une minute), l'application y voit une **erreur de prêt** : le geste ne
  change pas, mais ce prêt ne sera pas compté dans les statistiques. Voir
  [Module Statistiques](Module-Statistiques).
- **Le re-prêter** (action secondaire) — pour le cas où un bénévole a
  oublié de scanner un retour précédent : l'ancien prêt est automatiquement
  clôturé (comme s'il venait d'être rendu), et un nouveau prêt démarre avec
  un numéro de pochette qui est **souvent le même**. L'écran demande alors de
  vérifier que cette pochette est bien vide avant d'y glisser la pièce
  d'identité : si la personne précédente n'est jamais revenue, la sienne peut
  encore s'y trouver. Dans ce cas, presser **« Pochette pas vide — prévenir le
  bureau »** (voir plus bas, « Une pochette annoncée vide ne l'est pas »).
  Si vous tenez une autre pochette, le bouton **Utiliser une autre
  pochette** est proposé sous le grand numéro, comme après un prêt.

### Rendre un jeu et en prêter un autre sans toucher à la pochette

Jusqu'ici, une personne qui rapportait un jeu pour en reprendre un autre
imposait un aller-retour : **Rendre** (la pièce d'identité ressort de sa
pochette), puis **Prêter** (elle y retourne, souvent dans la même
pochette). Le bouton **« Rendre et prêter un nouveau jeu sans retour PI »**
évite ce double geste : la pochette ne bouge pas, seul le jeu qui lui est
associé change.

![Écran du transfert : scanner le nouveau jeu, la pièce d'identité reste dans sa pochette](images/module-pret-transfert.png)

Le déroulé, en trois écrans :

1. Sur l'écran du jeu sorti, presser le premier bouton, en vert, **« Rendre et prêter
   un nouveau jeu sans retour PI »**.
2. Un écran caméra s'ouvre : « Pochette n°… conservée — scannez le nouveau
   jeu. » Une **saisie manuelle** est disponible en dessous si le QR ne
   scanne pas, comme sur le scanner normal. Le lien **« Annuler — rien n'a
   été écrit, le retour classique reste possible »** permet de revenir en
   arrière à tout moment.
3. Une fois la nouvelle boîte reconnue, un écran de confirmation affiche
   les deux jeux (par exemple « Catan → Dixit ») et le numéro de pochette
   conservé, avec un bouton **Confirmer**. **Rien n'est encore enregistré à
   ce stade** : c'est le moment de rattraper un scan de la mauvaise boîte,
   via les liens **Rescanner** ou **Annuler — rien n'a été écrit**.
4. Après confirmation, l'écran de résultat affiche le numéro de pochette
   dans la **couleur du site** (celle que l'association a choisie ; ni le vert
   habituel du prêt, ni le bleu du retour), avec
   la consigne **« La pièce d'identité reste en place — ne touchez pas à la
   pochette. »**, suivie du rappel des deux jeux. L'emplacement de
   rangement de la boîte **rendue** s'affiche ensuite, comme pour un retour
   classique.

### Si le jeu à emporter est marqué « déjà sorti »

C'est le cas d'un retour oublié : la boîte est devant vous, mais
l'application la croit encore prêtée. Un avertissement le dit, avec le numéro
de la pochette concernée, et demande de **vérifier que cette pochette est bien
vide** : elle va être rendue disponible pour le prochain emprunt. Deux boutons
suivent, selon ce que vous trouvez :

- **« Pochette vide, je continue »** — le prêt oublié est clôturé, puis le
  transfert se fait comme d'habitude. L'écran de résultat le rappelle :
  « Prêt oublié sur … clôturé : la pochette n°… est rendue disponible pour le
  prochain emprunt. »
- **« Pochette pas vide — prévenir le bureau »** — une pièce d'identité est
  encore là : la personne n'est pas repassée. **Rien n'est transféré.** Le
  bureau est prévenu, et l'écran vous dit de **laisser la pièce d'identité
  dans sa pochette, sans y toucher** : elle reste enregistrée sur cette boîte,
  et presser **Rendre** sur la boîte indiquera la pochette à qui viendra la
  chercher. La caméra reste active : proposez un autre jeu au visiteur.

```mermaid
flowchart TD
    A["Le jeu à emporter est marqué « déjà sorti »"] --> B{"La pochette annoncée est-elle vide ?"}
    B -- "Oui" --> C["Pochette vide, je continue"]
    C --> D["Le prêt oublié est clôturé, le transfert est fait"]
    B -- "Non, une pièce d'identité s'y trouve" --> E["Pochette pas vide — prévenir le bureau"]
    E --> F["Rien n'est transféré : la pièce reste dans sa pochette"]
    F --> G["Le visiteur choisit un autre jeu"]
```

Ces boutons apparaissent à deux moments : sur l'écran de confirmation (avant
même d'essayer), et après le message de refus, au-dessus de la caméra —
celle-ci reste active, il suffit donc de viser une autre boîte si l'on
préfère. Le bouton **Confirmer** habituel reste proposé à côté : la boîte a pu
être rendue entre-temps par quelqu'un d'autre. Sur une sortie de tournoi
oubliée, il n'y a pas de pochette à vérifier : un seul bouton est proposé,
**« Clôturer la sortie oubliée et transférer »**.

### Une pochette annoncée vide ne l'est pas

Deux écrans demandent de vérifier qu'une pochette est vide : le transfert
ci-dessus, et le résultat de **Le re-prêter**. Les deux portent le même
bouton, **« Pochette pas vide — prévenir le bureau »**. Il ne demande rien à
écrire : l'application envoie elle-même au bureau un signalement sur la boîte,
qui s'affiche sur sa fiche et dans le carnet de maintenance. Il ne nomme
personne et ne porte aucun numéro de pochette.

Ce qu'on fait de la pièce d'identité n'est pas pareil aux deux endroits :

- **pendant un transfert**, rien n'a été enregistré : la pièce **reste dans
  sa pochette**, toujours rattachée à la boîte ;
- **après un re-prêt**, l'ancien prêt est déjà clôturé : la pièce n'est plus
  rattachée à rien. **La sortir de la pochette et la remettre au bureau**,
  puis y glisser celle du nouveau visiteur si l'écran l'indique.

**Côté bureau** : un signalement « Pochette pas vide » sur une boîte encore
sortie se règle en scannant la boîte et en pressant **Rendre** — l'écran
indique la pochette où récupérer la pièce d'identité. Le marquer traité
ensuite, depuis la fiche ou le carnet.

Quelques points à connaître :

- Ce bouton n'apparaît **que sur un prêt au public** ; il n'y a pas de
  pièce d'identité à transférer sur une sortie de tournoi.
- Scanner **la même boîte** qu'on vient de rendre est accepté : la
  personne s'est ravisée, elle repart avec la même pochette.
- Le numéro de pochette conservé peut ne **pas** être le plus petit numéro
  libre à cet instant — c'est la seule exception à cette règle dans toute
  l'application. La pièce d'identité n'a jamais quitté son casier, donc ce
  casier n'a jamais été rendu disponible pour quelqu'un d'autre.
- **Rien n'est écrit tant que Confirmer n'a pas été pressé.** Abandonner en
  cours de route (fermer l'écran, appuyer sur Annuler) ne casse rien : le
  jeu reste simplement noté sorti, et **Rendre** reste disponible en un
  tap.

### Le visiteur vous tend d'abord le jeu qu'il veut

En pleine affluence, le visiteur tend souvent le jeu qu'il veut emporter
**avant** celui qu'il rapporte. Vous l'avez scanné : l'écran dit
« Disponible ». Inutile de revenir en arrière : c'est le même échange de
pochette, pris par l'autre bout.

![Écran de l'échange : scanner le jeu que le visiteur rend](images/module-pret-echange.png)

1. Sur l'écran du jeu qu'il veut, presser **Échanger contre un jeu rendu**,
   juste sous **Prêter**.
2. Un écran caméra s'ouvre : « **…** — scannez le jeu que le visiteur
   rapporte. » Scanner le jeu rapporté, ou taper son code dans la **saisie
   manuelle**, en dessous. Le lien **« Annuler — rien n'a été écrit, le
   prêt simple reste possible »** ramène sur le jeu voulu, où **Prêter**
   reste à un tap.
3. L'écran **Confirmer l'échange** affiche les deux jeux dans l'ordre du
   geste, par exemple « Catan (rendu) → Dixit (emporté) », et le numéro de
   pochette conservé. **Rien n'est encore enregistré** : les liens
   **Rescanner le jeu rendu** et **Annuler — rien n'a été écrit** permettent
   de rattraper un mauvais scan.
4. Presser **Confirmer**. L'écran de résultat est celui du transfert
   habituel : la pochette ne bouge pas, puis l'emplacement où ranger le jeu
   rendu.

```mermaid
flowchart TD
    A["Scanner le jeu que le visiteur veut"] --> B["Écran « Disponible »"]
    B --> C["Échanger contre un jeu rendu"]
    C --> D["Scanner le jeu qu'il rapporte"]
    D --> E{"Ce jeu est-il noté sorti, sur une pochette ?"}
    E -- "Oui" --> F["Confirmer l'échange"]
    F --> G["La pochette ne bouge pas,<br/>seul le jeu change"]
    E -- "Non" --> H["Message : pas de pochette à reprendre"]
    H --> I["Prêter le jeu voulu,<br/>ou scanner un autre jeu rapporté"]
```

Le résultat est exactement celui de **Rendre et prêter un nouveau jeu sans
retour PI** : les deux chemins mènent au même enregistrement. Choisissez
celui qui suit l'ordre dans lequel le visiteur vous tend les boîtes.

### Sortir un jeu pour un tournoi ou une démo
Sur un jeu disponible, deux boutons secondaires permettent de prélever un
jeu sans déposer de pièce d'identité ni attribuer de numéro de pochette :

- **Sortir pour un tournoi** — le jeu sert sur une table de tournoi ;
- **Sortir pour une démo** — un bénévole montre le jeu à une table
  (explication des règles, partie de découverte).

Ces sorties n'apparaissent **jamais** dans les statistiques de prêt (ce ne
sont pas des prêts au public), mais le jeu apparaît bien comme « sorti »
ailleurs dans l'application, pour ne pas le proposer par erreur à quelqu'un
d'autre. L'écran confirme « Sorti pour une démo (sans pochette). Ce jeu
n'est pas comptabilisé dans les statistiques. » (ou « pour un tournoi »).

Une boîte ainsi sortie affiche **Sorti — démo** (ou **Sorti — tournoi**) et
un seul bouton, **Rendre** (« retour de démo », « retour de tournoi ») :
pas de pochette à libérer, ni de transfert possible. Au retour, l'écran dit
« Retour de démo enregistré. » et, si le bureau l'a renseigné, où ranger le
jeu.

Choisir le bon bouton compte : les statistiques comptent à part les sorties
« tournoi » et les sorties « démo ». Une démo passée par « tournoi » fausse
les comptes des tournois.

### Un QR éphémère pas encore nommé

Un jeu arrivé **sans étiquette** — apporté pendant l'événement, ou trop
récent pour avoir été étiqueté — reçoit un **QR éphémère** : une étiquette
vierge, imprimée d'avance par le bureau, qui porte un code `X01`, `X02`… et
une ligne **Nom du jeu** où l'on écrit le nom au crayon.

![QR éphémère pas encore nommé : le champ Nom du jeu et le bouton Nommer ce jeu](images/module-pret-qr-ephemere.png)

1. Coller le QR éphémère sur la boîte et écrire le nom du jeu au crayon.
2. Scanner le QR (ou taper son code dans la saisie manuelle : `x1` suffit
   pour `X01`). L'écran **QR éphémère X01** dit « Ce QR éphémère n'est
   rattaché à aucun jeu ».
3. Taper le nom dans **Nom du jeu**. Le téléphone propose les noms du
   catalogue : en choisir un rattache la boîte à ce jeu ; sinon, un nouveau
   jeu est créé, avec son nom seulement. Écrire **le nom du jeu seulement,
   jamais celui de la personne qui l'a apporté**.
4. Presser **Nommer ce jeu**. L'écran de prêt s'ouvre (« QR X01 : « … »
   enregistré. ») : presser **Prêter**, comme d'habitude.

Ensuite, la boîte se prête, se rend, s'échange et sort pour un tournoi ou
une démo comme toutes les autres, et elle compte dans les statistiques. Un
visiteur qui scanne un QR éphémère pas encore nommé lit « Ce jeu n'est pas
encore enregistré. Demandez à un bénévole. ».

**Une faute de frappe dans le nom ?** Tant que la boîte n'a jamais été
prêtée, l'écran de prêt propose **Corriger le nom**, en bas, à côté de
**Signaler un problème** : retaper le nom, puis presser **Corriger le nom**.
Une fois la boîte prêtée, seul le bureau, connecté à l'administration, voit
encore **Corriger le nom** : signalez-lui l'erreur avec **Signaler un
problème**.

**Après l'événement**, le bureau **libère** les QR éphémères : les jeux de
passage quittent le catalogue en gardant leurs prêts, et chaque QR redevient
vierge. La même feuille resservira l'année suivante : un QR `X01` scanné
après la libération propose de nouveau **Nommer ce jeu**, pour un autre jeu.
Ne décollez donc pas les QR éphémères des boîtes avant leur départ : ils
servent jusqu'au bout de l'événement.

```mermaid
flowchart TD
    A[Jeu sans étiquette] --> B[Coller un QR éphémère, nom au crayon]
    B --> C[Scanner le QR]
    C --> D[Taper le nom du jeu]
    D --> E[Nommer ce jeu]
    E --> F[Prêter]
```

### La boîte est retirée du catalogue

Une boîte perdue, abîmée, donnée ou vendue est **retirée** par le bureau
(voir le [guide administrateur](Guide-Admin), « Retirer une boîte du
catalogue »). Son QR code reste peut-être collé. La scanner, ou taper son
code, ouvre un écran **Boîte retirée** : « Cette boîte ne fait plus partie du
catalogue depuis le … : elle ne peut plus être prêtée ni sortie pour un
tournoi ou une démo. Si vous l'avez en main, remettez-la au bureau. » Il n'y a aucun
bouton de prêt, seulement **Voir le catalogue**.

Un visiteur qui ouvre son QR code lit « Cette boîte ne fait plus partie du
catalogue », avec **Voir « … » au catalogue** s'il reste d'autres boîtes du
même jeu.

Si vous proposez une boîte retirée lors d'un transfert de pochette, l'écran
le dit (« La boîte … a été retirée du catalogue ») et rien n'est enregistré :
la pièce d'identité reste dans sa pochette, sur le jeu rendu. Proposez une
autre boîte.

## Signaler un problème sur une boîte

Il manque un dé, le livret de règles a disparu, le couvercle est déchiré :
ces constats se faisaient jusqu'ici à l'oral, au voisin de comptoir, et
étaient perdus le soir même. Le **carnet de maintenance** leur donne un
réceptacle.

En pied de l'écran de prêt/retour, un lien **« ⚠️ Signaler un problème »**
est disponible **en permanence**, quel que soit l'état de la boîte : sortie,
rendue à l'instant, ou simplement disponible. Une boîte ouverte sur une
table à laquelle il manque une pièce n'oblige donc pas à simuler un prêt
pour être signalée.

Le déroulé tient en deux écrans :

1. Le lien **ouvre un écran** — il n'enregistre rien. On y choisit une
   **catégorie** parmi celles proposées (pièce manquante, règle manquante,
   boîte abîmée, matériel abîmé, autre — la liste est réglable par le
   bureau), puis on peut ajouter un **Détail (facultatif)**. La catégorie
   seule suffit : « pièce manquante » sur un jeu se comprend sans
   commentaire.
2. Le bouton **« Envoyer le signalement »** enregistre, et l'écran de la
   boîte revient avec le message « Signalement envoyé. Merci ! ».

> ⚠️ **« Décrivez la boîte, jamais une personne. »** Cette consigne est
> rappelée sous le champ de détail, et ce n'est pas une formule de style :
> ce texte reste lisible de tous les bénévoles, sans limite de durée.
> « Il manque un dé rouge » : oui. « Cassé par le garçon en pull rouge de la
> table 3 » : non. Voir [RGPD](Rgpd).

### Être prévenu au prêt suivant

Dès qu'une boîte porte au moins un signalement non traité, un bandeau
orange **« ⚠️ Signalements en cours sur cette boîte »** apparaît en tête de
son écran de prêt/retour, avec pour chacun sa catégorie, son détail et sa
date.

Ce bandeau se voit **dès l'ouverture de l'écran, avant toute action** :
c'est avant de tendre la boîte qu'il faut prévenir le visiteur, pas dans la
confirmation qui suit. En revanche, **un signalement n'empêche jamais un
prêt** : aucun bouton n'est masqué, aucune confirmation supplémentaire n'est
demandée. Une boîte à qui il manque un dé se prête très bien — le bénévole
prévient, et c'est tout.

### Marquer un signalement traité

Une fois le problème réglé, vous pouvez refermer vous-même le signalement,
sans attendre le bureau : sous sa ligne dans le bandeau, un bouton nomme la
catégorie concernée, par exemple **« Marquer « Boîte abîmée » comme traité »**.
Un tap referme la ligne, et l'écran de la boîte le confirme (« Signalement
refermé »).

> ⚠️ **Ce geste est irréversible : il n'existe pas de « Rouvrir ».** En cas
> d'erreur ou si le problème revient, on ouvre un nouveau signalement (le
> lien reste disponible en permanence) plutôt que d'essayer d'annuler la
> fermeture.

Le bandeau disparaît de lui-même une fois le signalement traité — par vous ou
par le bureau (voir le [Guide administrateur](Guide-Admin)).

### Voir toutes les boîtes signalées

Le bandeau ne parle que de la boîte que vous tenez. Pour la liste complète —
ce qu'il y a à réparer, dans toute la ludothèque — ouvrir **Carnet** dans le
menu. On y retrouve les mêmes signalements, filtrables par état et par
catégorie, avec le même bouton **Marquer traité**. Voir le
[guide bénévole](Guide-Benevole).

## Ne jamais bloquer

Principe central de l'application : si la réalité physique ne correspond
pas exactement à ce que dit l'écran (par exemple un jeu marqué disponible
alors qu'il est en fait sur une table), l'application ne renvoie jamais une
erreur bloquante. Elle affiche un message explicite et propose une action
de rattrapage en un geste (comme « Le re-prêter »).

## Si ça ne marche pas

**Sur téléphone, les outils du bureau n'apparaissent pas en bas du
catalogue.** Ils ne s'affichent que connecté avec le mot de passe du bureau
ou de l'administrateur (un téléphone seulement activé comme bénévole ne les
a pas). Sur un écran large, ils sont dans le bandeau de gauche, **Jeux et
boîtes**, et plus en bas de page.

**Au catalogue : « Aucun jeu ne porte toutes ces catégories. »**
Aucun jeu ne porte à la fois toutes les catégories cochées. Toucher **Retirer
les catégories**, juste dessous : les autres filtres (nom, âge, joueurs,
disponibles) sont gardés. Ou retirer une seule catégorie en touchant sa
pastille. Si d'autres filtres sont posés, le message est « Aucun jeu ne
correspond à ces critères. », avec le même lien.

**Au catalogue : la ligne « Jeux rangés à : » n'apparaît pas.**
Elle n'existe que si le module **Nos rendez-vous** est activé pour vous
(voir [Fonctionnalités](Fonctionnalites)) et qu'au moins un lieu, non
archivé, est relié à un emplacement de rangement (écran **Lieux** des
rendez-vous). Un lien vers un lieu archivé ou sans emplacement ouvre le
catalogue entier, sans filtre.

**Au catalogue, sur ordinateur : pas de bandeau à gauche.**
Il n'apparaît qu'à un appareil activé (bénévole) ou au bureau connecté, et
sur un écran large. Activer l'appareil par le lien d'activation, ou
élargir la fenêtre.

**Au catalogue : « Aucun jeu n'est rangé à ce lieu pour l'instant. »**
Aucune boîte n'a encore pour emplacement celui de ce lieu. Ranger les jeux
à cet emplacement (voir [Module Rangement](Module-Rangement)), ou toucher la
pastille du lieu pour revoir tout le catalogue.

**« Cet exemplaire était déjà sorti (pochette n°… ). Rien n'a été
modifié. »**
Quelqu'un a déjà enregistré ce prêt, ou vous avez appuyé deux fois. Rien
n'a été dupliqué. Si la boîte est devant vous et qu'elle repart avec une
autre personne, utiliser **Le re-prêter** : l'ancien prêt est clos et un
nouveau numéro est attribué.

**« Cet exemplaire était déjà sorti (pochette n°0). Rien n'a été
modifié. »**
Le numéro 0 veut dire que la boîte est déjà sortie **pour un tournoi ou
une démo**, sans pochette : un autre bénévole l'a fait juste avant, ou vous
avez appuyé deux fois. Rien n'a été dupliqué. Rescanner la boîte : l'écran
dit laquelle (**Sorti — tournoi** ou **Sorti — démo**).

**J'ai pressé « Sortir pour un tournoi » au lieu de « Sortir pour une
démo » (ou l'inverse).**
Presser aussitôt **Rendre**, puis le bon bouton. La première sortie reste
comptée une fois à part dans les statistiques (« Sorties « tournoi » du
prêt ») : aucun écran ne permet de la corriger. Elle ne compte jamais
parmi les prêts au public.

**« La pochette n°… est déjà prise par … Rien n'a été modifié. »**
Vous avez demandé, avec **Utiliser une autre pochette**, un numéro qu'un
autre prêt en cours occupe déjà : l'application refuse de mettre deux
pièces d'identité dans la même pochette. Le prêt reste sur le numéro
indiqué juste dessous. Choisir un autre numéro dans le champ resté ouvert,
ou garder celui-là.

**Une pochette en bon état n'est plus jamais proposée**
Elle a été écartée par **Utiliser une autre pochette**. La remettre en
service depuis le bloc **Pochettes écartées**, en bas de la page
[Jeux sortis](Jeux-Sortis).

**« Boîte retirée » au scan d'une boîte que vous avez en main**
Le bureau l'a retirée du catalogue. Ne la prêtez pas : remettez-la au
bureau, qui la remettra en service si c'est une erreur.

**« Cette boîte a été retirée du catalogue entre-temps. Rien n'a été
enregistré. »**
Le bureau l'a retirée pendant que son écran était ouvert. Proposez une autre
boîte du même jeu.

**« … n'est pas un numéro de pochette »**
Le champ attend un nombre entier entre 1 et 9999, sans lettre ni espace.
Rien n'a été modifié : retaper le numéro.

**« Cet exemplaire était déjà disponible. Rien à rendre. »**
Le retour a déjà été enregistré, par vous ou par un autre bénévole. Il n'y
a rien à faire.

**« Un autre bénévole enregistrait une opération au même moment. Rien n'a
été enregistré. »**
Deux enregistrements sont arrivés dans la même fraction de seconde.
L'application les traite volontairement l'un après l'autre, pour que deux
pièces d'identité ne se retrouvent jamais dans la même pochette. Appuyer à
nouveau sur le bouton : comme rien n'a été enregistré, il n'y a aucun
risque de créer un doublon. Si ce message revient souvent, le signaler au
bureau. Ce message peut aussi apparaître pendant un transfert de pochette.

**La fiche qui s'ouvre après une saisie n'est pas le bon jeu**
Le bandeau bleu en tête d'écran est là pour ça : presser **Ressaisir le code
de la boîte** et retaper. Tant qu'aucune action n'a été pressée, rien n'a été
enregistré — il n'y a rien à défaire. Si un prêt a déjà été enregistré sur la
mauvaise boîte, presser **Rendre** sur cette fiche, puis prêter la bonne : un
retour en moins d'une minute est compté comme une erreur de prêt, pas comme un
vrai prêt.

**En saisie manuelle : « Aucune boîte ne porte le code « … ». Vérifiez et
réessayez. »**
Le code tapé ne correspond à aucune boîte du catalogue, même en ignorant les
zéros du début et les majuscules. Le champ garde ce qui a été tapé : il n'y a
rien à ressaisir en entier. Vérifier sur l'étiquette qu'il s'agit bien du
**grand nombre** du cadre du bas, et non du petit code de rangement à côté.
Si le code contient une lettre et que le clavier n'en propose pas, presser
**Le code de ma boîte contient une lettre — afficher le clavier complet**.

**En saisie manuelle : « Plusieurs boîtes ressemblent à « … » : … »**
Deux boîtes du catalogue ne se distinguent que par un zéro du début.
L'application ne choisit jamais à votre place : recopier le code
**exactement** tel qu'il est écrit sur l'étiquette. Les codes possibles sont
affichés dans le message.

**Pendant un transfert de pochette :**

- **« … est déjà sortie, enregistrée sur la pochette n°… »** — la boîte
  visée par le transfert est notée prêtée. Rien n'a été enregistré. Deux
  suites possibles : viser une autre boîte (la caméra est restée active), ou,
  si la boîte est devant vous parce que son retour n'a jamais été scanné,
  vérifier la pochette annoncée, puis presser **« Pochette vide, je
  continue »** ou **« Pochette pas vide — prévenir le bureau »**.
- **« Le bureau est prévenu. Rien n'a été transféré. »** — c'est la suite
  normale de **« Pochette pas vide — prévenir le bureau »**. Laisser la pièce
  d'identité où elle est et viser un autre jeu. Si le bureau a vidé la
  pochette entre-temps, rescanner la boîte : **« Pochette vide, je
  continue »** est de nouveau proposé.
- **« Cette boîte a déjà été rendue par un autre bénévole entre-temps. Il
  n'y a plus de pochette à transférer. »** — un autre bénévole a rendu le
  jeu de départ avant que le transfert ne soit lancé. La pochette a déjà
  été libérée normalement ; utiliser **Prêter** pour la suite.
- **« Cette sortie est un prêt de tournoi : il n'y a pas de pièce
  d'identité à transférer. »** (ou **« Cette sortie est une démo : … »**)
  — le bouton de transfert ne devrait pas
  s'afficher dans ce cas ; si ce message apparaît malgré tout (lien ouvert
  depuis un ancien onglet, par exemple), utiliser **Rendre**.
- **« Aucune boîte ne porte le code « … ». Vérifiez et réessayez. »** — le
  code tapé dans la saisie manuelle du transfert ne correspond à aucun
  exemplaire du catalogue, même en ignorant les zéros du début et les
  majuscules. Vérifier le code sur l'étiquette : c'est le **grand nombre** du
  cadre du bas, pas le petit code de rangement à côté.
- **« Plusieurs boîtes ressemblent à « … » : … »** — deux boîtes du catalogue
  ne se distinguent que par un zéro du début. L'application ne choisit pas à
  la place du bénévole : recopier le code **exactement** tel qu'il est écrit
  sur l'étiquette, zéros compris.

**Pendant un échange (le jeu voulu scanné en premier) :**

- **« C'est le jeu que le visiteur emporte. Scannez celui qu'il
  rapporte. »** — vous avez scanné à nouveau le jeu qu'il veut. Rien n'a été
  enregistré ; la caméra reste active : viser l'autre boîte.
- **« … n'est pas noté sorti : il n'y a pas de pochette à reprendre. »** —
  le jeu rapporté a déjà été rendu (par vous ou par un autre bénévole), ou
  n'a jamais été prêté. Il n'y a pas de pochette à garder : le visiteur a
  déjà récupéré sa pièce d'identité, ou ne l'a jamais déposée. Presser
  **Prêter …** pour un prêt ordinaire, avec une nouvelle pochette, ou viser
  un autre jeu rapporté avec la caméra.
- **« … est sorti pour un tournoi : il n'a pas de pièce d'identité. »**
  (ou **« … est sorti pour une démo : … »**) — le jeu rapporté revient
  d'une table de tournoi ou de démo. Presser **Ouvrir … pour le
  rendre** pour enregistrer son retour, puis **Prêter …** sur le jeu voulu ;
  ou presser directement **Prêter …** sur cet écran.
- **« Aucune boîte ne porte le code « … ». Vérifiez et réessayez. »** — le
  code scanné ou tapé ne correspond à aucune boîte du catalogue. Vérifier le
  **grand nombre** de l'étiquette, ou scanner à nouveau.
- **« … est déjà sortie, enregistrée sur la pochette n°… »** sur l'écran
  **Confirmer l'échange** — un autre bénévole a prêté le jeu voulu pendant
  que vous scanniez. Si la boîte est devant vous, c'est un retour qui n'a
  pas été scanné : mêmes boutons que pour le transfert, ci-dessus.
- **« La boîte … a été retirée du catalogue »** — le bureau a retiré le jeu
  voulu entre-temps. Rien n'a été enregistré : proposer une autre boîte.
- Après **Confirmer**, un refus s'affiche comme pour un transfert habituel
  (voir la liste juste au-dessus) : rien n'a été enregistré, la pièce
  d'identité reste dans sa pochette.

**En signalant un problème : « Choisissez une catégorie avant d'envoyer. »**
Aucune catégorie n'a été cochée. Le formulaire revient **avec le détail déjà
tapé** : rien n'est à ressaisir, il suffit de cocher une ligne et de
renvoyer.

**« Cette catégorie n'est plus disponible. Choisissez-en une autre. »**
Le bureau a retiré cette catégorie de la liste entre le moment où l'écran
s'est affiché et l'envoi. Là encore, le détail tapé est conservé : choisir
une autre catégorie suffit.

**Un visiteur dit que son QR affiche « Ce jeu n'est pas encore
enregistré ».**
C'est un QR éphémère que personne n'a encore nommé. Le scanner avec votre
téléphone de bénévole et nommer le jeu (voir « Un QR éphémère pas encore
nommé »).

**Un QR éphémère déjà nommé propose de nouveau « Nommer ce jeu ».**
Le bureau a libéré les QR éphémères : ce QR est redevenu vierge. Si le jeu
est encore là et doit être prêté, le nommer à nouveau : il redevient une
boîte prêtable, l'ancienne garde ses prêts passés.

**En nommant un QR éphémère : « Écrivez le nom du jeu avant
d'enregistrer. » ou « Ce nom est trop long… ».**
Le formulaire revient avec ce que vous avez tapé : compléter ou raccourcir
le nom (le nom du jeu seulement), puis presser à nouveau **Nommer ce jeu**.

**« Un autre bénévole vient de nommer ce QR « … ». Rien n'a été
modifié. »**
Quelqu'un a nommé ce QR juste avant vous. Vérifier que le nom affiché est
bien celui du jeu en main ; sinon, presser **Corriger le nom** en bas de
l'écran.

**« Le nom ne se corrige plus ici : cette boîte a déjà été sortie. »**
La boîte a déjà été prêtée : son nom se corrige au bureau. Le prévenir avec
**Signaler un problème**.

**Le QR éphémère ne se lit pas.** Taper son code dans la saisie manuelle du
scanner : `X03`, ou simplement `x3`.

**Deux bénévoles voient le même numéro de pochette.**
Cela ne doit plus se produire. Si vous le constatez malgré tout : ne pas
mettre les deux pièces d'identité dans la même pochette, en placer une
dans une pochette libre, noter les deux numéros et prévenir le bureau.

## Les numéros de pochette

Pourquoi le n°7 peut revenir alors qu'on en est au 84ᵉ prêt de la journée :

```mermaid
flowchart LR
    L["Numéro libre"] -->|"Prêt : on prend<br/>le plus petit libre"| O["Numéro occupé<br/>une pièce d'identité<br/>est dedans"]
    O -->|"Retour : la pièce<br/>est rendue"| L
    O -->|"Re-prêt : oubli de scan"| L
    L2["Aucune limite haute :<br/>si tous sont pris,<br/>on crée le suivant"] -.-> L
```

- La numérotation commence à 1. À chaque nouveau prêt, le **plus petit
  numéro libre** est attribué.
- Un numéro libéré au retour est immédiatement **recyclé** pour le prêt
  suivant.
- **Aucune limite** : le stock de pochettes numérotées est extensible, un
  prêt n'est jamais refusé faute de numéro disponible.
- Le numéro doit toujours rester **physiquement attaché** à la pièce
  d'identité déposée (pochette ou ticket numéroté), pour permettre une
  restitution rapide au retour.
- Une fois le prêt terminé, le numéro est **effacé de l'historique**. Il ne
  sert qu'à retrouver une pièce d'identité pendant le prêt : la pochette
  étant rendue puis réutilisée pour quelqu'un d'autre, le conserver
  n'apprendrait plus rien et exposerait inutilement cette information dans
  les exports et les sauvegardes. La ligne du prêt, elle, reste : les
  statistiques ne changent pas.
- **Seule exception à la règle du plus petit numéro libre** : le transfert
  de pochette (voir plus haut, « Rendre un jeu et en prêter un autre sans
  toucher à la pochette ») conserve toujours le numéro déjà attribué, même
  si un numéro plus petit est libre à cet instant — la pièce d'identité
  n'ayant pas bougé, la pochette n'a jamais été rendue disponible.

## Ce qui n'est jamais stocké

Aucun nom, aucune coordonnée, aucune information sur la personne qui
emprunte n'est enregistrée. Voir [RGPD](Rgpd) pour le détail complet.

## Suivi dans le journal d'activité

Chaque prêt, retour, re-prêt, sortie pour un tournoi ou pour une démo, et transfert de
pochette laisse une ligne dans le [journal d'activité](Journal-Activite),
avec le **nom du jeu** (jamais le numéro de pochette) — un transfert porte
les **deux** noms de jeux (« Catan → Dixit »). Les **échecs** aussi :
« déjà sorti », « déjà disponible », une boîte retirée du catalogue, un
transfert refusé (boîte déjà rendue, boîte déjà prêtée, boîte retirée,
sortie de tournoi ou de démo), ou un conflit d'accès
simultané (« occupé », si deux bénévoles scannent la même boîte au même
instant) — c'est justement le genre d'incident qu'on cherche à comprendre
après coup. Ce journal
complète les statistiques (qui gardent tout l'historique des prêts), il ne
les remplace pas.

Nommer un **QR éphémère**, ou corriger son nom, laisse une ligne avec le
code et le nom du jeu. Un nom refusé (vide, trop long) n'y figure jamais.

Les **signalements** y laissent également une ligne — à leur création comme
à leur clôture par le bureau —, avec le nom du jeu et la catégorie choisie.
Le **détail libre n'y figure jamais** : il reste dans le carnet de
maintenance, visible des seuls bénévoles et administrateurs.

## Pour les bénévoles au quotidien

Voir le [Guide bénévole](Guide-Benevole) pour le mode d'emploi pas à pas
du jour de l'événement, et la [FAQ](FAQ) pour les cas particuliers
(jeu absent du catalogue, retour oublié, étiquette abîmée…).
