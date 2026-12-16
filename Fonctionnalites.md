# Fonctionnalités (visibilité des modules)

En plus du système d'accès décrit dans [Accès et jeton](Acces-et-Token),
l'application permet de régler, module par module, **qui peut voir et
utiliser** chaque grande fonctionnalité : Tournois, Programme, Statistiques,
Planning bénévole, Écran de salle, À propos, Carnet de maintenance, Tombola
et Nos rendez-vous.

C'est utile par exemple pour masquer le module Tournois en dehors des
périodes d'événement, ou pour cacher le lien vers l'écran de salle du menu
public tout en le laissant fonctionner sur le projecteur.

Ce réglage se trouve dans `/admin` → « Fonctionnalités ».

## Les quatre états possibles

Chaque module peut être réglé indépendamment sur l'un de ces quatre états :

### Visible par tous
Le module apparaît dans les menus et son adresse fonctionne pour tout le
monde. C'est le réglage par défaut.

> **Une exception : le carnet de maintenance.** Cet état ne lui est pas
> proposé — un tiret s'affiche à la place du bouton. La liste nomme des boîtes
> abîmées et contient le texte libre saisi au comptoir : elle n'a pas à être
> lisible par le public. Son réglage par défaut est donc
> **Bénévoles uniquement**.

> **La tombola part désactivée.** Une association sans tombola ne doit rien
> voir changer : tant que l'administrateur ne l'a pas activée, son réglage est
> **Désactivé**. Pour l'utiliser, choisir **Visible par tous** — voir
> [Module Tombola](Module-Tombola) et le tableau plus bas.

> **Nos rendez-vous part désactivé**, comme la tombola : une association
> sans rendez-vous hors événement ne voit rien changer. Le bureau prépare ses
> lieux et ses rendez-vous, puis l'administrateur choisit **Visible par tous** — voir
> [Module Rendez-vous](Module-Rendez-vous). Ce réglage ne concerne que la
> page publique : les écrans du bureau restent ouverts à l'administration.

> **Les statistiques partent réservées aux bénévoles.** Elles servent
> d'abord au bilan du bureau : leur réglage de départ est **Bénévoles
> uniquement**. Comme elles ne contiennent aucune donnée personnelle,
> **Visible par tous** reste proposé, pour qui veut les montrer au public —
> voir [Module Statistiques](Module-Statistiques).

### Bénévoles uniquement
Le module n'apparaît dans les menus, et ne fonctionne, que pour les
appareils reconnus comme bénévoles (jeton activé) ou pour un administrateur
connecté. Un visiteur qui tenterait de taper l'adresse directement se
verrait refuser l'accès.

*Exemple d'usage* : réserver le module Planning bénévole aux seuls
bénévoles, puisque le grand public n'a rien à y faire.

### Accessible, lien masqué
L'adresse du module continue de fonctionner pour tout le monde (aucun accès
n'est bloqué), mais **le lien n'apparaît dans aucun menu**. C'est l'état
pensé pour l'écran de salle : on ouvre l'adresse directement sur
l'ordinateur relié au projecteur, sans que ce lien n'encombre la navigation
des visiteurs ordinaires, qui n'ont pas d'intérêt à cliquer dessus depuis
leur téléphone.

### Désactivé
Le module est complètement coupé : son adresse affiche une page
« module indisponible » plutôt que son contenu normal, et aucun lien
n'apparaît nulle part.

*Exemple d'usage* : désactiver entièrement le module Tournois plusieurs
mois avant le prochain événement, le temps qu'il soit reconfiguré pour
la nouvelle édition.

## Comment régler l'état d'un module

![Écran Fonctionnalités : un module par ligne, ses quatre états en cases à libellé, l'état choisi encadré](images/fonctionnalites-quatre-etats.png)

1. Se connecter à `/admin` avec le mot de passe administrateur.
2. Ouvrir « Fonctionnalités ».
3. Pour chaque module (Tournois, Programme, Statistiques, Planning bénévoles,
   Écran de salle, À propos, Carnet de maintenance, Tombola, Nos rendez-vous),
   toucher l'un des quatre états : toute la case est cliquable, l'état
   choisi est encadré. Sur ordinateur, un module par ligne, ses états
   alignés en colonnes ; sur téléphone, une carte par module, ses états
   l'un sous l'autre.
4. Toucher **Enregistrer**, en bas de la page.

Le changement est immédiat pour tous les visiteurs. Le message
« Réglages enregistrés. » le confirme ; « Aucun réglage n'a changé : rien
n'a été modifié. » veut dire qu'aucun état n'avait été changé.

## Modules concernés par ce réglage

| Module | Réglable ? |
|---|---|
| Catalogue et prêt (`/catalogue`, `/pret`, `/scanner`) | Non — toujours actif, c'est le cœur de l'application |
| [Tournois](Module-Tournois) | Oui |
| [Programme](Module-Programme) | Oui |
| [Statistiques](Module-Statistiques) | Oui — bénévoles uniquement au départ |
| [Planning bénévole](Module-Planning) | Oui |
| [Écran de salle](Module-Ecran-Salle) | Oui |
| À propos | Oui — son seul lien est au pied de page |
| Carnet de maintenance (`/maintenance`) | Oui, sauf « Visible par tous » |
| [Tombola](Module-Tombola) | Oui — désactivée au départ |
| [Nos rendez-vous](Module-Rendez-vous) | Oui — désactivé au départ |

### La grille par lieu, partagée par Tournois et Programme

La [grille par lieu](Module-Programme) (`/grille`) sert les deux modules. Elle
répond si l'un des deux au moins est ouvert au visiteur, et un module
**désactivé**, ou réservé aux bénévoles pour un visiteur, n'y montre rien. Un
module en **Accessible, lien masqué** n'y apparaît aux visiteurs que si l'autre
n'est pas **Visible par tous**. La page **Programme** montre les tournois
seulement s'ils sont visibles de ce visiteur.

L'entrée **Programme** du menu mène à cette grille, et suit la même règle :
elle apparaît si le module **Programme** ou le module **Tournois** est visible
(avec **Programme** désactivé et **Tournois** visible, elle ouvre une grille
des seuls tournois). En tête de la grille, le lien **Programme en liste** mène
à la page **Programme du week-end**, si le module **Programme** est visible.
Quand un module de la barre du bas disparaît, sa case s'en va et les autres
s'élargissent ; rien ne la remplace.

### Ce que le menu du public montre entre deux éditions

Pour le public, le menu ne dépend pas seulement de l'état des modules, mais
aussi de ce qui est prévu :

- **Programme** n'apparaît que s'il reste au programme de l'édition une
  animation publiée ou un tournoi annoncé qui n'est pas encore fini. Une fois
  la dernière séance passée, ou sans date d'événement réglée, l'entrée quitte
  le menu du public. Les pages restent ouvertes à qui en a l'adresse.
- **Rendez-vous** est dans la barre du bas dès que le module **Nos
  rendez-vous** est **Visible par tous**, qu'un rendez-vous soit annoncé ou
  non ; sur ordinateur, il est dans le menu du haut sous son nom complet,
  **Nos rendez-vous**, en dernier avant **Plus**.

Barre du bas du public, les autres modules visibles par tous :

| Séance à venir | Module Nos rendez-vous visible par tous | Barre du bas |
| --- | --- | --- |
| oui | oui | **Catalogue**, **Programme**, **Rendez-vous**, **Plus** |
| oui | non | **Catalogue**, **Programme**, **Plus** |
| non | oui | **Catalogue**, **Rendez-vous**, **Plus** |
| non | non | **Catalogue**, **Plus** |

Quand **Plus** ne contiendrait qu'une seule entrée (par exemple **Aide**, si
l'administrateur n'a gardé que les rendez-vous), cette entrée prend directement sa
place, en bas de l'écran comme dans le menu du haut.

Pour les bénévoles, la même règle joue sur leur troisième case : tant
qu'une séance est à venir, c'est **Programme** ; une fois la dernière séance
passée (ou sans date d'événement réglée), c'est **Rendez-vous**, si le module
**Nos rendez-vous** est visible. **Programme** ne quitte pas leur menu pour
autant : il passe dans **Plus**, thème **L'événement**, pour préparer
l'édition suivante ; il ouvre lui aussi la grille par lieu.

Le [palmarès](Module-Tournois) (`/palmares`) suit l'état du module **Tournois** seul. Les
gagnants projetés sur l'[écran de salle](Module-Ecran-Salle) aussi : en **Bénévoles
uniquement** ou **Désactivé**, aucun nom n'y figure.

La proposition de [sortir les boîtes](Module-Tournois#sortir-les-boîtes-avant-la-séance)
au scanner suit le module de la séance : un tournoi quand **Tournois** n'est pas
**Désactivé**, une animation quand **Programme** ne l'est pas.

### Ce que chaque état montre de la tombola

Les numéros gagnants s'affichent à trois endroits, qui ne suivent pas tous
la même règle : l'écran de salle est un écran projeté, pas un lien de menu.

| État de la Tombola | Écran de salle | Page de la tombola | Page d'accueil | Statistiques |
|---|---|---|---|---|
| **Visible par tous** | oui | oui | oui | oui |
| **Accessible, lien masqué** | oui | oui, pour qui connaît l'adresse | bénévoles seulement | bénévoles seulement |
| **Bénévoles uniquement** | oui | bénévoles seulement | bénévoles seulement | bénévoles seulement |
| **Désactivé** | non | « Module indisponible » | non | non |

En **Accessible, lien masqué**, la page de la tombola répond, mais l'accueil
ne la montre pas aux visiteurs : c'est le sens de « lien masqué ».

Le [journal d'activité](Journal-Activite) n'apparaît pas dans cette liste :
ce n'est pas un module public que l'on montre ou cache, mais un outil
d'administration toujours disponible depuis `/admin`.

## Si ça ne marche pas

- **« Aucun réglage n'a changé : rien n'a été modifié. »** : aucun état
  n'était différent de celui déjà enregistré. Toucher la case voulue sur la
  ligne du module, puis **Enregistrer**.
- **Un visiteur ne voit plus une rubrique** : relire son état dans la liste.
  « Bénévoles uniquement » la cache aux visiteurs, « Accessible, lien
  masqué » retire seulement son lien des menus, « Désactivé » la coupe
  entièrement. Repasser sur « Visible par tous », **Enregistrer** : rien
  n'a été perdu entre-temps.
- **« Visible par tous : impossible » pour le carnet de maintenance** :
  c'est voulu, ce carnet reste réservé aux bénévoles (son réglage normal est
  « Bénévoles uniquement »).
- **Après une mise à jour, les statistiques sont toujours « Visible par
  tous »** : leur nouveau réglage de départ, « Bénévoles uniquement », ne
  s'applique que si cette page n'a jamais été enregistrée. Une fois
  enregistrée, elle garde le réglage de chaque module, statistiques
  comprises. Cocher **Bénévoles uniquement** sur la ligne **Statistiques**,
  puis **Enregistrer**.
- **Une rubrique reste visible alors qu'elle est réglée « Bénévoles
  uniquement »** : la personne qui regarde a peut-être activé l'accès
  bénévole sur son téléphone — c'est alors normal qu'elle la voie.

## Voir aussi

- [Accès et jeton](Acces-et-Token) — l'autre grand système de
  permissions de l'application, à ne pas confondre avec celui-ci : le
  jeton distingue *visiteur* et *bénévole* de façon globale, tandis que
  cette page de réglages ajuste la visibilité *module par module*.
- [Journal d'activité](Journal-Activite) — pour savoir qui a changé quoi,
  et quand.
