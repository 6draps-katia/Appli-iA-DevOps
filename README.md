# Assistant IA local avec Docker Compose

Déploiement d'un assistant IA local avec deux conteneurs Docker Compose (`ollama` et `web` en Streamlit), sans clé API externe.

## Lancement
1. Démarrer la stack : `docker compose up -d --build`
2. Télécharger le modèle : `docker compose exec ollama ollama pull llama3.2:1b`
3. Accéder à l'interface : http://localhost:8501
