# Mode formation

Une **seconde version de l'application**, en tout point semblable à la
vraie, mais qui ne touche **jamais** aux vraies données (catalogue, prêts,
tournois, planning). Elle sert à s'entraîner — apprendre à scanner un jeu,
essayer le tableau de bord admin, tester un tournoi — sans aucun risque.

## Comment la reconnaître

Sur le site de formation, deux signes apparaissent sur **toutes** les
pages, publiques comme bénévole ou admin :

- un **bandeau orange** en haut : « 🎓 SITE DE FORMATION — aucun effet sur
  LudoteX » ;
- un **filigrane** discret « FORMATION » en diagonale sur le fond de la
  page.

Si vous ne voyez ni l'un ni l'autre, vous êtes sur le vrai site : vos
actions comptent pour de bon.

## Y accéder

Le site de formation vit à une adresse différente du site principal
(en général un sous-domaine dédié). Deux façons de la trouver :

- depuis l'administration **du vrai site**, un lien **🎓 Site de
  formation** apparaît dans le thème « Réglages » s'il a été configuré pour
  cette édition ;
- sinon, demander l'adresse à la personne qui gère l'application — c'est
  elle qui l'a mise en place.

Le mot de passe administrateur y est, au départ, celui du vrai site. S'il
est changé sur l'un des deux sites, il ne change pas sur l'autre. La
réinitialisation des données de formation ne le modifie pas.

Aucune activation n'y est demandée : sur le site de formation, les écrans
bénévole (**Scanner**, prêt et retour) s'ouvrent directement, sans lien
d'activation. Le lien d'activation du vrai site n'y sert à rien : ouvert là,
il affiche « Aucun jeton n'est requis sur cette installation ».

#### Si ça ne marche pas

- **Le Scanner du site de formation affiche « Accès réservé aux bénévoles »** : il a
  reçu un jeton, par exemple parce que quelqu'un a cliqué sur
  **Réinitialiser le jeton** dans son administration. Prévenir la personne
  qui gère le serveur : elle sait rouvrir le site.

## Ce que contient la formation

À chaque réinitialisation, le site de formation se repeuple avec des
données fictives réalistes : des jeux, des prêts déjà en
cours et déjà terminés, plusieurs tournois à différents stades (brouillon,
annoncé, inscriptions ouvertes, en cours, terminé avec un gagnant fictif, annulé), un programme du week-end
(animations publiées, un brouillon, une animation annulée) et un planning
bénévole prérempli. Un tournoi et une animation portent des responsables et une
consigne interne, avec des prénoms fictifs, pour voir où les bénévoles les lisent. La date de l'événement est réglée sur **aujourd'hui**,
pour que la frise de l'accueil et l'écran de salle affichent tout de suite
quelque chose. De quoi s'entraîner sur des écrans qui ressemblent vraiment à
ceux du jour de l'événement.

## Scanner de vraies boîtes pendant une formation

Les QR collés sur les boîtes contiennent le numéro de la boîte. Pour qu'un
scan aboutisse sur le site de formation, il faut donc que celui-ci
connaisse les **mêmes boîtes** que le vrai site.

- Si le catalogue y a été recopié (la personne qui gère l'application sait
  le faire, c'est l'affaire de quelques minutes), les étiquettes déjà
  collées fonctionnent : vous scannez une vraie boîte, l'écran
  prêt/retour du site de formation s'ouvre avec le bon jeu, et rien de ce
  que vous faites ne compte pour de bon.
- Sinon, le site de formation ne contient qu'une soixantaine de jeux
  inventés : scanner une vraie boîte affiche **« boîte inconnue »**. Ce
  n'est pas une panne — demandez à ce que le catalogue soit recopié, ou
  entraînez-vous sur les boîtes d'exemple listées dans le catalogue du
  site de formation.

> **Toujours passer par le bouton Scanner de l'application**, jamais par
> l'appareil photo du téléphone : l'appareil photo ouvre l'adresse écrite
> dans le QR, c'est-à-dire le **vrai site**, où vos essais compteraient
> pour de bon.

## Réinitialiser les données de formation

Depuis le tableau de bord admin **du site de formation** (jamais visible
sur le vrai site), le cadre rouge **Actions définitives** porte
**Réinitialiser les données de formation…**. Il vide et repeuple les trois
bases d'un coup. Pratique pour repartir d'un état propre entre deux
sessions d'entraînement, ou avant de faire essayer l'application à un
nouveau bénévole.

1. Appuyer sur **Réinitialiser les données de formation…**.
2. Sur la page de confirmation, cocher **Je confirme vouloir réinitialiser
   les données de formation.**
3. Appuyer sur **Réinitialiser les données de formation**.

**Annuler** ramène au tableau de bord sans rien changer.

### Si ça ne marche pas

- *La page revient avec « Cochez la case pour confirmer »* : la case
  n'était pas cochée. Rien n'a été réinitialisé ; cocher la case et
  recommencer.
- *Le cadre Actions définitives ne propose pas la réinitialisation* : vous
  êtes sur le vrai site. Elle n'existe que sur le site de formation.

## Voir aussi

- [Guide administrateur](Guide-Admin) pour le tableau de bord dont le site
  de formation est une copie fidèle.
- [Guide bénévole](Guide-Benevole) pour s'entraîner au geste du scan avant
  le jour J.
