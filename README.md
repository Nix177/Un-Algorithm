# The Un-Algorithm : Le Curseur de Conscience

Reprendre le pouvoir sur l'IA de recommandation par la transparence radicale.

## Concept
The Un-Algorithm transforme la boîte noire des flux sociaux en un tableau de bord ajustable. Il permet aux utilisateurs de passer d'un modèle où l'IA déduit les préférences à un modèle où ils les pilotent explicitement.

## Structure du Projet

### 1. Ingestion (`ingestion/Service.py`)
Service d'extraction de flux asynchrone utilisant Firecrawl pour transformer les pages (LinkedIn, X) en données structurées.

### 2. Classification Sémantique (`classification/LLMClassifier.ts`)
Utilise LangChain et GPT-4o pour scorer les contenus sur plusieurs dimensions (Technique, Émotionnel, etc.) et applique un reranking.

### 3. Interface (`frontend/InterfaceSliders.vue`)
Tableau de bord Vue.js implémentant la formule MMR (Maximal Marginal Relevance) pour laisser l'utilisateur ajuster le mix de son flux (Pertinence vs Découverte).

### 4. Viralité (`recipes/`)
Système de partage de configurations ("Recettes") pour échanger des filtres algorithmiques (ex: "Mode Zen").

## Usage
Ce projet est une preuve de concept active. 

### 🌐 Démo Live
**[Voir la Démo (GitHub Pages)](https://[YOUR-USERNAME].github.io/un-algorithm/)**

### Fonctionnalités V2.1
- **Interface Glassmorphism** : Design immersif et réactif.
- **Cookie Drop** : Glissez vos "cookies" pour calibrer l'algorithme.
- **Pilotage Fin** : Boostez ou Bannissez chaque contenu individuellement.
- **Exploration Radicale** : Algorithme MMR simulé.
- **Gamification** : Débloquez le badge "Explorateur" en sortant de votre zone de confort.
- **Viralité** : Partagez vos recettes de curation.

### Installation Locale
1. Clonez ce repo.
2. Ouvrez `index.html` dans votre navigateur.


