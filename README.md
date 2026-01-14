# Portfolio Website avec Chatbot RAG

Site web portfolio personnel de Frédéric Klein avec chatbot intelligent basé sur RAG (Retrieval-Augmented Generation) utilisant Claude AI.

## 🚀 Fonctionnalités

- **Portfolio moderne** : Présentation professionnelle du parcours, compétences et certifications
- **Chatbot intelligent** : Assistant virtuel utilisant RAG pour répondre aux questions sur le profil
- **Architecture RAG** : Indexation vectorielle du CV pour des réponses contextuelles précises
- **Design responsive** : Interface moderne optimisée pour tous les appareils
- **Stack Red Hat** : Construit avec Quarkus et technologies open-source

## 🛠️ Technologies

### Backend
- **Quarkus** : Framework Java cloud-native
- **Claude Sonnet 4.5** : LLM d'Anthropic pour le chatbot
- **Voyage AI** : Génération d'embeddings vectoriels
- **Qute Templates** : Templating server-side

### Frontend
- **HTML/CSS/JavaScript** : Interface utilisateur moderne
- **Server-Sent Events (SSE)** : Streaming des réponses du chatbot

### Déploiement
- **Docker** : Conteneurisation
- **AWS** : Cloud provider cible

## 📋 Prérequis

- **Java 21+**
- **Maven 3.9+**
- **Docker** (optionnel)
- **API Keys** :
  - Anthropic Claude API Key ([obtenir ici](https://console.anthropic.com/))
  - Voyage AI API Key ([obtenir ici](https://www.voyageai.com/))

## ⚙️ Configuration

1. Créer le fichier `.env` à partir de `.env.example`
```bash
cp .env.example .env
```

2. Éditer `.env` et ajouter vos API keys
```bash
ANTHROPIC_API_KEY=sk-ant-votre-cle-ici
VOYAGE_API_KEY=votre-cle-voyage-ici
```

## 🚀 Démarrage

### Mode développement (avec auto-reload)

```bash
export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"
export JAVA_HOME="/opt/homebrew/opt/openjdk@21"
source .env

./mvnw quarkus:dev
```

L'application sera accessible sur `http://localhost:8080`

### Build et run en production

```bash
# Build
./mvnw package

# Run
source .env
java -jar target/quarkus-app/quarkus-run.jar
```

### Avec Docker

```bash
# Build l'image
docker build -t fklein/portfolio .

# Run le container
docker run -p 8080:8080 --env-file .env fklein/portfolio
```

### Avec Docker Compose

```bash
docker-compose up --build
```

## 📚 APIs

### Endpoints principaux

- `GET /` - Page d'accueil du portfolio
- `GET /api/profile` - Données du profil en JSON
- `POST /api/chat/stream` - Chat avec streaming (SSE)
- `POST /api/chat` - Chat sans streaming
- `GET /api/chat/health` - Health check
- `GET /swagger-ui` - Documentation Swagger

### Exemple de requête chat

```bash
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Quelle est ton expérience avec Kubernetes?", "role": "user"}'
```

## 🏗️ Architecture RAG

1. **Indexation** (au démarrage)
   - Chargement du CV depuis `cv.json`
   - Découpage en chunks sémantiques
   - Génération d'embeddings avec Voyage AI
   - Stockage dans le vector store en mémoire

2. **Pipeline de requête**
   - Réception de la question utilisateur
   - Génération de l'embedding de la question
   - Recherche de similarité dans le vector store
   - Construction du contexte avec les top-K chunks
   - Génération de la réponse avec Claude
   - Streaming de la réponse au client

## 📁 Structure du projet

```
portfolio/
├── src/
│   ├── main/
│   │   ├── java/com/fklein/
│   │   │   ├── models/           # Modèles de données
│   │   │   ├── services/         # Services (RAG, Claude, Embeddings, VectorStore)
│   │   │   └── resources/        # REST Controllers
│   │   └── resources/
│   │       ├── data/
│   │       │   └── cv.json       # Données du CV
│   │       ├── templates/        # Templates Qute
│   │       ├── META-INF/resources/
│   │       │   ├── css/          # Styles
│   │       │   └── js/           # Scripts frontend
│   │       └── application.properties
│   └── test/                     # Tests
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

## 👤 Auteur

**Frédéric Klein**
- LinkedIn: [fklein82](https://www.linkedin.com/in/fklein82/)
- Website: [fklein.me](https://www.fklein.me)
- Blog: [blog.fklein.me](https://blog.fklein.me)

## 📄 Licence

Ce projet est un portfolio personnel.

---

Propulsé par Quarkus, Claude AI et Voyage AI
