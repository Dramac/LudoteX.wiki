# Guide administrateur

Ce guide couvre tout ce qui se fait depuis l'espace d'administration
(`/admin`), protégé par mot de passe. Il s'adresse aux deux niveaux qui y
entrent :

- **le bureau**, avec le mot de passe du bureau : la gestion courante de
  l'événement et des jeux, durablement, depuis son téléphone ;
- **l'administrateur**, avec le mot de passe administrateur : tout ce que
  fait le bureau, plus la sécurité, les sauvegardes, les réglages de
  l'application et les effacements définitifs.

Pour savoir lequel vous avez : connecté avec le mot de passe du bureau, le
tableau de bord affiche en tête « Connecté avec le mot de passe du bureau. ».
Les sections d'un geste que le bureau n'a pas commencent par
*Réservé à l'administrateur.* La liste de ce que le bureau ouvre est dans « Ce que le
bureau peut ouvrir », plus bas. Membre du bureau, commencez par le
[Guide bureau](Guide-Bureau), plus court, qui vous renvoie ici au bon endroit.

## Se connecter

Toucher **Connexion du bureau**, tout en bas de n'importe quelle page (ou
ouvrir `/admin`), entrer le **Mot de passe**, puis toucher
**Se connecter**. Ce mot de passe est différent du jeton bénévole (voir
[Accès et jeton](Acces-et-Token) pour la différence entre les deux). Une
fois connecté, vous arrivez sur le **tableau de bord** de l'administration
(ou sur la page que vous aviez demandée avant de vous connecter).

C'est le même écran pour le **mot de passe du bureau**, s'il a été défini
(voir « Le mot de passe du bureau » plus bas) : c'est le mot de passe tapé
qui décide. Avec celui du bureau, vous arrivez sur le tableau de bord du
bureau, qui affiche en tête « Connecté avec le mot de passe du bureau. ».
Le bureau ouvre la gestion courante (jeux et boîtes, événement, planning,
rendez-vous…), mais pas les pages réservées à l'administrateur : la liste
est plus bas, dans « Ce que le bureau peut ouvrir ». Le téléphone reste
connecté d'un jour sur l'autre et ouvre aussi les écrans bénévole (prêt,
scanner…) sans le lien d'activation.

### Si ça ne marche pas

- **« Mot de passe incorrect. »** : retaper le mot de passe administrateur
  ou celui du bureau (pas le jeton bénévole) ; attention aux majuscules.
  Avec le mot de passe du bureau, il a peut-être été **changé ou retiré**
  par l'administrateur : lui demander le nouveau.
- **Un téléphone du bureau a été déconnecté sans rien faire** : le mot de
  passe du bureau a été changé ou retiré, ce qui déconnecte tous les
  appareils du bureau. Se reconnecter avec le nouveau mot de passe.
- **« Trop de tentatives depuis cette connexion. »** : attendre le délai
  indiqué sans réessayer ; chaque essai d'ici là le repousse.
- **« L'administration n'est pas encore ouverte »** ou **« Aucun mot de passe
  administrateur n'est défini. »** : la personne qui s'occupe du serveur doit
  d'abord définir le mot de passe ; rechargez ensuite la page.

## Se repérer dans l'administration

Les outils de l'administration sont rangés en six thèmes : **Jeux et
boîtes**, **Rendez-vous**, **L'événement**, **Accès et sécurité**,
**Données** et **Réglages**.

- **Sur ordinateur** (écran large), un **bandeau à gauche** les présente sur
  toutes les pages de l'administration : **Tableau de bord** en tête, puis
  les six thèmes, et **Se déconnecter** en dernier. La page où vous êtes y
  est surlignée.
- **Sur téléphone ou tablette**, le tableau de bord présente les mêmes
  outils en **grandes tuiles**, par thème. Le menu des bénévoles reste dans
  la barre du bas.
- En haut de chaque page de l'administration, le lien **← Administration**
  ramène au tableau de bord ; à côté, le nom du thème rappelle où vous êtes.
- **Le thème « Jeux et boîtes »** n'a qu'une entrée, **Catalogue et
  outils**, qui ouvre le catalogue. Les outils du bureau sur les jeux
  (**Rechercher un jeu**, **Créer un jeu**, **Étiquettes**, **Rangement**,
  **Carnet de maintenance**, **Catégories de signalement**, **Jeux
  demandés**) se trouvent là :
  - **sur ordinateur**, dans le bandeau de gauche du catalogue, **Jeux et
    boîtes** : **Catalogue** en tête, **Au comptoir** (**Jeux sortis**,
    **Carnet**, **Noter un jeu demandé**), puis **Outils du bureau** (les
    sept outils) et, en dernier, **Administration**, qui ramène au tableau
    de bord ;
  - **sur téléphone ou tablette**, en **tuiles tout en bas du catalogue**,
    sous la liste des jeux : **Outils du bureau**, les mêmes sept outils et
    **Administration**. Seuls le bureau et l'administrateur les voient.

  Une fois un outil ouvert, le lien **← Administration** en haut de la page
  ramène au tableau de bord.
- **Le thème « Rendez-vous »** rassemble ce qui sert toute l'année :
  **Calendrier des rendez-vous**, **Créer des rendez-vous**, **Valises**,
  **Communication** (les visuels et le texte du programme d'un mois, voir
  [Rendez-vous](Module-Rendez-vous)) et **Bilan des rendez-vous**.
- **Cinq outils du thème « L'événement »** (**Programme et tournois**,
  **Importer le programme**, **Types de séance**, **Publics**, **Lieux et
  tables**) restent eux aussi à leur place dans le bandeau et dans les
  tuiles. Sur ordinateur, une fois l'un d'eux ouvert, le bandeau de gauche
  devient celui de **Tournois et programme** : **Tournois** en tête,
  **Préparer**, **Pendant l'événement**, **Aide**, puis **Outils du bureau**
  et **Administration** en dernier. Le lien **← Administration ·
  L'événement** reste en haut de la page.

Certaines pages sont faites pour un grand écran : **Étiquettes**,
**Importer le programme**, **Bilan des rendez-vous** et **Catalogue et
sauvegardes**. Leur tuile porte la marque 💻 et, sur téléphone, un bandeau
le rappelle en haut de la page : **Écran fortement conseillé sur
ordinateur**. Rien n'y est bloqué : vous pouvez continuer au téléphone.

![Tableau de bord de l'administration sur ordinateur : le bandeau latéral rangé par thème, l'état du serveur et les actions définitives](images/guide-admin-tableau-de-bord.png)

### Le tableau de bord

De haut en bas :

1. **À traiter** : n'apparaît que s'il y a quelque chose à faire, une ligne
   par sujet avec son bouton — l'accès bénévole expiré ou sur le point de
   l'être (**Prolonger**), des signalements ouverts dans le carnet de
   maintenance (**Voir**), et, juste après la clôture de fin d'événement,
   des QR éphémères encore nommés (**Libérer**).
2. Les **tuiles** par thème (téléphone et tablette seulement).
3. **État du serveur** : une ligne par point surveillé (sauvegarde, disque,
   bases, accès bénévole, annonces affichées en salle s'il y en a, version),
   chacune avec « Ok » ou « Attention ». Le détail est sur **Toute la
   supervision**.
4. **Actions définitives**, dans un cadre rouge : **Clôturer tous les
   prêts…** (voir « Clôture de fin d'événement ») et, sur le site de
   formation seulement, **Réinitialiser les données de formation…**. Chacune
   ouvre d'abord une page de confirmation.
5. **Se déconnecter**.

### Si ça ne marche pas

- *Je ne vois pas le bandeau à gauche* : il n'apparaît que sur un écran
  large (ordinateur, tablette tenue en largeur de grande taille). Sur un
  écran plus étroit, utiliser les tuiles du tableau de bord, ou le lien
  **← Administration** en haut de chaque page.
- *Le bandeau de gauche ne montre plus les six thèmes* : vous êtes sur un
  outil de **Jeux et boîtes** (ou sur le catalogue), ou de **Tournois et
  programme** (ou sur la liste des tournois), qui ont leur propre bandeau.
  Cliquer sur **Administration**, en bas de ce bandeau, ou sur
  **← Administration** en haut de la page.
- *Sur téléphone, je ne trouve plus « Rechercher un jeu » (ni les autres
  outils des jeux)* : dans le tableau de bord, toucher **Catalogue et
  outils**, puis descendre tout en bas du catalogue, sous la liste des
  jeux : les **Outils du bureau** y sont en tuiles. Ils n'apparaissent que
  connecté avec le mot de passe du bureau ou de l'administrateur.
- *Je ne trouve plus « Hors événement » ni « Programme du mois »* : le
  thème s'appelle désormais **Rendez-vous**, juste sous **Jeux et boîtes**,
  et le programme du mois se prépare depuis son entrée **Communication**.
- *Je ne trouve plus un outil* : plusieurs entrées ont changé de nom dans le
  menu. **Gestion de l'événement** s'appelle **Nom, date, éditions** ;
  **Types de programme**, **Types de séance** ; **Publics du programme**,
  **Publics** ; **Lieux du programme**, **Lieux et tables** ; **Données &
  sauvegarde**, **Catalogue et sauvegardes** ; **Palmarès**, **Gagnants des
  tournois**. Les pages portent désormais le même titre que le menu.
  **Rangement** est passé dans **Jeux et boîtes**. Trois entrées sont
  nouvelles : **Programme et tournois**, **Tombola** et **Valises**.
- *Le bloc « À traiter » a disparu* : c'est qu'il n'y a plus rien à faire.
- *Connecté avec le mot de passe du bureau, je ne vois ni « État du
  serveur » ni « Actions définitives »* : c'est voulu, ils sont réservés à
  l'administrateur. Le tableau de bord du bureau garde **À traiter** et les
  tuiles des pages qu'il peut ouvrir.

## Les listes réglables

Cinq listes de noms se gèrent de la même façon : **Types de séance**,
**Publics**, **Lieux et tables** (thème « L'événement »), **Catégories de
signalement** et la liste des emplacements du local, sur la page
**Rangement** (un des outils du bureau de **Jeux et boîtes**, atteints
par **Catalogue et outils**).

Sur téléphone, chaque entrée est une carte : son nom en tête, puis son
**État** (actif ou archivé), son usage (combien de séances, de signalements
ou de boîtes s'y rattachent) et son **Ordre**. Sur ordinateur, les mêmes
informations sont en colonnes.

![Une catégorie de signalement en carte sur téléphone, le repli Modifier ouvert : nom, Renommer, Archiver, puis Supprimer… en rouge](images/guide-admin-liste-reglable.png)

- **Ajouter** : la carte **Ajouter …** est au-dessus de la liste. Remplir
  **Nom** (et, selon la liste, **Icône** ou **Nombre de tables**), puis
  toucher **Ajouter**.
- **Changer l'ordre** : les flèches **▲** et **▼** de la ligne. La première
  entrée n'a pas de ▲, la dernière pas de ▼.
- **Renommer, archiver** : toucher **Modifier** sur la ligne. Le repli
  s'ouvre : corriger le **Nom** (et l'**Icône** ou le **Nombre de tables**)
  puis toucher **Renommer** (ou **Enregistrer** pour un lieu) ; ou toucher
  **Archiver** pour retirer l'entrée des formulaires sans rien perdre
  (**Réactiver** la remet).
- **Supprimer**, en trois temps :
  1. toucher **Modifier** sur la ligne, puis **Supprimer…**, en rouge, en
     bas du repli ;
  2. sur la page qui s'ouvre, cocher **Je confirme vouloir supprimer « … »** ;
  3. toucher **Supprimer définitivement**. **Annuler** ramène à la liste.

  **Supprimer…** n'apparaît que pour une entrée que plus rien n'utilise. À
  sa place, une phrase dit combien d'éléments en dépendent : archiver
  l'entrée suffit alors à ne plus la proposer.

![Page de confirmation de la suppression d'une catégorie : case à cocher, Supprimer définitivement, Annuler](images/guide-admin-liste-supprimer.png)

```mermaid
flowchart LR
  A[Modifier] --> B[Supprimer…]
  B --> C[Cocher la case]
  C --> D[Supprimer définitivement]
  B -.-> E[Annuler : retour à la liste]
```

### Si ça ne marche pas

- *Je ne vois pas Supprimer…* : l'entrée est encore utilisée (le repli le
  dit). **Archiver** la retire des formulaires ; ou changer d'abord ce qui
  s'y rattache.
- *« Cochez la case pour confirmer la suppression : rien n'a été
  supprimé. »* : la case n'était pas cochée. La cocher, puis toucher de
  nouveau **Supprimer définitivement**.
- *« Suppression refusée : … »* : quelqu'un a utilisé l'entrée entre-temps.
  Rien n'est supprimé ; **Archiver** reste possible.
- *« Entrée introuvable : elle a sans doute déjà été supprimée. Rien n'a
  été modifié. »* : la page était ancienne, ou un autre appareil a déjà
  supprimé l'entrée. La liste affichée est à jour.
- *Le nombre de tables est refusé* : le repli de la ligne reste ouvert, avec
  ce que vous aviez tapé et le message sous le champ. Taper un nombre entier,
  1 ou plus, ou vider la case, puis **Enregistrer**.

## L'aide en ligne

L'entrée **❓ Aide** de l'administration (thème « Réglages ») ouvre un
mode d'emploi intégré à l'application, à `/admin/aide`. Il reprend
l'essentiel de ce guide, organisé autrement : par **moment de l'événement**
plutôt que par écran — *Avant*, *Pendant*, *Après*, et *En cas de problème*.
Le **sommaire** sous le titre mène directement à chacune des quatre parties ;
toutes restent dépliées, ce qui permet de chercher un mot dans la page avec
la recherche du navigateur.

C'est la page à ouvrir quand on hésite devant un bouton, en particulier
avant une action irréversible. Les écrans les plus délicats (données et
sauvegarde, accès bénévole, fonctionnalités, planning) portent d'ailleurs
chacun un petit bloc **« ❓ »** dépliable qui rappelle l'essentiel sur place
et renvoie au paragraphe correspondant.

Ce guide-ci reste plus détaillé ; l'aide en ligne a l'avantage d'être
disponible sans quitter l'application, y compris depuis une tablette le jour
de l'événement.

## Importer / exporter le catalogue

*Réservé à l'administrateur.*

Depuis **Catalogue et sauvegardes** (thème « Données »). La page commence
par les exports et les archives du serveur, gestes sans risque ; viennent
ensuite l'import du catalogue, puis, en dernier, dans le cadre rouge
**Actions définitives**, la restauration d'une sauvegarde complète (sur
téléphone, tout en bas de la page ; sur ordinateur, en bas de la seconde
colonne).

![Écran Catalogue et sauvegardes : exports, archives du serveur, import du catalogue et restauration dans les actions définitives](images/guide-admin-donnees-sauvegarde.png)

- **Catalogue — importer (CSV)** : choisir un fichier CSV (le même format
  que celui utilisé pour la mise en place initiale), cocher la case **Je mets
  à jour le catalogue avec ce fichier**, puis presser **Importer**, pour
  créer ou mettre à jour des fiches de jeux en une fois. La phrase sous la
  case rappelle ce qui va se passer : aucun jeu n'est supprimé, mais les
  fiches présentes dans le fichier sont remplacées par lui.
  Seul le CSV est accepté : un classeur Excel s'enregistre d'abord au format
  CSV, et le fichier obtenu s'importe tel quel, accents compris. Dans ce cas
  le message de fin d'import précise que le fichier « a été lu comme un CSV
  enregistré par Excel » : ouvrez alors le catalogue et vérifiez qu'un nom
  accentué s'affiche correctement. S'il s'affiche avec des caractères
  étranges, enregistrez le classeur au format « CSV UTF-8 » et réimportez-le.
  L'import est tolérant : il accepte les colonnes qu'il reconnaît et
  ignore les autres, et peut être relancé plusieurs fois sans dupliquer les
  jeux déjà en base. ⚠️ Pour un jeu déjà connu, une colonne **laissée vide
  dans le fichier vide aussi la fiche** (sauf les colonnes de rangement et
  les colonnes **Lettres classement** et **Fiche BoardGameGeek**, qui sont
  préservées). Réimportez un fichier complet plutôt qu'un fichier partiel.
- **Un fichier plus ancien qu'une correction faite à l'écran** (voir
  « Corriger la fiche d'un jeu » plus bas) est importé quand même : c'est le
  fichier qui fait foi. Mais le message de fin d'import le dit — combien de
  fiches, lesquelles, et pour chacune ce qui valait avant et ce que le fichier
  a mis à la place, avec un lien vers la fiche pour la corriger de nouveau.
  Pour éviter cela, **exportez le catalogue après vos corrections** et
  travaillez sur ce fichier-là : il les contient déjà, et son import ne
  signale rien.
- **Un jeu renommé à l'écran** se retrouve dans le fichier exporté sous son
  nouveau nom, et le réimport le reconnaît : il ne crée pas de second jeu. Une
  boîte ajoutée dans le fichier sous ce nouveau nom rejoint le même jeu. En
  revanche, donner à une boîte **un autre nom** dans le fichier la fait
  changer de jeu, comme avant. Pour réunir deux jeux saisis sous deux noms,
  préférez l'écran : « Rattacher les boîtes d'un jeu à un autre jeu », plus
  bas. Si **toutes** les boîtes d'un jeu changent de nom dans le fichier,
  l'ancien jeu reste, sans aucune boîte : il disparaît du catalogue et
  de **Rechercher un jeu**. Si le message de fin d'import donne un lien vers
  sa fiche, celle-ci s'ouvre normalement : elle indique « Ce jeu n'a plus
  aucune boîte » et propose **Ajouter un exemplaire**.
- **Un fichier exporté avant un rattachement** remet les boîtes sous leur
  ancien nom, donc dans leur ancien jeu, qui est recréé : le fichier fait
  foi. Le message de fin d'import le signale, comme une correction défaite,
  sur la fiche du jeu qui avait reçu les boîtes. Exportez le catalogue après
  un rattachement, et travaillez sur ce fichier-là.
- **La colonne « Type jeu »** porte les catégories du jeu. Un jeu peut en
  avoir plusieurs : séparez-les par une virgule, par exemple
  « Cartes, Ambiance ». LudoteX reconnaît une catégorie déjà connue même
  écrite autrement — « bluff », « BLUFF » ou « Bluff », « strategie » ou
  « Stratégie » : c'est la même, et elle garde l'écriture qu'elle a déjà dans
  le catalogue. Changer seulement les majuscules ou les accents d'une
  catégorie dans le fichier ne la renomme donc pas. Une catégorie que
  LudoteX ne connaît pas encore est **créée**, et le message de fin d'import
  la nomme, par exemple « 1 nouvelle catégorie créée : Hasard. » : relisez
  ce message, une faute de frappe dans le fichier y apparaît tout de suite.
  Une catégorie que plus aucun jeu ne porte disparaît du catalogue. Pour
  corriger une catégorie mal écrite partout, corrigez-la dans le fichier,
  puis réimportez-le.
- **La colonne « Fiche BoardGameGeek »** porte le numéro de la fiche du jeu
  sur BoardGameGeek (voir « Corriger la fiche d'un jeu »). On peut y mettre
  le numéro ou l'adresse de la page, ou **pas sur BGG** pour un jeu que
  BoardGameGeek ne connaît pas (voir « Relier les jeux un par un ») :
  l'export l'écrit ainsi, et l'import le relit, en majuscules comme en
  minuscules. Une case vide, ou un fichier sans cette colonne, **n'efface
  jamais** un numéro ni une marque déjà enregistrés ; un numéro dans la case
  retire la marque ; une case illisible laisse le jeu s'importer sans elle, et
  le message de fin d'import le signale.
- **La colonne « Lettres classement »** reçoit les trois lettres du code de
  classement (voir « Le code de classement » plus bas). Elle **restera vide**
  tant que la classification automatique n'est pas en service, et vous
  n'avez rien à y taper. Une case vide, ou un fichier sans cette colonne,
  **n'efface jamais** des lettres déjà enregistrées. Si une case porte des
  lettres que LudoteX ne reconnaît pas, le jeu est importé quand même, sans
  ces lettres, et le message de fin d'import le signale : c'est normal
  aujourd'hui, aucune lettre n'étant encore reconnue.
- **Catalogue — exporter** : **Télécharger en CSV** (ré-importable tel
  quel) ou **Télécharger en Excel** (fait pour être lu : pour le
  réimporter, l'enregistrer d'abord au format CSV).
- **Télécharger la sauvegarde complète (.zip)** : un lien génère un zip
  des trois bases de données (prêt, tournois, planning) et le propose au
  téléchargement direct dans le navigateur. Pratique pour garder une copie
  de côté avant une manipulation importante — voir la section
  « Supervision » plus bas pour une précision utile sur ce lien. Le fichier
  contient les noms et contacts des bénévoles du planning : rangez-le comme
  un document confidentiel (voir [RGPD](Rgpd)). Chaque téléchargement, de
  cette sauvegarde comme d'une archive du serveur, est inscrit au
  [journal d'activité](Journal-Activite).
- **Archives du serveur** : la liste des archives que le serveur dépose
  lui-même, voir ci-dessous.
- **Sauvegarde complète — restaurer** (dans **Actions définitives**, en
  dernier) : remplace **toutes** les données (prêts, tournois, programme,
  planning) par le contenu d'une sauvegarde. Deux temps, sur la même page :
  choisir le fichier `.zip`, puis cocher la case **Je remplace toutes les
  données par cette sauvegarde**, et enfin cliquer sur le bouton rouge
  **Restaurer**. L'état actuel est d'abord mis de côté sur le serveur
  (**Filet avant restauration**, dans « Archives du serveur »).

> La sauvegarde contient les **données**, pas les images : après une
> restauration, **le logo est à redéposer** depuis « Identité ». Voir
> « L'identité de l'association » plus bas. Les images des boîtes, elles, se
> recopient depuis BoardGameGeek : écran **Rechercher un jeu**, **Récupérer les données
> BGG manquantes**.

### Récupérer une archive du serveur

La section « Archives du serveur » liste, de la plus récente à la plus
ancienne, chaque archive présente sur le serveur, avec sa date, sa taille et
sa nature :

- **Sauvegarde de routine** — la sauvegarde automatique, faite deux fois par
  jour (à 3h et à 15h, heure du serveur) ;
- **Filet avant mise à jour** — la copie faite juste avant chaque mise à
  jour de l'application ;
- **Filet avant restauration** — la copie de l'état d'avant, faite
  automatiquement juste avant chaque restauration.

Pour revenir à l'une d'elles :

1. Cliquer sur **Télécharger** sur sa ligne : le fichier arrive dans le
   navigateur.
2. Dans **Actions définitives**, « Sauvegarde complète — restaurer » : choisir ce fichier, cocher la case **Je remplace toutes les
   données par cette sauvegarde**, puis cliquer sur **Restaurer**.

La liste ne permet ni de supprimer ni de modifier une archive : le serveur
garde les 60 sauvegardes de routine les plus récentes (un mois) et efface
les filets au bout de 30 jours.

> Chaque archive contient les trois bases, **planning bénévole compris** :
> les noms et contacts des bénévoles y figurent. Un fichier téléchargé se
> garde en lieu sûr, comme la sauvegarde complète.

#### Si ça ne marche pas

- **« Aucune archive sur le serveur pour l'instant. »** : la sauvegarde
  automatique n'a encore rien produit. Le bloc « Sauvegarde »
  de la supervision le signale aussi ; prévenir la personne référente
  technique.
- **« Cette archive n'est pas (ou plus) sur le serveur »** : elle a été
  effacée entre-temps (filet de plus de 30 jours, ou sauvegarde de routine
  remplacée par une plus récente). La page affiche la liste à jour : en
  choisir une autre.
- **« le dossier des sauvegardes n'a pas pu être lu »** : un problème de
  réglage sur le serveur. Prévenir la personne référente technique ; la
  sauvegarde complète du haut de la page reste disponible.
- **« Cochez la case … pour restaurer : rien n'a été remplacé »** (ou
  « … pour importer : rien n'a été importé ») : la case de confirmation
  n'était pas cochée. Rien n'a changé. Le navigateur ne garde pas le fichier
  choisi : le choisir de nouveau, cocher la case, puis recommencer.
- **La restauration refuse le fichier** : vérifier qu'il s'agit bien du
  fichier `.zip` téléchargé, sans l'avoir ouvert ni modifié. Voir aussi
  l'aide en ligne, « J'ai restauré la mauvaise sauvegarde ».
- **« Fichier trop volumineux : 15 Mo au maximum »** (restauration) ou
  **« … 8 Mo au maximum »** (import du catalogue) : une sauvegarde ou un
  catalogue pèsent bien moins que cela, c'est presque toujours un autre
  fichier choisi par erreur. Rien n'a été modifié : choisir le bon fichier et
  recommencer. Si c'est bien le bon, prévenir la personne référente
  technique.
- **Une page « Ce fichier est trop volumineux », sans le menu du site** : le
  fichier choisi est si lourd que le serveur l'a refusé avant même de le
  transmettre. Même cause, même remède : rien n'a été modifié, choisir le bon
  fichier et recommencer depuis **Revenir à l'administration**. Cette page
  peut aussi apparaître en déposant un logo beaucoup trop lourd.
- **« une fois décompressées, ses bases dépasseraient 200 Mo »** : ce fichier
  n'est pas une sauvegarde de l'application. Rien n'a été modifié ; choisir
  une archive de la liste ci-dessus.
- **« il ne ressemble pas à un catalogue »** (import) : le fichier compte
  plus de 20 000 lignes, bien plus qu'un catalogue de jeux. Rien n'a été
  importé : vérifier qu'il s'agit du bon export, puis recommencer.
- **Le message d'import annonce des dizaines de nouvelles catégories**
  (« … et 40 autres ») : la colonne « Type jeu » ne contient sans doute pas
  des catégories — une colonne décalée dans le tableur, le plus souvent. Les
  jeux sont importés quand même. Corriger le fichier, puis le réimporter :
  les catégories créées par erreur disparaissent d'elles-mêmes, dès que plus
  aucun jeu ne les porte.

## Créer une fiche de jeu

Depuis « Créer un jeu » : remplir le nom, le type (jeu ou extension), la
catégorie, le nombre de joueurs, la durée, l'âge conseillé, l'éditeur,
l'auteur, l'année et un descriptif. Un identifiant d'exemplaire est
attribué automatiquement. Les catégories existantes sont proposées en cases
dans le bloc **Catégories** : cocher celles du jeu, autant qu'il en faut.
Pour une catégorie qui n'est pas dans la liste, la taper dans le champ
**Ajouter une catégorie** ; plusieurs, séparées par une virgule (« Cartes,
Ambiance »). Une catégorie déjà connue est reconnue même tapée sans ses
majuscules ni ses accents : « bluff » rejoint « Bluff », sans en créer une
seconde. Même règle quand on corrige la fiche d'un jeu.

Presser **Créer le jeu** : la fiche du nouveau jeu s'ouvre, avec sa première
boîte et son étiquette à imprimer.

### Si ça ne marche pas

- **« Le nom est obligatoire. »** Le jeu n'est pas créé ; ce que vous avez
  tapé reste dans les cases. Taper le nom dans **Nom du jeu**, puis presser
  à nouveau **Créer le jeu**.

## Corriger la fiche d'un jeu

Une coquille dans un nom, un âge faux, un nombre de joueurs manquant : la
fiche se corrige directement, sans passer par le fichier du catalogue.

1. Depuis l'administration, **Rechercher un jeu**, puis ouvrir le jeu.
2. Dans l'encadré **Modifier la fiche** (lien **Fiche** du sommaire, en
   haut de page), corriger ce qui doit l'être. Pour
   **retirer** une information fausse, vider sa case.
3. Presser **Enregistrer la fiche**. Le message « Fiche enregistrée. »
   confirme ; « Rien n'a changé » veut dire que la fiche était déjà ainsi.

```mermaid
flowchart LR
    A[Rechercher un jeu] --> B[Modifier la fiche]
    B --> C[Enregistrer la fiche]
    C --> D{Le nom, l'âge, les joueurs<br/>ou la durée ont changé ?}
    D -- oui --> E[Réimprimer les étiquettes de ce jeu]
    D -- non --> F[Rien d'autre à faire]
```

Ce qu'il faut savoir :

- **La fiche d'un jeu se lit de haut en bas** : son nom et sa référence,
  puis un sommaire **Sur cette page** dont chaque lien descend à un encadré.
  Viennent ensuite **Relier à BoardGameGeek** (seulement pour un jeu qui n'y
  est pas encore relié), **Boîtes** (avec **➕ Ajouter un exemplaire**, puis
  une carte par boîte : étiquette, rangement, **Retirer…**), **Modifier la
  fiche**, **Prêts et rendez-vous**, **Lettres de classement** quand le jeu
  en porte, et tout en bas **Actions définitives**. Le sommaire ne montre
  que les encadrés présents sur la fiche ouverte.
- **Le nom peut changer, les étiquettes restent bonnes.** Le QR code de
  chaque boîte et les statistiques restent rattachés au jeu, quel que soit son
  nouveau nom. Donner à un jeu le nom d'un jeu qui existe déjà ne les réunit
  pas : voir « Rattacher les boîtes d'un jeu à un autre jeu », juste après.
- **Les catégories** : les cases de celles du jeu sont déjà cochées.
  Décocher pour retirer, cocher pour ajouter, ou taper une nouvelle catégorie
  dans **Ajouter une catégorie**. L'ordre des catégories du jeu, celui du
  tableur, est gardé : les nouvelles viennent à la suite. Enregistrer sans
  rien toucher ne change rien.
- **Les nombres de joueurs vont par deux** : indiquer le minimum et le
  maximum, le même nombre pour un jeu qui se joue à un nombre fixe de
  joueurs, ou vider les deux cases.
- **Fiche BoardGameGeek** : coller le numéro de la fiche du jeu sur
  boardgamegeek.com, ou simplement l'adresse de sa page. Un lien apparaît
  alors juste sous la case — **Ouvrir *nom du jeu* sur BoardGameGeek**, ou
  **Ouvrir la fiche n° …** tant que LudoteX ne connaît pas encore son nom —,
  qui ouvre la page dans un nouvel onglet : c'est l'occasion de vérifier que
  c'est le bon jeu. Vider la case retire le lien. Écrire **pas sur BGG** dans
  la case marque le jeu comme absent de BoardGameGeek, comme le bouton **Ce
  jeu n'est pas sur BGG** (voir « Relier les jeux un par un »). Sur la fiche
  publique, ce lien n'apparaît que si l'association l'a choisi (voir
  « L'identité de l'association »).
- **Retrouver les jeux qui n'ont pas encore de fiche BoardGameGeek** : sur
  l'écran **Rechercher un jeu**, cocher **Seulement les jeux sans fiche
  BoardGameGeek**, puis **Rechercher**. Le compte au-dessus de la liste dit
  combien il en reste ; la case se combine avec un début de nom. Les jeux
  marqués « pas sur BGG » n'y figurent pas.
- **Retrouver les jeux d'une ou plusieurs catégories** : sur l'écran
  **Rechercher un jeu**, ouvrir **Catégories**, cocher une ou plusieurs
  cases, puis **Rechercher**. Comme au catalogue, la liste ne garde que les
  jeux qui portent **toutes** les catégories cochées. Les cases se combinent
  avec un début de nom et avec **Seulement les jeux sans fiche
  BoardGameGeek**. Si la liste annonce « 0 jeu », décocher une catégorie.
- **Quand l'étiquette change.** Si la correction touche à ce qui est imprimé
  sur l'étiquette — le nom, l'âge, le nombre de joueurs ou la durée —, la
  fiche le signale aussitôt : l'étiquette déjà collée sur les boîtes n'est
  plus à jour. Le bouton **Réimprimer les étiquettes de ce jeu** produit, en
  un geste, la planche de toutes ses boîtes, au format de 8 lignes sur 2
  colonnes. Pour une autre mise en page, passer par l'écran « Étiquettes ».
  Ce rappel n'apparaît qu'une fois, juste après l'enregistrement : LudoteX ne
  sait pas ce qui a déjà été imprimé.
- **Lettres de classement.** Quand un jeu en porte, la fiche les affiche dans
  l'encadré **Lettres de classement**, avec leur sens. On ne peut pas les
  taper ; on peut seulement les retirer, les trois ensemble : tout en bas,
  sous **Actions définitives**, toucher **Effacer les trois lettres…**. Une
  page de confirmation montre les lettres et rappelle qu'elles ne
  reviendront qu'avec une prochaine classification ; cocher la case, puis
  toucher **Effacer les trois lettres**, ou **Annuler**.
- **Corriger à l'écran, puis réimporter un ancien fichier** défait la
  correction : voir « Importer / exporter le catalogue » plus haut.

### Si ça ne marche pas

- **« La fiche n'est pas enregistrée »** : une case au moins est refusée ;
  son message est écrit juste dessous, et tout ce que vous aviez tapé est
  conservé. Corriger cette case et presser de nouveau **Enregistrer la
  fiche**. Les cases de catégories cochées et le champ **Ajouter une
  catégorie** reviennent eux aussi tels que vous les aviez laissés.
- **« Ce texte fait … caractères : 200 au plus. »** sous **Ajouter une
  catégorie** : le champ a reçu un texte trop long, sans doute un collage
  par erreur. Cocher les catégories existantes ne compte pas dans cette
  limite.
- **« n'est pas un nombre »** : un âge, une durée, un nombre de joueurs ou une
  année ne prennent que des chiffres (« 10 », pas « 10 ans »).
- **« Indiquez aussi le maximum »** (ou le minimum) : une seule des deux
  cases de joueurs est remplie. Remplir l'autre, ou vider les deux.
- **Une année refusée** : l'année d'édition va de 1900 à 2099.
- **« Collez le numéro de la fiche… »** : le texte collé dans **Fiche
  BoardGameGeek** n'est ni un numéro, ni l'adresse d'une page de jeu sur
  boardgamegeek.com, ni « pas sur BGG ». Copier l'adresse depuis la barre du
  navigateur, sur la page du jeu.
- **Le lien « Ouvrir … sur BoardGameGeek » mène au mauvais jeu** : le numéro
  est faux. Coller la bonne adresse et enregistrer.
- **Le rappel d'étiquette n'est pas apparu** : la correction ne change rien à
  ce qui est imprimé (un éditeur, un descriptif…). Les étiquettes collées
  restent justes.
- **La correction a disparu** : un fichier de catalogue plus ancien a été
  importé depuis. Le message de cet import l'a signalé ; refaire la
  correction, puis exporter le catalogue pour repartir d'un fichier à jour.
- **« Cochez la case pour confirmer : aucune lettre n'a été effacée. »** :
  la case de la page de confirmation n'était pas cochée. Rien n'a changé ;
  cocher la case, puis toucher de nouveau **Effacer les trois lettres**.
- **« Ce jeu n'a aucune lettre de classement »** : il n'y a rien à effacer
  (les lettres l'ont peut-être déjà été depuis un autre onglet). Toucher
  **Revenir à la fiche du jeu**.

## Rattacher les boîtes d'un jeu à un autre jeu

Un même jeu saisi deux fois, sous deux noms (« time line » et « Timelines »,
une faute de frappe, une ancienne graphie) : LudoteX en voit deux, et compte
leurs boîtes à part, au catalogue comme dans les statistiques. Corriger le
nom de l'un ne suffit pas à les réunir. Le rattachement fait passer les
boîtes d'un jeu dans l'autre.

1. Ouvrir la fiche du jeu **à faire disparaître** (le plus souvent celui au
   nom fautif).
2. Tout en bas, sous **Actions définitives**, dans **Rattacher ces boîtes à
   un autre jeu** (lien **Actions définitives** du sommaire), taper une
   partie du nom du bon jeu dans **Nom de l'autre jeu**, puis presser
   **Chercher le jeu**.
3. Presser **Choisir « … »** sous le bon jeu. Le jeu ouvert n'est jamais
   proposé.
4. Un écran de confirmation dit ce qui va se passer : les boîtes qui
   changent de jeu, ce qui sera repris, ce qui sera perdu. Rien n'a encore
   bougé. Presser le bouton rouge **Rattacher les … boîtes à « … »**, ou
   **Annuler et revenir à la fiche « … »**.
5. La fiche du jeu qui a reçu les boîtes s'ouvre, avec un message qui dit
   combien de boîtes l'ont rejointe et ce qui a été repris.

```mermaid
flowchart LR
    A[Fiche du jeu en double] --> B[Chercher le jeu]
    B --> C["Choisir « … »"]
    C --> D[Confirmation :<br/>repris, perdu]
    D --> E["Rattacher les … boîtes"]
    E --> F[Fiche du bon jeu,<br/>avec toutes les boîtes]
```

**Deux jeux qui portent déjà le même nom** (à la casse et aux accents
près) : leurs fiches le signalent en haut, dans un encadré « Un autre jeu
porte déjà ce nom », avec un lien vers l'autre fiche et un bouton
**Rattacher les boîtes de ce jeu à « … » (…)**, qui mène droit à la
confirmation. Le bouton rattache les boîtes **de la fiche ouverte** à
l'autre jeu ; pour faire l'inverse, ouvrir l'autre fiche et presser son
bouton. Les deux noms affichés étant identiques, la **référence** entre
parenthèses dit lequel est lequel.

Ce qu'il faut savoir :

- **Les boîtes gardent tout** : leur QR code, leurs prêts (un jeu sorti se
  rattache aussi, et se rend comme d'habitude), leurs signalements, leur
  rangement. Les statistiques les comptent désormais avec le bon jeu.
- **Le jeu vidé est supprimé.** Avant cela, ce qu'il porte remplit les cases
  **vides** du bon jeu : éditeur, durée, âge, catégories, lettres de
  classement, fiche BoardGameGeek… Le bon jeu garde **toujours** ses propres
  valeurs. Ce que le jeu supprimé était seul à porter, et que le bon jeu a
  déjà sous une autre valeur, est perdu : la confirmation en dresse la liste.
- **Ce geste ne se défait pas** en le refaisant dans l'autre sens, puisque
  le jeu supprimé n'existe plus. D'où la confirmation.
- **L'étiquette** : si les boîtes déplacées n'impriment plus la même chose
  (le nom, ou le code de classement), la fiche propose **Réimprimer les
  étiquettes de ce jeu**. La planche contient toutes les boîtes du jeu ; pour
  une seule boîte, utiliser **Ouvrir / imprimer l'étiquette** sous elle.
- **Après un rattachement, exportez le catalogue** : un fichier plus ancien
  remettrait les boîtes dans leur ancien jeu (voir « Importer / exporter le
  catalogue »).

### Si ça ne marche pas

- **« Aucun autre jeu ne porte un nom qui contient … »** : taper une partie
  plus courte du nom (« timel » plutôt que « Timelines 2e édition »). Un jeu
  qui n'a aucune boîte n'est pas proposé.
- **« … jeux trouvés, les 20 premiers affichés »** : préciser le nom.
- **Le bouton de l'encadré n'apparaît pas** : la fiche ouverte n'a aucune
  boîte, il n'y a rien à rattacher. Ouvrir l'autre fiche, par le lien.
- **« Ce jeu n'existe plus »** : le rattachement a déjà été fait, sans doute
  depuis un autre onglet. Ouvrir le bon jeu par **Rechercher un jeu**.
- **« Le jeu choisi n'existe pas, ou plus »** : le chercher de nouveau par son
  nom.
- **Les boîtes sont revenues dans l'ancien jeu** : un fichier de catalogue
  plus ancien a été importé depuis. Refaire le rattachement, puis exporter le
  catalogue pour repartir d'un fichier à jour.

## Retirer une boîte du catalogue

Une boîte perdue, abîmée, donnée ou vendue se **retire** : elle quitte le
catalogue, mais elle n'est pas effacée. Ses prêts passés restent comptés
dans les statistiques des périodes où elle était au catalogue : le bilan
d'une édition déjà passée ne change pas.

![Écran de retrait d'une boîte du catalogue, avec son motif facultatif](images/guide-admin-retirer-boite.png)

1. Ouvrir la fiche du jeu. Plus vite : scanner la boîte, puis, connecté en
   administrateur, toucher **Gérer cette boîte** en bas de sa page de prêt.
   La fiche s'ouvre sur cette boîte.
2. Dans la carte de la boîte, sous son rangement, toucher **Retirer…**. Ce
   lien reste avec sa boîte, et non sous **Actions définitives** : le
   retrait se défait.
3. Un écran dit ce que fait le retrait et ce qu'il ne fait pas. Rien n'a
   encore bougé. Choisir, si on le veut, un motif : **Perdue**, **Abîmée**,
   **Donnée ou vendue** ou **Autre**.
4. Toucher **Retirer cette boîte**, ou **Annuler et revenir à la fiche du
   jeu**.
5. La fiche revient sur la boîte, marquée « retirée le … », avec le message
   « La boîte … est retirée du catalogue. »
6. **Mettre ensuite votre tableur à jour** : supprimer la ligne de la boîte.

```mermaid
flowchart LR
    A[Scanner la boîte] --> B[Gérer cette boîte]
    B --> C[Retirer…]
    C --> D[Confirmation,<br/>motif au choix]
    D --> E[Retirer cette boîte]
    E --> F[Fiche du jeu :<br/>« retirée le … »]
    F --> G[Supprimer la ligne<br/>du tableur]
```

Ce que fait le retrait :

- La boîte disparaît du catalogue, des étiquettes, du rangement et des
  compteurs de l'accueil et de l'écran de salle.
- Elle ne peut plus être prêtée ni sortie pour un tournoi ou une démo. Un bénévole qui
  la scanne voit **Boîte retirée**, sans bouton de prêt. Son QR code, ouvert
  par un visiteur, dit « Cette boîte ne fait plus partie du catalogue », avec
  un lien vers le jeu s'il lui reste d'autres boîtes.
- Si c'était la **dernière boîte** du jeu, le jeu disparaît du catalogue
  public. Sa fiche reste ouverte ici, avec ses boîtes retirées.

Ce qu'il ne fait pas :

- La boîte n'est pas supprimée, ses prêts non plus.
- Son code n'est pas libéré : aucune autre boîte ne pourra le porter.
- Le tableur n'est pas modifié. Un import ne remet **jamais** une boîte
  retirée en service, et ne retire jamais une boîte absente du tableur : le
  message de fin d'import signale les boîtes retirées qu'il porte encore
  (« 1 boîte retirée est encore dans le tableur : … »).
- L'export du catalogue ne contient que les boîtes au catalogue.

**Remettre en service** : une boîte retirée par erreur, ou retrouvée, se
remet d'un tap. Sur la fiche du jeu, sous la boîte marquée « retirée le … »,
toucher **Remettre en service**. Elle se prête de nouveau aussitôt. Pensez
à remettre sa ligne dans le tableur.

### Si ça ne marche pas

- **« Cette boîte est sortie : elle ne peut pas être retirée tant qu'elle
  est dehors »** : la boîte est prêtée, ou sortie pour un tournoi ou une
  démo. Toucher
  **Ouvrir sa page de prêt pour la rendre**, puis **Rendre**, et
  recommencer. Une boîte jamais revenue : attendre la **clôture de fin
  d'événement**, qui la rend, puis la retirer.
- **Une boîte retirée est réapparue après un import** : elle ne réapparaît
  pas, un import ne remet jamais une boîte en service. Relire le message de
  fin d'import : il nomme les boîtes retirées que le tableur porte encore.
  Supprimer leurs lignes du tableur.
- **« Le code … est celui d'une boîte retirée »**, au message de fin
  d'import : le tableur donne à un autre jeu le code d'une boîte retirée.
  Cette ligne n'a pas été importée. Donner un autre code à ce jeu dans le
  tableur, puis réimporter.
- **Un jeu a disparu du catalogue** : toutes ses boîtes sont retirées. Il
  reste dans **Rechercher un jeu**, marqué « toutes ses boîtes sont
  retirées ». Sa fiche le dit aussi ; **Remettre en service** une boîte le
  fait revenir au catalogue.
- **« Rien n'a changé »** après avoir touché deux fois le bouton : le
  premier tap avait suffi.

## Comparer une fiche avec BoardGameGeek, et reprendre ses valeurs

Quand le site a reçu une clé d'accès à BoardGameGeek (c'est la personne qui
administre le serveur qui la pose), la fiche d'un jeu relié à BoardGameGeek
peut afficher, sous les cases, ce que BoardGameGeek en dit : « BGG : 3 ». Sans
cette clé, le bouton **Interroger BoardGameGeek** n'existe pas, et le reste
de la fiche fonctionne comme d'habitude.

Deux boutons, deux gestes à ne pas confondre :

- **Interroger BoardGameGeek** va chercher les valeurs **chez
  BoardGameGeek** et met à jour les lignes « BGG : » sous les cases. Vos
  valeurs ne changent pas ; seules les cases vides reçoivent une
  proposition, marquée « repris de BGG ».
- **Copier les valeurs BGG dans les cases** met les valeurs de
  BoardGameGeek **dans vos cases**, y compris celles déjà remplies. Rien
  n'est enregistré avant **Enregistrer la fiche**.

Les deux rechargent la fiche : enregistrer d'abord ce que vous venez de
taper.

1. Dans l'encadré **Modifier la fiche**, presser **Interroger
   BoardGameGeek**. Le message « Données BGG récupérées » confirme, et la date de la
   copie s'affiche (« Données BGG du 14/10/2026 »), avec en dessous la
   petite image de la boîte, copiée sur le site depuis BoardGameGeek : de
   quoi repérer d'un coup d'œil un jeu relié à la mauvaise fiche. Quand vous collez un
   numéro de fiche **nouveau** puis enregistrez, la récupération se fait
   toute seule, dans la foulée, et les cases vides se remplissent avec les
   valeurs de BoardGameGeek, marquées « repris de BGG » : relire, puis
   enregistrer de nouveau.
2. Lire les lignes **BGG :** sous les cases **Joueurs minimum**, **Joueurs
   maximum**, **Durée (minutes)**, **Âge minimum** et **Auteur**. Chacune dit
   si la valeur de BoardGameGeek est **identique** à la vôtre, **différente**,
   ou si votre case est vide. Pour une durée, BoardGameGeek donne souvent une
   fourchette (« BGG : 30 à 45 ») : c'est la plus petite valeur qui se compare
   à la vôtre.
3. Pour reprendre ces valeurs, presser **Copier les valeurs BGG dans les
   cases**. Le formulaire se remplit avec les valeurs de BoardGameGeek, marquées
   « repris de BGG » — **rien n'est encore enregistré**. Relire, corriger au
   besoin, puis presser **Enregistrer la fiche**.

```mermaid
flowchart LR
    A[Interroger BoardGameGeek] --> B[Lire les lignes « BGG : »]
    B --> C{Reprendre ?}
    C -- oui --> D[Copier les valeurs BGG dans les cases]
    D --> E[Relire]
    E --> F[Enregistrer la fiche]
    C -- non --> G[Rien à faire]
```

Ce qu'il faut savoir :

- **La boîte que vous avez en main fait foi.** Une réédition peut annoncer
  d'autres valeurs que BoardGameGeek. C'est pourquoi rien n'est jamais
  recopié sans que vous relisiez et enregistriez.
- **Une valeur que BoardGameGeek ne connaît pas ne vide jamais votre case.**
- **Le nom, l'année, le descriptif et l'éditeur ne sont pas comparés** :
  BoardGameGeek donne le nom anglais, l'année de première parution (pas celle
  de votre boîte), et la liste de tous les éditeurs du monde.
- **Ouvrir une fiche ne contacte jamais BoardGameGeek.** Ce qui s'affiche
  est la copie gardée lors de la dernière récupération ; si BoardGameGeek
  est en panne, la fiche s'ouvre et s'enregistre comme d'habitude.
- **L'image de la boîte est une copie gardée par le site.** Le site la copie
  depuis BoardGameGeek quand vous pressez **Interroger BoardGameGeek** ou
  **C'est ce jeu**, et quand vous pressez **Récupérer les données BGG
  manquantes** sur l'écran **Rechercher un jeu**. Ouvrir la fiche ne contacte donc pas
  BoardGameGeek. Elle n'apparaît que dans l'administration, jamais sur les
  pages publiques. Tant qu'elle n'est pas copiée, la fiche le dit en une
  phrase, sous la date des données.
- **Récupérer les jeux déjà reliés d'un coup** : sur l'écran **Rechercher un jeu**
  (« Rechercher un jeu »), l'encadré **Données BoardGameGeek** dit combien de
  fiches n'ont pas encore de données BGG, « ou pas encore l'image de la
  boîte ». Presser **Récupérer les données BGG manquantes** : chaque pression
  récupère d'abord les données qui manquent, puis copie les images, une
  centaine à la fois, en une demi-minute environ, et dit « … fiches
  récupérées, … images de boîte copiées, … restantes ». Presser de nouveau
  jusqu'à ce qu'il n'en reste plus. Si l'opération est interrompue, une
  nouvelle pression reprend là où elle s'était arrêtée.

### Si ça ne marche pas

- **Le bouton « Interroger BoardGameGeek » n'apparaît pas** : soit le
  jeu n'a pas de numéro dans **Fiche BoardGameGeek** (le coller, puis
  enregistrer), soit le site n'a pas de clé d'accès à BoardGameGeek. Dans ce
  second cas, demander à la personne qui administre le serveur.
- **« Ce site n'a pas de clé d'accès à BoardGameGeek »** : même réponse,
  demander à la personne qui administre le serveur.
- **« BoardGameGeek refuse la clé d'accès de ce site »** : la clé n'est plus
  valable. Rien n'a été modifié ; prévenir la personne qui administre le
  serveur.
- **« BoardGameGeek refuse les demandes venant de ce serveur »** : rien n'a
  été modifié. Réessayer plus tard ; si cela dure, prévenir la personne qui
  administre le serveur.
- **« BoardGameGeek demande d'attendre »** : BoardGameGeek limite le nombre
  de demandes. Rien n'est perdu : réessayer dans quelques minutes. Sur
  l'écran **Rechercher un jeu**, ce qui avait été récupéré avant le message est gardé.
- **« BoardGameGeek ne répond pas pour le moment »** : le site BoardGameGeek
  est en panne, ou la connexion du serveur est coupée. Réessayer plus tard.
- **« La réponse de BoardGameGeek est illisible »** : réessayer plus tard ;
  si cela se répète, prévenir la personne qui administre le serveur.
- **« BoardGameGeek ne connaît aucune fiche à ce numéro »** : le numéro
  collé dans **Fiche BoardGameGeek** est faux. Ouvrir la page du jeu sur
  boardgamegeek.com, copier son adresse, la coller, puis **Enregistrer la
  fiche**.
- **« Fiche enregistrée. » suivi d'un message sur BoardGameGeek** : vos
  corrections **sont** enregistrées ; seule la copie des données BGG n'a pas
  pu être faite. Presser **Interroger BoardGameGeek** plus tard.
- **« La fiche n'est pas enregistrée » après avoir repris les valeurs BGG** :
  une valeur de BoardGameGeek ne convient pas telle quelle (par exemple un
  nombre maximum de joueurs que BoardGameGeek ne donne pas). Le message est
  sous la case concernée : la compléter, puis enregistrer de nouveau.
- **L'image de la boîte ne s'affiche pas** sur la fiche d'un jeu relié :
  - *« L'image de la boîte n'est pas encore copiée sur ce site »* : presser
    **Interroger BoardGameGeek** sur la fiche, ou **Récupérer les données
    BGG manquantes** sur l'écran **Rechercher un jeu**.
  - *Ni image, ni phrase* : BoardGameGeek n'a pas d'image pour ce jeu, ou
    son image n'a pas pu être copiée (voir le message suivant). **Interroger
    BoardGameGeek** réessaie ; **Ouvrir … sur BoardGameGeek** montre la boîte
    en attendant.
- **« … images n'ont pas pu être copiées (absente de BoardGameGeek, ou
  fichier refusé) »** : ces jeux s'affichent sans image, et la copie n'est
  plus retentée à chaque pression. Rien d'autre n'est gêné. Pour un jeu
  précis, **Interroger BoardGameGeek** sur sa fiche réessaie.
- **« Les images de BoardGameGeek ne répondent pas pour le moment »**, ou
  **« Le site d'images de BoardGameGeek demande d'attendre »** : les données
  et les images déjà copiées sont gardées. Presser de nouveau plus tard.
- **« Le site d'images de BoardGameGeek refuse les demandes venant de ce
  serveur »** : réessayer plus tard ; si cela dure, prévenir la personne qui
  administre le serveur.
- **« Les images n'ont pas pu être enregistrées sur le serveur »** : le
  serveur manque de place, ou son dossier est protégé. Prévenir la personne
  qui administre le serveur ; les jeux s'affichent sans image en attendant.
- **Les images des jeux proposés par « Chercher sur BGG » ne s'affichent
  pas** (un cadre vide avec « Boîte de … ») : celles-là viennent directement
  de BoardGameGeek, avant que le jeu soit relié.
  - *Sur **tous** les jeux proposés* : le serveur n'a pas encore reçu la
    configuration qui autorise ces images. Rien n'est cassé, tout le reste
    fonctionne. Prévenir la personne qui administre le serveur : c'est un
    réglage à poser de son côté, une fois.
  - *Sur un seul, ou de temps en temps* : connexion lente (wifi de salle),
    ou image retirée chez BoardGameGeek. **Ouvrir … sur BoardGameGeek**
    montre la boîte.

## Relier les jeux un par un

Une partie du catalogue a été reliée à BoardGameGeek d'un coup, à la mise en
place. Les jeux qui restent se relient un par un, à la chaîne, depuis leur
fiche. Le site cherche sur BoardGameGeek et propose des jeux qui
ressemblent ; c'est **vous** qui reconnaissez le bon, la boîte en main.

1. Sur l'écran **Rechercher un jeu**, une ligne dit combien de jeux restent à
   relier. Presser **Relier les jeux un par un** : la fiche du premier
   s'ouvre, sur l'encadré **Relier à BoardGameGeek**.
2. Presser **Chercher sur BGG**. Après quelques secondes, jusqu'à cinq jeux
   trouvés s'affichent, le plus probable en premier : leur nom chez
   BoardGameGeek (souvent le nom anglais), leur année, la petite image de
   leur boîte, jeu ou extension, et
   leurs nombres comparés aux vôtres — **identique**, **différent** (avec
   votre valeur entre parenthèses), ou « la case est vide chez nous ».
3. Comparer l'image de chaque boîte avec celle que vous avez en main : c'est
   souvent le plus rapide pour reconnaître le bon jeu. Pour vérifier de plus
   près, presser **Ouvrir sur BoardGameGeek** : la page s'ouvre dans un
   nouvel onglet.
4. Presser **C'est ce jeu** sous le bon. Le jeu est relié, et la page
   descend à l'encadré **Modifier la fiche** du **même** jeu. Les cases qui
   étaient vides sont remplies avec les valeurs de BoardGameGeek, marquées
   « repris de BGG » ; les cases déjà remplies gardent votre valeur, avec
   celle de BoardGameGeek écrite dessous. **Rien n'est encore enregistré** :
   ce sont des suggestions.
5. Garder les valeurs proposées, ou les corriger d'après la boîte et votre
   expérience. Pour prendre toutes les valeurs de BoardGameGeek, y compris
   dans les cases déjà remplies, presser **Copier les valeurs BGG dans les
   cases**.
6. Presser **Enregistrer et passer au jeu suivant** : la fiche est
   enregistrée, et le jeu suivant s'ouvre, avec un message « La fiche « … »
   est enregistrée » et un lien **Revenir à « … »**. Pour enregistrer sans
   changer de jeu, presser **Enregistrer la fiche**.
7. Si BoardGameGeek ne trouve rien sous notre nom, remplacer le nom dans la
   case **Chercher un autre nom** — par le nom anglais, ou celui du pays
   d'origine — puis presser de nouveau **Chercher sur BGG**.
8. Si le jeu n'existe vraiment pas sur BoardGameGeek, presser **Ce jeu n'est
   pas sur BGG**. Il sort de la liste des jeux à relier, et vous restez sur
   sa fiche : la remplir à la main si besoin, puis presser **Enregistrer et
   passer au jeu suivant**.
9. Pour sauter un jeu sans rien décider (pas de boîte sous la main, doute),
   presser **Passer au jeu suivant**. Sur un jeu déjà relié ou marqué, ce
   lien s'appelle **Passer au jeu suivant sans enregistrer**, sous le
   formulaire.

```mermaid
flowchart TD
    A[Relier les jeux un par un] --> B[Chercher sur BGG]
    B --> C{Le bon jeu est proposé ?}
    C -- oui --> D[C'est ce jeu]
    D --> R[Relire les cases « repris de BGG », corriger au besoin]
    C -- non --> E{Essayer un autre nom ?}
    E -- oui --> F[Chercher un autre nom] --> B
    E -- non --> G[Ce jeu n'est pas sur BGG]
    G --> M[Remplir la fiche à la main si besoin]
    R --> S[Enregistrer et passer au jeu suivant]
    M --> S
    C -- je ne sais pas --> H[Passer au jeu suivant]
    S --> I[Le jeu suivant s'ouvre]
    H --> I
    I --> B
```

Ce qu'il faut savoir :

- **« Déjà relié à : … »** sous un jeu proposé : un autre jeu de votre
  catalogue est déjà relié à cette fiche. C'est souvent le signe d'une
  erreur (« Dobble Kids » relié à « Dobble »). Le choisir reste possible :
  deux éditions d'un même jeu peuvent partager une fiche.
- **Seul « Chercher sur BGG » contacte BoardGameGeek.** Ouvrir une fiche,
  revenir en arrière ou recharger la page ne relance aucune recherche. Le nom
  tapé dans **Chercher un autre nom** est envoyé à BoardGameGeek et n'est
  gardé nulle part : n'y taper qu'un nom de jeu.
- **Sans clé d'accès à BoardGameGeek** (sur le site de formation, par
  exemple), le bouton **Chercher sur BGG** n'existe pas. **Ce jeu n'est pas
  sur BGG** et **Passer au jeu suivant** fonctionnent quand même ; pour
  relier un jeu, coller son numéro dans la case **Fiche BoardGameGeek**.
- **Le dernier jeu** : la fiche dit « C'est le dernier jeu à relier. », et
  le bouton s'appelle **Enregistrer et revenir à la liste**. L'écran
  **Rechercher un jeu** s'ouvre alors et dit « Il ne reste plus aucun jeu à
  relier. »
- **Une étiquette à réimprimer** : si l'enregistrement change ce qui est
  imprimé sur l'étiquette, vous restez sur la fiche pour la réimprimer ;
  presser ensuite de nouveau **Enregistrer et passer au jeu suivant**.
- **Retrouver les jeux marqués « pas sur BGG »** : sur l'écran **Rechercher
  un jeu**, cocher **Seulement les jeux sans fiche BoardGameGeek**, puis
  **Rechercher** ; sous le compte, le lien **voir les jeux marqués « pas sur
  BGG »** les liste. La fiche d'un jeu marqué le dit, et propose **Annuler :
  ce jeu est peut-être sur BGG**.

### Si ça ne marche pas

- **« BoardGameGeek ne trouve aucun jeu sous ce nom »** : essayer un autre
  nom dans **Chercher un autre nom** — le nom anglais, le nom d'origine, ou
  le nom sans son sous-titre. Si rien ne vient, presser **Ce jeu n'est pas
  sur BGG**.
- **Le bon jeu n'est pas dans la liste proposée** : seuls les cinq plus
  proches s'affichent. Chercher un nom plus précis (avec le sous-titre, ou le
  nom anglais exact relevé sur la boîte).
- **Mauvais jeu choisi avec « C'est ce jeu »** : vous êtes encore sur sa
  fiche (sinon, presser **Revenir à « … »** dans le message du jeu
  suivant). Dans l'encadré **Modifier la fiche**, corriger le numéro de la
  case **Fiche BoardGameGeek** (ou la vider pour délier le jeu) et presser
  **Enregistrer la fiche**. Les valeurs proposées par le mauvais jeu n'ont
  pas été enregistrées ; celles du bon jeu se proposent à leur tour. Un jeu délié revient dans la liste des
  jeux à relier.
- **Jeu marqué « pas sur BGG » par erreur** : vous êtes encore sur sa fiche
  (sinon, presser **Revenir à « … »** dans le message, ou le retrouver par
  **voir les jeux marqués « pas sur BGG »**) ; presser **Annuler : ce jeu
  est peut-être sur BGG**. Il revient dans la liste ;
  on peut chercher tout de suite.
- **« BoardGameGeek demande d'attendre »** : BoardGameGeek limite le nombre
  de demandes. Rien n'est perdu : attendre quelques minutes, puis presser de
  nouveau **Chercher sur BGG**. En attendant, **Ce jeu n'est pas sur BGG** et
  **Passer au jeu suivant** restent possibles.
- **« La recherche a pris trop de temps »** : BoardGameGeek répond lentement,
  ou quelqu'un d'autre cherche en même temps sur le site. Réessayer dans un
  moment.
- **Les autres messages sur BoardGameGeek** (clé refusée, demandes refusées,
  site qui ne répond pas, réponse illisible) : mêmes réponses que dans
  « Comparer une fiche avec BoardGameGeek », plus haut. Rien n'a été modifié.
- **Les images des boîtes ne s'affichent pas** (un cadre vide avec « Boîte de
  … ») : voir « Les images des jeux proposés par « Chercher sur BGG » ne
  s'affichent pas », plus haut. Le nom,
  l'année et les nombres suffisent à choisir ; **Ouvrir sur BoardGameGeek**
  montre la boîte.
- **« Ce jeu est relié à une fiche BoardGameGeek : il ne peut pas être marqué
  « pas sur BGG » »** : un jeu relié ne peut pas être marqué. Pour le délier,
  vider la case **Fiche BoardGameGeek**, puis **Enregistrer la fiche**.

## Étiquettes QR

- **Réimprimer une étiquette abîmée** : depuis la fiche admin d'un jeu,
  chaque exemplaire propose son étiquette individuelle (image PNG), prête à
  réimprimer, rigoureusement identique à l'originale.
- **Réimprimer après une correction** : quand une correction de la fiche
  change l'étiquette, la fiche propose **Réimprimer les étiquettes de ce
  jeu** (voir « Corriger la fiche d'un jeu »).
- **Imprimer des étiquettes en lot** : depuis « Étiquettes », choisir au
  besoin une **Catégorie** et presser **Filtrer** (la liste garde les jeux
  qui portent cette catégorie parmi d'autres), cocher les jeux voulus, un
  par un ou par **Tout cocher**, régler la mise en page (marges, nombre de
  lignes et de colonnes), puis presser **Générer le PDF**, prêt à imprimer
  sur planche A4. L'écran est fait pour un ordinateur, qui imprime ; sur un
  téléphone il reste lisible et tout y marche, mais on choisit mal une
  planche sur un petit écran.

> Rappel important : l'adresse encodée dans chaque QR code dépend du nom de
> domaine choisi (réglage `BASE_URL`). N'imprimer les étiquettes
> **définitives** qu'une fois ce domaine figé — voir
> [Déploiement](Deploiement).

Les étiquettes portent le logo de votre association s'il est déposé (voir
« L'identité de l'association » plus bas), sinon le meeple LudoteX en noir.
Elles restent toujours en **noir et blanc**, y compris le logo : la couleur du
site ne s'y applique pas. L'écran « Étiquettes » rappelle si aucun logo n'est
déposé, avant que vous ne lanciez une impression.

### Une feuille de QR éphémères

Pour les jeux qui arrivent **sans étiquette** pendant l'événement — jeux
apportés par des bénévoles, jeux achetés trop tard —, imprimer d'avance une
feuille de **QR éphémères** : des étiquettes vierges, numérotées `X01` à
`X99`, avec une ligne **Nom du jeu** à remplir au crayon et le mot
« éphémère » à la place du code de classement. Le premier bénévole qui
scanne l'une d'elles nomme le jeu, puis le prête (voir
[Module Prêt](Module-Pret), « Un QR éphémère pas encore nommé »).

1. Ouvrir l'écran « Étiquettes », bloc **QR éphémères**, en bas.
2. Régler si besoin la mise en page (la même que pour les étiquettes du
   catalogue).
3. Remplir **Du numéro** et **au numéro** (par exemple 1 et 16 pour une
   planche de 8 lignes sur 2 colonnes).
4. Presser **Imprimer une feuille de QR éphémères** : le PDF se télécharge.

L'écran liste les codes **déjà nommés**, pour choisir les numéros d'une
nouvelle feuille. Réimprimer un code déjà nommé (étiquette perdue) donne la
même étiquette vierge : le nom s'écrit au crayon. Imprimer ne crée rien dans
l'application : un code n'existe qu'une fois nommé au comptoir.

Les boîtes éphémères comptent dans les statistiques et se voient au
catalogue, mais **ne vont ni dans l'export du catalogue ni dans les
étiquettes en lot** : le fichier du catalogue reste celui du parc
permanent. À l'import, une ligne dont le code est celui d'un QR éphémère est
laissée de côté, et un message le dit. Un nom mal tapé par un bénévole se
corrige sur l'**écran de prêt** de la boîte (la scanner, ou ouvrir le QR
`X…` depuis la saisie manuelle), lien **Corriger le nom** en bas : une fois
la boîte prêtée, il n'est plus offert qu'à l'administrateur connecté. La
boîte rejoint le bon jeu avec ses prêts. Ne pas passer par **Rattacher les
boîtes de ce jeu à…** : ce bouton déplace toutes les boîtes du jeu, celles
du catalogue comprises. En fin d'événement, libérer les QR pour qu'ils
resservent : voir ci-dessous.

### Libérer les QR éphémères en fin d'événement

Quand l'événement est fini et que les jeux de passage sont repartis, les
libérer : chaque boîte quitte le catalogue **en gardant ses prêts**, et son
QR éphémère redevient vierge — la même feuille resservira l'an prochain, pour
d'autres jeux. À faire **après** la clôture des prêts (voir « Clôture de fin
d'événement »).

1. Ouvrir l'écran « Étiquettes », bloc **QR éphémères**, et presser
   **Libérer les QR éphémères** (le lien n'apparaît que si au moins un QR est
   nommé). Après la clôture, le bloc **À traiter** du tableau de bord propose
   le même geste (bouton **Libérer**).
2. L'écran **Libérer les QR éphémères** liste chaque QR nommé : son code, le
   nom du jeu, et le code que la boîte prendra — par exemple « X01 Azul
   deviendra X01-2026 ». Une boîte encore dehors porte « sortie : ne sera
   pas libérée ». Rien n'est encore modifié.
3. Presser **Libérer ces QR éphémères**. Le résultat s'affiche sur le même
   écran : combien de QR sont libérés, et lesquels ; une boîte encore
   sortie est nommée, avec ce qu'il reste à faire.

Ce que la libération fait, et ne fait pas :

- la boîte prend un nouveau code (l'ancien, suivi de l'année : `X01-2026`),
  sous lequel elle est **retirée** du catalogue, avec le motif « Jeu de
  passage, reparti » ;
- ses prêts la suivent : les **statistiques de l'édition ne changent pas**,
  le bilan peut se télécharger avant comme après ;
- un signalement ouvert la suit aussi, au carnet de maintenance, sous son
  nouveau code ;
- le **nom du jeu n'est pas effacé** : sa fiche reste en administration ;
- le QR `X01` redevient **vierge** : le prochain bénévole qui le scanne nomme
  un nouveau jeu, sans toucher à l'ancien ;
- une boîte **encore sortie n'est pas libérée**, et n'empêche pas les autres.

Un jeu de passage finalement donné à l'association : ouvrir sa fiche (écran
« Jeux »), et presser **Remettre en service** sur sa boîte `X01-2026`. Elle
redevient une boîte du catalogue sous ce code, dans l'export et les
étiquettes en lot : lui imprimer une étiquette à son nouveau code, à coller
à la place du QR éphémère.

Rien n'oblige à libérer : un jeu de passage qui reviendra l'an prochain peut
garder son QR d'une édition à l'autre.

### Le code de la boîte sur l'étiquette

Chaque étiquette porte le **code de la boîte** — le même que celui du QR code —
dans le cadre du bas, à gauche du code de classement, et imprimé deux fois plus
haut que lui pour qu'on ne s'y trompe pas. C'est ce code qu'un bénévole tape
dans la **saisie manuelle** du scanner quand le QR ne se lit pas : étiquette
rayée, mouillée, recouverte de ruban adhésif, ou caméra capricieuse. Sans lui
écrit sur la boîte, ce secours ne sert à rien.

La case **Imprimer le code de la boîte sur l'étiquette**, en haut de l'écran
« Étiquettes », permet de le retirer. Elle est **cochée par défaut**. La
décocher, puis presser **Enregistrer ce réglage** : un message confirme le
choix.

> Ce réglage vaut pour **toutes** les étiquettes produites ensuite, y compris
> la réimpression d'une étiquette abîmée depuis la fiche d'un jeu. C'est
> voulu : une boîte réimprimée doit ressembler à ses voisines.

Le code imprimé est celui du catalogue, **tel quel** — les zéros de tête sont
conservés (`00472` ne devient jamais `472`). Tous les codes sortent à la même
taille, qu'ils fassent trois ou cinq caractères ; un code exceptionnellement
long s'imprimerait un peu plus petit, jamais tronqué.

### Le code de classement

À droite du code de la boîte, le cadre du bas résume le jeu : **âge minimum,
nombre de joueurs, durée en minutes**. Il aide à ranger et à conseiller ; il
ne se tape jamais nulle part. Deux formes au choix, dans l'encadré
**Forme du code de classement** de l'écran « Étiquettes » :

- **Lisible** (choisie par défaut) : `8+ · 2-4j · 30min` — dès 8 ans, de 2 à
  4 joueurs, 30 minutes. Une information absente de la fiche du jeu est
  simplement omise ; un jeu dont la fiche ne dit rien laisse la case vide.
- **Dense** : `8-2-4-30` — les mêmes nombres, dans le même ordre, sans unité.
  Une information absente s'imprime « ? ».

Choisir une forme, puis presser **Enregistrer ce réglage** (le même bouton que
pour le code de la boîte) : un message confirme le choix avec un exemple.
Comme le code de la boîte, ce réglage vaut pour toutes les étiquettes
produites ensuite, réimpressions comprises.

Trois **lettres de classement** viendront plus tard se placer devant, par
exemple `TPC · 8+ · 2-4j · 30min` : la première pour le public (**E** enfant,
**T** tout public, **I** initié, **X** expert, comme les catégories de l'As
d'Or), la deuxième pour la façon de jouer, la troisième pour le matériel. Elles
seront remplies par la classification automatique, qui n'est pas encore en
service : **aujourd'hui, aucune étiquette ne porte de lettres**, et c'est
normal. Elles ne s'impriment que lorsque les trois sont connues — jamais une
ou deux seules. Des lettres fausses se retirent depuis la fiche du jeu :
**Effacer les trois lettres…**, sous **Actions définitives**, puis la
confirmation.

Le code de classement s'imprime à sa taille habituelle ; quand il est trop
long pour sa case, il s'imprime un peu plus petit, jamais coupé.

### Si ça ne marche pas

- **Tout cocher ne fait rien.** Le navigateur n'exécute pas les scripts de
  la page (réglage, très vieux navigateur) : cocher les jeux case par case,
  la génération du PDF marche de même. Le compte « étiquette(s)
  sélectionnée(s) » sous la mise en page n'affiche alors qu'un tiret.
- **La liste ne change pas après le choix d'une catégorie.** Presser
  **Filtrer**, à côté du menu. **Toutes** remet la liste entière.
- **Le code n'apparaît pas sur les étiquettes.** Vérifier que la case
  **Imprimer le code de la boîte sur l'étiquette** est cochée, puis
  réimprimer : les étiquettes déjà sorties de l'imprimante ne changent pas
  toutes seules.
- **La case revient décochée.** Le réglage n'a pas été enregistré : il faut
  presser **Enregistrer ce réglage** après avoir coché la case. Le bouton
  **Générer le PDF**, lui, ne l'enregistre pas.
- **L'étiquette réimprimée depuis la fiche d'un jeu n'a pas le même aspect
  que les autres.** Le réglage a changé entre les deux impressions : le
  remettre dans l'état voulu et réimprimer.
- **Le code de classement est écrit tout petit.** Il est long — un jeu à
  beaucoup de joueurs et à longue durée, surtout en forme **Lisible** — et
  s'est réduit pour tenir dans sa case. Choisir la forme **Dense**, plus
  courte, puis **Enregistrer ce réglage** et réimprimer.
- **La case du code de classement est vide.** La fiche du jeu n'indique ni
  âge, ni nombre de joueurs, ni durée. Les compléter sur la fiche du jeu
  (voir « Corriger la fiche d'un jeu ») ; pour beaucoup de jeux d'un coup,
  dans le fichier du catalogue puis le réimporter. Ou choisir la forme
  **Dense**, qui imprime alors « ?-?-?-? ».
- **Les lettres de classement n'apparaissent pas.** C'est normal : la
  classification automatique qui les remplira n'est pas encore en service.
  Taper des lettres dans la colonne **Lettres classement** du catalogue n'y
  change rien aujourd'hui.
- **« Indiquez le premier et le dernier numéro, entre 1 et 99. »** ou
  **« Le premier numéro doit être plus petit que le dernier. »** : la feuille
  de QR éphémères n'est pas partie. Corriger les deux numéros et presser à
  nouveau **Imprimer une feuille de QR éphémères**.
- **« 1 boîte est encore sortie : elle n'a pas été libérée (…). »** Elle
  est dehors : le message donne son code et le nom du jeu. Si elle est
  revenue, presser **Ouvrir sa page de prêt**, sous le message, et
  enregistrer son retour ; si elle n'est jamais revenue, faire la clôture de
  fin d'événement (lien **clôturez les prêts**). Puis revenir sur l'écran
  **Libérer les QR éphémères** et presser à nouveau **Libérer ces QR
  éphémères**. Les autres QR, eux, sont déjà libérés.
- **« Ces QR éphémères étaient déjà libérés : rien n'a changé. »** Le bouton
  a été pressé deux fois, ou la page renvoyée : la première fois a suffi,
  rien n'a été fait en double.
- **« Un autre geste s'enregistrait au même moment »** : un bénévole
  enregistrait un prêt au même instant. Rien n'a été fait pour les QR nommés
  dans le message : presser à nouveau **Libérer ces QR éphémères**.
- **Le lien Libérer les QR éphémères n'apparaît pas.** Aucun QR éphémère
  n'est nommé : il n'y a rien à libérer.
- **Une feuille de QR éphémères est égarée.** En réimprimer une : les codes
  non nommés restent vierges, ceux déjà nommés mènent toujours à leur jeu.
  Pour ne pas coller deux fois le même code sur deux boîtes, choisir des
  numéros au-delà des codes **déjà nommés** affichés par l'écran.
- **Le QR ne se lit toujours pas alors que le code est bien là.** Le code se
  tape à la main dans **Saisie manuelle**, sous la caméra du scanner : c'est
  précisément à cela qu'il sert. Inutile d'insister auprès des bénévoles sur
  les zéros du début — la saisie les tolère, comme elle tolère les
  minuscules.

## Carnet de maintenance

Ce que les bénévoles ont signalé sur les boîtes pendant l'événement — pièce
manquante, règle disparue, boîte abîmée. C'est l'écran à ouvrir **après**
l'événement, au calme, pour décider ce qu'on répare, ce qu'on rachète et ce
qu'on retire.

Depuis « Carnet de maintenance ». Quand des signalements attendent, le bloc
**À traiter** du tableau de bord en donne le nombre, avec le bouton **Voir**.

Chaque ligne indique le **jeu**, la **boîte** concernée, la **catégorie**, le
**détail** écrit par le bénévole, la **date**, et les **emplacements de
rangement** de la boîte.

Un signalement **sans catégorie**, dont le détail commence par « Pochette pas
vide », n'a pas été écrit par un bénévole : c'est l'application qui l'envoie
quand un bénévole presse **« Pochette pas vide — prévenir le bureau »** (voir
[Module Prêt](Module-Pret), « Une pochette annoncée vide ne l'est pas »). Une
pièce d'identité attend quelque part : dans sa pochette si la boîte est encore
sortie — scanner la boîte et presser **Rendre** indique laquelle —, ou au
bureau. Il ne dépend d'aucune catégorie : supprimer ou archiver les vôtres ne
l'empêche pas d'arriver.

Un signalement dont le détail commence par « Manquant au retour de » vient du
bureau lui-même : un jeu noté manquant au retour d'une valise, signalé depuis
la fiche de sa sortie (voir [Module Rendez-vous](Module-Rendez-vous), « Les
valises »). Si le jeu revient, marquez-le **Retrouvé** sur la sortie et
**Marquer traité** ici.

- **Les deux emplacements sont affichés** — celui de l'événement et celui du
  local —, et non le seul contexte actif. Une boîte signalée en salle se
  traite souvent des semaines plus tard, quand le rangement est repassé en
  « local » : n'afficher que le contexte courant montrerait précisément
  l'emplacement qui ne sert plus. Un emplacement non renseigné n'affiche
  rien du tout.
- **« Marquer traité »** referme la ligne, sans page de confirmation. La
  boîte cesse aussitôt d'afficher son bandeau d'alerte au comptoir. Presser
  deux fois ne change rien. C'est sans retour : la ligne reste lisible avec
  le filtre « déjà traités », mais ne se rouvre pas ; en cas d'erreur, faites
  un nouveau signalement depuis la fiche de la boîte.
  Les bénévoles peuvent refermer eux-mêmes un signalement, depuis la fiche de
  la boîte concernée comme depuis leur propre carnet — ne vous étonnez donc
  pas de voir cette liste diminuer d'elle-même pendant l'événement, sans être
  passée par cet écran.
- Le panneau **« Filtrer »** croise l'état (à traiter, déjà traités, tous) et
  la catégorie. Chaque filtre posé apparaît en pastille, qu'on retire d'un
  tap.
- En bas de page, sous **Exporter**, deux boutons — **Exporter en Excel** et
  **Liste imprimable (PDF)** — emportent la liste **telle
  qu'elle est filtrée à l'écran**, pour l'emmener au local ou la présenter au
  bureau. Ces exports ne sortent que d'ici, jamais de la page publique des
  statistiques.

La **clôture de fin d'événement ne touche pas aux signalements** : c'est
justement à ce moment-là que la liste sert.

### Les bénévoles consultent la même liste

Depuis l'entrée **Carnet** de leur menu, les bénévoles voient la même liste et
les mêmes filtres, et peuvent y marquer un signalement traité. Sur un
téléphone, chaque signalement s'y lit comme une fiche empilée plutôt que comme
une ligne de tableau.

**Trois choses ne leur sont pas ouvertes** : les deux exports et le réglage
des catégories. Le carnet nomme des boîtes abîmées et contient le texte libre
saisi au comptoir : décider d'en faire un fichier qui circule reste au bureau.

Ce carnet est un **module réglable** depuis « Fonctionnalités » — vous pouvez
le réserver aux bénévoles (réglage par défaut), masquer son lien ou le
désactiver entièrement. L'état **« Visible par tous » ne lui est pas proposé**,
pour la raison ci-dessus : un tiret s'affiche à la place du bouton. Le désactiver
n'empêche ni de signaler une boîte, ni le bandeau d'alerte au comptoir : cela
retire seulement la liste d'ensemble.

Voir [Fonctionnalités](Fonctionnalites) et le
[guide bénévole](Guide-Benevole).

### Si ça ne marche pas

- **Un signalement a été marqué traité par erreur** : il ne se rouvre pas.
  Scanner la boîte et faire un nouveau signalement depuis sa fiche.
- **La liste a diminué sans que vous y touchiez** : un bénévole a marqué des
  signalements traités depuis son carnet ou depuis la fiche d'une boîte.
  Choisir « déjà traités » dans **Filtrer** pour les revoir.
- **« Aucun signalement ne correspond à ces filtres. »** : retirer les
  pastilles de filtre, ou toucher **Tout effacer**.
- **L'export ne contient pas tout** : il emporte la liste filtrée à l'écran.
  Retirer les filtres avant **Exporter en Excel** ou **Liste imprimable
  (PDF)**.

### Catégories de signalement

Depuis « Catégories de signalement » : la liste proposée aux bénévoles au
moment de signaler. Cinq entrées existent au départ (pièce manquante, règle
manquante, boîte abîmée, matériel abîmé, autre) et se modifient librement :
**Ajouter**, **Renommer**, **Archiver** / **Réactiver**, réordonner avec
les flèches ▲ ▼, **Supprimer…** — les gestes de toutes les
[listes réglables](#les-listes-réglables).

- **Renommer** corrige aussi l'affichage de tous les signalements déjà
  enregistrés : corriger une faute de frappe ne coupe pas l'historique en
  deux.
- **Archiver** est la voie normale pour retirer une entrée : elle cesse
  d'être proposée au comptoir, mais les signalements qui la portent la
  gardent.
- **Supprimer…** n'apparaît pas tant qu'un signalement s'y rattache : le
  repli **Modifier** le dit, et propose d'archiver.
- Garder cette liste **courte**. Elle se lit au comptoir, en pleine journée,
  entre deux visiteurs : un bénévole qui doit parcourir quinze entrées
  signalera moins. La consigne est rappelée sur l'écran, à l'endroit où l'on
  ajoute une entrée.

## Jeux demandés

Les jeux que des visiteurs ont demandés au comptoir, notés par les bénévoles
(voir [Guide bénévole](Guide-Benevole), « Noter un jeu demandé ») : de quoi
choisir les prochains achats. Depuis **Jeux demandés**, dans le thème « Jeux
et boîtes » de l'administration.

Une ligne par jeu : son nom, le **nombre de demandes**, la première et la
dernière, et s'il est **au catalogue** (le lien mène à sa fiche). Les plus
demandés en tête. Si vous avez déclaré des éditions (voir « Les éditions »),
le menu **Période** montre les demandes d'une seule édition ; **Toutes les
demandes** est choisi d'office.

```mermaid
flowchart LR
    A["Relire la liste"] --> B["Fusionner les graphies<br/>d'un même jeu"]
    B --> C["Télécharger la liste<br/>(Excel)"]
    C --> D["Tout purger"]
```

- **Fusionner** : un même jeu écrit de deux façons (« Catane » et « Catan »)
  occupe deux lignes. Sur la ligne à faire disparaître, choisir dans la liste
  le nom à garder, puis appuyer sur **Fusionner**. Une page résume ce qui va
  se passer ; cocher **Je confirme la fusion.** et appuyer sur **Fusionner**.
  Aucune demande n'est perdue : elles rejoignent la ligne choisie, sous son
  nom. C'est aussi ainsi qu'on corrige une faute de frappe.
- **Supprimer** une ligne : une demande qui n'a rien à faire là (un essai, un
  texte qui n'est pas un nom de jeu). Toucher **Autres actions** sur sa
  ligne, puis **Supprimer…**, en rouge. Une page demande de cocher **Je
  confirme la suppression.** puis de toucher **Supprimer**. C'est définitif.
- **Télécharger la liste (Excel)** : les jeux, leur nombre de demandes, les
  dates, et s'ils sont au catalogue — la période choisie seulement. Le
  téléchargement est inscrit au journal d'activité.
- **Tout purger…** (en bas de page, dans le cadre rouge **Actions
  définitives**) : efface toutes les demandes. Une page demande de cocher
  **Je confirme vouloir tout effacer.** puis de toucher **Tout purger**.
  C'est définitif : téléchargez la liste avant si vous en avez encore
  besoin. Réservé à l'administrateur : avec le mot de passe du bureau, ce
  cadre n'apparaît pas.

La clôture de fin d'événement **ne touche pas** aux demandes : elles restent
jusqu'à ce que vous les purgiez. Les sauvegardes les contiennent, comme le
planning (voir [RGPD](Rgpd), « Les jeux demandés »).

### Si ça ne marche pas

- **« Rien n'a changé : ces demandes ont sans doute déjà été fusionnées ou
  supprimées depuis une autre page. »** : la ligne avait déjà disparu (page
  restée ouverte, bouton pressé deux fois). Relire la liste affichée.
- **Pas de bouton « Fusionner »** : il n'y a qu'un seul jeu demandé, rien à
  fusionner.
- **« Cochez la case pour confirmer. »** : la case de la page de
  confirmation n'était pas cochée. Rien n'a été modifié.
- **Je ne vois pas Supprimer…** : il est replié sous **Autres actions**, sur
  la ligne du jeu.
- **Un jeu demandé contient un nom de personne** : le supprimer (**Autres
  actions**, puis **Supprimer…** sur sa ligne), ou le fusionner dans le bon
  nom de jeu — le nom tapé disparaît alors aussi.

## Gagnants des tournois

Le gagnant d'un tournoi est un pseudo ou un nom d'équipe, **public** : il est sur la page
du tournoi et sur le palmarès (`/palmares`). Les bénévoles l'enregistrent (voir
[Module Tournois](Module-Tournois#enregistrer-le-gagnant)) ; l'administrateur purge.

**Gagnants des tournois** (thème **Données** de l'administration) dit **combien** de
gagnants sont
enregistrés, jamais leurs noms :

- **Édition en cours** : les tournois à partir de trente jours avant la date de
  l'événement, et ceux sans date. C'est ce que montre le palmarès ;
- **Éditions passées** : sortis du palmarès, mais **pas effacés**. La page de chaque
  tournoi les montre encore, tant qu'il est public.

Régler la date de la prochaine édition fait sortir du palmarès les gagnants de la
précédente. Sans date d'événement, le palmarès ne montre que les trente derniers jours,
les tournois à venir et ceux sans date.

Pour effacer, en bas de page, dans le cadre rouge **Actions définitives** : **Purger les
éditions passées (…)…**, **Purger l'édition en cours (…)…** ou **Tout purger (…)…** ; le
nombre entre parenthèses est celui des gagnants concernés. La page suivante redit combien.
Cocher **Je confirme vouloir effacer ces gagnants.**, puis **Purger** (bouton rouge) ;
**Annuler** ramène à la page sans rien effacer. C'est définitif. **Les inscriptions et les scores restent** :
pour retirer aussi un pseudo inscrit, retirer l'inscription ou supprimer le tournoi.
La purge est réservée à l'administrateur : avec le mot de passe du bureau, le cadre
**Actions définitives** n'apparaît pas.

La clôture de fin d'événement **n'efface aucun gagnant** ; son message rappelle combien il
en reste. Ce que gardent les sauvegardes est dit dans [RGPD](Rgpd).

### Si ça ne marche pas

- **« Cochez la case pour confirmer la purge. »** : la case n'était pas cochée, rien n'est
  effacé.
- **« Il n'y avait aucun gagnant à effacer. »** : ils l'étaient déjà (bouton pressé deux
  fois, ou une autre personne).
- **Le cadre Actions définitives est absent** : aucun gagnant n'est enregistré (la page
  dit « Aucun gagnant enregistré. »). **Un lien de purge manque** : il n'y a aucun
  gagnant de cette sorte.
- **Le module Tournois est désactivé** : la page **Gagnants des tournois** de
  l'administration reste ouverte, la purge aussi.
- **Un nom purgé apparaît encore dans un moteur de recherche** : la page demande à ne pas
  être indexée, mais une copie déjà faite ailleurs ne dépend pas de LudoteX.
- **Des gagnants purgés sont revenus** : une sauvegarde d'avant la purge a été restaurée.
  Purger de nouveau.

## Responsables et consignes

Chaque tournoi et chaque élément du programme peut porter un **Responsable(s)** (qui s'en
occupe) et une **Consigne interne** (ce qu'il faut savoir). Les bénévoles les remplissent
sur la fiche (voir [Module Tournois](Module-Tournois#responsables-et-consigne-interne)) ;
le bureau peut aussi les remplir dans la trame de l'import (les deux dernières colonnes,
voir [Module Programme](Module-Programme#importer-le-programme-depuis-un-tableur)). Le
public ne les voit jamais ; ce sont souvent des prénoms : effacez-les quand l'édition est
finie.

**Responsables et consignes** (thème **Données** de l'administration) dit **combien** de
séances en portent, jamais leurs textes :

- **Édition en cours** : les séances à partir de trente jours avant la date de
  l'événement, et celles sans date ;
- **Éditions passées** : les plus anciennes.

Pour effacer, en bas de page, dans le cadre rouge **Actions définitives** : **Purger les
éditions passées (…)…**, **Purger l'édition en cours (…)…** ou **Tout purger (…)…** ; le
nombre entre parenthèses est celui des séances concernées. La page suivante redit combien.
Cocher **Je confirme vouloir effacer ces responsables et consignes.**, puis **Purger**
(bouton rouge) ; **Annuler** ramène à la page sans rien effacer. C'est définitif. Seuls ces deux textes
sont effacés : les séances, leurs inscrits et leurs gagnants restent. La purge est
réservée à l'administrateur : avec le mot de passe du bureau, le cadre
**Actions définitives** n'apparaît pas.

**Ce que la purge n'atteint pas** : une **trame téléchargée** (elle contient ces textes :
supprimez-la une fois l'import fait), une sauvegarde téléchargée, et les sauvegardes du
serveur faites avant, jusqu'à leur effacement automatique. Voir [RGPD](Rgpd).

La clôture de fin d'événement **n'efface rien** ; son message rappelle combien de séances
en portent encore.

### Si ça ne marche pas

- **« Cochez la case pour confirmer la purge. »** : la case n'était pas cochée, rien n'est
  effacé.
- **« Il n'y avait rien à effacer. »** : c'était déjà fait (bouton pressé deux fois, ou
  une autre personne).
- **Le cadre Actions définitives est absent** : aucune séance n'en porte (la page dit
  « Aucun responsable ni aucune consigne enregistrés. »). **Un lien de purge manque** :
  aucune séance de cette sorte n'en porte.
- **Le module Tournois ou Programme est désactivé** : la page reste ouverte, la purge
  aussi.
- **Des responsables purgés sont revenus** : une sauvegarde d'avant la purge a été
  restaurée, ou une ancienne trame a été réimportée. Purger de nouveau, et supprimer
  l'ancienne trame.

## Le jeton bénévole

Depuis « Accès bénévole » (`/admin/jeton`) :

![Écran du jeton bénévole, le jeton et le lien masqués](images/guide-admin-jeton.png)

- consulter le lien d'activation en vigueur et sa **date de fin de
  validité** ;
- le **partager** par WhatsApp, e-mail, SMS, ou le copier pour Discord ;
- **prolonger** la date de fin de validité sans changer le lien, avec
  **Prolonger sans changer le lien** : rien à rediffuser, les téléphones
  déjà activés continuent, même si la date était déjà dépassée ;
- voir les **appareils** qui ont ouvert le lien, une carte par appareil
  sur téléphone, et leur donner un **Libellé** (un poste, jamais une
  personne) — réservé à l'administrateur ;
- **réinitialiser** le jeton (réservé à l'administrateur ; génère un nouveau lien et invalide
  immédiatement tous les accès précédemment activés), tout en bas, dans
  l'encadré rouge **Actions définitives** : **Réinitialiser le jeton…** ouvre
  une page de confirmation où choisir une nouvelle date de fin (ou laisser
  la durée par défaut d'une semaine), cocher la case, puis toucher le bouton
  rouge **Réinitialiser le jeton**. C'est le geste pour **retirer** l'accès,
  pas pour repousser une date. Sans jeton, **Créer le jeton…** apparaît en
  tête de page et passe par la même confirmation.

Trois jours avant la date de fin de validité, le bloc **À traiter** du
tableau de bord le rappelle, avec le bouton **Prolonger**.

Voir [Accès et jeton](Acces-et-Token) pour tout comprendre de ce
mécanisme avant de le manipuler.

## Le mot de passe administrateur

*Réservé à l'administrateur.*

Depuis « Mot de passe », il est possible de le changer à tout moment :
remplir **Mot de passe actuel**, **Nouveau mot de passe** et **Confirmer le
nouveau mot de passe**, puis toucher **Changer le mot de passe**. Le nouveau
doit compter **au moins 8 caractères**.

### Si ça ne marche pas

- **« Le mot de passe actuel est incorrect »** : l'ancien mot de passe saisi
  n'est pas le bon. Rien n'a été modifié.
- **« Le nouveau mot de passe est trop court »** : 8 caractères au moins.
  Rien n'a été modifié.
- **« La confirmation ne correspond pas »** : les deux saisies du nouveau
  mot de passe diffèrent. Rien n'a été modifié.
- **« Trop de tentatives »** à la connexion : attendre le délai affiché,
  **sans réessayer entre-temps** (chaque essai le repousse). Ce blocage ne
  touche que la connexion à l'administration, jamais les bénévoles.
- **« Ce mot de passe est celui du bureau »** : le mot de passe
  administrateur doit être différent de celui du bureau. Rien n'a été
  modifié.
- **Mot de passe oublié** : aucune récupération depuis l'application. La
  personne qui s'occupe du serveur le remplace (voir
  [Déploiement](Deploiement), « Mot de passe administrateur oublié »), sans
  redémarrer le site.

## Le mot de passe du bureau

*Réservé à l'administrateur.*

Sur la même page « Mot de passe », sous celui de l'administrateur, la
section **Mot de passe du bureau** permet de donner au bureau son propre
mot de passe, pour se connecter sur le même écran que l'administrateur.
Une phrase dit où l'on en est : « Aucun mot de passe du bureau : la
connexion bureau est fermée. » ou « Un mot de passe du bureau est
défini. » Le mot de passe lui-même n'est jamais affiché.

- **Le définir ou le changer** : remplir **Nouveau mot de passe du bureau**
  et **Confirmer**, puis toucher **Enregistrer le mot de passe du bureau**.
  L'ancien n'est pas demandé. Il doit compter **au moins 8 caractères** et
  être **différent du mot de passe administrateur**.
- **Le retirer** : toucher **Retirer le mot de passe du bureau…**, cocher la
  case de la page de confirmation, puis toucher **Retirer le mot de passe du
  bureau**. La connexion bureau est alors fermée.

Enregistrer un nouveau mot de passe du bureau, ou le retirer,
**déconnecte tous les appareils du bureau** : c'est le moyen de couper
l'accès d'un téléphone perdu ou d'une personne qui quitte le bureau. Les
autres se reconnectent avec le nouveau mot de passe.

### Ce que le bureau peut ouvrir

Connecté avec le mot de passe du bureau, le menu de l'administration ne
montre que ces pages, rangées dans les mêmes thèmes :

- **Jeux et boîtes** : **Catalogue et outils**, qui mène aux outils du
  bureau sur les jeux (dans le bandeau de gauche du catalogue sur
  ordinateur, en tuiles en bas du catalogue sur téléphone) : **Rechercher
  un jeu** (et toute la fiche d'un jeu : correction, BoardGameGeek, boîtes,
  retrait), **Créer un jeu**, **Étiquettes**, **Rangement**, **Carnet de
  maintenance**, **Catégories de signalement**, **Jeux demandés**.
- **Rendez-vous** : **Calendrier des rendez-vous**, **Créer des
  rendez-vous**, **Valises**, **Communication**, **Bilan des rendez-vous**.
- **L'événement** : **Nom, date, éditions**, **Programme et tournois**,
  **Importer le programme**, **Types de séance**, **Publics**, **Lieux et
  tables**, **Écran de salle**, **Tombola**, **Planning bénévole**.
- **Accès et sécurité** : **Accès bénévole**, réduit au lien d'activation,
  à ses boutons de partage, à sa date de fin et à **Prolonger sans changer
  le lien** (voir [Accès et jeton](Acces-et-Token)).
- **Données** : **Gagnants des tournois** et **Responsables et consignes**,
  à consulter.
- **Réglages** : **Aide** et, s'il existe, **Site de formation**.

Depuis n'importe quelle page, l'entrée **Administration** du menu des
bénévoles ramène le bureau à son tableau de bord.

### Ce qui reste à l'administrateur

- Les pages **Mot de passe**, **Journal d'activité**, **Supervision**,
  **Catalogue et sauvegardes**, **Identité** et **Fonctionnalités**, qui
  n'apparaissent pas dans le menu du bureau.
- Sur les pages que le bureau ouvre, les gestes définitifs, dont le bouton
  n'apparaît pas pour lui : **Clôturer tous les prêts…** et
  **Réinitialiser les données de formation…** (tableau de bord),
  **Supprimer** une édition (**Nom, date, éditions**), toutes les purges
  (**Tout purger…** des jeux demandés, **Purger…** des gagnants des
  tournois et des responsables et consignes, **Purger cet événement…** du
  planning), **Réinitialiser le jeton…**, la liste des appareils et leurs
  libellés (**Accès bénévole**).

### Si ça ne marche pas

- **« Le mot de passe du bureau est trop court »** : 8 caractères au moins.
  Rien n'a été modifié.
- **« Ce mot de passe est celui de l'administrateur »** : les deux mots de
  passe doivent être différents. Rien n'a été modifié.
- **« La confirmation ne correspond pas au nouveau mot de passe du
  bureau. »** : les deux saisies diffèrent. Rien n'a été modifié.
- **« Cochez la case pour confirmer »** sur la page de retrait : la case
  n'était pas cochée ; le mot de passe du bureau n'a pas été retiré.
- **« Cette page est réservée à l'administrateur. »**, en tête du tableau
  de bord : connecté avec le mot de passe du bureau, vous avez ouvert une
  page qui ne lui est pas ouverte (un ancien favori, un lien reçu). Rien
  n'a été modifié. Demander à l'administrateur, ou vous reconnecter avec
  son mot de passe après **Se déconnecter**.

## L'identité de l'association

*Réservé à l'administrateur.*

Depuis **Identité** (`/admin/identite`), huit réglages à poser **une fois**,
à l'installation : le nom de votre association, le texte qui la présente, votre
adresse de contact, l'adresse du code source de l'application, votre logo, la
couleur du site et, si vous le souhaitez, le lien BoardGameGeek et l'image de
la boîte sur les fiches publiques.

![Écran Identité, rempli avec un nom d'association fictif](images/guide-admin-identite.png)

### Le nom de l'association

Ce nom apparaît partout — dans le bandeau et le pied de page de toutes les
pages, dans le titre des onglets du navigateur, sur la page « À propos », en
tête des exports de statistiques et du carnet de maintenance, dans les
fichiers d'agenda que les visiteurs téléchargent, et dans le message de
partage de l'accès bénévole.

80 caractères au plus. La modification est **immédiate** : elle s'applique
dès la page suivante, sans rien redémarrer.

**Laissé vide**, un nom par défaut s'affiche à la place — jamais un blanc.
L'écran indique lequel.

Ne pas le confondre avec le **nom de l'événement**, ci-dessous : celui-là
change à chaque édition, et il a donc son propre écran.

### Si ça ne marche pas

- **Le nom n'a pas changé sur les pages publiques.** Vérifier d'abord que
  l'enregistrement a bien été confirmé par le message vert **Nom
  enregistré.** Si c'est le cas, il s'agit du cache du navigateur : recharger
  la page en forçant l'actualisation.
- **Le champ paraît vide alors qu'un nom s'affiche sur le site.** C'est
  normal : le champ vide veut dire « je n'ai rien réglé ici », et c'est le
  nom par défaut qui s'affiche. Saisir le nom voulu pour le remplacer.
- **Un nom trop long est raccourci à l'enregistrement.** Il est ramené à
  80 caractères, pour tenir sur une ligne dans le bandeau et dans l'onglet du
  navigateur.

### La présentation de l'association

Le texte qui répond à « qui êtes-vous ? » sur la page **À propos**, dans la
section « L'association » : ce que fait votre association, ce qu'est
l'événement, à qui il s'adresse. Une quinzaine de lignes au plus.

Pour écrire **plusieurs paragraphes**, laissez une **ligne vide** entre eux.
Le texte s'affiche tel qu'il est saisi : ni gras, ni couleurs, ni liens
cliquables — c'est volontaire, et c'est ce qui garantit qu'un texte collé
depuis un traitement de texte ne peut rien casser sur le site.

**Laissé vide, rien ne s'affiche** : la section « L'association » disparaît de
la page À propos, son titre compris. Une page sans cette section reste
parfaitement lisible.

### L'adresse de contact

L'adresse e-mail à laquelle les visiteurs peuvent vous écrire, affichée dans la
section « Contact » de la page **À propos**. Un clic dessus ouvre le logiciel
de messagerie du visiteur.

**Laissée vide, la section « Contact » n'apparaît pas** : mieux vaut pas
d'adresse du tout qu'une adresse que personne ne relève.

### L'adresse du code source

Cette application est un **logiciel libre** : sa licence impose que les
personnes qui l'utilisent puissent accéder à son code. C'est ce que fait le
lien « code source » de la page **À propos**, et c'est cette adresse-là qu'il
utilise.

**Il n'y a aucune raison d'y toucher**, sauf si vous publiez votre propre
version modifiée de l'application — auquel cas la licence vous demande
justement d'indiquer où la trouver. Laissée vide, l'adresse d'origine est
utilisée ; l'écran indique laquelle.

### Le logo

Le logo de votre association. **Un seul dépôt suffit** : la même image sert
partout, et l'icône affichée dans l'onglet du navigateur est fabriquée
automatiquement à partir d'elle.

Où il apparaît une fois déposé :

- en haut de la **page d'accueil** et du **catalogue** ;
- dans l'**onglet du navigateur**, et sur l'icône posée sur l'écran d'accueil
  d'un téléphone ;
- sur les **étiquettes** collées sur les boîtes de jeux.

**Formats acceptés** : PNG (le meilleur choix, il garde les fonds
transparents), JPEG et WebP. **Les fichiers SVG ne sont pas acceptés** : ce
format peut contenir des instructions exécutables, et un site public n'a pas à
en afficher. Si votre graphiste ne vous a fourni qu'un SVG, demandez-lui un PNG
— tous les logiciels de dessin savent en produire.

**Taille** : 2 Mo au plus, et 2000 pixels de côté au plus. Une image bien plus
petite convient parfaitement : elle s'affiche en petit format.

**Tant que rien n'est déposé**, c'est le logo du logiciel (LudoteX) qui
s'affiche partout — pages ET étiquettes comprises. Sur les étiquettes, c'est un
**meeple noir** (silhouette du logo, une seule encre) plutôt que le logo en
couleur des pages : le papier n'a pas besoin de couleur, et l'imprimer en noir
et blanc économise l'encre sur un tirage de plusieurs centaines d'exemplaires.
Un rappel s'affiche sur l'écran **Étiquettes** tant qu'aucun logo n'est déposé,
avec un lien direct vers cet écran. **Déposez votre logo avant d'imprimer les
étiquettes** : celles déjà imprimées avec le meeple ne changeront pas
automatiquement.

Le bouton **« Revenir au logo LudoteX »** retire votre logo et réaffiche celui
du logiciel. Vos autres réglages ne sont pas touchés, et vous pouvez redéposer
votre logo à tout moment.

**Après une restauration de sauvegarde, le logo est à redéposer.** La
sauvegarde ne contient que les données (les jeux, les prêts, les tournois, le
planning), pas les images. C'est l'affaire d'une minute, mais il faut y penser.

### La couleur du site

La couleur de votre association, celle du bandeau en haut de chaque page, des
boutons et des aplats colorés. Elle s'écrit avec un **dièse suivi de six
caractères** — par exemple `#2a2724` : c'est la forme donnée par tous les
nuanciers, et celle qui vous permet de reprendre **exactement** la couleur de
votre charte graphique. Le petit carré à gauche du champ ouvre le sélecteur de
couleurs de votre ordinateur, si vous préférez choisir à l'œil.

**Vous ne savez pas quel code choisir ? Partez de votre logo.** Une fois
votre logo déposé, l'écran **Identité** affiche, juste sous le champ, les
**couleurs tirées de votre logo** : jusqu'à cinq, de la plus présente à la
moins présente. Le fond transparent, le blanc et le noir sont laissés de côté,
puisqu'ils ne sont presque jamais la couleur de l'association. Chaque couleur
est montrée telle que le bandeau la porterait, avec son code. Touchez celle qui
vous convient : son code s'inscrit dans le champ. Puis **Enregistrer**. Rien
n'est appliqué avant : déposer un logo ne change jamais la couleur du site à
votre place.

**Vous ne réglez qu'une seule couleur.** Les nuances qui en découlent — le
survol des boutons, les fonds teintés — sont **calculées automatiquement** à
partir d'elle, dans la même teinte.

**La couleur du texte du bandeau l'est aussi**, et ce n'est pas un oubli :
l'application choisit du blanc ou du noir, celui des deux qui se lit le mieux
sur la couleur que vous avez choisie. C'est ce qui fait qu'**aucune couleur ne
peut rendre le bandeau illisible** — y compris un jaune très clair ou un noir
profond. Il n'y a donc pas de réglage pour cette couleur-là, et il n'en faut
pas.

**Une couleur très claire est foncée là où elle sert de texte.** Votre
couleur s'écrit aussi en lettres sur fond clair : les chiffres des
statistiques, les filtres du catalogue, et surtout le **numéro de pochette
d'un transfert**, que les bénévoles lisent d'un coup d'œil. Un jaune pâle n'y
serait pas lisible. Dans ce cas, et seulement dans ce cas, le site emploie à
sa place une version plus foncée de la même teinte (un jaune devient un
olive). Le bandeau et les boutons, eux, gardent exactement votre couleur.
L'écran **Identité** vous le signale sous le champ, avec le code de la couleur
employée : rien n'est refusé, votre réglage est enregistré.

**Laissée vide, le site reprend sa couleur par défaut** (un gris anthracite
chaud).

Cette couleur habille aussi les tableaux des **exports PDF** — les
statistiques et le carnet de maintenance, ainsi que le planning bénévole : ils
adoptent eux aussi votre couleur, en-tête compris. Les **étiquettes**, elles,
n'en tiennent jamais compte : voir plus haut, « Étiquettes QR ».

Deux points à savoir avant de choisir :

- **Certaines couleurs ne changent jamais**, parce qu'elles portent un sens et
  non une identité : le vert du prêt, le bleu du retour, l'orange des messages
  d'attention, le rouge des erreurs. Votre couleur ne les remplace pas.
- **Évitez un vert ou un bleu très proches de ceux-là.** Sur l'écran de prêt,
  votre couleur sert aussi à dire « ne touchez pas à la pochette » : trop
  proche du vert « déposez » ou du bleu « récupérez », la différence se voit
  moins bien de loin. La phrase écrite à l'écran, elle, reste dans tous les
  cas.

### Si le logo ne s'affiche pas comme prévu

- **Rien ne change après l'enregistrement.** Vérifier que le message vert
  « Logo déposé. » est bien apparu. Si c'est le cas, forcer l'actualisation de
  la page (le navigateur garde les images en mémoire quelques instants).
- **Le fichier est refusé.** Le message dit précisément pourquoi : format,
  poids ou dimensions. Rien n'a été enregistré, et le logo précédent est resté
  en place.
- **Le logo est déformé dans l'onglet.** L'icône d'onglet est carrée : une
  image très allongée y est centrée, avec du vide de part et d'autre. Pour un
  meilleur rendu, déposer une version à peu près carrée.
- **Les étiquettes portent encore le meeple LudoteX alors que le logo
  s'affiche sur le site.** Les étiquettes déjà imprimées ne changent jamais
  automatiquement : réimprimer celles qui doivent l'être depuis
  **Étiquettes**, une fois le logo déposé.

### Si ça ne marche pas (les quatre réglages ci-dessus)

- **« Adresse de contact invalide ».** Le champ attend une adresse e-mail et
  rien d'autre : quelque chose, une arobase, un nom de domaine avec un point
  (`contact@mon-asso.fr`). Une adresse postale ou un numéro de téléphone y
  seront refusés.
- **« Adresse du dépôt invalide ».** L'adresse doit commencer par `https://`
  (ou `http://`). `github.com/mon-asso/…` sans le début est refusé.
- **« Couleur invalide ».** Le champ attend un dièse suivi de six caractères
  (`#2a2724`), et rien d'autre : un nom de couleur (« bleu »), une forme courte
  (`#abc`) ou un code sans dièse sont refusés. Passer par le petit carré de
  sélection écrit la bonne forme toute seule.
- **Aucune couleur n'est proposée sous le champ.** Les propositions
  n'apparaissent qu'une fois **votre** logo déposé : le logo LudoteX n'en
  donne pas. Un logo entièrement blanc n'en donne pas non plus. Dans ce cas,
  utiliser le petit carré de sélection.
- **J'ai touché une couleur, mais le site n'a pas changé.** Toucher une
  couleur la recopie seulement dans le champ : appuyer ensuite sur
  **Enregistrer**. Si toucher ne fait rien du tout, recopier son code (le
  dièse et les six caractères affichés) dans le champ, puis enregistrer.
- **La couleur proposée en premier n'est pas celle de l'association.** La
  liste est classée par place occupée dans le logo, pas par importance : un
  grand aplat secondaire peut passer devant. Choisir simplement celle qui
  vous ressemble.
- **La couleur ne change pas après l'enregistrement.** Vérifier que le message
  vert est bien apparu, puis forcer l'actualisation de la page — le navigateur
  garde en mémoire quelques instants la feuille de style de la page précédente.
- **Rien n'a été enregistré alors qu'un seul champ était en cause.** C'est
  voulu : plutôt qu'enregistrer la moitié du formulaire en silence, l'écran
  refuse tout et **vous rend votre saisie intacte**. Corrigez le champ signalé
  en rouge et réenregistrez, sans avoir à retaper le reste.
- **La section n'a pas disparu après avoir vidé le champ.** Vérifier que
  l'enregistrement a bien été confirmé par le message vert, puis recharger la
  page À propos en forçant l'actualisation.
- **Le lien « journal des versions » a disparu de la page À propos.** Il
  n'apparaît que lorsque l'adresse du code source pointe vers GitHub, seul cas
  où l'application sait construire ce lien. Sur un autre hébergeur de code, le
  lien vers le dépôt reste affiché : l'historique des versions s'y trouve.

### Le lien BoardGameGeek sur les fiches publiques

BoardGameGeek est le site de référence des jeux de société (en anglais).
Cocher **Afficher le lien BoardGameGeek sur les fiches publiques**, puis
**Enregistrer** : la fiche publique de chaque jeu relié à BoardGameGeek porte
alors un lien **Voir ce jeu sur BoardGameGeek**. Les jeux sans numéro de
fiche BoardGameGeek n'en ont pas.

La case est **décochée** au départ : tant que vous ne l'avez pas cochée, rien
de BoardGameGeek n'apparaît au public. Dès que votre site utilise
BoardGameGeek — case cochée, ou données BGG récupérées —, la page **À
propos** le cite comme source, avec son logo « Powered by BGG » : ses
conditions d'utilisation le demandent.

#### Si ça ne marche pas

- **Le lien n'apparaît pas sur la fiche publique d'un jeu** : vérifier que
  la case est cochée (le message « Lien BoardGameGeek affiché sur les fiches
  publiques » confirme l'enregistrement), puis que ce jeu a bien un numéro
  dans **Fiche BoardGameGeek**, sur sa fiche d'administration.
- **La mention BoardGameGeek reste sur « À propos » après avoir décoché** :
  c'est normal si des données BGG ont déjà été récupérées. Elles ont pu
  servir à corriger vos fiches, et la source doit rester citée.

### L'image de la boîte sur les fiches publiques

Le site garde une copie de l'image de la boîte de chaque jeu relié à
BoardGameGeek (voir plus haut, « L'image de la boîte est une copie gardée par
le site »). Au départ, seule l'administration la montre. Cocher **Afficher
l'image de la boîte sur les fiches publiques**, puis **Enregistrer** : la
fiche publique de chaque jeu qui a une image la montre, avec la mention
« Image : BoardGameGeek » juste en dessous. Le message « Image de la boîte
affichée sur les fiches publiques » confirme l'enregistrement.

- L'image s'affiche **après** le bouton **📷 Prêter / rendre ce jeu** des
  bénévoles : elle ne le fait jamais descendre sur le téléphone.
- C'est le site qui montre l'image : les visiteurs ne se connectent pas à
  BoardGameGeek en ouvrant une fiche.
- Les cartes du catalogue, elles, restent sans image.
- La case est **décochée** au départ. Décochée de nouveau, l'image disparaît
  des fiches publiques ; un visiteur qui l'avait déjà vue peut la garder en
  mémoire sur son téléphone une journée au plus, sans pouvoir la recharger.

#### Si ça ne marche pas

- **La case est cochée, mais la fiche publique d'un jeu n'a pas d'image** :
  - le jeu n'est pas relié à BoardGameGeek : remplir **Fiche
    BoardGameGeek** sur sa fiche d'administration, ou **Chercher sur BGG** ;
  - l'image n'est pas encore copiée sur le site : sa fiche d'administration
    le dit (« L'image de la boîte n'est pas encore copiée sur ce site »).
    Presser **Récupérer les données BGG manquantes** depuis l'écran
    **Rechercher un jeu** ;
  - BoardGameGeek n'a pas d'image pour ce jeu, ou elle n'a pas pu être
    copiée : voir « L'image de la boîte ne s'affiche pas » plus haut.
- **Une image montre des personnes** : c'est rare, une image de
  BoardGameGeek montre presque toujours une boîte. On ne peut pas masquer
  une seule image ; décocher la case retire toutes les images des fiches
  publiques. Elles restent visibles dans l'administration.

## Le nom, la date et les inscriptions de l'événement

Depuis **Nom, date, éditions** (thème « L'événement »), trois réglages à
poser une fois, en début de préparation.

Le **nom de l'événement** — « Festival du Jeu 2026 », « Week-end ludique de
printemps » — est rappelé aux visiteurs sur la page d'accueil, le programme
et les tournois, et il **titre l'écran de salle** projeté en salle.
80 caractères au plus. **Laissé vide, il n'apparaît
nulle part** : les pages restent exactement telles qu'elles étaient, sans
mention d'un nom manquant.

Ne pas le confondre avec le **nom de l'association**, qui figure dans le
bandeau et le pied de page de tout le site : celui-là se règle sur l'écran
**Identité** (voir plus haut) et ne change pas d'une année sur l'autre.

La **date de début** de l'événement se saisit au format `AAAA-MM-JJ`. Elle
fait apparaître, sur la page d'accueil publique, la frise du programme des
deux jours de l'événement. La laisser vide masque cette frise.

L'**inscription aux tournois** se règle sur cette même page, par deux
boutons :

- **Ouverte aux visiteurs** (réglage de départ) — n'importe qui s'inscrit
  en ligne, depuis la page d'un tournoi.
- **Réservée aux bénévoles** — l'inscription passe par le comptoir. La page
  d'un tournoi reste **publique et complète** (horaire, lieu, nombre de
  places, classement, bouton **📅 Ajouter à mon agenda**) : seul le bouton
  **S'inscrire** disparaît, remplacé par « Inscriptions auprès d'un
  bénévole, sur place. » Les bénévoles, eux, gardent le formulaire pour
  inscrire les gens, et chaque inscrit peut toujours se désinscrire seul
  avec son code.

Ce réglage vaut pour **tous** les tournois à la fois. Il se combine avec la
case **Inscription en ligne** de chaque tournoi, qui ferme les inscriptions
d'un tournoi précis : la case dit *si* les inscriptions sont ouvertes, ce
réglage-ci dit *qui* peut les prendre.

Cette page renvoie aussi vers les autres réglages qui concernent l'édition
en cours : écran de salle, types de programme, planning bénévole.

### Les éditions

Sur la même page, la section **Éditions** garde les **jours** de
l'événement de chaque année : un nom (« Festival du jeu 2026 ») et un
**Premier jour** et un **Dernier jour**, tous deux inclus. Les éditions
servent aux **statistiques** : le menu **Période** de la page des
statistiques les propose, de la plus récente à la plus ancienne, au lieu de
dates et d'heures à retaper (voir [Module Statistiques](Module-Statistiques)).
Les éditions passées restent : elles permettent de revoir, plus tard, les
chiffres d'une année précise.

- **Ajouter une édition** : remplir **Nom de l'édition**, **Premier jour**
  et **Dernier jour**, puis **Enregistrer l'édition**. Un nom laissé vide
  devient « Édition » suivi de l'année ; un dernier jour laissé vide vaut
  le premier (événement d'un seul jour).
- **Créer l'édition à partir de l'événement** : préremplit le formulaire
  avec le nom et le premier jour réglés plus haut. **Rien n'est
  enregistré** tant que vous n'avez pas appuyé sur **Enregistrer
  l'édition**.
- **Corriger** (sur la ligne d'une édition) : rouvre le formulaire avec ses
  valeurs ; **Enregistrer l'édition** pour valider, **Annuler la
  correction** pour renoncer.
- **Supprimer** (sur la ligne d'une édition) : une page demande de cocher
  **Je confirme vouloir supprimer cette édition.**, puis **Supprimer
  l'édition**. **Aucun prêt n'est supprimé** : seul le nom de cette période
  disparaît du menu des statistiques, les prêts restent dans « Toute la
  période ». L'édition peut être recréée à tout moment. Réservé à
  l'administrateur : avec le mot de passe du bureau, le lien **Supprimer**
  n'apparaît pas.

Créer l'édition **avant** l'événement est le plus simple, mais rien n'est
perdu si on l'oublie : créée après coup, elle retrouve tous les prêts de
ses jours. Ces éditions ne changent ni le nom ni la date réglés plus haut,
qui servent l'accueil, le programme et l'écran de salle.

```mermaid
flowchart LR
    A[Nom, date, éditions] --> B[Section Éditions]
    B --> C[Nom, premier jour, dernier jour]
    C --> D[Enregistrer l'édition]
    D --> E[Statistiques : menu Période]
```

#### Si ça ne marche pas

- **« Indiquez le premier jour de l'édition. »** ou **« Date invalide »** :
  le jour manque ou n'est pas une date. Rien n'a été enregistré ; corriger
  le champ signalé, les autres valeurs sont restées.
- **« Le dernier jour doit être le même que le premier, ou après. »** : les
  deux jours sont inversés.
- **« Ces jours croisent ceux de l'édition … »** : deux éditions ne peuvent
  pas se chevaucher, sinon un même prêt compterait deux fois. Vérifier
  l'année, puis corriger l'une ou l'autre — le lien **Corriger** du message
  ouvre directement l'autre édition.
- **« Cette édition n'existe plus »** : elle a été supprimée entre-temps,
  par exemple depuis un autre onglet. En ajouter une nouvelle si besoin.
- **Les statistiques d'une édition sont à zéro** : ses jours sont sans
  doute faux (une année ou un mois de travers). Les vérifier sur cette page
  et les corriger : les chiffres suivent aussitôt.

## L'écran de salle

Depuis « Écran de salle », gérer les **annonces** du moment (en haut de la
page) et, repliés sous **Réglages de l'écran**, les **panneaux** affichés sur le [tableau de bord `/live`](Module-Ecran-Salle), dont les
**gagnants des tournois du jour** : leur nom y est projeté, et annoncé 15 minutes. Le titre, lui,
ne se règle pas ici : c'est le nom de l'événement (la page le rappelle et
renvoie vers « Nom, date, éditions »).

**Ajouter une annonce** l'ajoute à celles qui passent déjà : plusieurs
annonces **défilent** l'une après l'autre dans le même bandeau, environ
8 secondes chacune. La liste **Affichées en salle** les montre toutes, avec
un bouton **Effacer** pour chacune, et la ligne **Tour complet de l'écran**
dit combien de temps il faut pour les voir toutes passer.

L'écran de salle est public : une annonce **décrit une situation, jamais une
personne** (« Un enfant attend ses parents à l'accueil », sans son nom).
Chacune a sa propre **durée d'affichage** — 30 minutes proposées, 12 heures
au plus — au bout de laquelle elle disparaît et son texte est **effacé** :
pour la reposer, il faut la retaper. Le journal d'activité ne garde jamais
son texte.

Le bloc **Annonce par les bénévoles** permet, case cochée, que les bénévoles
affichent eux-mêmes une annonce depuis leur téléphone (lien **Annonce en
salle** de leur menu). La case est décochée tant que vous ne l'avez pas
cochée. Leurs annonces s'ajoutent aux vôtres, chacun peut effacer celles des
autres, et décocher ne retire aucune annonce déjà affichée. Voir
[Module Écran de salle](Module-Ecran-Salle).

Sous **Réglages de l'écran**, chaque réglage replié dit où il en est
(« 6 sur 6 » panneaux, « oui » ou « non » pour les bénévoles, « éteinte » ou
« 15 à 90 min » pour l'alerte) : toucher sa ligne pour l'ouvrir.

La même page porte l'**alerte avant un tournoi** : un rappel affiché tout seul
en salle peu avant chaque tournoi, pour demander qu'on rapporte les boîtes du
jeu au stand de prêt. Il s'écrit une fois pour toutes avant l'événement et ne
demande plus rien le jour J. Attention, il **prend la place des annonces**
pendant qu'il est affiché — la page le dit, avec l'heure de reprise. Voir
[Module Écran de salle](Module-Ecran-Salle).

### Si ça ne marche pas

- **Les panneaux, la case des bénévoles ou l'alerte ont disparu de la page.**
  Ils sont repliés sous **Réglages de l'écran** : toucher la ligne du réglage.
- **Le réglage Panneaux affichés reste ouvert.** Une case est cochée alors
  que son module ne peut rien afficher (souvent la tombola, désactivée au
  départ), ou aucune case n'est cochée : la phrase dans le réglage dit quoi
  faire.
- **Effacer une annonce ne demande pas de confirmation.** C'est voulu : le
  geste doit être immédiat, et le message qui suit rappelle quelle annonce
  vient de partir. Pour la remettre, la retaper.

## Fonctionnalités (visibilité des modules)

*Réservé à l'administrateur.*

Depuis « Fonctionnalités », régler pour chaque module (Tournois,
Programme, Statistiques, Planning, Écran de salle, À propos, Carnet de
maintenance, Tombola, Nos rendez-vous) l'un des quatre états de visibilité,
puis toucher **Enregistrer**.
**Nos rendez-vous** part lui aussi **Désactivé** (voir
[Module Rendez-vous](Module-Rendez-vous)). La **Tombola**
part **Désactivée** : la régler sur **Visible par tous** pour afficher les
numéros gagnants sur l'accueil (voir [Module Tombola](Module-Tombola), qui dit
ce que montre chaque état). Les **Statistiques** partent en **Bénévoles
uniquement** : cocher **Visible par tous** pour les montrer au public (voir
[Module Statistiques](Module-Statistiques)). Voir le détail complet sur la
page [Fonctionnalités](Fonctionnalites).

## Supervision : vérifier que tout va bien

*Réservé à l'administrateur.*

Depuis « Supervision » (`/admin/supervision`), une page **entièrement en
lecture seule** : aucune action possible, uniquement des informations à
regarder. Pensée pour vérifier en quelques secondes, notamment le jour de
l'événement, que tout est en ordre. Recharger la page affiche les
informations les plus récentes. Le tableau de bord en donne un résumé, dans
**État du serveur**, sur téléphone comme sur ordinateur.

Chaque vérification commence par **Ok :** (en vert) ou par **Attention :**
(en orange). Un « Attention » n'apparaît que lorsque quelque chose ne va
réellement pas : il ne faut pas s'y habituer. Dans ce cas, prévenir la
personne référente technique ; les prêts, eux, continuent de fonctionner.

La page regroupe :

- **Bases de données** — pour chacune des trois bases (prêt, tournois,
  planning) : son état, sa taille et la date de sa dernière modification
  (une carte par base sur téléphone).
  L'état vaut **Ok** quand la base est présente et saine ; sinon
  **Introuvable**, **Vide** (le fichier existe mais ne contient rien),
  **Corrompue** (le fichier est abîmé) ou **Illisible pour l'instant** (la
  base est occupée ou inaccessible : recharger la page).
- **Espace disque** — la place encore libre sur le serveur. « Attention »
  sous 10 % d'espace libre : au-delà, les sauvegardes et le journal
  risquent de ne plus pouvoir s'écrire.
- **Sauvegarde** — la date et l'âge de la dernière **sauvegarde de
  routine**, celle que le serveur fait seul à 3h et à 15h. Voir ci-dessous.
- **Jeton bénévole** — si un jeton est défini, et s'il est valide, s'il
  **expire bientôt** (moins de trois jours) ou s'il est déjà expiré (voir
  [Accès et jeton](Acces-et-Token)).
- **Écran de salle** — n'apparaît que lorsque des annonces sont affichées en
  salle, avec leur texte et l'heure de fin de la dernière, pour ne pas les
  oublier.
- **Journal d'activité** — la taille du journal et la date de sa dernière
  écriture. « Attention » si un prêt ou un retour a été enregistré après
  cette date : le journal a cessé d'être écrit. Un journal qui reste muet
  des semaines hors événement, lui, est normal : il n'écrit que lorsqu'il se
  passe quelque chose (« Aucune activité enregistrée pour l'instant. », sans
  couleur).
- **Version déployée** — le numéro de version du code actuellement en
  ligne, utile en cas de contact avec la personne qui développe
  l'application. Ce même numéro est rappelé **en bas de chaque page** du
  site, à côté de la licence : inutile de revenir ici pour le lire.

### Ce que prouve le bloc « Sauvegarde »

Le serveur range trois sortes d'archives dans son dossier des sauvegardes :
la **sauvegarde de routine** (à 3h et à 15h), un **filet avant mise à jour**
et un **filet avant restauration**. Seule la première prouve que la
sauvegarde automatique fonctionne : le bloc ne tient donc compte que d'elle.

- **« Ok : dernière sauvegarde de routine le … »** : le dernier passage
  a bien eu lieu.
- **« Attention : la dernière sauvegarde de routine date du … »** : elle a
  plus de 14 heures, donc au moins un passage a été manqué.
- **« Attention : aucune sauvegarde de routine … »** : la sauvegarde
  automatique ne tourne pas, ou pas encore (juste après l'installation, la
  première a lieu au prochain passage, à 3h ou à 15h).
- **« Instance de formation : … »** : sur le site de formation, aucune
  sauvegarde automatique n'est faite, et c'est voulu — ses données sont
  jetables.

Le **dernier filet de sécurité**, s'il y en a un, est indiqué en dessous,
sans couleur : il sert à revenir en arrière, pas à prouver que la
sauvegarde de nuit tourne. Toutes ces archives se téléchargent depuis
« Catalogue et sauvegardes », section « Archives du serveur » (voir plus haut).

**Télécharger une sauvegarde à la main ne compte pas pour ce bloc.** Le
lien « Télécharger la sauvegarde complète (.zip) » envoie le fichier
directement dans le navigateur de la personne qui clique — il ne dépose
**rien** sur le serveur. C'est une excellente habitude, mais elle ne
remplace pas la sauvegarde de nuit.

Si ce bloc reste en « Attention », demander à la personne référente
technique de vérifier la sauvegarde automatique — la marche à suivre exacte
est détaillée dans [Déploiement](Deploiement), section « Sauvegarde de la
base de données ».

## Le journal d'activité

*Réservé à l'administrateur.*

Depuis « Journal d'activité » (`/admin/journal`), un historique en lecture
seule de qui a fait quoi et quand : connexions à l'administration (réussies
**et** ratées), réinitialisations de l'accès bénévole, imports de catalogue,
sauvegardes restaurées, modules activés ou désactivés, annonces de l'écran
de salle, tirages et remises de la tombola, clôture de fin d'événement.
Filtrable par module, type de
visiteur, action, appareil ou période, avec un bouton pour télécharger le
fichier complet. Sur téléphone, le tableau défile de gauche à droite dans
son cadre, l'heure restant visible à gauche.

Les prêts, les tournois, le programme, le planning et les signalements du
carnet de maintenance y figurent également, avec le nom du jeu ou du tournoi
concerné — ce que leurs propres écrans ne conservent pas toujours. Voir
[Journal d'activité](Journal-Activite) pour la liste exacte de ce qui est
enregistré, et pour ce qui n'y sera jamais (aucun numéro de pochette, aucun
pseudo, aucun code personnel, aucun détail libre de signalement).

> Une connexion administrateur **ratée** apparaît en orange dans ce journal.
> C'est le seul endroit où une tentative d'intrusion se voit : quelques
> lignes de ce type à la suite, à une heure où personne du bureau ne
> travaillait, méritent qu'on change le mot de passe administrateur.

## Clôture de fin d'événement

*Réservé à l'administrateur.*

Une fois l'événement terminé, la clôture referme d'un
coup tous les prêts et sorties encore ouverts, libère tous les numéros
de pochette et **efface les annonces de l'écran de salle**. Elle **termine
aussi la tombola** : les numéros encore en attente passent en « non
réclamés », et le message de clôture dit combien (rien n'est dit s'il n'y en
a aucun). La tombola se termine même si son module est désactivé ; la
page de confirmation ne la mentionne que s'il est activé. **L'historique
n'est jamais supprimé** : les statistiques restent consultables, y compris
rétrospectivement par période. Les panneaux choisis pour l'écran de salle
restent tels quels.

Elle garde les **jeux demandés** : le bureau s'en sert après l'événement,
puis l'administrateur les purge (voir « Jeux demandés »). Elle garde aussi les **gagnants** des tournois :
s'il y en a, son message dit combien (voir « Le palmarès »).

La clôture **ne libère pas** les QR éphémères. S'il en reste de nommés, le
message de clôture le dit, avec le lien **Libérer les QR éphémères** (voir
« Libérer les QR éphémères en fin d'événement »).

Pour clôturer :

1. Sur le tableau de bord, dans le cadre rouge **Actions définitives**,
   appuyer sur **Clôturer tous les prêts…**.
2. Une page de confirmation récapitule ce qui va se passer. Cocher **Je
   confirme vouloir clôturer tous les prêts et sorties en cours.**
3. Appuyer sur **Clôturer tous les prêts en cours**. Le tableau de bord
   revient avec le message de clôture.

**Annuler** ramène au tableau de bord sans rien changer.

> Conseil : une fois la clôture faite, télécharger le bilan de l'édition
> (page des statistiques, section **Bilan et exports** : voir
> [Module Statistiques](Module-Statistiques#bilan-et-exports)). Après la
> clôture, il est complet : plus aucun prêt ouvert, et la tombola terminée.

### Si ça ne marche pas

- *La page revient avec « Cochez la case pour confirmer la clôture »* : la
  case n'était pas cochée. Rien n'a été clôturé ; cocher la case puis
  appuyer de nouveau sur le bouton.
- *Un jeu est encore sorti juste après la clôture* : il a été prêté après
  elle. Enregistrer son retour au comptoir, ou refaire la clôture.
- *Le bouton **Clôturer tous les prêts…** n'apparaît pas, remplacé par
  « Rien à clôturer : aucun prêt ni sortie en cours. »* : il n'y a rien à
  faire. Le bouton revient dès qu'un jeu est sorti, qu'une annonce est
  affichée sur l'écran de salle ou que la tombola a commencé.

## Nos rendez-vous (hors événement)

Le thème **Rendez-vous** de l'administration (juste sous **Jeux et
boîtes**) a deux entrées pour créer et suivre les rendez-vous :

- **Calendrier des rendez-vous**, pour consulter : le rendez-vous en cours
  et son compteur en tête, puis un bloc replié par lieu, avec les filtres
  **Période :** (**À venir**, **Passés**), **Lieu :** et **Type :** (en
  pastilles, **Tous** en tête) et **Rechercher un rendez-vous**. Chaque rendez-vous se **Gère** un par un —
  déplacer, **Annuler le rendez-vous**, **Rétablir le rendez-vous** ;
- **Créer des rendez-vous**, pour créer : **Créer un rendez-vous régulier**
  en tête (« chaque mardi », « le 1er jeudi du mois » : ses rendez-vous des
  trois prochains mois sont créés tout seuls) et la liste des réguliers,
  puis **Ajouter un rendez-vous** ponctuel, puis **Gérer les lieux**.

Les heures se choisissent au quart d'heure. Sur la fiche d'un
rendez-vous, la fréquentation et les jeux viennent en premier, et
**Supprimer le rendez-vous** en dernier, dans **Actions définitives**.
Archiver un rendez-vous régulier passe par **Autres actions**, puis une page
de confirmation qui dit combien de rendez-vous à venir seront retirés (voir
[Module Rendez-vous](Module-Rendez-vous)). Seule
l'administration y écrit. Si la connexion a expiré, le mot de passe vous
ramène sur la page que vous aviez ouverte.

Pendant un rendez-vous, son compteur est en tête du **Calendrier des
rendez-vous**, sous **En ce moment** : **+ 1 présent**, **+ 1 première
venue** et leurs « − 1 ». Après coup, **Saisir le total** sur la fiche du
rendez-vous. Des totaux, jamais des noms. Le **Bilan des rendez-vous** (lien
en bas du calendrier et dans le thème **Rendez-vous**) les rassemble par période,
par mois, par lieu, par rendez-vous régulier et par type, avec
**Télécharger le bilan (PDF)** et **Tout en Excel**.

Les jeux d'un rendez-vous sont ceux de ses emplacements (**Jeux
disponibles** sur sa fiche : celui du lieu, plus une valise qu'on ajoute).
Pendant le rendez-vous, scanner une boîte propose **Joué ce soir** ; après,
la liste **Jeux joués** se coche sur la fiche. La section **Jeux** du bilan
dit les plus joués et ceux qui ne le sont jamais ; la fiche d'un jeu montre
**Prêts et rendez-vous** côte à côte.

Une valise part pour une intervention : **Valises**, **Faire partir une
valise** (son contenu est figé), **Imprimer la liste** à glisser dedans ; au
retour, **Contrôler le retour** scanne chaque boîte, puis **Terminer le
retour** note les manquants, à marquer **Retrouvé** ou à **Signaler** au
carnet de maintenance. Une sortie faite par erreur s'annule tout en bas de
sa fiche, dans **Actions définitives** (case à cocher, bouton rouge
**Annuler la sortie**), tant qu'aucun jeu n'a été contrôlé. Ces jeux ne
sont jamais « sortis » au comptoir.

Pour annoncer un rendez-vous, la section **Publier** de sa fiche prépare une
image à vos couleurs et à votre logo, le texte de la publication et son texte
alternatif : **Copier le texte**, **Partager l'image** (ou **Télécharger
l'image** sur un ordinateur), puis coller le texte dans la publication.
L'entrée **Communication** du thème **Rendez-vous** fait de même pour le
programme de tout un mois, avec une section
**Pour la lettre** (le programme, le lien de la page et celui de l'agenda).
LudoteX ne publie rien et n'envoie aucun e-mail.

Tout est décrit pas à pas, avec la section « Si ça ne marche pas », dans
[Module Rendez-vous](Module-Rendez-vous).

## Modules Tournois et Planning

La gestion quotidienne de ces deux modules (créer un tournoi, lancer un
préremplissage de planning, etc.) est décrite dans leurs pages dédiées :
[Module Tournois](Module-Tournois) et
[Module Planning bénévole](Module-Planning). Les deux sont accessibles
directement depuis l'administration : **Programme et tournois** et
**Planning bénévole**, thème « L'événement ». La saisie des tirages de la
tombola s'y trouve aussi, sous **Tombola** (voir [Module Tombola](Module-Tombola)).

Si l'une de ces trois pages affiche « Module indisponible », son module est
désactivé : la page le dit et, à l'administrateur, propose le lien
**Fonctionnalités**, où le réactiver.

## Voir aussi

- [Accès et jeton](Acces-et-Token)
- [Fonctionnalités](Fonctionnalites)
- [Journal d'activité](Journal-Activite)
- [Mode formation](Mode-Formation) pour former de nouveaux bénévoles sans
  risque avant l'événement.
- [Déploiement](Deploiement) pour la mise en production initiale et le
  réglage de la sauvegarde automatique.
