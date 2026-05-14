# FinAlert Shield AI — Structure complète du projet & Tech Stack

## 1. Vision globale

**FinAlert Shield AI** est un copilote financier prédictif pour PME marocaines.  
Il ne remplace pas un ERP ou un logiciel comptable : il ajoute une couche intelligente au-dessus des données existantes afin d’anticiper les tensions de trésorerie, expliquer les causes du risque et proposer des actions concrètes.

Le rapport de cadrage positionne déjà FinAlert Shield AI comme une solution d’alerte financière pour PME marocaines exposées aux tensions de trésorerie, aux retards de paiement, au risque de change, aux coûts importés et aux chocs de demande.

La promesse produit :

> Transformer des données financières brutes en prévisions, alertes, scores de risque, scénarios, emails, rapports et plans d’action.

---

## 2. Architecture complète en couches

```text
FinAlert Shield AI
│
├── 1. Data Sources
│   ├── Excel / CSV
│   ├── Factures clients
│   ├── Factures fournisseurs
│   ├── Paiements
│   ├── Relevés bancaires
│   ├── Charges fixes
│   ├── Projets / milestones
│   ├── ERP / outils comptables
│   └── Données externes économiques
│
├── 2. Frontend Web
│   ├── Dashboard dirigeant
│   ├── Import financier
│   ├── Cash flow forecast
│   ├── P&L analysis
│   ├── Clients & fournisseurs
│   ├── Scénarios IA
│   ├── Projets & milestones
│   ├── Rapports
│   ├── Emails IA
│   └── Assistant CFO
│
├── 3. Backend API
│   ├── Authentification
│   ├── Gestion entreprises/utilisateurs
│   ├── Gestion clients/fournisseurs
│   ├── Gestion factures/paiements
│   ├── Gestion charges/projets
│   ├── Calculs financiers
│   ├── Scénarios
│   ├── Rapports
│   ├── Emails
│   ├── Notifications
│   └── Orchestration IA
│
├── 4. Financial Engine
│   ├── Cash Flow Engine
│   ├── P&L Engine
│   ├── Margin Engine
│   ├── BFR Engine
│   └── KPI Engine
│
├── 5. AI Agents Layer
│   ├── Data & Privacy Agent
│   ├── Cash Flow Forecasting Agent
│   ├── Profitability & P&L Agent
│   ├── Risk Scoring Agent
│   ├── Scenario & Decision Agent
│   ├── Communication & Report Agent
│   └── Business Planning Agent
│
├── 6. Data Layer
│   ├── PostgreSQL
│   ├── Redis
│   ├── Object Storage
│   └── Vector Database
│
└── 7. External Services
    ├── Email provider
    ├── SMS / WhatsApp provider
    ├── Exchange rates API
    └── Public financial data sources
```

---

## 3. Agents IA consolidés

La structure corrigée utilise **7 agents IA principaux**, sans doublons.

| Agent final | Rôle | Agents/modules fusionnés |
|---|---|---|
| **Data & Privacy Agent** | Nettoyer, structurer et anonymiser les données | Data Cleaning + Privacy Guard + Import preparation |
| **Cash Flow Forecasting Agent** | Prévoir la trésorerie future | Cash Flow Generator + Forecasting Agent |
| **Profitability & P&L Agent** | Analyser rentabilité, charges et marges | P&L Analyzer + Margin Analysis |
| **Risk Scoring Agent** | Scorer clients, fournisseurs, factures, projets | Client Risk + Supplier Risk + Risk Scoring |
| **Scenario & Decision Agent** | Simuler les chocs et recommander des actions | Scenario Builder + Scenario Simulation + Action Planner |
| **Communication & Report Agent** | Générer emails, notifications et rapports | Email Agent + Notification Agent + Report Agent |
| **Business Planning Agent** | Propositions commerciales, acomptes, milestones | Proposal Builder + Project Timeline |

---

## 4. Détail des agents

### 4.1 Data & Privacy Agent

Responsabilités :

- importer Excel/CSV/PDF ;
- nettoyer les dates, montants et statuts ;
- supprimer les doublons ;
- classifier les transactions ;
- rapprocher factures et paiements ;
- détecter les valeurs manquantes ;
- anonymiser les noms clients/fournisseurs ;
- masquer ICE, RIB, adresses et identifiants ;
- préparer un contexte réduit pour le LLM.

---

### 4.2 Cash Flow Forecasting Agent

Responsabilités :

- calculer les entrées prévues ;
- calculer les sorties prévues ;
- prédire le solde futur ;
- estimer le cash runway ;
- détecter les dates critiques ;
- prévoir les risques à 15/30/60/90 jours ;
- expliquer les causes principales du risque.

---

### 4.3 Profitability & P&L Agent

Responsabilités :

- analyser chiffre d’affaires et charges ;
- calculer marge brute et marge nette ;
- détecter la baisse de marge ;
- identifier produits/services rentables ;
- comparer les périodes ;
- expliquer les causes d’une perte ou baisse de profit.

---

### 4.4 Risk Scoring Agent

Responsabilités :

- scorer les clients ;
- scorer les fournisseurs ;
- scorer les factures ;
- scorer les projets ;
- scorer les scénarios ;
- prioriser les risques.

Exemples de critères client :

- jours de retard ;
- montant dû ;
- factures ouvertes ;
- historique de paiement ;
- poids dans le chiffre d’affaires.

---

### 4.5 Scenario & Decision Agent

Responsabilités :

- simuler retard client ;
- simuler baisse ventes ;
- simuler hausse fournisseur ;
- simuler rejet de paiement ;
- simuler perte client majeur ;
- simuler nouveau projet ou recrutement ;
- calculer l’impact sur cash, marge et date critique ;
- proposer un plan d’action priorisé.

---

### 4.6 Communication & Report Agent

Responsabilités :

- générer relance client ;
- générer email banque ;
- générer email fournisseur ;
- générer notification interne ;
- générer rapport dirigeant ;
- générer rapport bancaire ;
- générer rapport cash flow ;
- générer résumé exécutif.

---

### 4.7 Business Planning Agent

Responsabilités :

- générer une proposition commerciale ;
- estimer la marge d’un projet ;
- recommander un acompte ;
- proposer un échéancier ;
- suivre les milestones ;
- relier milestones et paiements ;
- mesurer l’impact projet sur le cash.

---

## 5. Tech stack détaillé

### 5.1 Frontend

| Besoin | Technologie |
|---|---|
| Framework | Next.js |
| Langage | TypeScript |
| UI | Tailwind CSS |
| Composants | shadcn/ui |
| Graphiques | Recharts |
| Icons | Lucide React |
| Animations | Framer Motion |
| Formulaires | React Hook Form |
| Validation | Zod |
| Data fetching | TanStack Query |
| State léger | Zustand |
| Upload fichiers | React Dropzone |
| Tableaux | TanStack Table |

---

### 5.2 Backend

| Besoin | Technologie |
|---|---|
| API | FastAPI |
| Langage | Python |
| Validation | Pydantic |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Base principale | PostgreSQL |
| Cache/jobs | Redis |
| Background jobs | Celery ou RQ |
| Excel/CSV | Pandas + OpenPyXL |
| PDF | pdfplumber ou PyMuPDF |
| Rapports PDF | WeasyPrint ou ReportLab |
| Rapports DOCX | python-docx |
| Auth | JWT + RBAC |
| Logs | Loguru ou structlog |

---

### 5.3 IA / ML

| Besoin | Technologie |
|---|---|
| Prévision cash flow | Règles financières + Statsmodels/Prophet en version avancée |
| Anomalies | Isolation Forest, z-score, règles métier |
| Scoring risque | Scikit-learn + règles pondérées |
| Agents | LangGraph ou LangChain |
| LLM local | Ollama + Mistral/Llama/Qwen |
| LLM cloud optionnel | OpenAI, Mistral API, Azure OpenAI |
| RAG | LlamaIndex ou LangChain |
| Vector DB | ChromaDB pour MVP, Qdrant pour production |
| Embeddings | bge-m3, multilingual-e5, sentence-transformers |

---

### 5.4 Sécurité

| Besoin | Approche |
|---|---|
| Authentification | JWT |
| Autorisation | RBAC |
| Mot de passe | bcrypt/argon2 |
| Transport | HTTPS |
| Données sensibles | Masquage + anonymisation |
| Données vers LLM | Minimum nécessaire uniquement |
| Actions sensibles | Human-in-the-loop |
| Logs | Audit logs |
| Isolation entreprise | `company_id` partout |
| Données privées | Pas d’entraînement sur données client |

---

## 6. Structure complète du repository

```text
finalert-shield-ai/
│
├── frontend/
│   ├── app/
│   │   ├── auth/
│   │   └── dashboard/
│   │       ├── page.tsx
│   │       ├── cash-flow/page.tsx
│   │       ├── pnl/page.tsx
│   │       ├── scenarios/page.tsx
│   │       ├── reports/page.tsx
│   │       ├── clients/page.tsx
│   │       ├── suppliers/page.tsx
│   │       ├── projects/page.tsx
│   │       ├── assistant/page.tsx
│   │       └── settings/page.tsx
│   ├── components/
│   ├── lib/
│   ├── hooks/
│   ├── store/
│   └── types/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── dependencies.py
│   │   ├── core/
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── companies/
│   │   │   ├── clients/
│   │   │   ├── suppliers/
│   │   │   ├── invoices/
│   │   │   ├── payments/
│   │   │   ├── expenses/
│   │   │   ├── projects/
│   │   │   ├── milestones/
│   │   │   ├── cashflow/
│   │   │   ├── pnl/
│   │   │   ├── scenarios/
│   │   │   ├── reports/
│   │   │   ├── emails/
│   │   │   ├── notifications/
│   │   │   └── assistant/
│   │   ├── ingestion/
│   │   ├── financial_engine/
│   │   ├── ai/
│   │   │   ├── orchestrator.py
│   │   │   ├── agents/
│   │   │   ├── llm/
│   │   │   ├── ml/
│   │   │   └── rag/
│   │   ├── reports/
│   │   ├── tasks/
│   │   └── tests/
│   ├── alembic/
│   ├── requirements.txt
│   └── Dockerfile
│
├── docs/
├── data-samples/
├── infra/
├── docker-compose.yml
├── README.md
└── .env.example
```

---

## 7. Base de données complète

Tables principales :

```text
users
companies
company_members
clients
suppliers
invoices
payments
expenses
bank_transactions
projects
milestones
cashflow_forecasts
pnl_reports
risk_scores
scenarios
scenario_results
ai_reports
email_drafts
notifications
audit_logs
uploaded_files
```

---

## 8. Endpoints principaux

```http
POST /api/auth/register
POST /api/auth/login
GET  /api/auth/me

POST /api/import/excel
POST /api/import/csv
POST /api/import/pdf

GET /api/dashboard/summary
GET /api/dashboard/alerts
GET /api/dashboard/actions

GET  /api/cashflow/current
GET  /api/cashflow/forecast?days=30
GET  /api/cashflow/forecast?days=60
GET  /api/cashflow/forecast?days=90

GET /api/pnl/summary
GET /api/pnl/monthly

GET  /api/clients
GET  /api/clients/{id}/risk
POST /api/clients/{id}/generate-reminder-email

GET  /api/suppliers
GET  /api/suppliers/{id}/risk

POST /api/scenarios
POST /api/scenarios/{id}/run

POST /api/reports/generate
POST /api/emails/generate
POST /api/assistant/chat
```

---

## 9. Docker architecture

```text
docker-compose.yml
│
├── frontend
├── backend
├── postgres
├── redis
├── worker
├── minio
├── chromadb
└── ollama
```

---

## 10. Principe essentiel à défendre

> Les calculs financiers critiques ne sont pas inventés par le LLM. Ils sont produits par un moteur financier structuré. Le LLM intervient pour expliquer, recommander, générer des emails et produire des rapports validés par l’utilisateur.
