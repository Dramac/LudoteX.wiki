# Module Tournois

Ce module permet de créer et gérer des tournois pendant l'événement :
inscription en ligne du public, suivi des participants et des scores, et
saisie des résultats par les bénévoles. Il fonctionne avec sa **propre base
de données**, séparée de celle des prêts, mais partage le même jeton
bénévole et le même mot de passe administrateur — un seul lien à
distribuer, un seul mot de passe à retenir.

## Cycle de vie d'un tournoi

Un tournoi passe par quatre états, dans cet ordre :

1. **Brouillon** — le tournoi est créé mais pas encore visible pour
   s'inscrire ; on peut encore tout modifier tranquillement.
2. **Inscriptions ouvertes** — le public peut s'inscrire en ligne (si cette
   option a été activée) et le tournoi apparaît sur la page publique.
3. **Lancé** — un bénévole a choisi le mode de scoring (voir plus bas) et
   démarré le tournoi ; les appariements ou premiers scores sont générés.
4. **Terminé** — le tournoi est clos.

Le **mode de scoring se choisit au lancement**, pas à la création : cela
laisse la liberté de décider comment se déroulera le tournoi une fois qu'on
sait combien de personnes se sont inscrites.

Un bénévole peut aussi **ouvrir en un clic** tous les tournois programmés le
jour même (bouton « Ouvrir tous les tournois du jour » sur la liste des
tournois) — pratique le matin de l'événement plutôt que de les ouvrir un par
un.

Un tournoi peut être **dupliqué** pour reprogrammer le même jeu à un autre
horaire (nouvelle session repartant en brouillon, sans les inscrits ni les
résultats précédents).

## Inscription publique et vie privée

À l'inscription, un participant choisit un **pseudo** et peut, s'il le
souhaite, indiquer une adresse e-mail. L'application enregistre uniquement
le pseudo et un **code de désinscription** généré aléatoirement.
**L'adresse e-mail n'est jamais stockée** : elle ne sert, au moment de
l'inscription, qu'à recevoir ce code (si l'envoi d'e-mail est configuré).

Le code de désinscription est de toute façon **affiché directement à
l'écran** au moment de l'inscription, comme filet de sécurité si l'e-mail
n'arrive pas. Pour se désinscrire, il suffit d'ouvrir le lien de
désinscription avec ce code — aucun compte, aucun mot de passe à retenir.

Conséquence assumée de ce choix minimal : comme l'adresse n'est pas
conservée, il n'est pas possible de renvoyer le code en cas de perte, ni
d'envoyer un rappel avant le début du tournoi. Voir [RGPD](Rgpd.md) pour le
détail complet.

## Les trois modes de scoring

Au lancement d'un tournoi, un bénévole choisit l'un des trois modes
suivants.

### High score
Le plus simple : chaque participant cumule un score, saisi par un bénévole
au fil du tournoi. Le classement se fait par score décroissant. En cas
d'égalité, les participants partagent le même rang (classement dit
« sportif » : 1, 2, 2, 4…).

### Ronde suisse
Adapté aux tournois avec plusieurs manches et un nombre de participants qui
ne se prête pas à un arbre à élimination directe. À chaque ronde, les
participants sont appariés selon leur classement du moment, en évitant
autant que possible de faire rejouer deux fois les deux mêmes adversaires.
Si le nombre de participants est impair, l'un d'eux reçoit un « bye »
(victoire automatique) — en priorité celui qui n'en a pas encore eu. Le
nombre de rondes est fixé au lancement.

### Élimination directe
Un arbre classique : chaque perdant est éliminé, chaque vainqueur avance au
tour suivant, jusqu'à la finale. Si le nombre de participants n'est pas une
puissance de 2 (4, 8, 16…), certains reçoivent un « bye » au premier tour,
réparti équitablement selon l'ordre d'inscription.

## Option « best of 3 » (BO3)

Activable au lancement pour les modes ronde suisse et élimination directe
(elle n'a pas de sens en high score). Chaque rencontre se joue alors en
plusieurs manches, et la saisie se fait en nombre de manches gagnées de
chaque côté plutôt qu'en simple « qui a gagné ». Le score en manches (par
exemple « 2-1 ») apparaît sur la page de suivi public.

## Écrans bénévole

- **Créer / éditer un tournoi** : nom, jeu (texte libre), date et heure,
  durée approximative, nombre de places, emplacement, indication d'âge
  libre (ex. « 10+ », « tout public »), et si l'inscription en ligne est
  ouverte.
- **Gérer les participants** : ajout ou retrait manuel, en plus des
  inscriptions faites par le public lui-même.
- **Lancer le tournoi** : choix du mode de scoring (et de l'option BO3).
- **Saisir les résultats**, avec un écran dédié à chaque mode : la grille
  de scores pour le high score, les rondes pour la ronde suisse, l'arbre
  pour l'élimination directe.
- **Supprimer un tournoi** : protégé par une **double confirmation**, pour
  éviter une suppression accidentelle.

## Écrans publics

- **Liste des tournois** (`/tournois`) : à venir, en cours, terminés.
- **Page d'un tournoi** : informations pratiques, liste des participants (ou
  classement une fois le tournoi lancé), bouton d'inscription si des places
  restent disponibles.
- **Ajouter à mon agenda** : un bouton permet de télécharger l'événement au
  format standard (`.ics`), compatible avec la plupart des applications de
  calendrier, sans transmettre aucune donnée personnelle.
- **Page d'aide dédiée** (`/tournoi/aide`) : explique le cycle de vie d'un
  tournoi, l'inscription, et les trois modes, pour le public comme pour les
  bénévoles.

## Voir aussi

- [Accès et jeton](Acces-et-Token.md) pour comprendre qui peut créer/gérer
  un tournoi.
- [Fonctionnalités](Fonctionnalites.md) pour rendre le module tournois
  visible uniquement aux bénévoles (par exemple hors période d'événement).
- [RGPD](Rgpd.md) pour le détail des données liées à l'inscription.
