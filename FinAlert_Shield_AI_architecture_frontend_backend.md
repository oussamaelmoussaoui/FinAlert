# FinAlert Shield AI — Architecture Complète Frontend + Backend

## 1. Objectif du document

Ce document présente l’architecture complète du projet **FinAlert Shield AI**, incluant :

- l’architecture générale du système ;
- l’architecture frontend ;
- l’architecture backend ;
- les modules IA ;
- la base de données ;
- les flux fonctionnels ;
- la sécurité et la confidentialité ;
- l’architecture Docker ;
- le périmètre MVP recommandé ;
- le code PlantUML de l’architecture complète.

---

## 2. Vision générale du projet

**FinAlert Shield AI** est un copilote financier privé destiné aux PME marocaines.

Il aide les dirigeants à :

- anticiper les tensions de trésorerie ;
- comprendre leur rentabilité ;
- détecter les risques clients et fournisseurs ;
- générer des scénarios financiers ;
- produire des rapports financiers ;
- générer des emails de relance ou des emails bancaires ;
- recevoir des alertes intelligentes ;
- prendre des décisions avant qu’un risque ne devienne critique.

Le projet ne remplace pas un ERP comme Odoo.  
Il agit comme une **couche intelligente d’analyse, de prédiction et d’action** au-dessus des données existantes :

- fichiers Excel ;
- factures ;
- paiements ;
- relevés bancaires ;
- historiques clients ;
- charges fixes ;
- projets en cours ;
- données saisies manuellement.

---

## 3. Architecture générale du projet

```text
FinAlert Shield AI
│
├── Frontend Web
│   ├── Dashboard dirigeant
│   ├── Import des données financières
│   ├── Cash flow forecast
│   ├── P&L analysis
│   ├── Scénarios IA
│   ├── Gestion clients/fournisseurs
│   ├── Projets & milestones
│   ├── Rapports financiers
│   ├── Emails générés par IA
│   └── Assistant CFO IA
│
├── Backend API
│   ├── Authentification
│   ├── Gestion entreprises/utilisateurs
│   ├── Gestion factures/paiements
│   ├── Gestion clients/fournisseurs
│   ├── Gestion projets/milestones
│   ├── Calculs financiers
│   ├── Prévisions cash flow
│   ├── Scoring risques
│   ├── Scénarios
│   ├── Rapports
│   ├── Notifications
│   └── Orchestration IA
│
├── AI Layer
│   ├── Data Cleaning Agent
│   ├── Cash Flow Forecast Agent
│   ├── P&L Analyzer Agent
│   ├── Risk Scoring Agent
│   ├── Scenario Builder Agent
│   ├── Email Agent
│   ├── Financial Report Agent
│   ├── Proposal Builder Agent
│   └── Privacy Guard Agent
│
├── Data Layer
│   ├── PostgreSQL
│   ├── Redis
│   ├── Object Storage
│   └── Vector Database
│
└── External Services
    ├── Email provider
    ├── WhatsApp/SMS provider
    ├── Exchange rates API
    └── Public financial data sources
```

---

## 4. Tech stack recommandé

## 4.1 Frontend

| Besoin | Technologie recommandée |
|---|---|
| Framework web | Next.js |
| Langage | TypeScript |
| UI | Tailwind CSS |
| Composants | shadcn/ui |
| Graphiques | Recharts |
| Icons | Lucide React |
| Animations | Framer Motion |
| Gestion formulaires | React Hook Form + Zod |
| State management léger | Zustand |
| Data fetching | TanStack Query |
| Auth frontend | JWT + cookies sécurisés ou session |
| Upload fichiers | React Dropzone |
| Tableaux avancés | TanStack Table |

---

## 4.2 Backend

| Besoin | Technologie recommandée |
|---|---|
| API | FastAPI |
| Langage | Python |
| Validation données | Pydantic |
| ORM | SQLAlchemy |
| Migrations | Alembic |
| Base principale | PostgreSQL |
| Cache / jobs | Redis |
| Background tasks | Celery ou RQ |
| Traitement Excel | Pandas + OpenPyXL |
| Traitement PDF | pdfplumber ou PyMuPDF |
| Rapports PDF | WeasyPrint ou ReportLab |
| Rapports DOCX | python-docx |
| Auth | JWT + RBAC |
| Logs | Loguru ou structlog |

---

## 4.3 IA / Machine Learning

| Besoin | Technologie recommandée |
|---|---|
| Prévision cash flow | Prophet, Statsmodels, XGBoost ou modèles simples au début |
| Détection anomalies | Isolation Forest, z-score, règles métier |
| Scoring risque | Scikit-learn + règles financières |
| Agents IA | LangGraph ou LangChain |
| LLM local MVP | Ollama + Mistral/Llama/Qwen |
| LLM cloud optionnel | OpenAI, Mistral API, Azure OpenAI |
| Vector DB | ChromaDB pour MVP, Qdrant pour production |
| Embeddings | bge-m3, multilingual-e5 ou sentence-transformers |

---

## 5. Architecture frontend complète

## 5.1 Structure recommandée Next.js

```text
frontend/
│
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   │
│   ├── auth/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   │
│   ├── dashboard/
│   │   ├── page.tsx
│   │   ├── cash-flow/page.tsx
│   │   ├── pnl/page.tsx
│   │   ├── scenarios/page.tsx
│   │   ├── reports/page.tsx
│   │   ├── clients/page.tsx
│   │   ├── suppliers/page.tsx
│   │   ├── projects/page.tsx
│   │   ├── assistant/page.tsx
│   │   └── settings/page.tsx
│   │
│   └── api/
│       └── auth/
│
├── components/
│   ├── layout/
│   │   ├── Sidebar.tsx
│   │   ├── Header.tsx
│   │   ├── DashboardLayout.tsx
│   │   └── MobileNav.tsx
│   │
│   ├── dashboard/
│   │   ├── KpiCard.tsx
│   │   ├── RiskAlertCard.tsx
│   │   ├── CashRunwayCard.tsx
│   │   ├── FinancialHealthScore.tsx
│   │   └── ActionPriorityList.tsx
│   │
│   ├── cash-flow/
│   │   ├── CashFlowChart.tsx
│   │   ├── CashFlowTable.tsx
│   │   ├── ForecastSummary.tsx
│   │   └── CriticalDateCard.tsx
│   │
│   ├── pnl/
│   │   ├── PnlSummary.tsx
│   │   ├── MarginChart.tsx
│   │   ├── RevenueExpenseChart.tsx
│   │   └── CostBreakdown.tsx
│   │
│   ├── scenarios/
│   │   ├── ScenarioBuilder.tsx
│   │   ├── ScenarioResultCard.tsx
│   │   ├── ScenarioComparisonTable.tsx
│   │   └── ScenarioImpactChart.tsx
│   │
│   ├── clients/
│   │   ├── ClientRiskTable.tsx
│   │   ├── ClientProfileDrawer.tsx
│   │   └── PaymentHistoryChart.tsx
│   │
│   ├── suppliers/
│   │   ├── SupplierRiskTable.tsx
│   │   └── SupplierImpactCard.tsx
│   │
│   ├── projects/
│   │   ├── ProjectTimeline.tsx
│   │   ├── MilestoneCard.tsx
│   │   └── ProjectCashImpact.tsx
│   │
│   ├── reports/
│   │   ├── ReportGeneratorForm.tsx
│   │   ├── ReportPreview.tsx
│   │   └── ReportHistoryTable.tsx
│   │
│   ├── assistant/
│   │   ├── ChatInterface.tsx
│   │   ├── MessageBubble.tsx
│   │   └── SuggestedQuestions.tsx
│   │
│   ├── emails/
│   │   ├── EmailDraftPreview.tsx
│   │   ├── EmailToneSelector.tsx
│   │   └── EmailValidationModal.tsx
│   │
│   └── upload/
│       ├── FileUploader.tsx
│       ├── ImportMappingTable.tsx
│       └── ImportStatus.tsx
│
├── lib/
│   ├── api.ts
│   ├── auth.ts
│   ├── utils.ts
│   ├── validators.ts
│   └── constants.ts
│
├── hooks/
│   ├── useAuth.ts
│   ├── useDashboard.ts
│   ├── useCashFlow.ts
│   ├── useScenarios.ts
│   ├── useReports.ts
│   └── useAssistant.ts
│
├── store/
│   ├── authStore.ts
│   ├── companyStore.ts
│   └── uiStore.ts
│
└── types/
    ├── auth.ts
    ├── finance.ts
    ├── scenario.ts
    ├── report.ts
    └── project.ts
```

---

## 6. Pages frontend principales

## 6.1 Dashboard principal

Objectif : donner une vision rapide de la santé financière.

Contenu :

```text
- Score de santé financière
- Cash disponible
- Cash runway en jours
- Risque à 30/60/90 jours
- Factures critiques
- Clients à risque
- Alertes prioritaires
- Actions recommandées
- Mini graphique cash flow
```

Exemple d’alerte affichée :

```text
Risque critique dans 23 jours :
Le solde risque de passer sous 15 000 MAD si le client Alpha paie avec retard.
Action recommandée : relancer aujourd’hui + négocier fournisseur B.
```

---

## 6.2 Page Cash Flow

Contenu :

```text
- Courbe cash flow prévisionnelle
- Entrées prévues
- Sorties prévues
- Solde futur
- Dates critiques
- Encaissements incertains
- Décaissements obligatoires
- Forecast 15/30/60/90 jours
```

---

## 6.3 Page P&L

Contenu :

```text
- Chiffre d’affaires
- Charges
- Marge brute
- Marge nette
- Évolution mensuelle
- Produits/services rentables
- Charges anormales
- Résumé IA
```

---

## 6.4 Page Scénarios IA

L’utilisateur peut choisir un scénario :

```text
- Retard client
- Baisse des ventes
- Hausse fournisseur
- Perte client
- Nouveau projet
- Recrutement
- Demande bancaire
```

Puis FinAlert calcule :

```text
- Impact cash
- Impact marge
- Date critique
- Niveau de risque
- Recommandations
```

---

## 6.5 Page Clients

Contenu :

```text
- Liste clients
- Montant dû
- Factures ouvertes
- Retard moyen
- Score de risque
- Poids dans le chiffre d’affaires
- Historique de paiement
- Bouton : générer relance IA
```

---

## 6.6 Page Fournisseurs

Contenu :

```text
- Liste fournisseurs
- Paiements à venir
- Dépendance fournisseur
- Hausse de coût
- Impact sur marge
- Score de risque
- Recommandation de négociation
```

---

## 6.7 Page Projets & Milestones

Contenu :

```text
- Projets en cours
- Timeline
- Milestones
- Paiements associés
- Retards
- Factures à émettre
- Impact cash flow
```

---

## 6.8 Page Assistant CFO IA

Exemples de questions :

```text
Pourquoi ma trésorerie est en risque ?
Quel client dois-je relancer ?
Puis-je accepter ce nouveau projet ?
Est-ce que je peux recruter maintenant ?
Quel scénario est le plus dangereux ?
Comment améliorer ma marge ?
```

---

## 6.9 Page Rapports

Types de rapports :

```text
- Rapport dirigeant
- Rapport cash flow
- Rapport P&L
- Rapport bancaire
- Rapport client à risque
- Rapport fournisseur
- Rapport scénario
```

---

## 7. Architecture backend complète

## 7.1 Structure recommandée FastAPI

```text
backend/
│
├── app/
│   ├── main.py
│   ├── config.py
│   ├── dependencies.py
│   │
│   ├── core/
│   │   ├── security.py
│   │   ├── database.py
│   │   ├── redis.py
│   │   ├── permissions.py
│   │   ├── logging.py
│   │   └── exceptions.py
│   │
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   ├── schemas.py
│   │   │   └── models.py
│   │   │
│   │   ├── companies/
│   │   │   ├── router.py
│   │   │   ├── service.py
│   │   │   ├── schemas.py
│   │   │   └── models.py
│   │   │
│   │   ├── clients/
│   │   ├── suppliers/
│   │   ├── invoices/
│   │   ├── payments/
│   │   ├── expenses/
│   │   ├── projects/
│   │   ├── milestones/
│   │   ├── cashflow/
│   │   ├── pnl/
│   │   ├── scenarios/
│   │   ├── reports/
│   │   ├── notifications/
│   │   ├── emails/
│   │   └── assistant/
│   │
│   ├── ingestion/
│   │   ├── excel_parser.py
│   │   ├── csv_parser.py
│   │   ├── pdf_parser.py
│   │   ├── bank_statement_parser.py
│   │   ├── mapper.py
│   │   └── validator.py
│   │
│   ├── financial_engine/
│   │   ├── cashflow_engine.py
│   │   ├── pnl_engine.py
│   │   ├── margin_engine.py
│   │   ├── bfr_engine.py
│   │   ├── kpi_engine.py
│   │   └── rules.py
│   │
│   ├── ai/
│   │   ├── orchestrator.py
│   │   ├── agents/
│   │   │   ├── data_cleaning_agent.py
│   │   │   ├── forecasting_agent.py
│   │   │   ├── risk_scoring_agent.py
│   │   │   ├── scenario_agent.py
│   │   │   ├── report_agent.py
│   │   │   ├── email_agent.py
│   │   │   ├── proposal_agent.py
│   │   │   └── privacy_guard_agent.py
│   │   │
│   │   ├── ml/
│   │   │   ├── forecasting_models.py
│   │   │   ├── anomaly_detection.py
│   │   │   └── risk_models.py
│   │   │
│   │   ├── llm/
│   │   │   ├── local_llm_client.py
│   │   │   ├── cloud_llm_client.py
│   │   │   ├── prompt_templates.py
│   │   │   └── output_parsers.py
│   │   │
│   │   └── rag/
│   │       ├── embeddings.py
│   │       ├── vector_store.py
│   │       ├── retriever.py
│   │       └── document_indexer.py
│   │
│   ├── reports/
│   │   ├── templates/
│   │   ├── pdf_generator.py
│   │   ├── docx_generator.py
│   │   └── html_generator.py
│   │
│   ├── tasks/
│   │   ├── celery_app.py
│   │   ├── import_tasks.py
│   │   ├── forecasting_tasks.py
│   │   ├── report_tasks.py
│   │   └── notification_tasks.py
│   │
│   └── tests/
│
├── alembic/
├── requirements.txt
├── Dockerfile
└── docker-compose.yml
```

---

## 8. Modules backend principaux

## 8.1 Auth Module

Fonctions :

```text
- Register
- Login
- Logout
- Refresh token
- Password hashing
- Role-based access control
```

Rôles possibles :

```text
- OWNER
- FINANCE_MANAGER
- ACCOUNTANT
- VIEWER
```

---

## 8.2 Company Module

Fonctions :

```text
- Créer entreprise
- Modifier profil entreprise
- Paramétrer devise
- Paramétrer seuils de risque
- Paramétrer notifications
```

---

## 8.3 Financial Data Module

Gère :

```text
- Factures clients
- Factures fournisseurs
- Paiements
- Charges
- Revenus
- Dettes
- Taxes
- Relevés bancaires
```

---

## 8.4 Cash Flow Module

Fonctions :

```text
- Calcul du cash actuel
- Prévision 15/30/60/90 jours
- Cash runway
- Dates critiques
- Analyse des encaissements attendus
- Analyse des décaissements obligatoires
```

---

## 8.5 P&L Module

Fonctions :

```text
- Calcul chiffre d’affaires
- Calcul charges
- Calcul marge brute
- Calcul marge nette
- Analyse rentabilité
- Comparaison mensuelle
- Détection baisse de marge
```

---

## 8.6 Risk Module

Fonctions :

```text
- Score risque client
- Score risque fournisseur
- Score risque facture
- Score risque projet
- Score risque global entreprise
```

---

## 8.7 Scenario Module

Fonctions :

```text
- Créer scénario
- Simuler retard client
- Simuler baisse ventes
- Simuler hausse coût fournisseur
- Simuler nouveau projet
- Simuler recrutement
- Comparer scénarios
```

---

## 8.8 Report Module

Fonctions :

```text
- Générer rapport financier
- Générer rapport bancaire
- Générer rapport cash flow
- Générer rapport P&L
- Export PDF
- Export DOCX
- Historique des rapports
```

---

## 8.9 Email Module

Fonctions :

```text
- Générer email de relance
- Générer email banque
- Générer email fournisseur
- Prévisualiser email
- Modifier email
- Envoyer après validation humaine
```

---

## 8.10 Assistant CFO Module

Fonctions :

```text
- Chat IA
- Questions financières
- Réponses basées sur données privées
- RAG financier
- Recommandations
- Explications simples
```

---

## 9. Architecture IA détaillée

## 9.1 Principe important

Le LLM ne doit pas inventer les chiffres.

Architecture correcte :

```text
Données financières
        ↓
Moteur financier déterministe
        ↓
ML / Forecasting / Scoring
        ↓
Résultats structurés
        ↓
LLM pour expliquer, recommander, rédiger
```

Donc :

```text
Calculs = Financial Engine + ML
Explications = LLM
Emails = LLM
Rapports = LLM + templates
Décisions finales = utilisateur
```

---

## 9.2 Agents IA

```text
Data Cleaning Agent
│
├── nettoie les données
├── détecte doublons
├── classe transactions
└── prépare les inputs financiers

Cash Flow Forecast Agent
│
├── prédit cash futur
├── détecte dates critiques
└── estime cash runway

P&L Analyzer Agent
│
├── analyse rentabilité
├── détecte baisse marge
└── explique causes

Risk Scoring Agent
│
├── score clients
├── score fournisseurs
├── score factures
└── score projets

Scenario Builder Agent
│
├── simule hypothèses
├── compare scénarios
└── génère recommandations

Email Agent
│
├── rédige relances
├── rédige emails banques
└── adapte ton et urgence

Report Agent
│
├── génère synthèses
├── génère rapports PDF/DOCX
└── vulgarise les résultats

Privacy Guard Agent
│
├── anonymise données sensibles
├── masque noms/RIB/ICE
└── contrôle ce qui va vers le LLM
```

---

## 10. Base de données proposée

## 10.1 Tables principales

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

## 10.2 Relations principales

```text
Company 1--N Users
Company 1--N Clients
Company 1--N Suppliers
Company 1--N Invoices
Company 1--N Payments
Company 1--N Expenses
Company 1--N Projects

Client 1--N Invoices
Supplier 1--N Invoices
Invoice 1--N Payments
Project 1--N Milestones
Project 1--N Invoices

Company 1--N CashflowForecasts
Company 1--N Scenarios
Scenario 1--N ScenarioResults
Company 1--N Reports
Company 1--N Notifications
```

---

## 11. Endpoints API recommandés

## 11.1 Auth

```http
POST /api/auth/register
POST /api/auth/login
POST /api/auth/refresh
POST /api/auth/logout
GET  /api/auth/me
```

---

## 11.2 Company

```http
GET    /api/companies/me
PATCH  /api/companies/me
GET    /api/companies/settings
PATCH  /api/companies/settings
```

---

## 11.3 Import

```http
POST /api/import/excel
POST /api/import/csv
POST /api/import/pdf
GET  /api/import/status/{job_id}
POST /api/import/validate-mapping
```

---

## 11.4 Dashboard

```http
GET /api/dashboard/summary
GET /api/dashboard/alerts
GET /api/dashboard/actions
GET /api/dashboard/financial-health
```

---

## 11.5 Cash Flow

```http
GET  /api/cashflow/current
GET  /api/cashflow/forecast?days=30
GET  /api/cashflow/forecast?days=60
GET  /api/cashflow/forecast?days=90
POST /api/cashflow/recalculate
```

---

## 11.6 P&L

```http
GET /api/pnl/monthly
GET /api/pnl/summary
GET /api/pnl/margins
GET /api/pnl/ai-analysis
```

---

## 11.7 Clients

```http
GET  /api/clients
GET  /api/clients/{id}
GET  /api/clients/{id}/risk
GET  /api/clients/{id}/payment-history
POST /api/clients/{id}/generate-reminder-email
```

---

## 11.8 Suppliers

```http
GET /api/suppliers
GET /api/suppliers/{id}/risk
GET /api/suppliers/{id}/impact
POST /api/suppliers/{id}/generate-negotiation-email
```

---

## 11.9 Projects

```http
GET    /api/projects
POST   /api/projects
GET    /api/projects/{id}
PATCH  /api/projects/{id}
GET    /api/projects/{id}/milestones
POST   /api/projects/{id}/milestones
GET    /api/projects/{id}/cash-impact
```

---

## 11.10 Scenarios

```http
POST /api/scenarios
GET  /api/scenarios
GET  /api/scenarios/{id}
POST /api/scenarios/{id}/run
GET  /api/scenarios/{id}/results
POST /api/scenarios/compare
```

---

## 11.11 Reports

```http
POST /api/reports/generate
GET  /api/reports
GET  /api/reports/{id}
GET  /api/reports/{id}/download
```

---

## 11.12 Emails

```http
POST /api/emails/generate
GET  /api/emails/drafts
PATCH /api/emails/drafts/{id}
POST /api/emails/drafts/{id}/send
```

---

## 11.13 Assistant CFO

```http
POST /api/assistant/chat
GET  /api/assistant/history
POST /api/assistant/explain-risk
POST /api/assistant/recommend-actions
```

---

## 12. Flux principal du projet

## 12.1 Flux d’importation des données

```text
Utilisateur importe Excel/PDF/CSV
        ↓
Backend reçoit le fichier
        ↓
Stockage temporaire
        ↓
Parsing du fichier
        ↓
Mapping des colonnes
        ↓
Data Cleaning Agent
        ↓
Validation des données
        ↓
Sauvegarde PostgreSQL
        ↓
Recalcul cash flow + risques
        ↓
Dashboard mis à jour
```

---

## 12.2 Flux cash flow IA

```text
Factures + paiements + charges + projets
        ↓
Cash Flow Engine
        ↓
Forecasting Agent
        ↓
Détection dates critiques
        ↓
Risk Scoring Agent
        ↓
Action Planner Agent
        ↓
LLM explique les résultats
        ↓
Dashboard + notifications
```

---

## 12.3 Flux scénario IA

```text
Utilisateur choisit scénario
        ↓
Exemple : client paie avec 30 jours de retard
        ↓
Scenario Simulation Agent
        ↓
Cash Flow Engine recalcule
        ↓
Impact cash + marge + risque
        ↓
LLM génère explication
        ↓
Action Planner propose actions
```

---

## 12.4 Flux génération email

```text
Risque détecté sur un client
        ↓
Utilisateur clique : générer relance
        ↓
Privacy Guard anonymise le contexte
        ↓
Email Agent génère brouillon
        ↓
Utilisateur valide/modifie
        ↓
Envoi email
        ↓
Audit log
```

---

## 12.5 Flux assistant CFO

```text
Question utilisateur
        ↓
Analyse intention
        ↓
Récupération données financières
        ↓
RAG privé si besoin
        ↓
Moteur financier calcule
        ↓
LLM explique
        ↓
Réponse claire + recommandations
```

---

## 13. Architecture sécurité et confidentialité

C’est un point très important pour le jury.

## 13.1 Principes

```text
- Les données brutes restent privées.
- Le LLM ne reçoit pas les documents complets.
- Les noms clients et informations sensibles sont masqués.
- Les calculs financiers sont faits côté backend.
- L’utilisateur valide les emails avant envoi.
- Les actions sensibles sont loggées.
```

---

## 13.2 Privacy Guard Agent

Avant d’envoyer un contexte au LLM :

```text
Client réel : Société Atlas Distribution SARL
Montant : 87 500 MAD
ICE : XXXXX
RIB : XXXXX
Retard : 21 jours
```

Devient :

```text
Client A
Montant : 87 500 MAD
Retard : 21 jours
Historique : paiement moyen avec 18 jours de retard
Risque : élevé
```

---

## 14. Architecture Docker recommandée

```text
docker-compose.yml
│
├── frontend
│   └── Next.js app
│
├── backend
│   └── FastAPI app
│
├── postgres
│   └── Main database
│
├── redis
│   └── Cache + jobs
│
├── worker
│   └── Celery/RQ background jobs
│
├── minio
│   └── File storage
│
├── chromadb
│   └── Vector database
│
└── ollama
    └── Local LLM for privacy-first demo
```

---

## 15. Architecture MVP recommandée pour le Miathon

Pour ne pas se perdre, le périmètre recommandé est :

```text
MVP FinAlert Shield AI
│
├── Auth simple
├── Dashboard
├── Import Excel/CSV
├── Clients
├── Factures
├── Paiements
├── Cash flow forecast
├── Client risk scoring
├── Scenario simulator
├── Email generator
├── Mini financial report
└── Assistant CFO simple
```

---

## 16. Priorités d’implémentation

| Priorité | Module | Pourquoi |
|---|---|---|
| 1 | Import Excel/CSV | Montre que la solution utilise des données réelles |
| 2 | Dashboard | Visuel fort pour le jury |
| 3 | Cash flow forecast | Cœur du projet |
| 4 | Scenario Builder | Montre l’intelligence prédictive |
| 5 | Email Agent | Montre l’IA générative utile |
| 6 | Financial Report | Donne un livrable professionnel |
| 7 | Privacy Guard | Répond à la critique sur la confidentialité |

---

## 17. Organisation finale du repository

## 17.1 Option simple recommandée

```text
finalert-shield-ai/
│
├── frontend/
├── backend/
├── docs/
├── data-samples/
├── docker-compose.yml
├── README.md
└── .env.example
```

---

## 17.2 Option plus professionnelle

```text
finalert-shield-ai/
│
├── apps/
│   ├── web/
│   └── api/
│
├── packages/
│   ├── shared-types/
│   └── ui/
│
├── infra/
│   ├── docker/
│   └── nginx/
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   └── ai-agents.md
│
├── data/
│   ├── samples/
│   └── mock/
│
└── README.md
```

Pour le Miathon, l’option simple est préférable.

---

## 18. Architecture simplifiée à présenter au jury

Pour la présentation, il est préférable de présenter l’architecture en trois couches :

```text
1. Data Layer
Excel, factures, paiements, clients, fournisseurs, projets

2. Intelligence Layer
Cash flow forecast, scoring, scénarios, agents IA, privacy guard

3. Action Layer
Dashboard, rapports, emails, notifications, recommandations
```

Phrase de présentation :

> FinAlert Shield AI ne se limite pas à afficher des chiffres. Le backend calcule les indicateurs financiers, la couche IA prédit les risques et simule les scénarios, puis le frontend transforme ces résultats en décisions concrètes : relances, rapports, alertes et plans d’action.

---

# 19. Code PlantUML — Architecture frontend + backend complète

```plantuml
@startuml
title FinAlert Shield AI - Architecture Frontend + Backend

skinparam backgroundColor #FFFFFF
skinparam componentStyle rectangle
skinparam shadowing false
skinparam packageStyle rectangle

actor "Dirigeant PME" as Owner
actor "Responsable Finance" as Finance
actor "Banque" as Bank

package "Frontend - Next.js / React" {
  component "Auth Pages\nLogin / Register" as FEAuth
  component "Dashboard Page" as FEDashboard
  component "Cash Flow Page" as FECashflow
  component "P&L Page" as FEPnl
  component "Scenarios Page" as FEScenarios
  component "Clients Page" as FEClients
  component "Suppliers Page" as FESuppliers
  component "Projects Timeline Page" as FEProjects
  component "Reports Page" as FEReports
  component "Email Validation Page" as FEEmails
  component "AI CFO Assistant Chat" as FEAssistant
  component "File Import UI" as FEImport
}

package "Backend - FastAPI" {
  component "API Gateway" as API
  component "Auth Module\nJWT / RBAC" as Auth
  component "Company Module" as Company
  component "Import Module" as Import
  component "Clients Module" as Clients
  component "Suppliers Module" as Suppliers
  component "Invoices Module" as Invoices
  component "Payments Module" as Payments
  component "Expenses Module" as Expenses
  component "Projects Module" as Projects
  component "Cash Flow Module" as Cashflow
  component "P&L Module" as Pnl
  component "Scenarios Module" as Scenarios
  component "Reports Module" as Reports
  component "Emails Module" as Emails
  component "Notifications Module" as Notifications
  component "Assistant Module" as Assistant
}

package "Data Ingestion" {
  component "Excel Parser" as ExcelParser
  component "CSV Parser" as CSVParser
  component "PDF Parser" as PDFParser
  component "Bank Statement Parser" as BankParser
  component "Data Mapper" as Mapper
  component "Data Validator" as Validator
}

package "Financial Engine" {
  component "Cash Flow Engine" as CashflowEngine
  component "P&L Engine" as PnlEngine
  component "Margin Engine" as MarginEngine
  component "BFR Engine" as BFREngine
  component "KPI Engine" as KPIEngine
}

package "AI Layer" {
  component "AI Orchestrator" as AIOrchestrator
  component "Data Cleaning Agent" as CleaningAgent
  component "Forecasting Agent" as ForecastAgent
  component "Risk Scoring Agent" as RiskAgent
  component "Scenario Simulation Agent" as ScenarioAgent
  component "Report Generation Agent" as ReportAgent
  component "Email Generation Agent" as EmailAgent
  component "Action Planner Agent" as ActionAgent
  component "Privacy Guard Agent" as PrivacyAgent
}

package "LLM / RAG Layer" {
  component "Local LLM\nOllama / Mistral / Llama" as LocalLLM
  component "Cloud LLM\nOptional after anonymization" as CloudLLM
  component "Private RAG" as RAG
  component "Embedding Model" as Embeddings
  database "Vector DB\nChromaDB / Qdrant" as VectorDB
}

database "PostgreSQL\nMain DB" as DB
database "Redis\nCache / Jobs" as Redis
database "Object Storage\nFiles / Reports" as Storage
database "Audit Logs" as Audit

package "External Services" {
  component "Email Provider\nSMTP / SendGrid" as MailProvider
  component "WhatsApp / SMS Provider" as Messaging
  component "Exchange Rates API" as ExchangeAPI
  component "Public Financial Data" as PublicData
}

Owner --> FEDashboard
Owner --> FECashflow
Owner --> FEScenarios
Owner --> FEAssistant
Owner --> FEEmails
Finance --> FEReports
Finance --> FEPnl
Bank --> FEReports

FEAuth --> API
FEDashboard --> API
FECashflow --> API
FEPnl --> API
FEScenarios --> API
FEClients --> API
FESuppliers --> API
FEProjects --> API
FEReports --> API
FEEmails --> API
FEAssistant --> API
FEImport --> API

API --> Auth
API --> Company
API --> Import
API --> Clients
API --> Suppliers
API --> Invoices
API --> Payments
API --> Expenses
API --> Projects
API --> Cashflow
API --> Pnl
API --> Scenarios
API --> Reports
API --> Emails
API --> Notifications
API --> Assistant

Import --> ExcelParser
Import --> CSVParser
Import --> PDFParser
Import --> BankParser
ExcelParser --> Mapper
CSVParser --> Mapper
PDFParser --> Mapper
BankParser --> Mapper
Mapper --> Validator
Validator --> CleaningAgent

CleaningAgent --> PrivacyAgent
PrivacyAgent --> DB

Cashflow --> CashflowEngine
Pnl --> PnlEngine
CashflowEngine --> ForecastAgent
PnlEngine --> RiskAgent
MarginEngine --> RiskAgent
BFREngine --> ForecastAgent
KPIEngine --> ActionAgent

Clients --> RiskAgent
Suppliers --> RiskAgent
Projects --> ScenarioAgent
Scenarios --> ScenarioAgent

ForecastAgent --> AIOrchestrator
RiskAgent --> AIOrchestrator
ScenarioAgent --> AIOrchestrator
ReportAgent --> AIOrchestrator
EmailAgent --> AIOrchestrator
ActionAgent --> AIOrchestrator

AIOrchestrator --> PrivacyAgent
PrivacyAgent --> LocalLLM
PrivacyAgent --> CloudLLM
AIOrchestrator --> RAG

RAG --> Embeddings
Embeddings --> VectorDB

Reports --> ReportAgent
ReportAgent --> Storage
Reports --> DB

Emails --> EmailAgent
EmailAgent --> FEEmails
FEEmails --> MailProvider

Notifications --> Redis
Notifications --> Messaging

Auth --> DB
Company --> DB
Clients --> DB
Suppliers --> DB
Invoices --> DB
Payments --> DB
Expenses --> DB
Projects --> DB
Cashflow --> DB
Pnl --> DB
Scenarios --> DB
Assistant --> DB

API --> Audit
Emails --> Audit
Reports --> Audit

ExchangeAPI --> ForecastAgent
PublicData --> RiskAgent

note right of PrivacyAgent
Privacy-first:
- anonymisation
- masquage client/RIB/ICE
- minimum data to LLM
- no training on client data
end note

note bottom of CashflowEngine
Les calculs financiers critiques
sont faits par le moteur financier,
pas par le LLM.
end note

note bottom of FEEmails
Human-in-the-loop:
l'utilisateur valide les emails
avant envoi.
end note

@enduml
```

---

## 20. Conclusion

L’architecture recommandée pour FinAlert Shield AI repose sur une séparation claire :

- **Frontend** : visualisation, interaction, scénarios, validation humaine ;
- **Backend** : API, sécurité, données, calculs financiers ;
- **Financial Engine** : calcul fiable des indicateurs critiques ;
- **AI Layer** : prévision, scoring, scénarios, recommandations ;
- **LLM Layer** : explication, rapports, emails, assistant CFO ;
- **Privacy Layer** : anonymisation et protection des données sensibles.

Cette structure permet de construire un MVP convaincant pour le Miathon tout en gardant une base solide pour transformer le projet en produit réel.
