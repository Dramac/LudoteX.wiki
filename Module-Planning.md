# Module Planning bénévole

Ce module remplace le tableur Excel que le bureau préparait à la main pour
organiser qui fait quoi, sur quel créneau, pendant l'événement. Il possède
sa **propre base de données**, séparée à la fois de celle des prêts et de
celle des tournois, mais partage le même jeton bénévole et le même mot de
passe administrateur.

> Contrairement au reste de l'application, ce module **stocke des données
> personnelles** (noms, disponibilités, coordonnées). C'est une décision
> assumée en connaissance de cause — voir [RGPD](Rgpd) pour le détail.

## Les trois grandes étapes

```mermaid
flowchart TD
    P["Le bureau prépare la trame<br/>postes et créneaux"] --> C["COLLECTE<br/>chaque bénévole déclare<br/>ses disponibilités et ses préférences"]
    C --> F["Le bureau ferme<br/>le questionnaire"]
    F --> G["BROUILLON<br/>génération automatique<br/>d'une première proposition"]
    G --> A["Le bureau ajuste<br/>case par case<br/>et verrouille ce qui est sûr"]
    A --> G
    A --> PU["PUBLIÉ<br/>visible de tous<br/>chacun retrouve son planning<br/>avec son code"]
```

La génération automatique **laisse volontairement des trous**. Elle ne
place jamais quelqu'un contre une contrainte déclarée — un trou rouge est
une information, pas une panne. Le bureau peut relancer la génération
autant de fois qu'il le souhaite : elle ne touche jamais aux cases déjà
verrouillées.

1. **Collecte des souhaits** — chaque bénévole indique ses disponibilités
   et ses préférences via un formulaire en ligne.
2. **Préremplissage automatique** — l'application propose un brouillon de
   planning, en essayant de respecter les souhaits de chacun.
3. **Ajustement et publication** — un administrateur retouche le brouillon
   à la main, puis le publie pour que chaque bénévole puisse consulter
   « son » planning.

Le parti pris est celui d'une **ébauche honnête** : plutôt que de forcer des
affectations bancales pour remplir toutes les cases, l'algorithme laisse
volontairement des trous visibles là où personne ne convient, à charge pour
l'administrateur de les combler à la main.

## Le déroulé, étape par étape (côté bureau)

1. **Ouvrir le questionnaire** : un administrateur crée l'édition de
   l'événement depuis **Planning bénévole** (thème « L'événement » de
   l'administration), définit la trame (les postes à
   pourvoir — accueil, ludothèque, bar… — et les créneaux horaires de
   chaque jour), et obtient un lien de collecte unique à partager. Pour
   gagner du temps d'une édition à l'autre, le formulaire de création propose
   de **reprendre la structure d'une édition existante** (menu déroulant, la
   plus récente présélectionnée) : postes, créneaux et besoins sont recopiés
   dans la nouvelle édition. En indiquant la **date du 1er jour de la
   nouvelle édition**, tous les créneaux sont recalés d'autant (jours et
   heures conservés) — sans cette date, les créneaux sont recopiés tels
   quels. Rien n'est figé : la trame reprise reste entièrement modifiable
   avant de partager le lien de collecte. Les bénévoles et affectations de
   l'ancienne édition ne sont jamais repris.
2. **Partager le lien** aux bénévoles (par le canal de communication
   habituel de l'association).
3. **🔒 Fermer le questionnaire** quand le bureau juge que suffisamment de
   réponses sont arrivées — un bouton dédié, pas de date limite automatique.
   Le geste est immédiat et se défait : **↩ Rouvrir la collecte** rouvre le
   questionnaire, le message qui s'affiche le rappelle.
4. **⚙️ Générer le planning** — un autre bouton dédié, qui déclenche le
   préremplissage automatique. La première fois, il agit tout de suite.
   Quand des affectations non verrouillées existent déjà, une case au-dessus
   du bouton dit combien seront recalculées : la cocher, puis toucher le
   bouton. Pour garder une affectation, la verrouiller d'abord.
5. **Ajuster** la grille obtenue à la main, puis **publier**.

Il n'y a **pas de date limite automatique** : le bureau garde la main sur le
rythme, via ces deux boutons explicites.

## Le formulaire de souhaits (côté bénévole)

![Formulaire de souhaits d'un bénévole sur téléphone](images/module-planning-collecte-preferences.png)

Chaque bénévole indique :

- son **nom (ou pseudo)** et un moyen de contact ;
- un **plafond d'heures** à ne pas dépasser, s'il le souhaite ;
- ses **disponibilités**, créneau par créneau ;
- pour chaque poste, son **niveau de préférence** parmi quatre choix :
  - **Préféré** — j'aimerais vraiment faire ce poste ;
  - **OK** — ça me va ;
  - **Si nécessaire** — seulement s'il n'y a personne d'autre ;
  - **Surtout pas** — je préfère éviter ce poste.

À la fin, un **code personnel** est affiché : il permet de revenir corriger
sa réponse tant que la collecte reste ouverte (voir « Mon planning »
ci-dessous pour l'autre usage de ce code).

## Le préremplissage automatique

L'algorithme respecte toujours des règles strictes (dites « dures ») :
il ne propose jamais quelqu'un sur un créneau où il n'est pas disponible, ne
propose jamais un poste marqué « surtout pas », ne dépasse jamais le
plafond d'heures choisi, et ne place jamais la même personne sur deux
postes en même temps.

À préférence égale, deux critères plus fins départagent les candidats :
l'**équité** (privilégier qui a le moins d'heures déjà affectées) et la
**continuité** (privilégier qui est déjà sur le même poste au créneau
précédent, pour éviter de faire tourner les bénévoles sans raison). La prise
en compte automatique de l'expérience d'un bénévole sur un poste a été
**volontairement abandonnée** : c'est un ajustement que le bureau fait à la
main, au moment de la retouche.

## Ajuster la grille

![Grille du planning bénévole, avec des cases en manque](images/module-planning-grille-trous.png)

L'écran de gestion se parcourt par le sommaire placé sous son titre
(**1. Trame**, **2. Besoins**, **3. Générer**, **4. Grille**, **Réponses**,
**Actions définitives**). Sur un téléphone, chaque grille d'une journée
**défile de côté** dans son cadre ; la page, elle, reste à la largeur de
l'écran.

Une fois le brouillon généré, l'écran de gestion permet de toucher
chaque case (créneau × poste) pour : **Remplacer** la personne affectée, en
**Ajouter** une, en **Retirer** une, ou la **verrouiller** (le prochain
préremplissage ne la touchera plus). Les propositions de remplacement sont
classées par niveau de préférence déclaré pour ce poste, pour repérer d'un
coup d'œil les meilleurs choix.

Chaque case affiche combien de personnes elle a sur combien il en faut
(par exemple **1/2**), et une couleur dit son état : grisée (aucun besoin),
rouge (personne), orange (incomplète), verte (complète), bleue (trop de
monde). Un lecteur d'écran annonce l'état en mots.

L'horaire d'un créneau peut aussi être modifié directement depuis la
grille, en touchant l'horaire. **Retirer** une personne d'une case ne la
supprime pas du planning : elle reste dans les réponses et peut être
remise par **Ajouter**.

### Supprimer un poste ou un créneau

Dans **1. Trame**, chaque poste et chaque créneau a son lien rouge
**Supprimer…** ; un créneau se supprime aussi depuis sa page (toucher son
horaire dans la grille), dans le cadre rouge **Actions définitives**, en bas.
Une page dit combien de cases, d'affectations et de souhaits partent avec
lui. Cocher la case, puis toucher **Supprimer définitivement** ;
**Annuler** ramène à la gestion. C'est définitif.

## Publication et « Mon planning »

Une fois publié, le planning est consultable en lecture seule par les
bénévoles activés (jeton). Chaque bénévole peut aussi retrouver directement
**ses propres créneaux** via la page « Mon planning », en utilisant le code
personnel reçu lors de sa réponse au formulaire.

## Exports Excel et PDF

Depuis l'écran d'administration, le planning peut être exporté :

- en **Excel**, une feuille par jour, dans une mise en page proche du
  tableur historique du bureau ;
- en **PDF**, prêt à imprimer ou à afficher le jour de l'événement.

## Fin d'événement

Une fois l'événement passé, les données du planning (noms, disponibilités,
affectations) peuvent être **purgées** depuis l'espace administrateur — geste
recommandé pour respecter la finalité limitée de ces données personnelles.
C'est un geste de l'administrateur, pas un automatisme : tant que la purge
n'est pas confirmée, les données restent. Connecté avec le mot de passe du
bureau, on consulte et on ajuste le planning, mais le cadre **Actions
définitives** n'apparaît pas.

1. En bas de l'écran de gestion de l'édition, dans le cadre rouge **Actions
   définitives**, toucher **🗑️ Purger cet événement…**.
2. Une page dit **combien** de réponses, de souhaits et d'affectations
   seront effacés (jamais un nom). Cocher **Je confirme vouloir purger
   cette édition.**
3. Toucher le bouton rouge **Purger définitivement**. **Annuler** ramène à
   la gestion sans rien effacer.

```mermaid
flowchart LR
    A["🗑️ Purger cet événement…"] --> B["Page de confirmation<br/>(des nombres)"]
    B --> C["Cocher la case"]
    C --> D["Purger définitivement"]
    B --> E["Annuler : rien n'est effacé"]
```
 La purge ne touche pas
les sauvegardes déjà faites : celles du serveur disparaissent d'elles-mêmes
en une trentaine de jours, une sauvegarde téléchargée reste à supprimer
vous-même (voir [RGPD](Rgpd)).

## Suivi dans le journal d'activité

La fermeture du questionnaire, la génération (préremplissage) du planning,
sa publication et toute modification manuelle d'une case (ajout, retrait,
remplacement, verrouillage) laissent une ligne dans le [journal
d'activité](Journal-Activite). Ces lignes portent l'édition, le poste ou le
créneau concernés — **jamais un nom de bénévole** : cette information reste
propre à la base du planning, qui a sa propre purge RGPD (voir plus haut).
La purge d'une édition, elle, y figure déjà avec le nom de l'édition.

## Si ça ne marche pas

**Un envoi n'a pas été accepté.** Le formulaire revient **avec la saisie
intacte**, accompagné d'un message qui dit ce qui manque — le plus souvent le
**nom (ou pseudo)**, seul champ obligatoire. Il suffit de compléter et de
renvoyer : rien n'est à retaper.

**« La collecte est fermée pour cet événement. »** Le bureau a fermé le
questionnaire pendant que la page était ouverte. Les réponses déjà envoyées
sont conservées ; celle-ci ne peut plus l'être. Le bouton **↩ Rouvrir la
collecte**, sur l'écran d'administration de l'édition, permet de la rouvrir.

**« Cochez la case pour confirmer »** (purge, suppression d'un poste ou
d'un créneau, génération du planning). Rien n'a été effacé ni recalculé :
cocher la case affichée juste au-dessus du message, puis toucher de nouveau
le bouton.

**« Planning introuvable » ou « … introuvable : il a sans doute déjà été
supprimé ».** La page avait été ouverte avant une purge ou une suppression
faite ailleurs (un autre onglet, un autre membre du bureau). Rien n'a été
modifié : la liste ou la gestion affichée est à jour.

**La grille est coupée sur le téléphone.** Elle défile de côté : faire
glisser la grille, pas la page.

**Un bénévole a perdu son code personnel.** Il n'existe aucun moyen de le lui
renvoyer. Qu'il remplisse simplement le formulaire à nouveau : une nouvelle
réponse est créée, avec un nouveau code. Attention, l'ancienne réponse reste
en place et **l'application ne permet pas aujourd'hui de la supprimer** : la
personne apparaît donc deux fois dans la liste des bénévoles. Ne lui affectez
de créneaux que sur une seule des deux, et sachez que la purge de fin
d'événement effacera les deux.

**Le message « plusieurs personnes répondaient exactement en même temps ».**
Très rare, et sans gravité : rien n'a été perdu, la saisie est encore à
l'écran. Il suffit d'appuyer de nouveau sur **Envoyer mes souhaits**.

## Voir aussi

- [Fonctionnalités](Fonctionnalites) pour rendre ce module visible
  uniquement pendant la période de préparation de l'événement.
- [RGPD](Rgpd) pour la nuance importante entre ce module et le reste de
  l'application côté données personnelles.
- [Journal d'activité](Journal-Activite) pour l'historique des actions
  d'administration sur le planning.
