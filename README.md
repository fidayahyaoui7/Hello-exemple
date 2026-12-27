# CVMatch — Assistant intelligent de recrutement

![Flutter](https://img.shields.io/badge/Flutter-Android-02569B?logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)
![NLP + LLM](https://img.shields.io/badge/IA-NLP%20%2B%20LLM-6C5B7B)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)

[![Voir la démo](https://img.shields.io/badge/▶%20Voir%20la%20démo-Google%20Drive-F28F3B?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1MGdMzJfQfK8pFZ4Xs8JluaUNuhlFX-Sr?usp=sharing)

Application **Android (Flutter)** + **API Python (FastAPI)** : importez votre CV (PDF), collez ou importez une offre d'emploi (texte ou lien) et obtenez un **score de correspondance explicable**, les **compétences manquantes** et des **conseils personnalisés** pour améliorer votre CV.

> Projet n°3 — *Développement Mobile 2026* · Encadrement : **Dr-Ing. Amina JARRAYA**

---

## Sommaire

1. [Démo](#1-démo)
2. [Le problème et la solution](#2-le-problème-et-la-solution)
3. [Fonctionnalités](#3-fonctionnalités)
4. [Architecture](#4-architecture)
5. [Chaîne de traitement et calcul du score](#5-chaîne-de-traitement-et-calcul-du-score)
6. [Application mobile](#6-application-mobile)
7. [API](#7-api)
8. [Modèle de données](#8-modèle-de-données)
9. [Installation et lancement](#9-installation-et-lancement)
10. [Tests et intégration continue](#10-tests-et-intégration-continue)
11. [Mode dégradé, sécurité et confidentialité](#11-mode-dégradé-sécurité-et-confidentialité)
12. [Structure du dépôt](#12-structure-du-dépôt)
13. [Documentation détaillée](#13-documentation-détaillée)
14. [Organisation du travail](#14-organisation-du-travail)
15. [Équipe](#15-équipe)

---

## 1. Démo

**[▶ Voir la démonstration de l'application (Google Drive)](https://drive.google.com/drive/folders/1MGdMzJfQfK8pFZ4Xs8JluaUNuhlFX-Sr?usp=sharing)**

Le dossier contient les enregistrements de la démonstration : import d'un CV, saisie d'une offre, score, compétences manquantes et conseils.

Parcours de la démo en 5 étapes :

| # | Étape | Ce que l'on voit |
|---|-------|------------------|
| 1 | Importer un CV PDF | les compétences détectées apparaissent sous forme de puces |
| 2 | Coller une offre (ou un lien) | le champ de saisie, le bouton **Analyser** |
| 3 | Lancer l'analyse | l'écran de chargement, puis la page **Résultat** |
| 4 | Lire le résultat | jauge de score, détail par domaine, compétences acquises |
| 5 | Agir | onglets **Manquantes** et **Conseils**, export du rapport PDF |

![Les trois onglets de l'écran Résultat](docs/img/resultat.png)

---

## 2. Le problème et la solution

De nombreuses entreprises trient les candidatures avec des logiciels (**ATS**) qui écartent les CV ne contenant pas les bons mots-clés. Un candidat ne sait pas pourquoi il ne reçoit pas de réponse.

**CVMatch** compare un CV à une offre précise et répond à trois questions :

- *Quelle est la compatibilité de mon CV avec cette offre ?* → un **score de 0 à 100**, décomposé.
- *Que me manque-t-il ?* → les **compétences manquantes**, classées par importance.
- *Comment améliorer mon CV ?* → des **conseils concrets**, qui ne suggèrent jamais d'inventer une compétence.

---

## 3. Fonctionnalités

**Fonctionnalités du cahier des charges**

| Code | Fonctionnalité | Réalisation |
|------|----------------|-------------|
| F1 | Importation d'un CV PDF | sélecteur de fichier, contrôle de taille (5 Mo), extraction du texte |
| F2 | Extraction des compétences du CV | dictionnaire + LLM, avec **preuve** (la phrase du CV) |
| F3 | Analyse d'une offre d'emploi | même chaîne, depuis un texte ou un **lien** |
| F4 | Score de correspondance | preuve cherchée dans le CV (exacte, déduite, proche), embeddings pour les compétences hors dictionnaire ; score pondéré par l'importance |
| F5 | Compétences manquantes | triées par importance, avec les « bonus » à part |
| F6 | Recommandations | conseils générés par LLM, ou par règles en mode dégradé |

**Fonctionnalités ajoutées**

- Tableau de bord : évolution des scores, compétences à apprendre
- Historique des analyses (recherche, tri, suppression)
- Correction manuelle des compétences détectées
- Rapport PDF exportable
- Thème clair et sombre
- Anonymisation du CV et de l'offre avant tout envoi au LLM
- Suppression de toutes les données de l'utilisateur
- Mode dégradé si le LLM est indisponible

---

## 4. Architecture

![Architecture de CVMatch](docs/img/architecture.png)

Trois couches, chacune avec une responsabilité :

- **Application Flutter** : affiche les écrans et appelle l'API. *Aucune IA n'est embarquée* : l'application reste légère et testable.
- **API FastAPI** (`backend/app/main.py`) : valide les entrées (Pydantic), applique la limitation de débit et délègue aux services.
- **Services** (`backend/app/services/`) : un fichier par responsabilité (PDF, compétences, LLM, offre, score, conseils, rapport, anonymisation).

Côté mobile, le code suit lui aussi trois couches : **écran → `AnalysisProvider` (état) → `ApiService` (réseau Dio)**.

---

## 5. Chaîne de traitement et calcul du score

### 5.1 La chaîne de traitement

![Chaîne de traitement](docs/img/pipeline.png)

1. `POST /upload` : le PDF devient du texte, est anonymisé, puis les compétences sont extraites (dictionnaire + LLM, chaque compétence étant justifiée par une phrase du CV).
2. `POST /match` : l'offre suit le même chemin, ses compétences sont triées par importance, puis comparées à celles du CV (preuve exacte, déduite ou proche ; embeddings pour les compétences hors dictionnaire). Le score est pondéré par l'importance de chaque compétence, et détaillé par domaine.
3. `POST /advice` : les conseils sont générés à partir des écarts (LLM, ou règles si le LLM est indisponible). L'analyse est enregistrée dans l'historique.

### 5.2 Les échanges, de bout en bout

![Diagramme de séquence d'une analyse](docs/img/sequence-analyse.png)

### 5.3 Comment le score est calculé

![Calcul du score, avec un exemple chiffré](docs/img/score-calcul.png)

Pour **chaque compétence demandée**, on cherche la meilleure preuve dans le CV : exacte (1,0), déduite (1,0, par exemple *fastapi* implique *python*), proche (0,4, par exemple *react* et *angular*), ou, pour les compétences hors dictionnaire, par similarité d'embeddings. Le score vaut `100 × Σ(importance × couverture) ÷ Σ(importance)`. Les exigences pèsent de 1,0 à 0,7 selon leur place dans l'offre, et une compétence « serait un plus » pèse 0,35. Chaque score est donc **explicable** compétence par compétence.

### 5.4 L'intuition des embeddings

![Embeddings : des compétences proches ont des vecteurs proches](docs/img/embeddings.png)

Un embedding représente un texte par un vecteur de nombres : deux expressions de même sens (« apprentissage automatique » et « machine learning ») ont des vecteurs voisins. CVMatch s'en sert pour comparer les compétences qui ne figurent pas dans son dictionnaire.

---

## 6. Application mobile

![Écrans de l'application](docs/img/ecrans-mobile.png)

| Écran | Rôle |
|-------|------|
| **Accueil** (tableau de bord) | statistiques, évolution du score, compétences à apprendre |
| **Analyser** | import du CV, compétences détectées (touchez une puce pour voir la preuve), saisie de l'offre, bouton Analyser |
| **Résultat** | trois onglets : Score, Manquantes, Conseils ; copie du résumé et export PDF |
| **Historique** | analyses passées, avec recherche, tri et suppression |
| **Profil** | thème, adresse du serveur, suppression des données |

Technologies : Flutter, **Provider** (état), **Dio** (HTTP), `file_picker`, `fl_chart`, `shared_preferences`.

### 6.1 Maquettes de conception

![Maquettes de conception des écrans](docs/img/maquettes-conception.png)

### 6.2 Architecture du code mobile : trois couches

![Écran, provider, service, backend](docs/img/code-trois-couches.png)

Un écran n'appelle **jamais** le réseau directement : il appelle le `AnalysisProvider`, qui appelle `ApiService`. Quand la réponse arrive, le provider appelle `notifyListeners()` et les écrans se redessinent.

### 6.3 Navigation

![Navigation par onglets](docs/img/code-navigation.png)

### 6.4 Parcours d'une analyse dans l'application

![Du clic sur Importer à l'affichage du résultat](docs/img/code-parcours-analyse.png)

### 6.5 Le cycle de l'état

![Action, état, notifyListeners, écrans redessinés](docs/img/code-etat-provider.png)

### 6.6 Du JSON aux objets Dart

![fromJson transforme le JSON en objets typés](docs/img/code-json-vers-objets.png)

### 6.7 La fonction analyze()

![Organigramme de analyze()](docs/img/code-analyze.png)

### 6.8 La gestion des erreurs

![Traduction des erreurs techniques en messages clairs](docs/img/code-erreurs.png)

---

## 7. API

Documentation interactive (Swagger) : `http://localhost:8000/docs`

| Méthode | Route | Rôle |
|---------|-------|------|
| GET | `/health` | vérifier que l'API répond |
| POST | `/upload` | importer un CV PDF, renvoie `cv_id` et les compétences |
| GET | `/cv` | liste des CV de l'utilisateur |
| PUT | `/cv/{cv_id}/skills` | corriger les compétences d'un CV |
| DELETE | `/cv/{cv_id}` | supprimer un CV |
| POST | `/offer/from-url` | importer le texte d'une offre depuis un lien |
| POST | `/match` | score, compétences acquises et manquantes |
| POST | `/advice` | recommandations |
| GET | `/stats` | données du tableau de bord |
| GET | `/history` | historique des analyses |
| GET | `/history/{id}` | détail d'une analyse |
| GET | `/history/{id}/report.pdf` | rapport PDF |
| DELETE | `/history/{id}` | supprimer une analyse |
| DELETE | `/me` | supprimer toutes les données de l'utilisateur |
| GET | `/skills` | taxonomie de compétences |

L'utilisateur est identifié de façon **anonyme** par l'en-tête `X-Device-Id` (identifiant aléatoire généré par l'application) : aucun compte ni mot de passe.

---

## 8. Modèle de données

![Modèle de données](docs/img/modele-donnees.png)

Cinq tables : **user**, **cv**, **cv_skill** (compétences avec niveau et preuve), **job_offer** et **analysis** (score, résultat, conseils). Le texte du CV est stocké **anonymisé**. La base est SQLite en développement, PostgreSQL avec Docker.

---

## 9. Installation et lancement

### Prérequis

- Python 3.11+, Flutter (stable), Android Studio (émulateur) ou un téléphone Android
- Docker (facultatif)
- Une clé d'API LLM (facultative) : [Groq](https://console.groq.com) offre un accès gratuit

### Configuration (variables d'environnement)

| Variable | Rôle | Défaut |
|----------|------|--------|
| `LLM_KEY` (ou `GROQ_API_KEY`) | clé de l'API LLM ; **vide = mode dégradé** | vide |
| `LLM_URL` | adresse de l'API compatible OpenAI | `https://api.groq.com/openai/v1` |
| `LLM_MODEL` | modèle utilisé | `openai/gpt-oss-20b` |
| `DATABASE_URL` | base de données | SQLite locale |
| `CVMATCH_EMBEDDINGS` | `off` désactive les embeddings (repli lexical) | `on` |

Ne **jamais** commiter une clé : placez-la dans `backend/.env` (ignoré par Git) ou dans vos variables d'environnement.

### Backend, avec Docker (recommandé)

Créez à la racine du dépôt un fichier `.env` (ignoré par Git) :

```env
LLM_KEY=votre_cle          # facultatif : vide = mode dégradé
DB_PASSWORD=choisissez_un_mot_de_passe
```

puis lancez :

```bash
docker compose up --build
```

L'API et la base PostgreSQL démarrent ; ouvrez http://localhost:8000/docs.

### Backend, sans Docker

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install torch --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
$env:LLM_KEY="votre_cle"        # facultatif
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Le premier démarrage télécharge le modèle d'embeddings (environ 120 Mo).

### Application mobile

```powershell
cd mobile
flutter pub get
flutter run
```

- **Émulateur Android** : l'adresse par défaut `http://10.0.2.2:8000` désigne le PC hôte.
- **Téléphone réel** : lancez l'API avec `--host 0.0.0.0`, puis dans **Profil → adresse du serveur**, saisissez `http://IP-DU-PC:8000` (même réseau Wi-Fi).

---

## 10. Tests et intégration continue

```bash
cd backend && pytest --cov=app        # tests de l'API et de l'IA
cd mobile  && flutter test            # tests des modèles et des écrans
```

![Pipeline d'intégration continue](docs/img/ci.png)

À chaque `push` et chaque *pull request*, GitHub Actions exécute trois jobs : **backend** (tests, couverture minimale de 60 %), **docker** (validation du `docker-compose` et construction de l'image) et **mobile** (`flutter analyze` et `flutter test`).

---

## 11. Mode dégradé, sécurité et confidentialité

**Mode dégradé.** Si la clé LLM est absente ou si le LLM est en panne, rien ne plante : les compétences sont extraites par dictionnaire seul, les conseils sont générés par règles, et l'API renvoie `degraded: true`. L'application affiche alors un bandeau orange.

**Confidentialité.**

- CV et offre sont **anonymisés** (email, téléphone, liens) avant tout envoi à un LLM.
- Chaque compétence détectée est **justifiée** par une phrase du CV, ce qui limite les hallucinations.
- Identification anonyme de l'appareil, sans compte.
- Suppression d'une analyse, d'un CV ou de **toutes** les données (`DELETE /me`).

**Sécurité.**

- Aucune clé dans le code source : configuration par variables d'environnement.
- Contrôle du type et de la taille des fichiers (PDF, 5 Mo maximum).
- Limitation de débit sur les routes coûteuses.

**Éthique.** CVMatch est un outil d'aide au candidat : il informe et conseille, ne décide de rien, et ne suggère jamais d'inventer une compétence.

---

## 12. Structure du dépôt

```
cvmatch/
├── README.md
├── docker-compose.yml          ← API + PostgreSQL
├── .github/workflows/ci.yml    ← tests automatiques
├── docs/
│   ├── img/                    ← schémas de ce README
│   └── explications/           ← 12 documents d'explication détaillée
├── backend/                    ← Python, FastAPI
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app/
│   │   ├── main.py             ← routes HTTP
│   │   ├── schemas.py          ← contrat d'API (Pydantic)
│   │   ├── db.py               ← 5 tables SQLAlchemy
│   │   ├── config.py           ← variables d'environnement
│   │   ├── data/               ← taxonomie de compétences (JSON)
│   │   └── services/           ← PDF, compétences, LLM, offre, score, conseils, rapport…
│   └── tests/
└── mobile/                     ← Flutter
    ├── pubspec.yaml
    ├── lib/
    │   ├── main.dart
    │   ├── models/             ← JSON → objets Dart
    │   ├── services/           ← ApiService (Dio)
    │   ├── providers/          ← AnalysisProvider (état)
    │   ├── screens/            ← écrans
    │   └── widgets/            ← composants réutilisables
    └── test/
```

---

## 13. Documentation détaillée

Le dossier [`docs/explications/`](docs/explications) détaille chaque partie, pour comprendre le code avant de le présenter :

| Document | Sujet |
|----------|-------|
| [00 — Vue d'ensemble](docs/explications/00-vue-ensemble.md) | architecture et lancement |
| [01 — F1 Import du CV](docs/explications/01-F1-import-cv.md) | PDF vers texte |
| [02 — F2/F3 Compétences](docs/explications/02-F2-F3-extraction-competences.md) | dictionnaire, LLM, preuve |
| [03 — F4/F5 Score](docs/explications/03-F4-F5-score-et-manquantes.md) | similarité et pondération |
| [04 — F6 Recommandations](docs/explications/04-F6-recommandations.md) | conseils |
| [05 — Import par lien](docs/explications/05-import-offre-par-lien.md) | offre depuis une URL |
| [06 — Base de données](docs/explications/06-base-de-donnees-historique.md) | historique |
| [07 — Sécurité](docs/explications/07-securite-confidentialite.md) | confidentialité |
| [08 — DevOps](docs/explications/08-devops-docker-ci.md) | Docker et CI |
| [09 — Application mobile](docs/explications/09-application-mobile.md) | Flutter |
| [10 — Tests](docs/explications/10-tests.md) | stratégie de test |
| [11 — Questions du jury](docs/explications/11-questions-du-jury.md) | préparation à l'oral |

---

## 14. Organisation du travail

![Répartition des rôles dans le trinôme](docs/img/repartition-roles.png)

![Planning prévisionnel sur 8 semaines](docs/img/planning-gantt.png)

Méthode : une branche par fonctionnalité (`feature/...`), une *pull request* relue par un autre membre, des commits courts (`feat:`, `fix:`, `docs:`, `test:`), et une intégration continue qui bloque la fusion si un test échoue.

---

## 15. Équipe

| Rôle | Membre | Responsabilité |
|------|--------|----------------|
| **A — Mobile / UX** | Fida Yahyaoui | application Flutter : import, score, manquantes, conseils |
| **B — Backend / DevOps** | Rihab Fattani | API FastAPI, base de données, Docker, CI ; extension de l'application (tableau de bord, thème sombre) |
| **C — IA / NLP** | Emna Khelifi | extraction de compétences, score, prompts LLM, tests IA |

Encadrement : **Dr-Ing. Amina JARRAYA** — Projet Dev Mobile 2026.
