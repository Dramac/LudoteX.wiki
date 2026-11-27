# Module Rendez-vous

En dehors de l'événement, beaucoup d'associations se retrouvent
régulièrement pour jouer : une soirée chaque mardi dans un bar, un rendez-vous
le premier jeudi du mois à la médiathèque, une intervention dans une école.
Ce module permet au bureau de **préparer et d'annoncer** ces rendez-vous, et
au public de les retrouver sur la page **Nos rendez-vous**, ou dans son
propre agenda.

**Aucun jeu n'y est prêté** : les jeux rangés sur place sont joués sur place.
**Aucune donnée personnelle** n'y est gardée.

Les exemples de cette page sont fictifs : « Le Bar du Coin », « La
Médiathèque ».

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
passés**.

## Ce que voit le public

La page **Nos rendez-vous** (`/rendez-vous`) montre les rendez-vous à venir
**annoncés publiquement**, mois par mois : le type, le nom, la date et les
heures, le lieu et son adresse. Un rendez-vous non annoncé n'y paraît pas.

- **S'abonner à l'agenda** : ajoute tous les rendez-vous à l'agenda du
  téléphone ou de l'ordinateur, qui se met à jour tout seul. Un rendez-vous
  déplacé change de date ; un rendez-vous annulé y est retiré ou marqué
  annulé, selon l'agenda.
- **Ajouter à mon agenda**, sous chaque rendez-vous : ajoute celui-là seul.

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
  recréer avec **Ajouter un rendez-vous**.

## Voir aussi

- [Guide administrateur](Guide-Admin)
- [Fonctionnalités](Fonctionnalites)
- [Module Rangement](Module-Rangement) — les emplacements reliés aux lieux.
- [RGPD](Rgpd)
