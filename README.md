# flask-docker-proxy
Projet DevOps mars 2026 Docker + Flask : API proxy mocks pour tests autonomes.

## Description
Serveur web Python (Flask) dockerisé simulant des API backends. Projet personnel.

## Fonctionnalités
- Route `/api/backend1` : JSON mock `{"status": "ok"}` (simule réponse backend).
- Conteneurisé : Portable Ubuntu/cloud (avantages Docker : isolation/portabilité).

## Stack technique
- Backend : Python 3.9 + Flask (API REST).
- DevOps : Docker, Dockerfile.

## Installation & Usage
```bash
git clone <votre-repo-github>
cd flask-docker-proxy
docker build -t proxy-app .
docker run -p 5000:5000 proxy-app