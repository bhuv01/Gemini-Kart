# Gemini-Kart Enterprise K8s Deployment

This repository contains the complete GitOps state for the Gemini-Kart e-commerce platform.

## Architecture
- **Frontend**: Nginx (React/UI simulation)
- **Product Catalog**: Backend API
- **Order Service**: Backend API
- **Database**: PostgreSQL (Orders)
- **Cache**: Redis (Catalog caching)
- **Message Queue**: RabbitMQ (Async order processing)

## Deployment Steps
1. **Push to Git:** ArgoCD requires manifests to be in a Git repository. Initialize a git repo in this folder, commit the files, and push to a public or private repository.
2. **Update URLs:** Open `root-app.yaml` and `argocd-apps/microservices.yaml`. Change `repoURL: 'https://github.com/bhuv01/gemini-kart.git'` to your actual Git repository URL.
3. **Deploy the Root App:** 
   Run: `kubectl apply -f root-app.yaml`
4. **Watch ArgoCD:** Open your ArgoCD UI. You will see the `gemini-kart-root` app automatically discover the 6 microservices and deploy them into the `gemini-kart` namespace.
