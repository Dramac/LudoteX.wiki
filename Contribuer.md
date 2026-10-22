# Contribuer

Cette page s'adresse à toute personne (ou assistant IA) qui reprend le code
de l'application. Elle donne un point d'entrée rapide ; la documentation
technique de référence complète reste dans le dépôt, notamment
`docs/specification.md` (conception générale), `docs/conception-tournois.md`,
`docs/conception-planning.md`, `docs/deploiement.md` et `docs/guide-developpeur.md`.

## Stack technique

- **Backend** : Python + [FastAPI](https://fastapi.tiangolo.com/), servi par
  `uvicorn`.
- **Base de données** : SQLite (largement suffisante pour la charge réelle
  de l'événement), ouverte en mode WAL pour gérer les écritures simultanées
  de plusieurs bénévoles.
- **Front** : pages rendues côté serveur avec **Jinja2** (peu de
  JavaScript, sauf pour le scanner caméra et la grille du planning).
- **Écran d'accueil** : l'application peut être ajoutée à l'écran d'accueil
  d'un téléphone pour un lancement en un tap, sans passer par un store
  d'applications.
- **Déploiement cible** : VPS Debian/Ubuntu, HTTPS via Let's Encrypt (voir
  [Déploiement](Deploiement)).

## Conventions du projet

- **Langue du code : français** — variables, fonctions, colonnes de base de
  données, commentaires et messages affichés sont en français (à
  l'exception de quelques noms imposés par FastAPI/SQLite comme `request`
  ou `conn`).
- **Séparation stricte des responsabilités** :
  - `app/models.py` — schéma SQL uniquement, aucune logique.
  - `app/db.py` — ouverture de connexion et initialisation.
  - `app/services.py` — toute la logique métier et les requêtes SQL.
  - `app/routes/*.py` — uniquement du HTTP : lire les paramètres, appeler
    les services, rendre un gabarit. Jamais de SQL ni de logique métier
    directement dans une route.
  - `app/templates/*.html` — présentation (Jinja2).
  - `app/static/` — CSS et JS.
- Les modules **Tournois** et **Planning bénévole** suivent la même
  organisation, mais dans leurs propres sous-paquets (`app/tournoi/`,
  `app/planning/`) avec leur propre base de données SQLite, séparée de
  celle des prêts.

## Trois bases de données, volontairement séparées

| Base | Rôle |
|---|---|
| `data/pret-jeux.db` | Catalogue, exemplaires, prêts, pochettes, paramètres — **aucune donnée personnelle dans le modèle de données** ; les champs libres qui pourraient malgré tout en recevoir une sont listés dans [RGPD](Rgpd) |
| `data/tournoi.db` | Tournois, inscriptions (pseudo + code), rencontres — un pseudo peut être un vrai nom |
| `data/planning.db` | Événements, postes, créneaux, bénévoles, disponibilités, affectations — **seule base avec des données personnelles** |

Aucune clé étrangère ne relie ces trois bases entre elles. Voir
[RGPD](Rgpd) pour la raison de ce cloisonnement.

## Structure du dépôt

```
ludotex/
├── app/
│   ├── main.py          # point d'entrée FastAPI
│   ├── models.py        # schéma SQLite (base de prêt)
│   ├── db.py             # init + accès base + migrations
│   ├── services.py       # logique métier du prêt
│   ├── auth.py            # jeton bénévole + limitation de débit
│   ├── admin_auth.py      # mot de passe admin
│   ├── modules.py         # visibilité des modules (Fonctionnalités)
│   ├── etiquettes.py      # dessin des étiquettes QR
│   ├── exports.py         # exports Excel / PDF des stats
│   ├── routes/            # catalogue, pret, scanner, stats, acces, admin, live
│   ├── tournoi/            # module Tournois (base, modèles, services, routes séparés)
│   ├── planning/            # module Planning bénévole (idem)
│   ├── static/              # CSS, JS (dont jsQR pour le scanner)
│   └── templates/            # pages Jinja2
├── scripts/
│   ├── import_csv.py    # import / mise à jour du catalogue
│   └── generate_qr.py   # génération des QR (PNG + planche A4)
├── deploy/               # systemd, nginx, script de sauvegarde
├── data/                  # bases SQLite (non versionnées)
├── docs/                   # spécification, conception, déploiement…
├── tests/                   # test_services, test_routes, test_tournoi, test_planning
├── wiki/                     # ce wiki
├── requirements.txt
└── .env.example
```

## Lancer en local

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # puis éditer .env (jeton, chemin base, domaine)
python -m app.db              # initialise les bases SQLite vides
python -m scripts.import_csv <catalogue.csv>   # (optionnel) importe le catalogue
uvicorn app.main:app --reload
```

> Le scanner caméra exige un contexte sécurisé (HTTPS ou `localhost`). Pour
> tester le scan depuis un smartphone (pas seulement depuis l'ordinateur),
> exposer `uvicorn` via un tunnel HTTPS (type Cloudflare Tunnel ou ngrok).
> Le déploiement définitif sur VPS est détaillé dans
> [Déploiement](Deploiement).

## Lancer les tests

```bash
python -m pytest -q
```

La suite de tests couvre la logique métier (`tests/test_services.py`, base
en mémoire) et les routes HTTP (`tests/test_routes.py`, via `TestClient`,
base temporaire par test), ainsi que des fichiers dédiés pour les modules
Tournois et Planning bénévole. Elle est verte à chaque étape validée.

## Workflow git

Particularité de ce projet : le code est actuellement développé avec
l'aide d'un assistant IA qui **n'a pas d'accès direct pour pousser sur
GitHub** (pas de connecteur GitHub ni de CLI `gh` dans son environnement).

- L'assistant modifie les fichiers et commit **en local**.
- C'est **Simon** qui exécute `git push` depuis son terminal, après avoir
  validé chaque étape.
- Le dépôt distant est configuré en **HTTPS**, avec authentification par
  jeton d'accès personnel côté terminal de Simon — ce jeton ne transite
  jamais par la conversation avec l'assistant.

Ce même principe s'applique à ce wiki : une fois les pages rédigées dans le
dossier `wiki/`, c'est le propriétaire qui exécute
`git add . && git commit -m "..." && git push` depuis ce dossier pour les
publier sur GitHub.

## Sécurité du dépôt

Ne **jamais** committer : le jeton bénévole, le fichier `.env`, ou les
bases de données SQLite de production. Ces éléments sont exclus par
`.gitignore`. Utiliser `.env.example` comme modèle pour un nouvel
environnement.

## Pour aller plus loin

- `docs/specification.md` — ce que fait LudoteX et pourquoi : règles métier,
  invariants, périmètre, et un renvoi vers la note de conception de chaque
  module.
- `docs/conception-tournois.md` et `docs/conception-planning.md` — les
  notes de conception détaillées des deux modules ajoutés.
- `docs/guide-developpeur.md` — un point d'entrée plus
  détaillé pour reprendre le code, avec le détail du flux d'une requête et
  des recettes pour étendre le projet.
