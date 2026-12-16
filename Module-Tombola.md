# Module Tombola

Pendant l'événement, la tombola tire des numéros gagnants au fil de la
journée, et les visiteurs viennent chercher leur lot quand ils le peuvent. Ce
module tient la liste des **numéros gagnants en attente**, retire un numéro
quand son lot est remis, et garde l'heure de chaque tirage et de chaque
remise.

Les numéros en attente s'affichent pour le public sur **l'écran de salle**,
sur la **page de la tombola** et sur la **page d'accueil** (voir « Ce que voit
le public »). Ils en disparaissent dès que le lot est remis.

**Aucune donnée personnelle.** La tombola ne garde que des numéros et des
heures. On n'y note jamais le nom d'un gagnant, ni ce qu'il a gagné : il
n'existe aucun champ pour le faire. Voir [RGPD](Rgpd).

## Activer le module

*Réservé à l'administrateur.*

La tombola est **désactivée** tant que l'administrateur ne l'a pas activée :
une association sans tombola ne voit rien changer.

1. Se connecter à l'administration, ouvrir **Fonctionnalités**.
2. Sur la ligne **Tombola**, cocher **Visible par tous** — ou
   **Bénévoles uniquement** pour essayer d'abord la saisie entre bénévoles.
3. **Enregistrer**.

L'entrée **Tombola** apparaît alors dans le menu des bénévoles (elle mène à la
saisie des tirages) ; dans l'administration, elle figure toujours dans le
thème « L'événement », même module désactivé ; en **Visible par tous**, le public la trouve aussi dans
son menu, groupe **L'événement** (elle mène à la page publique). Ce que le
public voit dépend de l'état choisi :

| État | Écran de salle | Page de la tombola | Page d'accueil |
|---|---|---|---|
| **Visible par tous** | oui | oui | oui |
| **Accessible, lien masqué** | oui | oui, pour qui connaît l'adresse | bénévoles seulement |
| **Bénévoles uniquement** | oui | bénévoles seulement | bénévoles seulement |
| **Désactivé** | non | « Module indisponible » | non |

L'écran de salle montre les numéros dans tous les états sauf **Désactivé** :
c'est un écran projeté, pas un lien de menu. Voir
[Fonctionnalités](Fonctionnalites) pour les quatre états.

## La page Tombola

Elle s'ouvre par l'entrée **Tombola** du menu, sur un téléphone activé comme
bénévole (voir [Guide bénévole](Guide-Benevole)), ou par l'entrée **Tombola**
de l'administration (thème « L'événement ») : un administrateur connecté y
retrouve en plus le lien **← Administration** en haut de page. Le lien **Voir la page
publique**, sous le titre, montre ce que voient les visiteurs. De haut en
bas :

![Gestion de la tombola sur téléphone : remise des lots et saisie d'un tirage](images/module-tombola-gestion.png)

1. **Remettre un lot** : le champ **Numéro présenté** et le bouton
   **Lot remis**, le geste qu'on répète toute la journée ;
2. **Numéros en attente** : les numéros tirés dont le lot n'a pas encore été
   remis, groupés par tirage (« Tirage de 15h02 »), le plus récent en haut ;
3. **Saisir un tirage** : les numéros tirés à la main ;
4. **Tirage par l'application** : le secours, si le tirage à la main est
   impossible.

Tous les bénévoles peuvent saisir un tirage et remettre un lot.

## Saisir un tirage

### Le cas normal : les numéros tirés à la main

1. Dans **Saisir un tirage**, taper chaque numéro tiré dans **Numéro 1**,
   **Numéro 2**… Remplir de 1 à 5 champs ; les autres restent vides.
2. Appuyer sur **Afficher les numéros**.

Les numéros apparaissent en grand en haut de la page, puis dans **Numéros en
attente**. Un numéro de 1 à 9999 est accepté ; « 0045 » est lu 45.

Chaque numéro est vérifié **seul** : si l'un d'eux pose problème, les autres
sont quand même affichés, et le message dit lequel a été écarté et pourquoi :

- « ce n'est pas un numéro entre 1 et 9999 » ;
- « tapé deux fois dans ce tirage » ;
- « déjà sorti pendant cette tombola » — c'est forcément une faute de
  frappe : un numéro ne sort qu'une fois.

Si **aucun** numéro n'est valable, rien n'est affiché et votre saisie reste
dans les champs : la corriger, puis appuyer de nouveau sur **Afficher les
numéros**.

### Depuis la page « Annonce en salle »

Au stand, c'est souvent la même personne qui pose les annonces de l'écran de
salle et qui saisit les numéros tirés. La page **Annonce en salle** a donc,
sous les annonces, un bloc **Tombola** qui permet de saisir un tirage sans
changer de page :

1. Faire défiler jusqu'au bloc **Tombola**.
2. Taper les numéros tirés dans **Numéro 1**, **Numéro 2**… (de 1 à 5).
3. Appuyer sur **Afficher les numéros**.

La page revient d'elle-même à la hauteur du bloc : le message, juste sous le
titre **Tombola**, montre les numéros affichés en grand et, s'il y en a, les
numéros écartés avec leur raison, exactement comme sur la page Tombola.
Dessous, **En attente en salle** rappelle les numéros encore affichés,
groupés par tirage, **sans aucun bouton**.

Ce bloc ne sert **qu'à saisir un tirage à la main**. Pour **remettre un
lot**, **annuler une remise**, signaler une **erreur de saisie** ou faire un
**tirage par l'application**, appuyer sur **Gérer la tombola** : ces gestes
restent sur la page Tombola.

Le bloc n'apparaît que si le module Tombola est activé. Il ne dépend pas de
l'autorisation des annonces : même quand le bureau n'a pas ouvert les
annonces aux bénévoles, la page **Annonce en salle** montre le bloc Tombola
sous son explication. Mais l'entrée **Annonce en salle** du menu, elle,
n'apparaît que si les annonces sont ouvertes : sans elle, passer par
l'entrée **Tombola** du menu, qui fait tout.

### En secours : le tirage par l'application

Si le tirage à la main est impossible (urne oubliée, par exemple),
l'application peut tirer elle-même.

1. Dans **Tirage par l'application**, vérifier le **Plus grand numéro vendu**
   (il reste rempli d'un tirage à l'autre).
2. Appuyer sur **Tirer 5 numéros**.

L'application tire 5 numéros au hasard parmi ceux de 1 à ce maximum **qui ne
sont pas encore sortis**. Ils sont **enregistrés et affichés tout de suite**.

> **Un tirage ne se refait pas.** Il n'existe aucun bouton pour reprendre un
> tirage : pouvoir le refaire, ce serait pouvoir choisir les gagnants.
> Vérifier le plus grand numéro vendu **avant** d'appuyer.

S'il reste moins de 5 numéros possibles, l'application tire ceux qui
restent et le dit. S'il n'en reste aucun, rien n'est tiré.

## Remettre un lot

Un visiteur présente son billet :

1. Taper son numéro dans **Numéro présenté**.
2. Appuyer sur **Lot remis**.

Le message « Lot remis : numéro 45. » le confirme, et le numéro quitte la
liste des numéros en attente.

On peut aussi appuyer sur le bouton **Lot remis** placé à côté du numéro,
dans **Numéros en attente**.

### Annuler une remise

Une remise faite par erreur (mauvais numéro, visiteur qui n'avait pas le bon
billet) s'annule **pendant une minute** : appuyer sur **Annuler**, sous le
message « Lot remis ». Le numéro revient dans les numéros en attente. Passé
une minute, le bouton disparaît.

## Corriger une erreur de saisie

Un numéro mal tapé dans un tirage se retire **sans compter comme un lot
remis**, puis se remplace par le bon, **dans le même tirage** :

1. Appuyer sur **Erreur de saisie** sous le numéro mal tapé (87 au lieu de
   78, par exemple). Le bouton reste proposé **5 minutes** après le tirage,
   le temps de relire.
2. Le message « Numéro 87 retiré : erreur de saisie. » propose un champ
   **Numéro correct** : y taper le bon numéro.
3. Appuyer sur **Remplacer**.

Le message « Numéro 78 affiché à la place du 87, dans le même tirage. » le
confirme. Sur l'écran de salle, le tirage reste un seul tirage, à son heure.
Le remplacement est possible **pendant 5 minutes après le retrait**. Si vous
ne tapez rien, le numéro reste simplement retiré.

Passé ces délais, les boutons disparaissent : un numéro affiché depuis
longtemps est un vrai gagnant, et on ne doit pas pouvoir le faire
disparaître sans trace. Un numéro oublié se saisit alors comme un nouveau
tirage, dans **Saisir un tirage**.

## Ce que voit le public

### Sur l'écran de salle

Tant qu'il reste des numéros à retirer, un panneau **Tombola** occupe le
milieu de l'écran, au-dessus des derniers gagnants. Il montre **un tirage à la fois**
(« tirage de 15h02 ») avec ses numéros en très grand, et passe au suivant
toutes les douze secondes ; un repère « 2/3 » dit combien il y en a. Moins il
reste de numéros dans un tirage, plus ils sont grands.

- Un **nouveau tirage** s'affiche **tout de suite**, marqué **Nouveau**
  pendant 5 minutes.
- Un tirage dont tous les lots sont remis disparaît.
- Sans numéro en attente, le panneau n'apparaît pas : les gagnants des tournois,
  s'il y en a, prennent toute la colonne.

Le bureau peut retirer ce panneau de l'écran, sans toucher au reste de la
tombola : case **Panneau Tombola** dans **Écran de salle**, réglage
**Panneaux affichés** (voir
[Module Écran de salle](Module-Ecran-Salle)).

### Sur la page de la tombola

![Page publique de la tombola, avec les numéros tirés](images/module-tombola-page-publique.png)

Une page à elle, lisible sur téléphone : tous les tirages en attente, le plus
récent en haut, avec la phrase « Votre numéro est affiché ? Présentez votre
ticket aux bénévoles pour retirer votre lot. ». La page ne se recharge pas
seule : le lien **Actualiser** et l'heure de mise à jour (« Mis à jour à
15h12 ») le permettent. Sans numéro en attente, elle dit « Aucun numéro en
attente pour le moment. ».

### Sur la page d'accueil

Le bloc **Tombola — numéros à retirer** se place sous la présentation de
l'événement, avec **tous** les numéros en attente groupés par tirage et le
lien **Voir la page de la tombola**. Il n'apparaît que s'il y a des numéros
en attente, et seulement si le module est **Visible par tous** (voir le
tableau de « Activer le module »).

## Les statistiques

La page **Statistiques** a une section **Tombola** dès qu'un tirage a eu lieu
dans la période choisie : numéros tirés, lots remis, numéros encore affichés,
non réclamés, **délai médian de remise**, erreurs de saisie ; puis un tableau
**Par tirage** et un tableau **Par mode de tirage**. Voir
[Module Statistiques](Module-Statistiques).

Le **délai médian** est le temps entre l'affichage d'un numéro et la remise
de son lot : la moitié des gagnants est venue plus vite, l'autre moitié plus
tard. Il ne compte que les lots **remis** : un numéro non réclamé à la
clôture n'y entre pas. Une erreur de saisie n'entre dans aucun chiffre.

## La vie d'un numéro

```mermaid
stateDiagram-v2
    [*] --> Attente : tirage
    Attente --> Remis : Lot remis
    Remis --> Attente : Annuler (moins d'une minute)
    Attente --> Retire : Erreur de saisie (moins de 5 minutes)
    Retire --> Attente : Remplacer (le bon numéro, même tirage)
    Attente --> NonReclame : clôture de fin d'événement
    Remis --> [*]
    Retire --> [*]
    NonReclame --> [*]
```

## À la fin de l'événement

La **clôture de fin d'événement** (bouton **Clôturer tous les prêts…** du
tableau de bord, puis sa page de confirmation) **termine aussi la tombola** : les numéros
encore en attente passent en « non réclamés », et le message de clôture dit
combien. La tombola se termine même si le module a été désactivé entre-temps.

L'année suivante, le **premier tirage ouvre une nouvelle tombola** : les
numéros de l'an passé peuvent ressortir, et l'historique garde les deux
années séparées. Voir [Avant, pendant, après](Avant-pendant-apres).

## Si ça ne marche pas

- **Pas d'entrée « Tombola » dans le menu** : le module est désactivé (voir
  « Activer le module »), ou votre téléphone n'est pas activé comme bénévole
  (voir [Guide bénévole](Guide-Benevole)).
- **La page affiche « Module indisponible »** : l'administrateur a
  désactivé la tombola. Connecté en administrateur, la page propose le lien
  **Fonctionnalités** pour la réactiver (voir « Activer le module »).
- **Pas de bloc « Tombola » sur la page Annonce en salle** : le module
  Tombola est désactivé. Le bloc revient dès que l'administrateur le réactive (voir
  « Activer le module »).
- **Un numéro tapé dans le bloc « Tombola » est « écarté »** : le message
  dit pourquoi (pas un numéro entre 1 et 9999, tapé deux fois, déjà sorti).
  Les autres numéros sont affichés quand même. Si aucun n'est valable, votre
  saisie reste dans les cases : la corriger, puis appuyer de nouveau sur
  **Afficher les numéros**.
- **« Le numéro 45 n'a pas été tiré. »** : vérifier le billet du visiteur.
  Si le numéro a bien été tiré, il n'a pas été saisi : le saisir dans
  **Saisir un tirage**, puis remettre le lot.
- **« Le lot du numéro 45 a déjà été remis à 15h12. »** : quelqu'un l'a déjà
  remis, ou vous avez appuyé deux fois. Rien n'a changé. Si la remise date
  de moins d'une minute et était une erreur, **Annuler** est proposé.
- **« Le numéro 45 a été retiré : erreur de saisie. »** : ce numéro avait
  été mal tapé et retiré. Si c'est bien un gagnant, le saisir de nouveau.
- **« Tapez un numéro entre 1 et 9999. »** : le champ est vide ou contient
  autre chose qu'un numéro. Votre saisie est restée dans le champ.
- **« La remise du numéro 45 date de plus d'une minute : elle ne peut plus
  être annulée. »** : le lot est considéré comme remis. Si c'est vraiment
  une erreur, le signaler au bureau.
- **Le bouton « Erreur de saisie » a disparu** : le tirage date de plus de
  5 minutes. Le numéro reste affiché jusqu'à la remise du lot ou la clôture.
- **Le champ « Numéro correct » a disparu** (page rechargée, téléphone mis
  en veille) : le numéro mal tapé reste retiré. Saisir le bon numéro dans
  **Saisir un tirage** : il sera affiché, comme un tirage à part.
- **« Le numéro 5 est déjà sorti pendant cette tombola : il ne peut pas
  remplacer le 87. »** : vérifier le numéro sur l'urne ; le champ **Numéro
  correct** reste proposé pour le retaper.
- **« Le numéro 87 a été retiré il y a plus de 5 minutes »** : le
  remplacement n'est plus possible. Saisir le bon numéro dans **Saisir un
  tirage**.
- **« Le formulaire est parti deux fois : un seul remplacement a été
  enregistré. »** : vous avez appuyé deux fois ; un seul numéro a été
  ajouté.
- **Le panneau Tombola n'apparaît pas sur l'écran de salle** : il n'y a
  aucun numéro en attente, ou la case **Panneau Tombola** est décochée dans
  **Écran de salle** (réglage **Panneaux affichés**), ou le module est **Désactivé**. L'écran se met à jour
  tout seul en moins de 10 secondes.
- **Les numéros ne sont pas sur la page d'accueil** : le module est réglé
  sur **Accessible, lien masqué** ou **Bénévoles uniquement**. Dans ces
  états, l'accueil ne montre pas la tombola aux visiteurs ; la page de la
  tombola, elle, répond en état **Accessible, lien masqué**. Choisir
  **Visible par tous** pour l'afficher sur l'accueil.
- **Un visiteur ne voit pas encore le dernier tirage sur la page de la
  tombola** : la page ne se recharge pas seule ; appuyer sur **Actualiser**.
- **« Le formulaire est parti deux fois : un seul tirage a été
  enregistré. »** : vous avez appuyé deux fois, ou le réseau a renvoyé
  l'envoi. Un seul tirage compte ; les numéros affichés sont les bons.
- **« Tous les numéros de 1 à 120 sont déjà sortis »** : le plus grand
  numéro vendu est peut-être trop bas. Le corriger, puis appuyer de nouveau
  sur **Tirer 5 numéros**.

## Voir aussi

- [Guide bénévole](Guide-Benevole) — activer son téléphone.
- [Fonctionnalités](Fonctionnalites) — activer ou désactiver le module.
- [Module Écran de salle](Module-Ecran-Salle) — le panneau Tombola, et la
  page Annonce en salle.
- [Module Statistiques](Module-Statistiques) — la section Tombola et les
  exports.
- [Journal d'activité](Journal-Activite) — ce qui est enregistré pour
  chaque tirage et chaque remise.
- [RGPD](Rgpd) — pourquoi la tombola ne garde aucune donnée personnelle.
