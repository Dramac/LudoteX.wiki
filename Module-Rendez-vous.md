# Module Rendez-vous

En dehors de l'événement, beaucoup d'associations se retrouvent
régulièrement pour jouer : une soirée chaque mardi dans un bar, un rendez-vous
le premier jeudi du mois à la médiathèque, une intervention dans une école.
Ce module permet au bureau de **préparer et d'annoncer** ces rendez-vous, de
**compter qui vient**, de **noter les jeux qui ont servi** et d'en tirer un
**bilan**, et au public de les retrouver sur la page **Nos rendez-vous**, ou
dans son propre agenda.

**Aucun jeu n'y est prêté** : les jeux rangés sur place sont joués sur place.
**Aucune donnée personnelle** n'y est gardée.

Les exemples de cette page sont fictifs : « Le Bar du Coin », « La
Médiathèque », « Armoire du bar ».

## Les mots du module

- un **lieu** : l'endroit où se tient un rendez-vous (un bar, une
  médiathèque, une école) ;
- un **rendez-vous régulier** : ce qui revient, avec son lieu, son horaire et
  sa règle — « chaque mardi », « le 1er jeudi du mois », « le dernier
  vendredi du mois » ;
- un **rendez-vous** : une date précise. Il a un type : **Soirée**,
  **Intervention** ou **Événement extérieur**.

Le rendez-vous régulier **propose** des dates ; chaque rendez-vous se
retouche ensuite à la main, sans toucher aux autres.

```mermaid
flowchart LR
    R["Rendez-vous régulier<br/>« chaque mardi, 20 h – 23 h »"] -->|"crée tout seul,<br/>3 mois à l'avance"| V["Rendez-vous<br/>mardi 1er, mardi 8, mardi 15…"]
    V --> D["Déplacer<br/>(date, heures, lieu)"]
    V --> A["Annuler<br/>(reste affiché, barré)"]
    A --> T["Rétablir"]
    P["Ajouter un rendez-vous<br/>(ponctuel)"] --> V
```

## Activer le module

Le module est **désactivé** tant que le bureau ne l'a pas activé : une
association sans rendez-vous ne voit rien changer. Le bureau peut tout
préparer avant de l'ouvrir au public.

1. Se connecter à l'administration, ouvrir **Fonctionnalités**.
2. Sur la ligne **Nos rendez-vous**, cocher **Visible par tous**.
3. **Enregistrer**.

Le lien **Nos rendez-vous** apparaît alors dans les menus. Voir
[Fonctionnalités](Fonctionnalites) pour les quatre états. Les écrans du
bureau, eux, restent toujours ouverts à l'administration.

## Préparer les rendez-vous (bureau)

Tout se fait depuis l'administration, tableau de bord, groupe
**Hors événement**, lien **Nos rendez-vous**. Seule l'administration peut
écrire ici.

### 1. Les lieux

1. Sur **Nos rendez-vous**, ouvrir **Lieux**.
2. Dans **Ajouter un lieu**, remplir **Nom du lieu**, éventuellement
   **Adresse (publiée, facultative)**, et choisir dans **Jeux rangés sur
   place (emplacement)** l'emplacement où sont rangés les jeux de ce lieu
   (voir [Module Rangement](Module-Rangement)), ou **Aucun**.
3. Appuyer sur **Ajouter le lieu**.

Le nom et l'adresse sont **publiés** sur la page des rendez-vous. Pour
corriger un lieu, modifier ses champs puis **Enregistrer**. **Archiver**
retire le lieu des menus : les rendez-vous qui le portent le gardent.
**Réactiver** le remet. Les flèches ▲ ▼ changent l'ordre de la liste.

### 2. Les rendez-vous réguliers

1. Sur **Nos rendez-vous**, appuyer sur **Créer un rendez-vous régulier**
   (le bouton apparaît dès qu'un lieu existe).
2. Remplir **Nom (publié)**, choisir le **Lieu**, le **Type**, l'**Heure de
   début** et l'**Heure de fin**. Une heure de fin plus tôt que le début veut
   dire le lendemain : une soirée de 21 h à 1 h reste la soirée du jour où
   elle commence.
3. Dans **Quand**, choisir **Chaque semaine** ou **Un jour du mois**, puis
   le **Jour de la semaine** et, pour un jour du mois, **Lequel dans le
   mois** : 1er, 2e, 3e, 4e ou dernier. (Le « 5e jeudi » n'existe pas tous
   les mois : utilisez **dernier**.)
4. Laisser cochée **Annoncer publiquement** pour que les rendez-vous
   paraissent sur la page publique.
5. Appuyer sur **Créer le rendez-vous régulier**.

Les rendez-vous des **trois prochains mois** sont créés aussitôt, puis au
fil des jours, sans rien faire.

**Modifier** un rendez-vous régulier (règle, horaire, lieu, type, annonce)
recrée ses rendez-vous à venir, **sauf ceux que vous avez déjà retouchés**.
Les rendez-vous passés et celui du jour ne bougent pas. **Archiver** retire
ses rendez-vous à venir (sauf les retouchés) et n'en crée plus ;
**Réactiver** les recrée.

### 3. Retoucher un rendez-vous

Dans la liste **Prochains rendez-vous**, appuyer sur **Gérer**.

- **Déplacer ou modifier** : changer la **Date**, les heures, le **Lieu**,
  le **Type** ou **Annoncer publiquement**, puis **Enregistrer**. Un
  rendez-vous déplacé ne revient jamais à sa date d'origine : si votre
  rendez-vous du 1er jeudi glisse au 2e jeudi ce mois-ci, rien ne
  réapparaît au 1er jeudi. La page publique dit « Déplacé : il était prévu
  le… ».
- **Annuler le rendez-vous** : écrire un **Motif** court si vous le voulez
  (il est publié — jamais le nom d'une personne), puis appuyer sur le
  bouton. Le rendez-vous reste affiché sur la page publique, barré, avec la
  mention **Annulé** et son motif, jusqu'à sa date : le public venu pour
  rien est le pire cas.
- **Rétablir le rendez-vous** : annule l'annulation.
- **Supprimer le rendez-vous** : cocher la case de confirmation, puis
  appuyer sur le bouton. Définitif, et proposé seulement pour un rendez-vous
  ajouté à la main, ou un rendez-vous à venir. Pour prévenir le public,
  annulez plutôt.

### 4. Ajouter un rendez-vous ponctuel

Une intervention dans une école, un événement d'une autre structure, une
soirée en plus :

1. Sur **Nos rendez-vous**, appuyer sur **Ajouter un rendez-vous**.
2. Remplir la **Date**, les heures, le **Lieu**, le **Type**, et si besoin
   un **Intitulé (publié, facultatif)**.
3. Cocher **Annoncer publiquement** seulement s'il doit paraître sur la page
   publique (une intervention en classe, en général, non).
4. Appuyer sur **Ajouter le rendez-vous**.

Les rendez-vous d'avant aujourd'hui restent consultables : **Rendez-vous
passés**. Chacun y dit combien de présents il a eus, ou **Pas encore
compté**.

## Compter qui vient (bureau)

On compte **des personnes, jamais des noms** : deux chiffres par
rendez-vous, **Présents** et **Dont première venue** (les personnes qui
viennent pour la première fois — une idée de la fidélité, sans rien savoir
de personne). Une première venue compte aussi comme présent.

Un rendez-vous jamais compté reste **Pas encore compté** : ce n'est pas
« 0 présent », et le bilan ne le prend jamais pour 0.

### Pendant le rendez-vous : le compteur

1. Ouvrir **Nos rendez-vous** sur le téléphone. Le rendez-vous en cours est
   tout en haut, sous **En ce moment**, avec son compteur.
2. À chaque arrivée, appuyer sur **+ 1 présent** ; pour quelqu'un qui vient
   pour la première fois, sur **+ 1 première venue** (il compte aussi comme
   présent).
3. Un appui de trop ? **− 1 présent** ou **− 1 première venue** défait le
   « + » de sa ligne.

Après chaque appui, la page revient au même endroit, et une phrase sous les
boutons redit le chiffre (« Un présent de plus. 7 présents, dont 2 premières
venues. »). Les boutons ne bougent pas : on peut compter les arrivées à la
suite, sans regarder. À plusieurs, sur plusieurs téléphones, chacun compte :
rien ne s'écrase.

Un rendez-vous paraît **En ce moment** d'**une heure avant** son début à
**trois heures après** sa fin. En dehors, son compteur reste sur sa fiche
(**Gérer**, bloc **Fréquentation**), à partir du jour du rendez-vous.

### Après le rendez-vous : saisir le total

Pour un groupe arrivé d'un coup, une soirée comptée sur papier, le
lendemain ou pour corriger :

1. Ouvrir le rendez-vous (**Gérer**, ou **Saisir le total** sous le
   compteur).
2. Dans **Saisir le total**, remplir **Présents** et **Dont première
   venue** (vide : aucune première venue).
3. Appuyer sur **Enregistrer**.

Le total **remplace** ce que le compteur avait atteint. Pour revenir à
« pas encore compté » (un comptage fait sur le mauvais rendez-vous), **vider
les deux champs** puis **Enregistrer**.

```mermaid
flowchart LR
    N["Pas encore compté"] -->|"+ 1 présent<br/>ou total saisi"| C["Compté<br/>7 présents, dont 2 premières venues"]
    C -->|"+ / − ou nouveau total"| C
    C -->|"les deux champs vidés"| N
```

## Les jeux d'un rendez-vous (bureau)

Chaque lieu a ses jeux sur place : sur l'écran **Lieux**, le lieu est relié à
un **emplacement de rangement** (par exemple « Armoire du bar »). Les jeux
d'un rendez-vous sont ceux de **ses emplacements** : celui du lieu, plus
ceux que vous ajoutez (une valise qu'on apporte ce soir-là).

```mermaid
flowchart LR
    L["Emplacement du lieu<br/>« Armoire du bar »"] --> J["Jeux disponibles<br/>au rendez-vous"]
    V["Emplacement ajouté<br/>« Valise 1 »"] --> J
    J --> S["Au scan :<br/>« Joué ce soir »"]
    J --> F["En fin de rendez-vous :<br/>la liste à cocher"]
    S --> B["Bilan des jeux"]
    F --> B
```

### Les jeux disponibles

Sur la fiche d'un rendez-vous (**Gérer**), bloc **Jeux disponibles** :

- l'emplacement du lieu est rappelé (« l'emplacement du lieu ») ; il se
  change sur l'écran **Lieux** et vaut alors pour tous les rendez-vous de ce
  lieu ;
- **Ajouter un emplacement** : choisir dans le menu, puis **Ajouter** ;
- **Retirer** enlève un emplacement ajouté (les jeux déjà notés restent).

### Pendant le rendez-vous : « Joué ce soir »

Connecté à l'administration, scannez une boîte avec le **Scanner** de
LudoteX. Pendant un rendez-vous en cours (d'une heure avant le début à trois
heures après la fin), l'écran du jeu propose **Joué ce soir** à la place des
boutons de prêt — **Joué aujourd'hui** pour un rendez-vous qui commence
avant 17 h.

1. Appuyer sur **Joué ce soir**.
2. Vous revenez au scanner, prêt pour la boîte suivante, avec la phrase
   « « Catan » noté comme joué ce soir. »
3. Une erreur ? **Annuler cette note**, juste sous la phrase.

Bon à savoir :

- scanner deux fois la même boîte ne la compte qu'une fois : on note
  **quels** jeux ont servi, pas le nombre de parties ;
- une boîte rangée ailleurs est notée quand même. La phrase ajoute « Ce jeu
  n'est pas rangé à ce lieu. » et propose **Le ranger à « Armoire du
  bar »** si elle doit y rester ;
- deux rendez-vous en même temps : un bouton par rendez-vous, choisissez le
  vôtre ;
- pour prêter quand même, **Prêt et retour** ouvre l'écran habituel ;
- avec l'appareil photo du téléphone, le QR ouvre la fiche du jeu : le même
  bouton **Joué ce soir** y est, en haut.

Un bénévole qui n'a que l'accès bénévole ne voit **rien** de tout cela : son
écran de prêt reste le même.

### En fin de rendez-vous : la liste à cocher

Sur la fiche du rendez-vous, bloc **Jeux joués** : les jeux de chaque
emplacement, une case par boîte, déjà cochée si elle a été notée au scan ;
puis les jeux **Notés hors de ses emplacements**.

1. Cocher les jeux qui ont servi, décocher une erreur.
2. **Enregistrer**. La phrase dit combien de jeux ont été ajoutés ou
   retirés.

La liste se remplit le jour même ou plus tard, pas avant le rendez-vous. Une
boîte retirée du catalogue n'y paraît plus ; ses notes passées restent.

## Le bilan de fréquentation (bureau)

Sur **Nos rendez-vous**, lien **Bilan de fréquentation** (aussi dans le
tableau de bord, groupe **Hors événement** : **Bilan des rendez-vous**). Il
est séparé des **Statistiques**, qui restent celles de l'événement.

1. Choisir la **Période** : un raccourci (**12 derniers mois**, **Année**
   en cours ou précédente, **Saison** de septembre à août), ou deux dates
   **Du** et **Au** puis **Afficher**.
2. Lire la **Synthèse** : les présents, les rendez-vous comptés, la moyenne
   par rendez-vous compté, les premières venues et leur part.
3. Plus bas : **Présents par mois** (la tendance, en graphique puis en
   tableau), **Par lieu**, **Par rendez-vous régulier** et **Par type**.

Ce qu'il faut savoir pour un dossier :

- seuls les rendez-vous **comptés** entrent dans les totaux et les
  moyennes. Ceux qui ne le sont pas encore sont listés en tête, avec
  **Compter** : complétez-les avant d'exporter ;
- les rendez-vous **annulés** sont à part, hors bilan ;
- un rendez-vous **déplacé** compte pour le lieu où il s'est réellement
  tenu, et pour son rendez-vous régulier.

**Télécharger le bilan (PDF)** donne une page à joindre à un dossier ;
**Tout en Excel** donne tous les tableaux et la liste des rendez-vous de la
période.

En bas du bilan, la section **Jeux** : **Les plus joués** (le nombre de
rendez-vous où chaque jeu a servi, et la dernière fois) et, par emplacement,
les jeux **Jamais joués** sur la période. Elle ne compte que les
rendez-vous où au moins un jeu a été noté : un rendez-vous où personne n'a
rien noté ne dit pas qu'aucun jeu n'a servi. L'Excel en porte deux feuilles,
**Jeux les plus joués** et **Jeux jamais joués** ; le PDF n'en parle pas.

Sur la fiche d'un jeu (administration, **Jeux**), le bloc **Prêts et
rendez-vous** met côte à côte ses prêts à l'événement et le nombre de
rendez-vous où il a été joué.

## Ce que voit le public

La page **Nos rendez-vous** (`/rendez-vous`) montre les rendez-vous à venir
**annoncés publiquement**, mois par mois : le type, le nom, la date et les
heures, le lieu et son adresse. Un rendez-vous non annoncé n'y paraît pas.

- **S'abonner à l'agenda** : ajoute tous les rendez-vous à l'agenda du
  téléphone ou de l'ordinateur, qui se met à jour tout seul. Un rendez-vous
  déplacé change de date ; un rendez-vous annulé y est retiré ou marqué
  annulé, selon l'agenda.
- **Ajouter à mon agenda**, sous chaque rendez-vous : ajoute celui-là seul.

Le public ne voit **aucun chiffre de fréquentation**, ni les jeux joués, ni
sur la page ni dans l'agenda.

## Si ça ne marche pas

- **« Module indisponible » sur la page publique** : le module est
  désactivé. L'activer dans **Fonctionnalités** (voir plus haut).
- **Le bouton « Créer un rendez-vous régulier » n'apparaît pas** : aucun
  lieu n'est encore créé, ou tous sont archivés. Ouvrir **Lieux** et en
  ajouter un.
- **« Rien n'a été enregistré : corrigez les champs signalés. »** : une date
  ou une heure illisible, ou un lieu archivé entre-temps. La phrase sous le
  champ dit quoi corriger ; ce que vous aviez tapé est resté dans le
  formulaire.
- **Un rendez-vous n'apparaît pas sur la page publique** : vérifier qu'il est
  coché **Annoncer publiquement**, et qu'il n'est pas passé.
- **On me redemande le mot de passe en pleine soirée** : la connexion à
  l'administration dure 8 heures et se perd quand le serveur redémarre.
  Après le mot de passe, vous revenez sur la page que vous aviez ouverte.
- **Un rendez-vous supprimé par erreur** : il n'y a pas de corbeille. Le
  recréer avec **Ajouter un rendez-vous**. S'il était compté, son total part
  avec lui (la confirmation le dit) : le ressaisir dans **Saisir le total**.
- **Le rendez-vous de ce soir n'apparaît pas sous « En ce moment »** : il
  n'y paraît qu'à partir d'une heure avant son début, et pas s'il est
  annulé. Vérifiez sa date et ses heures (**Gérer**) ; vous pouvez aussi
  compter depuis sa fiche, bloc **Fréquentation**.
- **« Le compteur s'ouvre le jour du rendez-vous »** : le rendez-vous est à
  venir. Si sa date est fausse, corrigez-la dans **Déplacer ou modifier**.
- **Un chiffre est faux** : **− 1 présent** ou **− 1 première venue**
  défait un appui ; pour tout reprendre, **Saisir le total** (le total
  remplace le compteur). « Rien à retirer » veut dire que le chiffre est déjà
  à 0.
- **« Les premières venues font partie des présents »** : il y a plus de
  premières venues que de présents. Corrigez l'un des deux nombres ; ce que
  vous aviez tapé est resté dans le formulaire.
- **Un rendez-vous annulé a eu lieu finalement** : sur sa fiche, bloc
  **Fréquentation**, appuyer sur **Rétablir le rendez-vous**, puis compter.
  Tant qu'il est annulé, il n'entre pas dans le bilan.
- **Le bilan annonce des rendez-vous « pas encore comptés »** : ouvrez-les
  avec **Compter** et saisissez leur total. Un rendez-vous où personne n'est
  venu se saisit **0**, pas en laissant vide.
- **Le bouton « Joué ce soir » n'apparaît pas** : il faut être connecté à
  l'administration **sur ce téléphone**, et qu'un rendez-vous soit en cours
  (d'une heure avant son début à trois heures après sa fin, et pas annulé).
  Vérifiez la date et les heures du rendez-vous (**Gérer**). Après coup,
  cochez le jeu dans la liste **Jeux joués** de sa fiche.
- **Un jeu manque à la liste à cocher** : il n'est rangé dans aucun
  emplacement du rendez-vous. Ajoutez son emplacement dans **Jeux
  disponibles**, ou scannez la boîte pendant le rendez-vous puis **Le ranger
  à …**. Une boîte retirée du catalogue n'y paraît plus.
- **Le scan range la boîte au lieu de la noter** : le mode rangement est
  actif sur ce téléphone (bandeau bleu en haut). Appuyer sur **Quitter**,
  puis scanner de nouveau.
- **« Ce rendez-vous n'a pas encore eu lieu : la liste s'ouvre le jour
  même. »** : le rendez-vous est à venir. Si sa date est fausse, corrigez-la
  dans **Déplacer ou modifier**.

## Voir aussi

- [Guide administrateur](Guide-Admin)
- [Fonctionnalités](Fonctionnalites)
- [Module Rangement](Module-Rangement) — les emplacements reliés aux lieux,
  et le mode rangement pendant un rendez-vous.
- [RGPD](Rgpd)
