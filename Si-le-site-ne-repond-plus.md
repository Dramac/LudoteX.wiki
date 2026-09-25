# Si le site ne répond plus

Le wifi de la salle décroche, ou le site s'arrête, au milieu d'un prêt. Cette
page dit quoi faire **pendant** la coupure, et comment tout remettre d'aplomb
**quand le site revient**. Elle s'adresse aux bénévoles du comptoir et au
bureau.

Le principe tient en une phrase : **on continue sur une feuille, puis on
recopie la feuille dans l'application, dans l'ordre.**

## Reconnaître la situation

Deux écrans différents, le même réflexe :

- **Le téléphone affiche une page de son navigateur** (« Pas de connexion »,
  « Ce site est inaccessible »…) : le téléphone n'atteint plus le serveur. Le
  plus souvent, c'est le wifi de la salle.
- **Le téléphone affiche la page « Le site de prêt ne répond pas pour le
  moment »** : le réseau fonctionne, mais l'application est arrêtée ou
  redémarre. **Prévenir le bureau**, qui fait appel à la personne chargée du
  serveur.

Dans les deux cas, **ne pas appuyer encore et encore** sur « Prêter » ou
« Rendre ». Le geste a peut-être été enregistré, peut-être pas : ce n'est pas
grave, le rattrapage ci-dessous couvre les deux cas. Passer à la feuille.

## Avant l'événement : préparer les feuilles (bureau)

- Imprimer **une feuille de secours par poste de prêt**, et la ranger avec les
  pochettes, un stylo à côté. Un modèle suffit :

  | Heure | Code de la boîte | Prêt ou retour | Pochette n° | Rattrapé |
  |---|---|---|---|---|
  | 14 h 05 | 042 | prêt | 7 | ☐ |
  | 14 h 07 | 118 | retour | 3 | ☐ |

- Décider **qui fera le rattrapage** quand le site reviendra : une seule
  personne par feuille.

## Pendant la coupure (bénévoles)

Une ligne par geste, **dans l'ordre où les gestes sont faits**.

**Pour un prêt :**

1. Prendre la pochette vide qui porte le **plus petit numéro** — c'est ce que
   ferait l'application, et le rattrapage n'en sera que plus simple.
2. Y glisser la pièce d'identité, et donner le numéro à la personne, comme
   d'habitude.
3. Noter l'heure, le **code de la boîte** (le grand nombre dans le cadre du
   bas de l'étiquette), « prêt » et le **numéro de la pochette**.

**Pour un retour :**

1. Demander à la personne son numéro de pochette et lui rendre sa pièce
   d'identité. Si elle ne s'en souvient pas, la retrouver dans les pochettes,
   comme on le ferait sans application.
2. Noter l'heure, le code de la boîte, « retour » et le numéro de la pochette.

## Quand le site revient : rattraper la feuille

**Avant tout nouveau prêt dans l'application.** Tant que la feuille n'est pas
entièrement rattrapée, les autres bénévoles continuent de noter leurs gestes
**à la suite, sur la même feuille** : l'application pourrait sinon proposer
une pochette qui contient déjà une pièce d'identité notée seulement sur
papier.

La personne désignée reprend la feuille **depuis la première ligne**. Pour
chaque ligne, ouvrir la boîte dans l'application : scanner son QR si elle est
là, sinon taper son code dans **Saisie manuelle** (sous la caméra) puis
presser **Ouvrir la fiche de prêt**. Puis :

```mermaid
flowchart TD
    A["Ligne de la feuille"] --> B{"Prêt ou retour ?"}

    B -->|"retour"| R{"Que dit l'écran ?"}
    R -->|"Sorti — pochette n°N"| R1["Presser RENDRE<br/>(la pièce d'identité<br/>est déjà rendue)"]
    R -->|"Disponible"| R2["Rien à faire"]

    B -->|"prêt"| P{"Que dit l'écran ?"}
    P -->|"Disponible"| P1["Presser PRÊTER"]
    P -->|"Sorti — pochette n°N"| P2["Ne rien presser :<br/>le prêt était déjà<br/>enregistré"]
    P1 --> C{"Le numéro affiché est-il<br/>celui de la feuille ?"}
    P2 --> C
    C -->|"oui"| OK["Cocher « Rattrapé »"]
    C -->|"non"| D["Déplacer la pièce d'identité<br/>dans la pochette affichée"]
    D --> OK
    R1 --> OK
    R2 --> OK
```

**La règle d'or : le numéro de pochette affiché par l'application fait foi.**
S'il diffère de celui de la feuille, déplacer la pièce d'identité de la
pochette notée vers la pochette affichée, et corriger la feuille.

**Si la pochette affichée n'est pas vide**, c'est qu'elle a servi à un prêt
noté **plus bas** sur la feuille, pas encore rattrapé. Échanger le contenu des
deux pochettes, puis corriger le numéro sur **les deux** lignes. Chaque pièce
d'identité reste seule dans sa pochette, et la ligne du dessous sera rattrapée
à son tour.

**Inutile de prévenir la personne** dont la pochette a changé : à son retour,
l'écran « Rendre » indiquera la bonne pochette.

Une fois la dernière ligne cochée, tout le monde reprend l'application
normalement.

## Pourquoi l'application ne fonctionne pas « hors ligne »

On pourrait imaginer que chaque téléphone garde ses prêts en mémoire pendant
la coupure et les envoie plus tard. Ce serait dangereux ici : c'est le
**serveur**, qui voit tous les téléphones à la fois, qui choisit le numéro de
pochette. Deux téléphones coupés du réseau choisiraient le même numéro, et
deux pièces d'identité finiraient dans la même pochette, sans que personne ne
s'en aperçoive avant le retour. La feuille, elle, est posée sur la table : tout
le monde la voit.

## Si ça ne marche pas

- **La page « Le site de prêt ne répond pas » reste affichée plus de quelques
  minutes** : le bureau prévient la personne chargée du serveur (voir
  [Déploiement](Deploiement), « Vérifier que tout fonctionne »). Continuer
  sur papier en attendant.
- **Un seul téléphone n'accède plus au site, les autres oui** : c'est ce
  téléphone qui a perdu le réseau (wifi coupé, mode avion). Le reconnecter ;
  aucune feuille n'est nécessaire si un autre téléphone peut prendre le
  relais.
- **Au rattrapage, l'écran dit « Exemplaire inconnu »** : le code a été mal noté.
  Retrouver la boîte et lire le code sur son étiquette ; si elle est partie
  avec quelqu'un, laisser la ligne de côté et la rattraper à son retour.
- **Au rattrapage, l'écran dit « Sorti — tournoi »** sur une ligne « prêt » :
  la boîte revient d'un tournoi sans avoir été rendue. Presser **Rendre**,
  puis **Prêter**, et suivre la règle d'or.
- **La pochette affichée contient une pièce d'identité qu'aucune ligne de la
  feuille n'explique** : ne rien y ajouter. Mettre la pièce d'identité à
  prêter dans sa pochette d'origine, et prévenir le bureau.

## Voir aussi

- [Guide bénévole](Guide-Benevole) — le geste de tous les jours.
- [Avant, pendant, après](Avant-pendant-apres) — préparer l'événement.
- [FAQ](FAQ)
