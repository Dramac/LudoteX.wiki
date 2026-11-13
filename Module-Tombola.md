# Module Tombola

Pendant l'événement, la tombola tire des numéros gagnants au fil de la
journée, et les visiteurs viennent chercher leur lot quand ils le peuvent. Ce
module tient la liste des **numéros gagnants en attente**, retire un numéro
quand son lot est remis, et garde l'heure de chaque tirage et de chaque
remise.

> **Pour l'instant, les numéros ne s'affichent que sur la page des
> bénévoles.** Leur affichage pour le public (écran de salle, page d'accueil)
> est prévu dans une prochaine version. En attendant, annoncez les numéros
> comme d'habitude : de vive voix, ou sur un panneau.

**Aucune donnée personnelle.** La tombola ne garde que des numéros et des
heures. On n'y note jamais le nom d'un gagnant, ni ce qu'il a gagné : il
n'existe aucun champ pour le faire. Voir [RGPD](Rgpd).

## Activer le module

La tombola est **désactivée** tant que le bureau ne l'a pas activée : une
association sans tombola ne voit rien changer.

1. Se connecter à l'administration, ouvrir **Fonctionnalités**.
2. Sur la ligne **Tombola**, cocher **Bénévoles uniquement**.
3. **Enregistrer**.

L'entrée **Tombola** apparaît alors dans le menu des bénévoles. Voir
[Fonctionnalités](Fonctionnalites) pour les quatre états possibles.

## La page Tombola

Elle s'ouvre par l'entrée **Tombola** du menu, sur un téléphone activé comme
bénévole (voir [Guide bénévole](Guide-Benevole)). De haut en bas :

1. **Remettre un lot** : le champ **Numéro présenté** et le bouton
   **Lot remis**, le geste qu'on répète toute la journée ;
2. **Numéros en attente** : les numéros tirés dont le lot n'a pas encore été
   remis, groupés par tirage (« Tirage de 15:02 »), le plus récent en haut ;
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
remis** : appuyer sur **Erreur de saisie** sous ce numéro. Le bouton reste
proposé **5 minutes** après le tirage, le temps de relire. Un numéro retiré
ainsi peut être saisi à nouveau, correctement.

Passé ce délai, le bouton disparaît : un numéro affiché depuis longtemps est
un vrai gagnant, et on ne doit pas pouvoir le faire disparaître sans trace.

## La vie d'un numéro

```mermaid
stateDiagram-v2
    [*] --> Attente : tirage
    Attente --> Remis : Lot remis
    Remis --> Attente : Annuler (moins d'une minute)
    Attente --> Retire : Erreur de saisie (moins de 5 minutes)
    Attente --> NonReclame : clôture de fin d'événement
    Remis --> [*]
    Retire --> [*]
    NonReclame --> [*]
```

## À la fin de l'événement

La **clôture de fin d'événement** (bouton **Clôturer tous les prêts en
cours** du tableau de bord) **termine aussi la tombola** : les numéros
encore en attente passent en « non réclamés », et le message de clôture dit
combien. La tombola se termine même si le module a été désactivé entre-temps.

L'année suivante, le **premier tirage ouvre une nouvelle tombola** : les
numéros de l'an passé peuvent ressortir, et l'historique garde les deux
années séparées. Voir [Avant, pendant, après](Avant-pendant-apres).

## Si ça ne marche pas

- **Pas d'entrée « Tombola » dans le menu** : le module est désactivé (voir
  « Activer le module »), ou votre téléphone n'est pas activé comme bénévole
  (voir [Guide bénévole](Guide-Benevole)).
- **La page affiche « Module indisponible »** : le bureau a désactivé la
  tombola.
- **« Le numéro 45 n'a pas été tiré. »** : vérifier le billet du visiteur.
  Si le numéro a bien été tiré, il n'a pas été saisi : le saisir dans
  **Saisir un tirage**, puis remettre le lot.
- **« Le lot du numéro 45 a déjà été remis à 15:12. »** : quelqu'un l'a déjà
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
- **« Le formulaire est parti deux fois : un seul tirage a été
  enregistré. »** : vous avez appuyé deux fois, ou le réseau a renvoyé
  l'envoi. Un seul tirage compte ; les numéros affichés sont les bons.
- **« Tous les numéros de 1 à 120 sont déjà sortis »** : le plus grand
  numéro vendu est peut-être trop bas. Le corriger, puis appuyer de nouveau
  sur **Tirer 5 numéros**.

## Voir aussi

- [Guide bénévole](Guide-Benevole) — activer son téléphone.
- [Fonctionnalités](Fonctionnalites) — activer ou désactiver le module.
- [Journal d'activité](Journal-Activite) — ce qui est enregistré pour
  chaque tirage et chaque remise.
- [RGPD](Rgpd) — pourquoi la tombola ne garde aucune donnée personnelle.
