# Déploiement

Ce guide explique comment installer l'application sur un serveur pour de
vrai (« en production »), afin qu'elle soit accessible en permanence à une
adresse du type `https://pret.mon-asso.fr`. Il reprend et détaille
`docs/deploiement.md` dans le dépôt.

> Cette opération est réalisée par la personne référente technique de
> l'association, avec un accès administrateur (SSH) au serveur. Elle n'est
> pas destinée aux bénévoles ordinaires.

## Vue d'ensemble

L'application tourne sur un **VPS** (serveur privé virtuel) loué chez un
hébergeur, sous Linux (Debian ou Ubuntu). Le VPS fait tourner en permanence
le programme Python de l'application, et un logiciel appelé **nginx** sert
de portier devant lui : il reçoit les visites du public sur Internet, les
chiffre en HTTPS, et les transmet à l'application.

Le nom de domaine (ex. `pret.mon-asso.fr`) doit pointer vers l'adresse IP de
ce VPS avant de commencer.

## 0. Ce qu'il faut avant de commencer

- Un **VPS** sous **Ubuntu 24.04 LTS** ou **Debian 12**, avec un accès
  administrateur (SSH). L'application exige Python 3.11 ou plus récent, que
  ces deux systèmes fournissent nativement — contrairement à Ubuntu 22.04,
  qui n'a que Python 3.10 et ferait échouer le script d'installation.
- Un **nom de domaine** avec un sous-domaine réservé (ex.
  `pret.mon-asso.fr`), dont l'enregistrement DNS pointe vers l'adresse IP du
  VPS. On peut vérifier que ce réglage a bien pris effet avec la commande
  `dig +short pret.mon-asso.fr`, qui doit renvoyer l'IP du serveur.
- Les **ports 80 et 443 ouverts chez l'hébergeur**. Beaucoup d'hébergeurs
  placent devant le serveur un pare-feu qui leur est propre, réglé depuis
  leur interface web (il s'appelle selon les cas « pare-feu réseau »,
  « groupe de sécurité » ou « firewall »). L'installation ouvre le pare-feu
  du serveur lui-même, mais elle n'a aucune prise sur celui de l'hébergeur.
  Tant que le port 80 y est fermé, le certificat HTTPS ne peut pas être
  délivré.
- Le choix d'hébergeur, déjà validé par le bureau.

## 1. Préparer le serveur

On installe les logiciels de base (Python, git, nginx, l'outil de
certificat HTTPS Let's Encrypt) et on crée un compte système dédié à
l'application, sans droit de connexion, pour l'isoler du reste du serveur.
On ouvre aussi le pare-feu uniquement sur les ports nécessaires (connexion
à distance et web).

## 2. Récupérer le code

Le code de l'application est copié depuis le dépôt GitHub vers le dossier
`/opt/ludotex` du serveur, avec les droits du compte système créé à
l'étape précédente.

## 3. Environnement Python

On crée un environnement Python isolé (« virtualenv ») propre à
l'application, dans lequel on installe toutes les bibliothèques dont elle a
besoin (listées dans `requirements.txt`).

## 4. Configuration (fichier `.env`)

Un fichier `.env` (jamais partagé, jamais mis en ligne sur GitHub) contient
les réglages propres à ce serveur :

- **`PRET_TOKEN`** — le jeton d'accès bénévole (voir
  [Accès et jeton](Acces-et-Token)). On en génère un nouveau et aléatoire
  pour la mise en production.
- Le **mot de passe administrateur n'y figure pas** : le script
  d'installation le demande (8 caractères au moins) et l'enregistre, sous
  forme chiffrée, directement dans la base. Il n'est écrit en clair nulle
  part. Il se change ensuite depuis l'application elle-même.
- **`BASE_URL`** — l'adresse définitive du site, ex.
  `https://pret.mon-asso.fr`. C'est cette adresse qui sera encodée dans
  chaque QR code : elle doit être figée **avant** d'imprimer les étiquettes,
  et **conservée hors du serveur** (voir « Garder l'adresse du site hors du
  serveur », section 11).
- **`DATABASE_PATH`**, **`TOURNOI_DATABASE_PATH`**, **`PLANNING_DATABASE_PATH`**
  — emplacements des trois bases de données (prêt, tournois, planning ;
  volontairement séparées).
- **`NOM_ASSOCIATION`** — le nom affiché dans le bandeau, le pied de page,
  la page « À propos » et les exports.
- **`RATE_LIMIT_PER_MINUTE`** — nombre maximal de tentatives de connexion
  par minute et par adresse IP (protection contre les essais en rafale).
- **`APP_ENV`** — `production` une fois en ligne.

## 5. Initialiser la base de données et importer le catalogue

On crée les fichiers de base de données vides, puis on y importe le
catalogue des jeux à partir d'un fichier CSV (le même format que celui géré
depuis l'espace administrateur, voir [Guide administrateur](Guide-Admin)).

## 6. Service système (l'application qui tourne en permanence)

L'application est démarrée comme un **service système** (via `systemd`),
ce qui veut dire qu'elle se relance automatiquement si le serveur redémarre
ou si elle plante. Le fichier de configuration prêt à l'emploi se trouve
dans `deploy/ludotex.service` du dépôt.

## 7. nginx (le portier web)

nginx est configuré (fichier `deploy/nginx-ludotex.conf`) pour recevoir
les visites sur le nom de domaine choisi et les transmettre à
l'application. Deux autres rôles lui reviennent :

- **fermer la porte à tout le reste** : un visiteur qui s'adresse au serveur
  sans demander le nom du site (le plus souvent un robot qui balaie les
  adresses) ne reçoit aucune réponse (fichier `deploy/nginx-attrape-tout.conf`) ;
- **prendre le relais quand l'application est arrêtée** : au lieu d'une page
  d'erreur technique, il affiche une page qui dit aux bénévoles de continuer
  sur papier — voir [Si le site ne répond plus](Si-le-site-ne-repond-plus).

## 8. HTTPS (chiffrement de la connexion)

Un certificat HTTPS gratuit est obtenu automatiquement via **Let's
Encrypt** (certbot), qui se renouvelle tout seul par la suite. Le **HTTPS
est indispensable** : sans lui, le scanner de QR code (qui utilise
l'appareil photo du téléphone) refuse de fonctionner, pour des raisons de
sécurité du navigateur.

### Si ça ne marche pas

Si l'installation annonce un échec de l'obtention du certificat, c'est que
Let's Encrypt n'a pas réussi à joindre le serveur. Vérifier, dans cet ordre :

1. que le nom de domaine pointe bien vers le serveur (la commande
   `dig +short pret.mon-asso.fr` doit renvoyer son adresse IP) ;
2. que les ports 80 et 443 sont ouverts **dans l'interface de l'hébergeur**
   (voir « Ce qu'il faut avant de commencer »). Pour le savoir, ouvrir
   `http://pret.mon-asso.fr/sante` depuis un téléphone ou un autre
   ordinateur : si la page ne charge jamais, c'est ce pare-feu qui bloque.

Une fois la cause corrigée, relancer l'installation : elle reprend sans rien
casser et redemande le certificat.

## 9. Vérifier que tout fonctionne

Une fois les étapes précédentes terminées, on vérifie que :
- la page d'accueil et le catalogue s'affichent ;
- l'espace `/admin` accepte la connexion avec le mot de passe choisi ;
- un lien d'activation bénévole fonctionne et permet de tester un scan
  depuis un téléphone.

## 10. Imprimer les QR codes définitifs

**Cette étape ne doit être faite qu'une fois le domaine figé** : chaque QR
code encode l'adresse complète du serveur (ex.
`https://pret.mon-asso.fr/jeu/00472`), et cette adresse ne doit plus changer
une fois les étiquettes collées sur les boîtes. Avant cette étape, on peut
tester avec des QR provisoires (générés en local, voir
[Contribuer](Contribuer)).

Les étiquettes définitives sont générées en planche A4, prêtes à imprimer.

## 11. Sauvegarde de la base de données

Une sauvegarde automatique, deux fois par jour (script
`deploy/sauvegarde.sh`, lancé par une tâche planifiée), produit une **archive .zip unique
regroupant les trois bases** (prêt, tournois, planning), déposée dans
`data/sauvegardes/`, à côté de la base de prêt (sur une installation par
défaut : `/var/lib/ludotex/sauvegardes/`). Cette archive est **au même
format que l'export manuel** proposé dans l'espace admin (« Catalogue et
sauvegardes ») : elle se télécharge depuis ce même écran (section « Archives
du serveur ») et s'y restaure (« Sauvegarde complète — restaurer »), sans
manipulation supplémentaire. Elle
contient les **trois bases**, et rien d'autre : le logo déposé depuis
« Identité » n'y est pas, et reste donc à redéposer après une restauration.
Pour plus
de sécurité, une copie **hors du serveur** (vers un espace type Nextcloud
ou Google Drive, via l'outil `rclone`) reste recommandée — en cas de panne
du VPS lui-même, on ne perd rien.

Le script d'installation (`deploy/install.sh`) propose de mettre en place
cette tâche automatiquement lors de l'installation initiale : un **minuteur**
du système, qui lance la sauvegarde **à 3h et à 15h** (heure du serveur),
tous les jours, et rattrape au démarrage suivant un passage manqué parce que
le serveur était éteint. Deux passages plutôt qu'un : pendant un événement de
deux jours, une seule sauvegarde par nuit pouvait laisser une journée entière
de prêts sans copie. Le serveur garde les 60 dernières, soit un mois.

### Vérifier que la sauvegarde automatique tourne vraiment

⚠️ **Ne pas se contenter de vérifier qu'une tâche est programmée.** Pendant
sept semaines, une tâche de sauvegarde s'est affichée correctement sur le
serveur tout en échouant chaque nuit, sans aucun message : pas une seule
sauvegarde de nuit n'a été produite. Ce qui compte, c'est **le résultat** :
une archive récente.

Le matin (et, pendant un événement, en fin d'après-midi), se connecter au
serveur et copier ces deux commandes.

**1. Le dernier passage :**

```bash
systemctl status ludotex-sauvegarde.service --no-pager
```

Si tout va bien, on lit une ligne `Active: inactive (dead) since …` avec
l'heure du dernier passage prévu, peu après **03:00** ou **15:00**, et plus bas
`status=0/SUCCESS`. « inactive » est normal : la sauvegarde ne dure que
quelques secondes.

**2. Une sauvegarde de moins de 14 heures :**

```bash
sudo find /var/lib/ludotex/sauvegardes -name 'ludotex-backup-*.zip' -mmin -840
```

Si tout va bien, au moins une ligne, par exemple
`…/ludotex-backup-20260913-150001.zip` : `20260913` est la date, `150001`
l'heure, 15:00:01. La commande ne garde que les archives de moins de 840
minutes, soit 14 heures : deux passages sont espacés de 12 heures, plus deux
heures de marge.

**C'est la seule vraie preuve.** Le dossier reçoit aussi d'autres
archives, qui portent leur propre nom : `avant-mise-a-jour-…` (avant chaque
mise à jour) et `avant-restauration-…` (avant chaque restauration). Un
dossier rempli d'archives ne prouve donc pas que la sauvegarde automatique
fonctionne. **Une archive `ludotex-backup-…` de moins de 14 heures, si.** Les
mises à jour faites avant l'arrivée de ces noms ont laissé la leur sous le
nom `ludotex-backup-…` : elles disparaissent d'elles-mêmes au fil des
sauvegardes.

Sans accès au serveur, le bloc « Sauvegarde » de la page
[Supervision](Guide-Admin) (`/admin/supervision`) donne la même
information : la date et l'âge de la dernière sauvegarde de routine, en
« Attention » au-delà de 14 heures.

#### Si ça ne marche pas

- **`Active: failed`**, ou un `status=` autre que `0/SUCCESS` : la sauvegarde
  a été lancée et a échoué. Transmettre à la personne référente technique ce
  qu'affiche `sudo journalctl -u ludotex-sauvegarde --since yesterday --no-pager`.
- **`Unit ludotex-sauvegarde.service could not be found.`** : le minuteur
  n'est pas installé sur ce serveur (installation antérieure à son arrivée,
  ou sauvegarde automatique refusée à l'installation). Les gestes pour
  l'installer sont dans `docs/notes-de-deploiement.md` du dépôt.
- **Aucune ligne** à la commande 2 : au moins un passage n'a rien produit ;
  reprendre la commande 1 pour savoir pourquoi. Si le serveur était éteint à
  l'heure prévue, la sauvegarde est faite à son redémarrage, et l'archive
  porte l'heure du redémarrage : elle compte quand même.
- **L'heure paraît décalée** : c'est l'heure du serveur, souvent réglée en
  temps universel — 3h et 15h sur le serveur, c'est 5h et 17h en France
  l'été, 4h et 16h l'hiver.

### Garder l'adresse du site hors du serveur

Les archives contiennent les trois bases, mais **pas le fichier `.env`** — et
c'est voulu, puisqu'il contient des secrets. Or c'est lui qui porte
**`BASE_URL`**, l'adresse encodée dans chaque QR code déjà collé sur les
boîtes. Si le serveur est perdu, il faudra la redonner **exactement**, sans
une lettre de différence.

Conserver donc `BASE_URL` — idéalement tout le contenu du `.env` — **en
dehors du serveur**, dans le gestionnaire de mots de passe de l'association
(jamais par courriel, jamais dans un dossier partagé) :

```bash
sudo cat /opt/ludotex/.env
```

À refaire à chaque modification de ce fichier.

> C'est ce dossier des sauvegardes que consulte le bloc « Sauvegarde » de la
> page [Supervision](Guide-Admin) (`/admin/supervision`), et que liste la
> section « Archives du serveur » de « Catalogue et sauvegardes », d'où chaque
> archive se télécharge. **Un zip téléchargé à la main** depuis « Catalogue et
> sauvegardes » est exactement au même format et tout aussi valable pour une
> restauration, mais il part directement dans le navigateur de la personne
> qui clique au lieu d'être déposé dans ce dossier — la supervision ne le
> voit donc pas. Voir [Guide administrateur](Guide-Admin) pour le détail.

## 12. Mettre à jour l'application

Quand une nouvelle version du code est prête (une fois validée par la personne qui développe l'application), la
mise à jour se fait sur le serveur. **Il y a deux cas**, à distinguer avant de
commencer. Les gestes propres à chaque version — dont une mise à jour de
nginx — sont écrits dans `docs/notes-de-deploiement.md` du dépôt : **le lire
avant de commencer**, pour toutes les versions entre celle qui tourne (elle
s'affiche sur la page « À propos » du site) et celle qu'on installe.

### Cas courant : la mise à jour ne touche pas à nginx

C'est le cas de la grande majorité des mises à jour (nouvel écran, nouveau
comportement, correctif). Un seul script s'occupe de tout — sauvegarde des
trois bases, récupération du nouveau code, mise à jour des bibliothèques
Python, migrations des bases (automatiques, sans perte de données),
redémarrage du service, vérification que l'application répond :

```bash
cd /opt/ludotex
sudo ./deploy/update.sh
```

*À voir à la fin :*

- à l'étape **[6/7] Vérification**, une ligne par site, par exemple
  `ludotex répond sur /sante (port 8000) : version X.Y.Z`. Le numéro doit
  être celui de la version qu'on vient d'installer ;
- à l'étape **[7/7] Contrôle de report**, une ligne par point contrôlé
  (configuration de nginx, fichiers du système, fichier `.env`, tâche de
  sauvegarde, paquets, permissions), marquée **conforme** ou
  **à examiner**, puis un bilan.

Ce contrôle **ne change rien** sur le serveur et **n'empêche jamais** la mise à
jour de se terminer. Il signale ce que le script ne sait pas mettre en place
tout seul, pour qu'on ne l'oublie pas.

#### Si ça ne marche pas

- **Une ou plusieurs lignes « à examiner » à l'étape 7.** La mise à jour est
  faite ; seuls ces points attendent une décision. Chercher le geste
  correspondant dans `docs/notes-de-deploiement.md`, et pour nginx suivre le
  cas rare ci-dessous. En cas de doute, transmettre le texte affiché au
  référent technique : il ne contient aucune valeur du fichier `.env`, ni mot
  de passe ni jeton.
- **« répond en version … alors que le dépôt porte la … »** : le service tourne
  encore sur l'ancien code. Lancer `sudo systemctl restart ludotex` (ou
  `ludotex-formation`), puis relancer `sudo ./deploy/update.sh`.
- **« ne répond pas sur /sante »** : consulter les dernières lignes du journal
  avec `sudo journalctl -u ludotex -e`, et prévenir le référent technique.
- **Pas d'étape 7, ni de numéro de version à l'étape 6** : c'est normal lors
  de la mise à jour qui **apporte** ce contrôle — le script qui s'exécute est
  encore l'ancien. Lancer le contrôle une fois à la main, comme l'indique
  `docs/notes-de-deploiement.md` ; les mises à jour suivantes le feront
  d'elles-mêmes.

### Cas rare : la mise à jour touche aussi la configuration de nginx

Certaines mises à jour changent le fichier qui configure **nginx**, le
« portier web » installé à l'étape 7. `sudo ./deploy/update.sh` ne s'en
occupe **jamais** : il faut alors les quelques commandes ci-dessous, en plus.

Le principe : on **réinstalle le fichier complet** livré avec la nouvelle
version, puis on laisse l'outil `certbot` y remettre lui-même les lignes du
certificat HTTPS. On ne recopie aucune ligne à la main.

> **Une seule chose est vraiment interdite ici** : taper
> `sudo systemctl reload nginx` **entre l'étape 2 et l'étape 4**. Le fichier
> qui vient d'être installé ne contient pas encore les lignes du certificat —
> les visiteurs en HTTPS tomberaient sur le mauvais site, avec un
> avertissement de sécurité du navigateur. La commande `sudo nginx -t` de
> l'étape 3, elle, ne fait que **relire** le fichier : elle ne change rien à
> ce qui tourne, et on peut la lancer autant de fois qu'on veut.

**Étape 0 — écrire l'adresse du site, une seule fois.** Dans la première
ligne ci-dessous, remplacer `ADRESSE-DU-SITE-A-REMPLACER` par l'adresse réelle
du site (celle qui figure dans la barre du navigateur, sans `https://`), puis
coller les trois lignes. Les commandes suivantes réutilisent cette adresse :
il n'y a plus rien à remplacer ensuite.

```bash
DOMAINE=ADRESSE-DU-SITE-A-REMPLACER
valeur_ok() { case "$1" in ""|*" "*|*"<"*|*">"*|*/*|*:*|*example*|*REMPLACER*) echo "STOP : « $1 » n'est pas une adresse de site. Reprendre l'étape 0." >&2; return 1;; esac; }
valeur_ok "$DOMAINE" && echo "OK : le site est $DOMAINE"
```

*À voir :* une ligne « OK : le site est … » avec la bonne adresse. Si la
ligne commence par **STOP**, l'adresse n'a pas été remplacée : recommencer
l'étape 0. Tant qu'elle n'a pas répondu « OK », les étapes 2 et 4 refusent
d'écrire quoi que ce soit.

> **Si la connexion au serveur est coupée en cours de route**, l'adresse est
> oubliée : refaire l'étape 0 en vous reconnectant, puis reprendre là où vous
> en étiez.

**Étape 1 — mettre l'ancien fichier de côté.** À faire avant tout le reste :
c'est ce qui permet de revenir en arrière si quoi que ce soit se passe mal.

```bash
sudo mkdir -p /root/sauvegarde-nginx
sudo cp -a /etc/nginx/sites-available/ludotex /root/sauvegarde-nginx/ludotex.$(date +%Y%m%d-%H%M%S)
ls -l /root/sauvegarde-nginx/
```

*À voir :* un fichier daté du jour apparaît dans la liste. Ne pas continuer
sans l'avoir vu.

**Étape 2 — installer le nouveau fichier.** Rien à remplacer : l'adresse
vient de l'étape 0.

```bash
sudo cp /opt/ludotex/deploy/nginx-ludotex.conf /etc/nginx/sites-available/ludotex
valeur_ok "$DOMAINE" && sudo sed -i "s/pret\.example\.fr/$DOMAINE/g" /etc/nginx/sites-available/ludotex
sudo grep -n 'example.fr' /etc/nginx/sites-available/ludotex
sudo grep -n 'server_name' /etc/nginx/sites-available/ludotex
sudo grep -c "server_name $DOMAINE;" /etc/nginx/sites-available/ludotex
```

*À voir :* la troisième commande n'affiche **rien du tout** ; la quatrième
affiche **une seule ligne** ; la dernière affiche **`1`**. Sinon, ne pas
aller plus loin : le site continue de fonctionner sur l'ancienne
configuration tant qu'on ne recharge rien. Reprendre à l'étape 0, ou remettre
la sauvegarde de l'étape 1 (voir « Si ça ne marche pas »).

**Étape 3 — vérifier, sans rien appliquer.**

```bash
sudo nginx -t
```

*À voir :* deux lignes se terminant par `syntax is ok` et
`test is successful`. Tant qu'on ne les voit pas, le site continue de
fonctionner normalement sur l'ancienne configuration : on a tout le temps de
corriger.

**Étape 4 — remettre le certificat HTTPS.** L'adresse vient toujours de
l'étape 0 :

```bash
valeur_ok "$DOMAINE" && sudo certbot --nginx -d "$DOMAINE" --redirect
```

*À voir :* l'outil signale que le certificat existe déjà et propose un choix
numéroté. **Répondre `1`** (réinstaller le certificat existant). Ne jamais
répondre `2` : en fabriquer un nouveau ne sert à rien et le fournisseur limite
le nombre de demandes.

**Étape 5 — confirmer.**

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Puis ouvrir le site dans un navigateur : il doit s'afficher normalement, avec
le cadenas.

#### Le même geste pour le site de formation

Si le serveur porte aussi le site de formation, faire les cinq étapes pour
lui **avant** la production : c'est le même geste, sur un site dont l'arrêt
ne gêne personne. Les commandes ne sont **pas** celles de la production, avec
un mot changé : les voici en entier. L'adresse du site de formation s'écrit,
elle aussi, une seule fois, à l'étape 0.

> **Ne pas adapter les commandes de la production à la main.** Le fichier de
> la formation contient déjà le mot `formation` : la commande de la
> production y fabriquerait une adresse en double
> (`formation.formation.…`), et le contrôle `example.fr` ne le verrait pas.
> Et le dossier `/opt/ludotex` est **le même** pour les deux sites.

**Étape 0 — écrire l'adresse du site de formation, une seule fois.**
Remplacer `ADRESSE-FORMATION-A-REMPLACER` par l'adresse du site de formation,
en entier, sans `https://` :

```bash
DOMAINE_FORMATION=ADRESSE-FORMATION-A-REMPLACER
valeur_ok() { case "$1" in ""|*" "*|*"<"*|*">"*|*/*|*:*|*example*|*REMPLACER*) echo "STOP : « $1 » n'est pas une adresse de site. Reprendre l'étape 0." >&2; return 1;; esac; }
valeur_ok "$DOMAINE_FORMATION" && echo "OK : le site de formation est $DOMAINE_FORMATION"
```

*À voir :* « OK : le site de formation est … », avec la bonne adresse.

**Étape 1 — mettre l'ancien fichier de côté.**

```bash
sudo mkdir -p /root/sauvegarde-nginx
sudo cp -a /etc/nginx/sites-available/ludotex-formation /root/sauvegarde-nginx/ludotex-formation.$(date +%Y%m%d-%H%M%S)
ls -l /root/sauvegarde-nginx/
```

**Étape 2 — installer le nouveau fichier.**

```bash
sudo cp /opt/ludotex/deploy/nginx-ludotex-formation.conf /etc/nginx/sites-available/ludotex-formation
valeur_ok "$DOMAINE_FORMATION" && sudo sed -i "s/formation\.pret\.example\.fr/$DOMAINE_FORMATION/g" /etc/nginx/sites-available/ludotex-formation
sudo grep -n 'example.fr' /etc/nginx/sites-available/ludotex-formation
sudo grep -n 'server_name' /etc/nginx/sites-available/ludotex-formation
sudo grep -c "server_name $DOMAINE_FORMATION;" /etc/nginx/sites-available/ludotex-formation
```

*À voir :* rien pour la première recherche ; une seule ligne pour la
deuxième ; **`1`** pour la dernière.

**Étape 3 — vérifier, sans rien appliquer.**

```bash
sudo nginx -t
```

**Étape 4 — remettre le certificat HTTPS** (répondre `1`) :

```bash
valeur_ok "$DOMAINE_FORMATION" && sudo certbot --nginx -d "$DOMAINE_FORMATION" --redirect
```

**Étape 5 — confirmer.**

```bash
sudo nginx -t && sudo systemctl reload nginx
```

#### Le fichier « attrape-tout »

Un troisième fichier, `deploy/nginx-attrape-tout.conf`, ferme toute visite
qui ne vise ni le site ni la formation (robots qui balaient les adresses du
serveur). Il n'a ni adresse à remplacer, ni certificat : sa mise à jour tient
en trois commandes, sans risque pour les deux sites.

```bash
sudo cp -a /etc/nginx/sites-available/attrape-tout /root/sauvegarde-nginx/attrape-tout.$(date +%Y%m%d-%H%M%S)
sudo cp /opt/ludotex/deploy/nginx-attrape-tout.conf /etc/nginx/sites-available/attrape-tout
sudo nginx -t && sudo systemctl reload nginx
```

Sa **toute première** installation est un geste à part, décrit dans
`docs/notes-de-deploiement.md` du dépôt, à la version qui l'apporte.

#### Si ça ne marche pas

- **Une commande répond « STOP : … n'est pas une adresse de site »** : rien
  n'a été écrit. L'adresse de l'étape 0 est restée celle de l'exemple, ou a
  été tapée avec `https://`, des espaces ou des chevrons. Refaire l'étape 0
  avec l'adresse seule (par exemple `jeux.monasso.fr`), puis reprendre.
- **Une commande répond `valeur_ok: command not found`** : la connexion au
  serveur a été coupée, ou une nouvelle fenêtre a été ouverte, et l'étape 0
  est oubliée. Rien n'a été écrit. Refaire l'étape 0, puis reprendre.
- **La dernière commande de l'étape 2 n'affiche pas `1`** : l'adresse n'est
  pas en place. Ne pas aller plus loin : rien n'est cassé tant qu'on ne
  recharge pas. Reprendre l'étape 2 **depuis la copie** (`sudo cp …`).
- **`sudo nginx -t` affiche une erreur.** Rien n'est cassé : le site tourne
  toujours sur l'ancienne configuration. Le message indique le numéro de
  ligne en cause. En cas de doute, revenir en arrière (ci-dessous) et
  demander de l'aide au référent technique.
- **Le site ne répond plus, ou le navigateur affiche un avertissement de
  sécurité.** Revenir à l'état d'avant avec le fichier mis de côté à
  l'étape 1 :
  ```bash
  ls -l /root/sauvegarde-nginx/
  sudo cp -a /root/sauvegarde-nginx/ludotex.LE-FICHIER-DATÉ /etc/nginx/sites-available/ludotex
  sudo nginx -t && sudo systemctl reload nginx
  ```
  Pour le site de formation, même chose avec `ludotex-formation` aux deux
  endroits de la deuxième ligne.
- **`sudo grep -n 'server_name'` affiche `formation.formation.…`, ou une
  adresse qui n'est pas la bonne.** Le mauvais motif a été employé à
  l'étape 2. Rien n'est cassé tant qu'on n'a pas rechargé : reprendre
  l'étape 2 **depuis la copie** (`sudo cp …`), avec la commande exacte du
  site concerné.
- **Une page semble cassée après coup** (bouton sans effet, image absente) :
  ouvrir la console du navigateur (touche F12, onglet « Console ») et
  chercher une ligne commençant par « Refused to », ou contenant « violates
  the following Content Security Policy directive ». Elle signale une
  protection trop stricte, à signaler au référent technique — et revenir en
  arrière en attendant.
- **`certbot` répond que le domaine est introuvable** : l'adresse tapée ne
  correspond pas au certificat installé. La liste des adresses connues
  s'obtient par `sudo certbot certificates`.

Dans les deux cas, le schéma des bases de données se met à jour tout seul au
redémarrage du service (migrations automatiques) : aucune perte de données à
prévoir.

## 13. Exploitation courante

- **Renouveler le jeton bénévole** chaque année : se fait entièrement depuis
  `/admin` → « Accès bénévole » (voir [Guide administrateur](Guide-Admin)),
  sans avoir besoin de toucher au serveur.
- **Consulter les journaux** de l'application (utile en cas de souci) : via
  la commande `journalctl` sur le serveur.
- **Mot de passe administrateur oublié** : voir ci-dessous.
- **Mises à jour automatiques du système** et **surveillance** : voir
  « Mises à jour automatiques du système » plus bas, avant le § 14.

### Mot de passe administrateur oublié

L'application n'envoie rien par e-mail (elle ne conserve aucune adresse). Le
remplacer demande un accès au serveur. **Faire d'abord une sauvegarde** (voir
section 11), puis :

```bash
cd /opt/ludotex
sudo -u pretjeux .venv/bin/python scripts/reinitialiser_mot_de_passe.py
```

Pour le **site de formation**, ajouter à la fin de la même commande :
`--env /etc/ludotex-formation.env`.

La commande affiche d'abord la base qu'elle va modifier (`Base visée : …`) :
vérifier qu'il s'agit bien de la bonne, puis répondre `o`. Elle demande
ensuite le nouveau mot de passe deux fois ; rien ne s'affiche pendant la
frappe, c'est normal. Elle répond `Mot de passe admin remplacé.` : le nouveau
mot de passe fonctionne aussitôt, **sans redémarrer** le site, et l'ancien ne
fonctionne plus.

#### Si ça ne marche pas

- **`Cette base n'existe pas`** : la commande n'a rien créé ni modifié. Elle
  a été lancée depuis un autre dossier que `/opt/ludotex`, ou avec un mauvais
  fichier après `--env`. Recommencer en recopiant les deux lignes ci-dessus.
- **`Mot de passe trop court`** : 8 caractères au moins. Rien n'a été
  modifié ; relancer la commande.
- **`Les deux saisies ne correspondent pas`** : rien n'a été modifié ;
  relancer la commande.
- Modifier le fichier `.env` ou relancer le script d'installation **ne
  change pas** un mot de passe existant : c'est cette commande qu'il faut.
- **Maintenance du serveur** : il est recommandé qu'une personne référente
  technique s'occupe des mises à jour de sécurité du système
  d'exploitation et surveille que les sauvegardes se déroulent bien.

### Mises à jour automatiques du système

**Le serveur se met à jour tout seul.** Sur Debian et Ubuntu, les correctifs
de sécurité du système s'installent chaque jour sans que personne n'intervienne
(les paquets `unattended-upgrades` et `needrestart`). Quand un correctif
touche un composant utilisé par l'application, **le serveur redémarre
lui-même les services concernés** : l'application et le site de formation,
et aussi nginx, qui est arrêté puis relancé. Constaté en production : plus de
quarante démarrages de l'application depuis juillet, dont tous ne sont pas des
mises à jour faites à la main — le 12 septembre à 6 h 58, par exemple, c'est
le système qui a tout redémarré, sans que personne y ait touché.

Hors événement, c'est le bon réglage : un VPS que personne n'administre au
quotidien doit recevoir ses correctifs de sécurité. **Pendant l'événement**,
c'est une coupure de quelques secondes qui peut tomber au pire moment — et,
conséquence moins visible, **un code mis sur le serveur sans passer par la
mise à jour décrite au § 12 serait mis en service par ce redémarrage**, sans
que personne l'ait voulu.

**La veille de l'événement**, suspendre les deux minuteries qui déclenchent ces
mises à jour :

```bash
sudo systemctl stop  apt-daily-upgrade.timer apt-daily.timer
systemctl is-active apt-daily-upgrade.timer apt-daily.timer   # doit répondre deux fois « inactive »
```

**Après l'événement**, les rétablir :

```bash
sudo systemctl start apt-daily-upgrade.timer apt-daily.timer
systemctl is-active apt-daily-upgrade.timer apt-daily.timer   # doit répondre deux fois « active »
```

**Pourquoi ce geste est écrit ici** : pour que personne ne le prenne pour un
réglage oublié et ne le « nettoie » plus tard. Il ne change rien de permanent
au serveur : il retarde seulement les correctifs de quelques jours. Si le
serveur redémarre entre-temps (panne, intervention de l'hébergeur), les
minuteries repartent d'elles-mêmes — relancer la première commande de
vérification le matin de l'événement.

### Surveillance : il n'y a aucune alerte

**Si l'application tombe, personne n'est prévenu** : le dépôt ne contient
aucun mécanisme d'alerte (ni courriel, ni SMS, ni sonde). Le bureau l'apprend
par un bénévole qui constate que le scan ne marche plus.

Le geste minimal, pendant l'événement : **ouvrir l'adresse du site suivie de
`/sante` depuis un téléphone**, de temps en temps et chaque matin. Elle doit
afficher `{"statut":"ok","version":"…"}`. La commande `systemctl show ludotex
-p Restart -p RestartUSec` confirme que systemd relance l'application après
un arrêt, trois secondes plus tard, sans limite de tentatives.

**Piste, à décider par le bureau** : une *sonde externe gratuite*, qui
interroge `/sante` à intervalles réguliers depuis Internet et prévient par
courriel quand la réponse manque. Elle n'envoie aucune donnée à qui que ce
soit (`/sante` ne publie que « ok » et le numéro de version, déjà public), mais
c'est un service extérieur de plus à créer et à garder : ce n'est donc pas
installé, et c'est une décision à prendre.

## 14. Mesurer les temps de réponse après une mise en situation

Depuis la version qui suit ce guide, chaque ligne des journaux nginx porte
deux durées : le temps total de la requête (`rt=`) et le temps qu'a mis
l'application elle-même à répondre (`uct=`). Après un événement, cela permet
de savoir si un ressenti de lenteur vient du serveur ou d'autre chose (wifi de
la salle, téléphone).

Chaque site a son propre journal : `/var/log/nginx/ludotex-access.log` pour
le site de prêt, `/var/log/nginx/ludotex-formation-access.log` pour le site de
formation. Les mesures de l'un ne se mêlent donc pas à celles de l'autre.

Sur le serveur, la commande suivante calcule, pour toutes les visites des
écrans de prêt (`/pret/…`) du site de prêt, le temps de réponse **médian** (la moitié des
visites sont plus rapides) et le temps du **95ᵉ centile** (19 visites sur 20
sont plus rapides que cette valeur — c'est lui qui révèle les cas les plus
lents, qu'une moyenne masquerait). À copier-coller tel quel :

```bash
awk '/ \/pret\// { for (i=1; i<=NF; i++) if ($i ~ /^rt=/) { split($i, a, "="); print a[2] } }' /var/log/nginx/ludotex-access.log \
  | sort -n \
  | awk '{ v[NR]=$1 } END {
      if (NR == 0) { print "Aucune visite /pret/ trouvée dans ce journal."; exit }
      med = (NR % 2) ? v[(NR+1)/2] : (v[NR/2] + v[NR/2+1]) / 2
      p95 = v[(int(NR * 0.95) < 1) ? 1 : int(NR * 0.95)]
      printf "Visites /pret/ analysées : %d\nTemps de réponse médian : %.3f s\nTemps de réponse du 95e centile : %.3f s\n", NR, med, p95
    }'
```

> Cette commande ne lit que le journal **du jour** : les jours précédents sont
> dans les fichiers tournés (`ludotex-access.log.1`, puis `….2.gz`, etc., 14
> jours au plus). Pour le site de formation, remplacer le nom du fichier par
> `ludotex-formation-access.log`. Les visites d'avant la séparation des deux
> sites sont dans l'ancien `/var/log/nginx/access.log` et ses archives,
> production et formation mêlées : leur chiffre ne distingue pas les deux.

## 15. Mesurer la vitesse du scan sur un téléphone

Les durées de la section précédente ne disent rien de ce qui se passe **dans
le téléphone** : le temps d'allumage de la caméra, la mise au point, et le
travail de décodage du QR code. C'est souvent là que se loge un ressenti de
« ça cherche longtemps » alors que le serveur répond en quelques millisecondes.

Pour le mesurer, ouvrir l'adresse du scanner en ajoutant `?debug=1` à la fin :

```
https://votre-domaine/scanner?debug=1
```

Une ligne de chiffres apparaît sous le message **Visez un QR code…** :

| Ce qui est affiché | Ce que cela veut dire |
| --- | --- |
| `caméra 1280×720` | la définition d'image que le téléphone fournit réellement |
| `analyse 640×360` | la définition réellement examinée pour y chercher un QR code |
| `jsQR 18.4 ms` | le temps moyen d'un essai de lecture |
| `1re image à 900 ms` | le délai entre l'ouverture de la page et le premier essai — c'est le temps d'allumage de la caméra et de mise au point |

Un `jsQR` en dessous de 40 ms tient la cadence : le scan paraît instantané.
Au-delà de 150 ms, le téléphone n'a plus que quelques essais par seconde et
la caméra semble figée.

Pour comparer plusieurs téléphones, scanner une dizaine d'étiquettes avec
chacun et noter ces chiffres. Ils restent **sur le téléphone** : rien n'est
envoyé au serveur, rien n'est enregistré.

Sans `?debug=1`, aucune mesure n'est faite et rien ne s'affiche : les
bénévoles ne voient jamais cette ligne.

### Si ça ne marche pas

- **Aucune ligne de chiffres n'apparaît** : vérifier que l'adresse se termine
  bien par `?debug=1` (et non `?debug=0`, ni `&debug=1` s'il n'y a pas d'autre
  paramètre). La ligne n'apparaît qu'une fois la caméra autorisée.
- **La caméra ne démarre pas du tout** : l'adresse doit commencer par
  `https://` — les navigateurs refusent la caméra sur une connexion non
  chiffrée. Voir aussi *Le QR code ne scanne pas* dans la [FAQ](FAQ).
- **Les chiffres ne bougent plus** : revenir sur la page et la recharger. La
  mesure s'arrête dès qu'un QR code est reconnu, au moment où l'écran de prêt
  s'ouvre.

## Pour aller plus loin

Le détail technique complet (commandes exactes) reste dans
`docs/deploiement.md` du dépôt, à destination de la personne qui exécute le
déploiement.
