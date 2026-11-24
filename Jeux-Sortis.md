# Jeux sortis

La page **Jeux sortis** liste toutes les boîtes dehors à l'instant présent,
avec leur numéro de pochette. On s'en sert au comptoir, pendant
l'événement : retrouver une boîte qu'un visiteur dit avoir rendue, savoir
quelle pochette correspond à un jeu, repérer les jeux sortis depuis
longtemps.

Elle est **réservée aux bénévoles et aux administrateurs** : le numéro de
pochette indique où se trouve une pièce d'identité. On l'ouvre par l'entrée
**Jeux sortis** du menu bénévole, juste après **Scanner**.

Elle fait partie du prêt, pas des statistiques : même si le bureau masque ou
désactive la page **Statistiques**, la page **Jeux sortis** reste ouverte
aux bénévoles.

## Ce qu'on y voit

![Liste des jeux sortis sur téléphone, avec le numéro de pochette de chacun](images/jeux-sortis-liste.png)

Une phrase en tête donne le total des jeux dehors (« 12 jeux dehors en ce
moment, dont 2 en tournoi et 1 en démo »). Viennent ensuite trois blocs :

1. **Prêtés au public** — une carte par boîte : le nom du jeu, le code de la
   boîte, l'heure de sortie, depuis combien de temps elle est dehors, et à
   droite, en gros, le **numéro de pochette** ;
2. **En tournoi** — les mêmes informations, avec le mot **tournoi** à la
   place du numéro : aucune pièce d'identité n'est en jeu ;
3. **En démo** — de même, avec le mot **démo** : les jeux qu'un bénévole
   montre à une table.

Un bloc vide affiche « Aucun. ».

Dans chaque bloc, **les plus anciennes sorties sont en tête** : la boîte
dehors depuis le plus longtemps est en haut de la liste. Une sortie qui date
d'un jour précédent affiche sa date en plus de l'heure (« sortie le 15/11 à
13:32 »).

```mermaid
flowchart TD
    A["Un jeu prêté au public"] --> B{"Dehors depuis 3 heures ou plus ?"}
    B -- Non --> C["Carte simple"]
    B -- Oui --> D["Carte avec un bord orange épais<br/>et la mention « Longue sortie »"]
```

## Les longues sorties

Un jeu prêté au public et dehors depuis **3 heures ou plus** porte la mention
**Longue sortie**, avec un bord orange épais sur la gauche de sa carte. Ce
n'est pas une alerte : une partie peut durer longtemps. C'est une piste à
vérifier quand on a un moment, car une longue sortie cache parfois une boîte
oubliée sur une table, ou un retour qu'on a oublié de scanner.

Les sorties **en tournoi** et **en démo** n'ont jamais cette mention : un
tournoi ou une démo longs sont normaux.

## Chercher un jeu sorti

En haut de la page, le champ **Chercher un jeu sorti** retrouve une boîte par
le nom du jeu ou par son code :

1. Taper quelques lettres du nom (« ecl » trouve « Éclipse » : majuscules et
   accents ne comptent pas) ou quelques chiffres du code de la boîte.
2. Presser **Chercher**.

Les trois blocs ne gardent que les boîtes qui correspondent, et une ligne
indique combien ont été trouvées sur le total des sorties. **Tout afficher**
revient à la liste complète.

## En fin d'événement

C'est la page à consulter pour relancer les retours manquants avant de tout
clôturer : les jeux encore dehors y sont tous, les plus anciens en tête.

## Si ça ne marche pas

- **« Accès réservé aux bénévoles »** au lieu de la liste : ce téléphone n'a
  pas activé l'accès bénévole, ou ne s'en souvient plus (navigation privée,
  données du navigateur effacées, autre navigateur). Rouvrir le **lien
  d'activation** distribué par le bureau, puis revenir sur **Jeux sortis**.
  Voir [Accès et jeton](Acces-et-Token).
- **La recherche affiche « 0 boîte trouvée »** : aucune boîte sortie ne porte
  ce nom ni ce code ; le jeu est peut-être déjà revenu. Vérifier
  l'orthographe ou taper moins de lettres, ou presser **Tout afficher** pour
  revoir toute la liste.
- **« Aucun jeu n'est sorti en ce moment. »** : tous les jeux sont rentrés,
  ou l'événement a été clôturé.
- **Un jeu montré à une table apparaît « En tournoi »** : il a été sorti
  avec **Sortir pour un tournoi** au lieu de **Sortir pour une démo**. Le
  rendre, puis le ressortir avec le bon bouton (voir
  [Module Prêt](Module-Pret), « Si ça ne marche pas »).
- **Un ancien favori ouvre la page Statistiques** : cette liste se trouvait
  autrefois en bas de la page **Statistiques**. Un lien **Jeux sortis**, en
  haut de celle-ci, mène à la nouvelle page ; mettre à jour le favori.
