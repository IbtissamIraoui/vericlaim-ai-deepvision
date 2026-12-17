# VeriClaim AI — DeepVision

**Instruction traçable des sinistres automobiles par agents d'IA multimodaux.** Chaque décision ne s'appuie que sur des preuves extraites des pièces du dossier (photos, devis, déclaration vocale), et chaque preuve est citée jusqu'à sa source.

Projet réalisé pour l'**AXA HackShield Graduate Hackathon 2026**, track Data & AI (décembre 2026), sur données synthétiques uniquement.

![Vue d'ensemble](docs/screenshots/vue-ensemble.jpg)

## Ce que fait le système

1. **Déclaration** : formulaire et pièces téléversées (photo, devis PDF ou scanné, message vocal), vérifiées à l'entrée (signature, taille, SHA-256, SVG nettoyé puis rasterisé).
2. **Agents spécialisés en parallèle** (LangGraph) :
   - **Vision** : localisation du dommage par OpenCV, pièce nommée par un modèle de vision, côté retenu seulement si 3 votes sur 3 sont unanimes ;
   - **Documents** : texte, PDF et scans par OCR local (RapidOCR), extraction des champs métier avec leur provenance ;
   - **Audio** : transcription horodatée ; date et montant cités à l'instant où ils sont dits (aucune analyse d'émotion ou de mensonge) ;
   - **Formulaire** : normalisation de la déclaration.
3. **EvidenceStore** : preuves validées, citables par identifiant (`fichier#localisateur`), relations « soutient / contredit ».
4. **Contrat, fraude, cohérence** : clauses retrouvées et citées, signaux de risque expliqués (jamais présentés comme une fraude établie), contradictions entre pièces.
5. **Arbitre déterministe et pare-feu de citations** : une citation absente de l'EvidenceStore renvoie le dossier en revue humaine.
6. **Revue humaine** : le gestionnaire confirme, modifie ou demande des pièces ; le jeton de revue reste côté serveur.

## Captures

| Graphe des preuves (revue fraude) | Revue humaine |
|---|---|
| ![Graphe des preuves](docs/screenshots/graphe-des-preuves.jpg) | ![Revue humaine](docs/screenshots/revue-humaine.jpg) |
| **Centre multi-agents** | **Laboratoire OCR** |
| ![Centre multi-agents](docs/screenshots/centre-multi-agents.jpg) | ![Laboratoire OCR](docs/screenshots/lab-ocr.jpg) |

Mode clair :

![Mode clair](docs/screenshots/mode-clair.jpg)

## Résultats mesurés

- **4 dossiers officiels** : décisions, routage et citations conformes à 100 % (évaluation recalculée en direct ; 4 dossiers ne prouvent pas la généralisation).
- **Tests** : 165 tests backend (pytest, version d'intégration du 11/12/2026) et 60 tests de bout en bout Playwright (desktop et mobile) sur la version finale.
- **Audit QA et sécurité indépendant** : architecture, 10 interfaces, sécurité (OWASP), 17 anomalies classées et scénarios de concurrence rejouables — voir [docs/multimodal/audit-qa](docs/multimodal/audit-qa/README.md).

## Stack

Python 3.12, FastAPI, LangGraph, MongoDB 8, Pydantic · OpenCV, RapidOCR, modèles OpenAI (vision, transcription) · Next.js 16, React, TypeScript, Tailwind CSS 4, TanStack Query, React Flow · Playwright, pytest.

## Lancer le projet

Prérequis : Python 3.12, Node.js, Docker.

```powershell
docker compose up -d mongodb
python -m venv .venv
.venv\Scripts\pip install -e ".[test]"
copy .env.example .env          # renseigner REVIEW_API_TOKEN (et les clés OpenAI si besoin)
.venv\Scripts\uvicorn backend.api.main:app --port 8000
```

Dans un second terminal :

```powershell
cd frontend
npm ci
# frontend/.env.local : REVIEW_API_TOKEN=<même valeur que dans .env>
npm run build
npm run start -- -p 3001
```

Puis ouvrir http://localhost:3001 (le proxy de revue n'accepte que le port 3001 par défaut, voir `REVIEW_ALLOWED_HOSTS`). Sans clé OpenAI, les agents s'abstiennent proprement au lieu d'inventer.

## Équipe et contributions

- **Ibtissam Iraoui** : agents multimodaux (vision, OCR et documents, audio), interface Next.js (10 interfaces, thèmes, graphe des preuves, revue humaine), tests Playwright, audit QA et sécurité.
- **Douaa** : cœur de décision (EvidenceStore, contrat, fraude, cohérence, arbitre), API, persistance MongoDB et intégration finale.

Le sujet, le contrat EvidenceStore et les données synthétiques viennent du kit du hackathon : voir [HACKATHON_KIT.md](HACKATHON_KIT.md).

## Avertissement

Prototype de recherche sur données synthétiques : aucune décision d'assurance réelle, aucune donnée personnelle. Un indicateur de risque n'est jamais une preuve de fraude. Photo du scanner : Hyundai Motor Group (Pexels, licence gratuite), dégâts ajoutés pour l'illustration.
