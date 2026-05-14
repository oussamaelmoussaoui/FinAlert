# FinAlert Shield AI — MVP Recommandé

## 1. Objectif du MVP

Le MVP de **FinAlert Shield AI** doit démontrer une promesse simple et forte :

> Une PME importe ses données financières, FinAlert détecte un risque de trésorerie, simule des scénarios, puis génère des actions concrètes : alertes, email de relance et mini rapport financier.

L’objectif du MVP n’est pas de construire une plateforme complète.  
L’objectif est de convaincre les jurys que l’IA apporte une vraie valeur :

- prévoir ;
- expliquer ;
- recommander ;
- générer des actions ;
- protéger les données sensibles.

---

## 2. Positionnement du MVP

Nom proposé pour le MVP :

> **Cash Risk Copilot**

Positionnement :

> Un copilote IA de trésorerie pour PME marocaines, capable de transformer un fichier financier brut en prévisions de cash flow, scoring client, scénarios de risque, actions recommandées, emails professionnels et rapport financier.

---

## 3. Périmètre recommandé du MVP

```text
FinAlert Shield AI MVP
│
├── 1. Import Excel/CSV
│
├── 2. Dashboard financier
│   ├── cash disponible
│   ├── cash runway
│   ├── risque à 30/60 jours
│   ├── factures critiques
│   └── actions recommandées
│
├── 3. Cash Flow Forecast
│   ├── entrées prévues
│   ├── sorties prévues
│   ├── solde futur
│   └── date critique
│
├── 4. Client Risk Scoring
│   ├── score client
│   ├── montant exposé
│   ├── retard moyen
│   └── priorité de relance
│
├── 5. Scenario Builder
│   ├── retard client
│   ├── baisse ventes
│   └── hausse fournisseur
│
├── 6. AI Email Agent
│   ├── relance client
│   ├── email banque
│   └── email fournisseur
│
├── 7. Mini Financial Report
│
└── 8. Privacy Guard Demo
    ├── anonymisation client
    ├── masquage données sensibles
    └── validation humaine
```

---

## 4. Modules à implémenter

## 4.1 Module 1 — Import Excel/CSV

### Objectif

Permettre à l’utilisateur d’importer un fichier financier simple.

### Données importées

Le fichier peut contenir :

- clients ;
- factures ;
- montants ;
- dates d’échéance ;
- statut de paiement ;
- charges fixes ;
- paiements fournisseurs ;
- projets en cours.

### Exemple de données

```text
Client Atlas Market — facture 45 000 MAD — retard 18 jours
Client Noor Services — facture 22 000 MAD — paiement prévu dans 12 jours
Fournisseur CasaTech — paiement de 30 000 MAD dans 8 jours
Salaire mensuel — 55 000 MAD
Loyer — 12 000 MAD
```

### Pourquoi ce module est important

Ce module montre que FinAlert Shield AI travaille sur des données financières concrètes, et non uniquement sur un chatbot.

---

## 4.2 Module 2 — Dashboard financier

### Objectif

Afficher une vision simple, claire et rapide de la santé financière de la PME.

### Indicateurs à afficher

```text
Cash disponible
Cash runway en jours
Risque à 30 jours
Risque à 60 jours
Factures critiques
Clients à risque
Montant exposé
Actions recommandées
```

### Exemple d’affichage

```text
Cash disponible : 92 000 MAD
Cash runway : 24 jours
Risque à 30 jours : Critique
Factures en retard : 3
Montant exposé : 87 000 MAD
Client le plus risqué : Atlas Market
```

### Recommandation design

Le dashboard doit être :

- clair ;
- premium ;
- non chargé ;
- orienté décision ;
- basé sur des cartes KPI ;
- accompagné d’un graphique de cash flow simple.

---

## 4.3 Module 3 — AI Cash Flow Forecast

### Objectif

Prévoir la trésorerie future de la PME.

### Éléments calculés

```text
Solde actuel
Entrées attendues
Sorties prévues
Solde futur à 15 jours
Solde futur à 30 jours
Solde futur à 60 jours
Date critique
```

### Exemple de sortie

```text
Dans 23 jours, votre trésorerie risque de passer sous le seuil critique de 20 000 MAD.
Cause principale : retard probable du client Atlas Market + paiement fournisseur CasaTech.
```

### Approche technique MVP

Pour le MVP, il n’est pas nécessaire d’utiliser un modèle ML complexe.

Approche recommandée :

```text
règles financières simples
moyenne des retards clients
calculs de cash flow
score de risque pondéré
LLM pour expliquer les résultats
```

### Principe important

Le LLM ne doit pas inventer les chiffres.  
Les calculs doivent être effectués par un moteur financier simple, puis le LLM explique les résultats.

---

## 4.4 Module 4 — AI Client Risk Scoring

### Objectif

Identifier les clients les plus dangereux pour la trésorerie.

### Critères de scoring

```text
Nombre de jours de retard
Montant dû
Poids du client dans le chiffre d’affaires
Historique de retard
Nombre de factures ouvertes
```

### Niveaux de risque

```text
Faible
Moyen
Élevé
Critique
```

### Exemple

```text
Client : Atlas Market
Montant dû : 45 000 MAD
Retard : 18 jours
Poids dans le chiffre d’affaires : 28%
Score de risque : 82/100 — Critique
```

### Valeur du module

Ce module permet de répondre à la question :

> Quel client dois-je relancer en priorité ?

---

## 4.5 Module 5 — AI Scenario Builder

### Objectif

Permettre à l’utilisateur de simuler des événements financiers critiques.

### Scénarios MVP recommandés

```text
1. Un client important paie avec 30 jours de retard
2. Les ventes baissent de 20%
3. Un fournisseur doit être payé 15 jours plus tôt
```

### Résultats affichés

Pour chaque scénario, FinAlert calcule :

```text
Impact cash
Impact marge
Solde minimum prévu
Cash runway après scénario
Date critique
Niveau de risque
Actions recommandées
```

### Exemple

```text
Scénario : Atlas Market paie avec 30 jours de retard

Impact :
- Solde minimum prévu : -12 000 MAD
- Cash runway : passe de 24 jours à 13 jours
- Niveau de risque : Critique

Actions recommandées :
1. Relancer Atlas Market aujourd’hui
2. Demander un paiement partiel de 50%
3. Négocier +15 jours avec CasaTech
```

### Valeur du module

Ce module est très utile dans un pitch, car il montre une IA prédictive et décisionnelle, pas seulement générative.

---

## 4.6 Module 6 — AI Email Agent

### Objectif

Générer des emails professionnels liés aux risques financiers détectés.

### Types d’emails MVP

```text
Relance client
Email banque
Email fournisseur
```

### Exemple d’email de relance

```text
Objet : Relance concernant la facture FA-2026-041

Bonjour,

Nous nous permettons de vous contacter concernant la facture FA-2026-041 d’un montant de 45 000 MAD, arrivée à échéance le 26 avril 2026.

Sauf erreur de notre part, le règlement n’a pas encore été reçu. Nous vous remercions de bien vouloir nous confirmer la date prévue de paiement.

Cordialement,
```

### Règle importante

L’email ne doit jamais être envoyé automatiquement sans validation humaine.

Principe :

```text
IA génère
Utilisateur vérifie
Utilisateur modifie si besoin
Utilisateur valide l’envoi
```

Ce principe est appelé **human-in-the-loop**.

---

## 4.7 Module 7 — Mini Financial Report Generator

### Objectif

Générer un rapport financier court, clair et partageable.

### Contenu du rapport

```text
Résumé de la situation
Cash disponible
Cash runway
Risques principaux
Clients critiques
Scénarios testés
Actions recommandées
```

### Exemple de résumé

```text
L’entreprise présente un risque de trésorerie à horizon 30 jours. Le risque principal vient de deux factures clients en retard représentant 67 000 MAD. En cas de retard supplémentaire de 30 jours du client Atlas Market, le cash runway passe de 24 à 13 jours.
```

### Formats possibles

Pour le MVP :

```text
HTML dans l’application
Markdown exportable
PDF simple si le temps le permet
```

---

## 4.8 Module 8 — Privacy Guard Demo

### Objectif

Montrer que FinAlert Shield AI protège les données sensibles.

### Données sensibles à masquer

```text
Nom réel du client
ICE
RIB
Adresse
Identifiants bancaires
Documents complets
Informations non nécessaires
```

### Exemple

Avant anonymisation :

```text
Client réel : Atlas Distribution SARL
Montant : 87 500 MAD
ICE : 001525896000078
RIB : 123456789XXXXXXXX
Retard : 21 jours
```

Après anonymisation :

```text
Client A
Montant : 87 500 MAD
Retard : 21 jours
Historique : paiement moyen avec 18 jours de retard
Risque : élevé
```

### Message à transmettre au jury

> Les données brutes restent privées. Le LLM ne reçoit que le minimum nécessaire, après anonymisation ou masquage.

---

# 5. Ce qu’il ne faut pas inclure dans le MVP

Il faut éviter de construire trop large.

À ne pas inclure au MVP :

```text
Connexion directe aux banques
Connexion Odoo complète
Application mobile
WhatsApp réel
Modèle ML complexe
Multi-tenant SaaS complet
Paiement en ligne
Signature électronique
OCR avancé de factures
ERP complet
Gestion comptable complète
```

Ces éléments peuvent être proposés dans la roadmap future, mais ils sont trop lourds pour un hackathon.

---

# 6. Version technique du MVP

## 6.1 Frontend

```text
Next.js
TypeScript
Tailwind CSS
shadcn/ui
Recharts
TanStack Query
React Hook Form
Zod
```

### Rôle frontend

```text
Dashboard
Upload fichier
Graphique cash flow
Liste clients à risque
Simulateur de scénarios
Prévisualisation email IA
Rapport financier
Assistant simple
```

---

## 6.2 Backend

```text
FastAPI
Python
Pandas
SQLAlchemy
PostgreSQL
Pydantic
OpenPyXL
```

### Rôle backend

```text
Recevoir fichiers
Parser Excel/CSV
Nettoyer les données
Calculer cash flow
Calculer scores clients
Simuler scénarios
Appeler le LLM
Générer emails
Générer rapports
Sauvegarder les résultats
```

---

## 6.3 IA

```text
LLM local ou API cloud
LangChain optionnel
Service LLM simple possible
Règles financières maison
Scoring pondéré
Prompt templates pour emails
Prompt templates pour rapports
```

### Recommandation

Pour aller vite, il est possible de ne pas utiliser LangChain au début.  
Un simple service `ai_service.py` avec des prompts bien structurés peut suffire pour le MVP.

---

## 6.4 Base de données

Option rapide :

```text
SQLite
```

Option plus propre :

```text
PostgreSQL
```

Recommandation :

```text
SQLite pour prototype très rapide
PostgreSQL pour démo finale si l’équipe est à l’aise
```

---

## 6.5 Fichiers

```text
CSV / Excel upload
Pandas
OpenPyXL
Stockage local temporaire
```

---

# 7. Structure recommandée du projet MVP

```text
finalert-shield-ai/
│
├── frontend/
│   ├── app/
│   │   ├── dashboard/
│   │   │   └── page.tsx
│   │   ├── cash-flow/
│   │   │   └── page.tsx
│   │   ├── scenarios/
│   │   │   └── page.tsx
│   │   ├── clients/
│   │   │   └── page.tsx
│   │   ├── reports/
│   │   │   └── page.tsx
│   │   └── assistant/
│   │       └── page.tsx
│   │
│   ├── components/
│   │   ├── dashboard/
│   │   ├── cash-flow/
│   │   ├── scenarios/
│   │   ├── clients/
│   │   ├── reports/
│   │   └── upload/
│   │
│   ├── lib/
│   │   ├── api.ts
│   │   └── utils.ts
│   │
│   └── types/
│       ├── finance.ts
│       ├── scenario.ts
│       └── report.ts
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   │
│   │   ├── modules/
│   │   │   ├── import_data/
│   │   │   │   ├── router.py
│   │   │   │   └── service.py
│   │   │   │
│   │   │   ├── dashboard/
│   │   │   │   ├── router.py
│   │   │   │   └── service.py
│   │   │   │
│   │   │   ├── cashflow/
│   │   │   │   ├── router.py
│   │   │   │   └── service.py
│   │   │   │
│   │   │   ├── clients/
│   │   │   │   ├── router.py
│   │   │   │   └── service.py
│   │   │   │
│   │   │   ├── scenarios/
│   │   │   │   ├── router.py
│   │   │   │   └── service.py
│   │   │   │
│   │   │   ├── emails/
│   │   │   │   ├── router.py
│   │   │   │   └── service.py
│   │   │   │
│   │   │   └── reports/
│   │   │       ├── router.py
│   │   │       └── service.py
│   │   │
│   │   ├── financial_engine/
│   │   │   ├── cashflow_engine.py
│   │   │   ├── risk_engine.py
│   │   │   └── scenario_engine.py
│   │   │
│   │   ├── ai/
│   │   │   ├── ai_service.py
│   │   │   ├── email_prompts.py
│   │   │   ├── report_prompts.py
│   │   │   └── privacy_guard.py
│   │   │
│   │   └── database/
│   │       ├── db.py
│   │       └── models.py
│   │
│   └── requirements.txt
│
├── data-samples/
│   └── sample_pme_finance.csv
│
├── docs/
│   └── mvp.md
│
├── README.md
└── docker-compose.yml
```

---

# 8. Endpoints MVP recommandés

## 8.1 Import

```http
POST /api/import/csv
POST /api/import/excel
GET  /api/import/status/{job_id}
```

---

## 8.2 Dashboard

```http
GET /api/dashboard/summary
GET /api/dashboard/alerts
GET /api/dashboard/actions
```

---

## 8.3 Cash Flow

```http
GET  /api/cashflow/forecast?days=30
GET  /api/cashflow/forecast?days=60
POST /api/cashflow/recalculate
```

---

## 8.4 Clients

```http
GET  /api/clients/risk
GET  /api/clients/{client_id}/risk
POST /api/clients/{client_id}/generate-reminder-email
```

---

## 8.5 Scenarios

```http
POST /api/scenarios/run
POST /api/scenarios/client-delay
POST /api/scenarios/sales-drop
POST /api/scenarios/supplier-pressure
```

---

## 8.6 Emails

```http
POST /api/emails/generate
GET  /api/emails/drafts
POST /api/emails/validate
```

---

## 8.7 Reports

```http
POST /api/reports/generate
GET  /api/reports/latest
```

---

## 8.8 Assistant CFO simple

```http
POST /api/assistant/ask
```

---

# 9. Modèle de données MVP

## 9.1 Tables minimales

```text
companies
clients
suppliers
invoices
payments
expenses
cashflow_forecasts
risk_scores
scenarios
email_drafts
reports
uploaded_files
```

---

## 9.2 Description rapide

### companies

Stocke les informations de l’entreprise.

### clients

Stocke les clients de la PME.

### suppliers

Stocke les fournisseurs.

### invoices

Stocke les factures clients ou fournisseurs.

### payments

Stocke les paiements reçus ou effectués.

### expenses

Stocke les charges fixes ou variables.

### cashflow_forecasts

Stocke les prévisions de trésorerie générées.

### risk_scores

Stocke les scores de risque clients/fournisseurs.

### scenarios

Stocke les scénarios testés et leurs résultats.

### email_drafts

Stocke les emails générés par l’IA.

### reports

Stocke les rapports financiers générés.

### uploaded_files

Stocke les fichiers importés.

---

# 10. Flux de démonstration idéal

Voici le scénario de démo recommandé devant le jury :

```text
1. La PME importe un fichier Excel.
2. Le dashboard affiche la santé financière.
3. FinAlert détecte un risque dans 23 jours.
4. L’utilisateur ouvre le scénario “client en retard”.
5. Le cash runway chute de 24 jours à 13 jours.
6. L’IA explique pourquoi.
7. L’IA propose 3 actions.
8. L’utilisateur génère un email de relance.
9. L’utilisateur génère un mini rapport financier.
10. Le système montre que les données sensibles sont anonymisées avant LLM.
```

Phrase forte de démonstration :

> En moins de deux minutes, FinAlert Shield AI transforme un fichier financier brut en prévision de cash flow, risque client, scénario de crise, plan d’action, email de relance et rapport financier.

---

# 11. Roadmap de développement MVP

## Phase 1 — Données et calculs

Objectif : construire la base fonctionnelle.

Tâches :

```text
Créer dataset Excel/CSV réaliste
Créer import CSV/Excel
Parser les données avec Pandas
Calculer cash disponible
Calculer entrées/sorties prévues
Calculer cash runway
Identifier factures en retard
```

---

## Phase 2 — Dashboard

Objectif : rendre la solution visuelle et démontrable.

Tâches :

```text
Créer page dashboard
Créer cartes KPI
Créer graphique cash flow
Créer liste des alertes
Créer liste des actions recommandées
```

---

## Phase 3 — Risk Scoring

Objectif : identifier les clients prioritaires.

Tâches :

```text
Calculer score client
Classer les clients par risque
Afficher tableau clients à risque
Créer détail client
```

---

## Phase 4 — Scénarios

Objectif : démontrer l’intelligence prédictive.

Tâches :

```text
Scénario client en retard
Scénario baisse des ventes
Scénario pression fournisseur
Comparer avant/après
Générer recommandations
```

---

## Phase 5 — IA générative

Objectif : montrer l’utilité concrète du LLM.

Tâches :

```text
Créer prompts email
Créer prompts rapport
Générer email de relance
Générer email banque
Générer mini rapport
Ajouter validation humaine
```

---

## Phase 6 — Privacy Guard

Objectif : répondre à la critique sur la confidentialité.

Tâches :

```text
Créer fonction anonymisation
Masquer noms clients
Masquer ICE/RIB si présents
Afficher avant/après anonymisation
Expliquer que le LLM reçoit un contexte réduit
```

---

# 12. Priorités réelles de développement

| Ordre | Tâche | Importance |
|---:|---|---|
| 1 | Créer dataset Excel/CSV réaliste | Très élevée |
| 2 | Backend import + parsing | Très élevée |
| 3 | Calcul cash flow simple | Très élevée |
| 4 | Dashboard frontend | Très élevée |
| 5 | Score client | Élevée |
| 6 | Scénarios | Élevée |
| 7 | Email IA | Élevée |
| 8 | Rapport financier | Moyenne |
| 9 | Privacy Guard demo | Très élevée |
| 10 | Auth | Moyenne pour hackathon |

---

# 13. Architecture MVP simplifiée

```text
Frontend
│
├── Upload Excel/CSV
├── Dashboard
├── Cash Flow Chart
├── Client Risk Table
├── Scenario Simulator
├── Email Preview
└── Financial Report Preview

Backend
│
├── Import Service
├── Cash Flow Engine
├── Risk Engine
├── Scenario Engine
├── AI Email Service
├── AI Report Service
└── Privacy Guard

Data
│
├── CSV/Excel files
├── SQLite/PostgreSQL
└── Generated reports

AI
│
├── LLM for explanations
├── LLM for emails
├── LLM for reports
└── No LLM for critical calculations
```

---

# 14. Message final à présenter au jury

> Notre MVP montre comment une PME peut passer d’un simple fichier Excel à une décision financière concrète. FinAlert Shield AI importe les données, calcule le cash flow, détecte un risque, simule son impact, explique la cause, puis génère un plan d’action, un email de relance et un rapport financier. Le tout avec une approche privacy-first où les données sensibles sont masquées avant toute interaction avec un LLM.

---

# 15. Conclusion

Le meilleur MVP de FinAlert Shield AI est un **AI Cash Risk Copilot**.

Il doit prouver cinq choses :

1. La solution utilise des données financières concrètes.
2. Elle prédit un risque de trésorerie.
3. Elle explique la cause du risque.
4. Elle propose des actions pratiques.
5. Elle protège les données sensibles.

Ce MVP est assez simple pour être développé rapidement, mais assez fort pour convaincre un jury technique, business et innovation.
