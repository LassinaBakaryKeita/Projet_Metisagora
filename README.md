# Métisagora — Assistant commercial intelligent sur WhatsApp

**Métisagora** est une plateforme full-stack d'assistance commerciale et de gestion de boutique combinant un **chatbot intelligent connecté à WhatsApp Cloud API** et une **interface web d'administration** dédiée aux commerçants.

L'application repose sur deux piliers complémentaires :
1. **Côté client (WhatsApp) :** un agent conversationnel propulsé par **Google Gemini** qui comprend les demandes en langage naturel, interroge en temps réel la base de données produits et formule des réponses commerciales fiables (prix, disponibilités, comparaisons, recommandations) sans hallucination.
2. **Côté commerçant (Dashboard Web) :** une interface d'administration permettant de gérer le catalogue produits et les stocks, de suivre les indicateurs d'activité et de traiter les **escalades humaines** lors de demandes complexes ou de réclamations clients.

---

## Origine et signification du nom : Métisagora

**Métisagora** est un néologisme formé par composition savante à partir de deux racines du grec ancien : **μῆτις** (*mêtis*) et **ἀγορά** (*agora*).

- ***Mêtis* (μῆτις) — L’intelligence pratique et le conseil avisé :** Désigne dans la pensée grecque l'intelligence agile, adaptative et stratégique, capable d'analyser une situation concrète pour formuler la réponse la plus pertinente. Dans l'architecture du projet, cette racine incarne le moteur conversationnel (propulsé par l'API Google Gemini) qui interprète les demandes en langage naturel sur WhatsApp afin d'orienter les clients sur les produits, les tarifs et les disponibilités.
- ***Agora* (ἀγορά) — La place du marché et l’espace d’échange :** Représente le cœur commercial et public de la cité grecque, à la fois lieu de négoce et espace de dialogue. Dans la plateforme, elle symbolise l'écosystème complet de la boutique : le canal de messagerie WhatsApp côté client, la gestion du catalogue et des stocks depuis l'interface d'administration React, ainsi que la supervision humaine via le système d'escalade et de notifications.

> **Synthèse :** **Métisagora** signifie littéralement *« le marché animé par une intelligence de conseil »* — une solution hybride qui automatise le support et la vente sur WhatsApp tout en plaçant le commerçant au contrôle de son activité.

---

## Rôles et fonctionnalités principales

| Espace | Acteur | Fonctionnalités clés |
| :--- | :--- | :--- |
| **Canal WhatsApp** | `Client` | • Analyse d'intention en deux phases (classification JSON stricte puis génération commerciale ancrée sur PostgreSQL)<br>• Consultation du catalogue complet ou filtré uniquement sur les articles en stock<br>• Recherche ciblée par nom/description, vérification des prix, des quantités en stock et des extrêmes tarifaires (produit le plus cher / moins cher)<br>• Comparaison multi-produits et recommandations personnalisées avec prévention stricte des hallucinations<br>• Détection automatique des situations critiques (demande d'agent humain, réclamation, problème de commande) |
| **Interface Web** | `Administrateur / Vendeur` | • Gestion complète du catalogue produits (création, modification, suppression, mise à jour des prix et des stocks)<br>• Tableau de bord analytique de suivi de l'activité commerciale et des interactions<br>• Centre de notifications temps réel pour les escalades humaines avec niveaux de priorité (`high`, `medium`) |

### Architecture technique & Résilience
- **Traitement asynchrone des webhooks :** acquittement HTTP `200 OK` immédiat auprès de Meta (`< 100 ms`) et traitement IA exécuté en tâche de fond (`BackgroundTasks`) pour éliminer tout risque de timeout.
- **Circuit Breaker & Fallback multi-modèles :** basculement automatique entre plusieurs modèles Gemini avec mise en quarantaine temporaire en cas de saturation (`429` / `503` / timeout) et message de repli gracieux.

---

## Stack technique

| Couche | Technologies |
| :--- | :--- |
| **Frontend** | React, Vite, TypeScript / JavaScript, Tailwind CSS |
| **Backend** | Python 3.11+, FastAPI, Pydantic v2, SQLAlchemy, HTTPX |
| **Intelligence Artificielle** | Google Gemini API (`google-genai` SDK) — Pipeline en 2 phases (Intent Analysis + Response Generation) |
| **Intégration Messagerie** | Meta WhatsApp Business Cloud API (`v25.0` / Webhooks `v27.0`) |
| **Base de données** | PostgreSQL (**NeonDB**) |
| **Déploiement** | **Vercel** (Frontend SPA), **Render** (Backend FastAPI) |

---

## Installation et exécution en local

### 1. Prérequis
- **Python 3.11+** et `pip`
- **Node.js (v20+)** et `npm`
- Une base de données **PostgreSQL** (locale ou cloud sur NeonDB)
- Une clé API **Google Gemini** et un compte **Meta for Developers** (WhatsApp Cloud API)

### 2. Lancement du Backend (`port 8000`)

1. Placez-vous dans le dossier `backend`, créez un environnement virtuel et installez les dépendances :
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate        # Sous Windows : venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Configurez vos variables d'environnement dans un fichier `.env` à la racine du backend :
   - `DATABASE_URL`
   - `GEMINI_API_KEY`
   - `WHATSAPP_ACCESS_TOKEN`
   - `WHATSAPP_VERIFY_TOKEN`
   - `WHATSAPP_PHONE_NUMBER_ID`
   - `WHATSAPP_API_VERSION=v25.0`
3. Démarrez le serveur FastAPI :
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```
   > La documentation interactive Swagger est accessible sur `http://localhost:8000/docs` (incluant l'endpoint `POST /api/v1/chatbot/test` pour tester l'agent directement).

### 3. Lancement du Frontend (`port 3000` / `5173`)

1. Dans un autre terminal, placez-vous dans le dossier `frontend` et installez les dépendances :
   ```bash
   cd frontend
   npm install
   ```
2. Configurez l'URL de l'API backend (`VITE_API_URL=http://localhost:8000/api/v1`) puis lancez le serveur de développement :
   ```bash
   npm run dev
   ```

---

## Déploiement en production

### Backend (Render)
- **URL de production :** `https://backend-metisagora.onrender.com`
- **Webhook Meta WhatsApp :** `https://backend-metisagora.onrender.com/api/v1/integrations/whatsapp/webhook`
- **Commande de démarrage :** `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

### Frontend (Vercel)
- **URL de production :** `https://metisagora.vercel.app`
- **Framework Preset :** `Vite`
- **Build Command :** `npm run build`
- **Output Directory :** `dist`

---

## Auteur

**Lassina Bakary Keïta**  
Élève-ingénieur en Ingénierie Logicielle et Intelligence Artificielle (ILIA) — École Nationale des Sciences Appliquées de Fès (ENSA Fès).