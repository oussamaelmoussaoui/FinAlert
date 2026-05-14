# FinAlert Shield AI — Structure du MVP

## 1. Objectif du MVP

Le MVP doit être simple, démontrable et centré sur les points forts du projet :

> Une PME importe un fichier financier, FinAlert détecte un risque de trésorerie, simule un scénario critique, explique la cause, propose des actions, génère un email de relance et produit un mini rapport financier.

Le MVP ne doit pas essayer de couvrir toute la plateforme.  
Il doit prouver que l’IA sert à :

- prévoir ;
- expliquer ;
- scorer ;
- simuler ;
- recommander ;
- générer des actions ;
- protéger les données.

---

## 2. Positionnement du MVP

Nom interne proposé :

> **Cash Risk Copilot**

Pitch MVP :

> En moins de deux minutes, FinAlert Shield AI transforme un fichier financier brut en prévision de trésorerie, score de risque client, scénario de crise, plan d’action, email de relance et rapport financier.

---

## 3. Périmètre MVP recommandé

```text
FinAlert Shield AI MVP
│
├── 1. Import Excel/CSV
├── 2. Dashboard financier
├── 3. Cash Flow Forecast
├── 4. Client Risk Scoring
├── 5. Scenario Builder
├── 6. AI Email Generator
├── 7. Mini Financial Report
└── 8. Privacy Guard Demo
```

---

## 4. Agents IA du MVP

Le MVP utilise **5 agents seulement**.

| Agent MVP | Rôle | Pourquoi il est essentiel |
|---|---|---|
| **Data & Privacy Agent** | Importer, nettoyer et anonymiser les données | Montre la confidentialité |
| **Cash Flow Forecasting Agent** | Prévoir le cash futur | Cœur du projet |
| **Risk Scoring Agent** | Identifier clients/factures risqués | Priorise les actions |
| **Scenario & Decision Agent** | Simuler l’impact d’un choc | Montre l’IA décisionnelle |
| **Communication & Report Agent** | Générer email + mini rapport | Montre l’IA générative utile |

Agents reportés après le MVP :

| Agent complet | Pourquoi le reporter |
|---|---|
| Profitability & P&L Agent | Important, mais moins prioritaire que le cash flow |
| Business Planning Agent | Plus large : propositions commerciales, milestones, échéanciers |

---

## 5. Modules du MVP

### 5.1 Import Excel/CSV

Colonnes recommandées :

```text
transaction_id
type
client_or_supplier
invoice_id
amount
issue_date
due_date
payment_date
status
category
project_name
risk_note
```

Types possibles :

```text
client_invoice
supplier_invoice
expense
payment_received
payment_due
project_milestone
```

---

### 5.2 Dashboard financier

KPIs affichés :

```text
Cash disponible
Cash runway
Risque à 30 jours
Risque à 60 jours
Factures en retard
Montant exposé
Client le plus risqué
Actions recommandées
```

Exemple :

```text
Cash disponible : 92 000 MAD
Cash runway : 24 jours
Risque à 30 jours : Critique
Factures en retard : 3
Montant exposé : 87 000 MAD
Client le plus risqué : Atlas Market
```

---

### 5.3 Cash Flow Forecast

Calculs MVP :

```text
solde actuel
entrées prévues
sorties prévues
solde à 15 jours
solde à 30 jours
solde à 60 jours
date critique
cash runway
```

Approche technique :

```text
règles financières simples
moyenne des retards clients
calculs déterministes
score pondéré
LLM pour explication
```

Le LLM n’invente pas les chiffres. Il explique les résultats calculés.

---

### 5.4 Client Risk Scoring

Critères :

```text
jours de retard
montant dû
poids du client dans le chiffre d’affaires
historique de retard
nombre de factures ouvertes
```

Niveaux :

```text
Stable
Attention
Élevé
Critique
```

---

### 5.5 Scenario Builder

Scénarios MVP :

```text
1. Client important paie avec 30 jours de retard
2. Ventes baissent de 20%
3. Fournisseur exige paiement 15 jours plus tôt
```

Sortie :

```text
impact cash
solde minimum prévu
cash runway après scénario
date critique
niveau de risque
actions recommandées
```

---

### 5.6 AI Email Generator

Types d’emails MVP :

```text
relance client
demande à la banque
négociation fournisseur
```

Règle obligatoire :

```text
IA génère
Utilisateur vérifie
Utilisateur modifie si nécessaire
Utilisateur valide
```

Aucun email sensible n’est envoyé automatiquement.

---

### 5.7 Mini Financial Report

Contenu :

```text
résumé de la situation
cash disponible
cash runway
risques principaux
clients critiques
scénarios testés
actions recommandées
note de confidentialité
```

Format MVP :

```text
HTML preview
Markdown export
PDF simple si le temps le permet
```

---

### 5.8 Privacy Guard Demo

Avant :

```text
Client réel : Atlas Distribution SARL
ICE : 001525896000078
RIB : 123456789XXXXXXXX
Montant : 87 500 MAD
Retard : 21 jours
```

Après :

```text
Client A
Montant : 87 500 MAD
Retard : 21 jours
Historique : paiement moyen avec 18 jours de retard
Risque : élevé
```

---

## 6. Tech stack MVP

### Frontend

```text
Next.js
TypeScript
Tailwind CSS
shadcn/ui
Recharts
TanStack Query
React Hook Form
Zod
React Dropzone
```

### Backend

```text
FastAPI
Python
Pandas
Pydantic
SQLAlchemy
SQLite ou PostgreSQL
OpenPyXL
```

### IA

```text
LLM local ou API cloud
Service LLM simple
Prompt templates
Règles financières maison
Scoring pondéré
Privacy Guard
```

Recommandation :

> Pas besoin de LangChain au début. Un simple `ai_service.py` avec des prompts propres suffit pour le MVP.

---

## 7. Structure MVP du repository

```text
finalert-shield-ai/
│
├── frontend/
│   ├── app/
│   │   ├── dashboard/page.tsx
│   │   ├── cash-flow/page.tsx
│   │   ├── scenarios/page.tsx
│   │   ├── clients/page.tsx
│   │   ├── reports/page.tsx
│   │   └── assistant/page.tsx
│   ├── components/
│   ├── lib/
│   └── types/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── modules/
│   │   │   ├── import_data/
│   │   │   ├── dashboard/
│   │   │   ├── cashflow/
│   │   │   ├── clients/
│   │   │   ├── scenarios/
│   │   │   ├── emails/
│   │   │   └── reports/
│   │   ├── financial_engine/
│   │   ├── ai/
│   │   └── database/
│   └── requirements.txt
│
├── data-samples/
├── docs/
├── README.md
└── docker-compose.yml
```

---

## 8. Endpoints MVP

```http
POST /api/import/csv
POST /api/import/excel

GET /api/dashboard/summary
GET /api/dashboard/alerts
GET /api/dashboard/actions

GET  /api/cashflow/forecast?days=30
GET  /api/cashflow/forecast?days=60

GET  /api/clients/risk
POST /api/clients/{client_id}/generate-reminder-email

POST /api/scenarios/client-delay
POST /api/scenarios/sales-drop
POST /api/scenarios/supplier-pressure

POST /api/emails/generate
POST /api/reports/generate
POST /api/assistant/ask
```

---

## 9. Démo idéale

```text
1. La PME importe un fichier Excel.
2. Le dashboard affiche la santé financière.
3. FinAlert détecte un risque dans 23 jours.
4. L’utilisateur lance un scénario de retard client.
5. Le cash runway passe de 24 jours à 13 jours.
6. L’IA explique la cause.
7. L’IA propose trois actions.
8. L’IA génère un email de relance.
9. L’IA génère un mini rapport financier.
10. Le système montre l’anonymisation avant LLM.
```

---

## 10. À ne pas développer dans le MVP

```text
connexion bancaire réelle
connexion Odoo complète
application mobile
WhatsApp réel
OCR avancé
modèle ML complexe
multi-tenant SaaS complet
paiement en ligne
signature électronique
ERP complet
```

---

## 11. Roadmap MVP

| Priorité | Tâche | Importance |
|---:|---|---|
| 1 | Dataset Excel/CSV réaliste | Très élevée |
| 2 | Backend import + parsing | Très élevée |
| 3 | Calcul cash flow simple | Très élevée |
| 4 | Dashboard frontend | Très élevée |
| 5 | Score client | Élevée |
| 6 | Scénarios | Élevée |
| 7 | Email IA | Élevée |
| 8 | Rapport financier | Moyenne |
| 9 | Privacy Guard demo | Très élevée |
| 10 | Auth | Moyenne |

---

## 12. Message jury

> Notre MVP montre comment une PME peut passer d’un simple fichier Excel à une décision financière concrète. FinAlert Shield AI importe les données, calcule le cash flow, détecte un risque, simule son impact, explique la cause, puis génère un plan d’action, un email de relance et un rapport financier. Le tout avec une approche privacy-first où les données sensibles sont masquées avant toute interaction avec un LLM.
