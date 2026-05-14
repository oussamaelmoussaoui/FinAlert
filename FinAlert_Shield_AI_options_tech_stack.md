# FinAlert Shield AI — Options, Modules IA et Tech Stack

## 1. Vision générale du projet

**FinAlert Shield AI** est un copilote financier privé destiné aux PME marocaines.  
Il aide les dirigeants à anticiper les tensions de trésorerie, comprendre la rentabilité, détecter les risques clients/fournisseurs, générer des scénarios financiers et préparer des actions concrètes : relances clients, rapports financiers, demandes bancaires, notifications et recommandations.

Le projet ne remplace pas un ERP comme Odoo.  
Il agit comme une **couche intelligente d’analyse, de prédiction et d’action** au-dessus des données existantes : fichiers Excel, factures, paiements, relevés bancaires, historiques clients, charges fixes, projets en cours et données saisies manuellement.

---

## 2. Concepts financiers intégrés

### 2.1 Cash Flow

Le **cash flow** représente les entrées et sorties réelles d’argent dans l’entreprise.

Il répond à la question :

> Est-ce que l’entreprise aura assez d’argent disponible dans les prochains jours ou mois ?

Exemples d’éléments utilisés :

- Encaissements clients
- Paiements fournisseurs
- Salaires
- Loyers
- Charges fixes
- Dettes
- Taxes
- Remboursements bancaires
- Factures en retard
- Paiements attendus

Objectif dans FinAlert Shield AI :

- Prévoir le cash disponible à 15, 30, 60 et 90 jours
- Identifier les périodes critiques
- Détecter les risques de manque de trésorerie
- Recommander des actions avant la crise

---

### 2.2 P&L — Profit and Loss

Le **P&L**, ou **Profit and Loss Statement**, correspond au compte de résultat.

Il répond à la question :

> Est-ce que l’entreprise est rentable ?

Il compare les revenus et les charges sur une période donnée.

Exemple :

| Élément | Exemple |
|---|---:|
| Chiffre d’affaires | 200 000 MAD |
| Coût des marchandises | -90 000 MAD |
| Salaires | -40 000 MAD |
| Charges fixes | -25 000 MAD |
| Résultat | +45 000 MAD |

Différence importante :

| Concept | Question principale |
|---|---|
| Cash Flow | Est-ce que j’ai assez d’argent disponible ? |
| P&L | Est-ce que mon activité est rentable ? |

Une PME peut être rentable sur papier, mais avoir un problème de trésorerie si les clients paient trop tard.

---

## 3. Options principales du projet

## 3.1 Diagnostic financier instantané

Cette option permet à une PME d’obtenir une vision claire de sa situation actuelle.

### Fonctionnalités

- Cash disponible
- Charges fixes
- Créances clients
- Dettes fournisseurs
- Factures en retard
- Marge globale
- Solde prévisionnel
- Niveau de risque financier
- Besoin potentiel de financement

### Valeur business

Le dirigeant comprend rapidement si son entreprise est stable, sous pression ou en situation critique.

---

## 3.2 AI Cash Flow Generator

Cette option génère automatiquement une prévision de trésorerie.

### Données utilisées

- Historique des paiements
- Factures clients
- Factures fournisseurs
- Charges fixes
- Relevés bancaires
- Délais moyens de paiement
- Projets en cours
- Échéances futures

### Sorties générées

- Cash flow à 15 jours
- Cash flow à 30 jours
- Cash flow à 60 jours
- Cash flow à 90 jours
- Date probable de tension de trésorerie
- Solde minimum prévu
- Actions recommandées

### Exemple d’alerte

> Dans 26 jours, votre solde risque de passer sous le seuil critique à cause du retard probable du client A et du paiement fournisseur B.

---

## 3.3 AI P&L Analyzer

Cette option analyse la rentabilité de l’entreprise.

### Fonctionnalités

- Analyse du chiffre d’affaires
- Analyse des charges
- Détection de baisse de marge
- Identification des produits ou services les plus rentables
- Comparaison entre revenus et coûts
- Analyse mensuelle ou trimestrielle
- Résumé automatique en langage simple

### Exemple de sortie

> Votre chiffre d’affaires augmente, mais votre marge baisse à cause de la hausse des coûts fournisseurs et des remises accordées à certains clients.

---

## 3.4 AI Scenario Builder

Cette option permet de simuler des scénarios financiers.

### Scénarios possibles

- Retard de paiement d’un client important
- Baisse des ventes
- Hausse des charges
- Hausse du prix fournisseur
- Retard d’un projet
- Perte d’un client majeur
- Recrutement d’un nouvel employé
- Demande de crédit bancaire
- Paiement anticipé d’une dette
- Nouveau projet commercial

### Résultats

Pour chaque scénario, l’IA calcule :

- Impact sur le cash
- Impact sur la marge
- Niveau de risque
- Date critique
- Actions recommandées

### Exemple

> Si le client A paie avec 30 jours de retard, votre cash runway passe de 47 jours à 19 jours.

---

## 3.5 AI Client Payment Risk Agent

Cet agent évalue le risque de paiement de chaque client.

### Critères analysés

- Retards passés
- Montants dus
- Nombre de factures ouvertes
- Délais moyens de paiement
- Poids du client dans le chiffre d’affaires
- Historique d’incidents
- Évolution récente du comportement

### Sorties

- Score de risque client
- Niveau : faible, moyen, élevé, critique
- Montant exposé
- Recommandation de relance
- Conditions de paiement recommandées

### Exemple

> Client B : risque élevé. Il représente 32% du chiffre d’affaires mensuel et paie en moyenne avec 22 jours de retard.

---

## 3.6 AI Supplier Risk Agent

Cet agent analyse les fournisseurs qui peuvent fragiliser la trésorerie ou la marge.

### Critères analysés

- Hausse des prix
- Délais de paiement imposés
- Dépendance à un fournisseur
- Factures critiques à venir
- Risque de rupture
- Impact sur la marge

### Sorties

- Score fournisseur
- Fournisseurs à surveiller
- Paiements à négocier
- Recommandations de report ou de fractionnement

---

## 3.7 AI Proposal Builder

Cette option aide les PME à construire de nouvelles propositions commerciales.

### Fonctionnalités

- Génération de devis
- Génération de propositions commerciales
- Estimation de marge
- Recommandation d’acompte
- Proposition de calendrier de paiement
- Détection du risque financier avant signature
- Conseils sur les conditions de paiement

### Exemple

> Pour ce projet de 120 000 MAD, il est recommandé de demander 40% d’acompte afin d’éviter une tension de trésorerie pendant l’exécution.

---

## 3.8 Project Milestones & Timeline Tracker

Cette option relie les projets en cours à la trésorerie.

### Fonctionnalités

- Suivi des projets actifs
- Suivi des milestones
- Paiements liés aux étapes
- Retards de livraison
- Factures à émettre
- Impact des retards sur le cash flow
- Timeline visuelle du projet

### Exemple

> Le projet A est en retard de 8 jours. Cela décale un encaissement de 35 000 MAD et augmente le risque de trésorerie fin du mois.

---

## 3.9 AI Email Agent

Cet agent génère des communications professionnelles.

### Types d’emails générés

- Relance client avant échéance
- Relance douce après retard
- Relance ferme
- Demande de paiement partiel
- Email à une banque
- Demande de facilité de caisse
- Email fournisseur pour négocier un délai
- Notification interne au dirigeant

### Sécurité

Les emails ne sont jamais envoyés automatiquement sans validation humaine.

### Exemple

> L’agent prépare l’email, mais le dirigeant doit le valider avant l’envoi.

---

## 3.10 AI Notification Agent

Cette option déclenche des alertes intelligentes.

### Types de notifications

- Facture critique en retard
- Solde prévisionnel insuffisant
- Marge en baisse
- Client à risque élevé
- Fournisseur critique
- Projet en retard
- Paiement bancaire proche
- Besoin probable de financement

### Canaux possibles

- Dashboard
- Email
- WhatsApp Business
- SMS
- Notification web
- Notification mobile

---

## 3.11 AI Financial Report Generator

Cette option génère des rapports financiers compréhensibles.

### Rapports possibles

- Rapport mensuel dirigeant
- Rapport de trésorerie
- Rapport P&L
- Rapport bancaire
- Rapport investisseurs/associés
- Rapport de risque client
- Rapport fournisseur
- Rapport de performance projet
- Rapport de scénarios

### Exemple de rapport bancaire

Le rapport peut contenir :

- Situation actuelle
- Prévision de cash flow
- Risques identifiés
- Besoin de financement
- Justification
- Plan d’action
- Capacité de remboursement

---

## 3.12 AI Action Planner

Cette option transforme les risques en actions concrètes.

### Exemple de plan d’action

| Priorité | Action | Impact estimé |
|---|---|---:|
| 1 | Relancer client A | +40 000 MAD potentiel |
| 2 | Négocier fournisseur B | +15 jours de cash |
| 3 | Reporter une dépense non urgente | +12 000 MAD |
| 4 | Préparer une demande bancaire | Sécuriser 30 jours |

### Valeur

Le produit ne fait pas seulement de l’analyse.  
Il aide le dirigeant à agir rapidement.

---

## 3.13 AI Anomaly Detector

Cette option détecte les comportements inhabituels.

### Anomalies possibles

- Facture anormalement élevée
- Charge inhabituelle
- Paiement manquant
- Client qui ralentit ses paiements
- Hausse soudaine d’un fournisseur
- Baisse brutale de marge
- Doublon de facture
- Dépense non classifiée
- Écart entre facture et paiement

---

## 3.14 AI Assistant CFO

L’utilisateur peut discuter avec un assistant financier intelligent.

### Questions possibles

- Pourquoi ma trésorerie est en risque ?
- Quel client dois-je relancer en premier ?
- Est-ce que je peux accepter ce nouveau projet ?
- Est-ce que je peux recruter maintenant ?
- Quelle dépense dois-je reporter ?
- Comment améliorer ma marge ?
- Dois-je demander un financement bancaire ?
- Quel scénario est le plus dangereux ?

### Réponse attendue

L’assistant répond en langage simple, avec :

- Explication
- Chiffres clés
- Cause du risque
- Recommandation
- Action proposée

---

## 3.15 Alertes sectorielles et externes

Cette option enrichit l’analyse avec des données externes.

### Données possibles

- Taux de change
- Tendances import/export
- Inflation
- Risques sectoriels
- Délais de paiement sectoriels
- Données économiques publiques
- Données Bank Al-Maghrib
- Données Office des Changes
- Données Observatoire TPME

### Utilité

Aider la PME à comprendre si le risque vient seulement de son activité interne ou aussi du contexte économique.

---

# 4. Modules IA recommandés

## 4.1 Data Cleaning Agent

### Rôle

Préparer les données avant analyse.

### Tâches

- Nettoyer les fichiers Excel
- Supprimer les doublons
- Classifier les transactions
- Rapprocher factures et paiements
- Détecter les valeurs manquantes
- Identifier les incohérences

---

## 4.2 Financial Engine

### Rôle

Effectuer les calculs financiers fiables.

### Tâches

- Calcul de cash flow
- Calcul de marge
- Calcul de cash runway
- Calcul de BFR
- Calcul de dettes/créances
- Calcul de rentabilité
- Calcul de seuils critiques

Important :

> Les calculs financiers ne doivent pas dépendre uniquement du LLM.

---

## 4.3 Forecasting Agent

### Rôle

Prévoir les flux futurs.

### Tâches

- Prévision des encaissements
- Prévision des décaissements
- Estimation des retards probables
- Projection du solde futur
- Prévision 15/30/60/90 jours

---

## 4.4 Risk Scoring Agent

### Rôle

Attribuer un score de risque aux éléments financiers.

### Entités scorées

- Clients
- Fournisseurs
- Factures
- Projets
- Scénarios
- Charges
- Échéances

---

## 4.5 Scenario Simulation Agent

### Rôle

Tester des hypothèses financières.

### Tâches

- Simuler des retards
- Simuler des baisses de ventes
- Simuler des hausses de coûts
- Simuler un nouveau projet
- Simuler un besoin bancaire
- Comparer plusieurs scénarios

---

## 4.6 Report Generation Agent

### Rôle

Générer des rapports structurés.

### Tâches

- Résumé dirigeant
- Rapport bancaire
- Rapport P&L
- Rapport cash flow
- Rapport de risque
- Rapport de scénario

---

## 4.7 Communication Agent

### Rôle

Générer les communications professionnelles.

### Tâches

- Emails clients
- Emails banques
- Emails fournisseurs
- Notifications internes
- Messages courts
- Relances personnalisées

---

## 4.8 Proposal Builder Agent

### Rôle

Aider la PME à vendre sans fragiliser sa trésorerie.

### Tâches

- Générer proposition commerciale
- Calculer marge estimée
- Proposer acompte
- Proposer échéancier
- Identifier risque financier du projet

---

## 4.9 Privacy Guard Agent

### Rôle

Protéger les données sensibles avant interaction avec un LLM.

### Tâches

- Masquer les noms clients
- Masquer RIB, ICE, identifiants
- Anonymiser les données
- Réduire les données envoyées au minimum nécessaire
- Bloquer les informations sensibles non nécessaires

---

# 5. Tech Stack détaillé proposé

## 5.1 Frontend Web

### Framework

- Next.js
- React
- TypeScript

### UI

- Tailwind CSS
- shadcn/ui
- Recharts
- Lucide React
- Framer Motion

### Fonctionnalités frontend

- Dashboard dirigeant
- Import de fichiers
- Visualisation cash flow
- Timeline projets
- Scénarios interactifs
- Chat assistant CFO
- Alertes
- Rapports exportables
- Validation des emails générés

---

## 5.2 Backend API

### Framework

- FastAPI
- Python

### Rôle

- Gestion des utilisateurs
- API de données financières
- Gestion des imports
- Orchestration des agents IA
- Génération de rapports
- Gestion des alertes
- Communication avec base de données
- Sécurité et authentification

### Libraries utiles

- Pydantic
- SQLAlchemy
- Alembic
- Pandas
- NumPy
- OpenPyXL
- PyMuPDF ou pdfplumber
- python-docx
- WeasyPrint ou ReportLab

---

## 5.3 Base de données

### Base principale

- PostgreSQL

### Données stockées

- Utilisateurs
- Entreprises
- Clients
- Fournisseurs
- Factures
- Paiements
- Charges
- Projets
- Milestones
- Scénarios
- Rapports
- Alertes
- Logs d’actions

### Cache / jobs

- Redis

Utilisation :

- File d’attente
- Cache temporaire
- Sessions
- Jobs asynchrones
- Notifications

---

## 5.4 Stockage fichiers

### Option locale pour MVP

- Stockage local sécurisé

### Option production

- MinIO
- S3 compatible storage
- Cloud privé

### Fichiers stockés

- Excel
- CSV
- PDF
- Relevés bancaires
- Rapports générés
- Exports

---

## 5.5 IA et Machine Learning

### Traitement de données

- Pandas
- NumPy
- Scikit-learn

### Prévision cash flow

- Prophet
- Statsmodels
- XGBoost
- LightGBM
- modèles de séries temporelles simples pour MVP

### Détection d’anomalies

- Isolation Forest
- Local Outlier Factor
- règles métier
- z-score
- détection de variation inhabituelle

### Scoring risque

- Scikit-learn
- XGBoost
- règles financières pondérées
- scoring hybride ML + rules

---

## 5.6 LLM et Agents IA

### Option locale / privée

- Llama 3.x
- Mistral
- Mixtral
- Phi
- Qwen
- Ollama pour MVP local
- vLLM pour déploiement plus avancé

### Option cloud contrôlée

- OpenAI API
- Mistral API
- Azure OpenAI
- Google Gemini

### Recommandation projet

Pour un pitch où la confidentialité est critique :

- MVP : Ollama + modèle local pour démonstration privacy-first
- Production : architecture hybride avec anonymisation avant appel LLM externe

### Framework agents

- LangChain
- LangGraph
- LlamaIndex
- CrewAI si besoin de démonstration multi-agent

### Usage du LLM

Le LLM doit servir à :

- Expliquer les résultats
- Générer les emails
- Générer les rapports
- Interpréter les scénarios
- Répondre aux questions du dirigeant
- Reformuler les recommandations

Le LLM ne doit pas être seul responsable des calculs financiers.

---

## 5.7 RAG financier privé

### Objectif

Permettre à l’assistant CFO de répondre à partir des documents de l’entreprise.

### Données indexées

- Rapports financiers
- Factures
- Historique de paiements
- Documents bancaires
- Notes de projets
- Politiques internes

### Vector database

- ChromaDB pour MVP
- Qdrant pour version plus robuste
- pgvector si vous voulez rester dans PostgreSQL

### Embeddings

- sentence-transformers
- multilingual-e5
- bge-m3
- OpenAI embeddings si cloud accepté

---

## 5.8 Sécurité et confidentialité

### Authentification

- JWT
- OAuth2
- Refresh tokens
- RBAC

### Sécurité données

- Chiffrement au repos
- Chiffrement en transit
- HTTPS
- Hashing des mots de passe
- Audit logs
- Accès par rôle
- Masquage des données sensibles
- Isolation par entreprise

### Privacy AI

- Anonymisation avant LLM
- Redaction des données sensibles
- LLM local possible
- Pas d’entraînement sur les données clients
- Human-in-the-loop
- Logs contrôlés

---

## 5.9 Génération de rapports

### Formats

- PDF
- DOCX
- HTML
- CSV
- Excel

### Outils

- WeasyPrint
- ReportLab
- Jinja2 templates
- python-docx
- OpenPyXL

---

## 5.10 Notifications

### Canaux

- Email
- Dashboard
- WhatsApp Business API
- SMS
- Web push
- Mobile push

### Services possibles

- SMTP
- SendGrid
- Mailgun
- Twilio
- WhatsApp Business Cloud API
- Firebase Cloud Messaging

---

## 5.11 DevOps et déploiement

### Conteneurisation

- Docker
- Docker Compose

### CI/CD

- GitHub Actions

### Monitoring

- Prometheus
- Grafana
- Sentry
- OpenTelemetry

### Reverse proxy

- Nginx
- Traefik

### Déploiement MVP

- VPS
- Docker Compose
- PostgreSQL
- Redis
- FastAPI
- Next.js
- Ollama local si machine suffisante

### Déploiement avancé

- Kubernetes
- Helm
- Managed PostgreSQL
- Object storage privé
- GPU server pour LLM local

---

# 6. MVP recommandé pour le Miathon

Pour le Miathon, il est préférable de ne pas tout implémenter.

## MVP conseillé

### Module 1

Import Excel/CSV de données financières fictives.

### Module 2

Dashboard financier :

- cash disponible
- cash runway
- factures en retard
- clients à risque
- prévision à 30/60/90 jours

### Module 3

AI Cash Flow Generator.

### Module 4

AI Scenario Builder :

- retard client
- baisse ventes
- hausse fournisseur

### Module 5

AI Email Agent :

- génération d’un email de relance client
- validation humaine avant envoi

### Module 6

AI Financial Report Generator :

- mini rapport financier PDF ou HTML

### Module 7

Privacy-first demo :

- anonymisation des données avant LLM
- explication que les données brutes restent locales

---

# 7. Différenciation forte

## Pourquoi ce n’est pas juste un ERP ?

Un ERP enregistre les opérations.  
FinAlert Shield AI prédit les risques, explique les causes et propose des actions.

## Pourquoi ce n’est pas juste un dashboard ?

Un dashboard affiche des chiffres.  
FinAlert Shield AI transforme les chiffres en décisions.

## Pourquoi l’IA est nécessaire ?

L’IA permet de :

- comprendre les comportements de paiement
- simuler des scénarios
- détecter des anomalies
- générer des rapports
- écrire des emails adaptés
- expliquer les risques en langage simple
- recommander des actions personnalisées

## Pourquoi c’est adapté aux PME marocaines ?

Les PME ont souvent :

- des fichiers Excel dispersés
- une faible visibilité sur la trésorerie future
- des retards clients
- des difficultés à préparer des demandes bancaires
- peu de ressources financières internes
- un besoin d’outils simples, pratiques et confidentiels

---

# 8. Résumé final

FinAlert Shield AI doit être présenté comme un système complet composé de :

1. Un moteur financier fiable
2. Une couche IA prédictive
3. Des agents spécialisés
4. Un assistant CFO conversationnel
5. Un générateur de scénarios
6. Un générateur de rapports
7. Un générateur d’emails
8. Une architecture privacy-first

La promesse principale :

> Aider les PME marocaines à anticiper les tensions financières, comprendre leurs causes et agir avant que la situation devienne critique.
