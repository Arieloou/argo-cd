# argo-cd

Despliegue GitOps de una aplicación web en Kubernetes con **Argo CD**. Este repositorio es la
fuente de verdad: Argo CD detecta cada cambio en la rama `main` y sincroniza automáticamente
los recursos con el clúster.

## Estructura

```
k8s/
  deployment.yml   # Deployment web-app: 2 réplicas, requests/limits de CPU y memoria, puerto 80
  service.yml      # Service NodePort: 80 -> 80, nodePort 30080
  hpa.yml          # HPA: mínimo 2, máximo 5 réplicas, objetivo 50 % de CPU
argocd/
  application.yml  # Application de Argo CD que apunta a k8s/ con Automated Sync
```

## Aplicación

Imagen `registry.k8s.io/hpa-example` (Apache + PHP). Cada petición ejecuta un cálculo que consume
CPU, lo que permite observar el escalado del HPA.

## Requisitos

- Clúster Kubernetes (probado en minikube) con **Metrics Server**
  (`minikube addons enable metrics-server`).
- Argo CD instalado en el namespace `argocd`.

## Despliegue

```bash
kubectl apply -f argocd/application.yml
```

Argo CD crea el namespace `taller-argocd` y aplica los manifiestos de `k8s/`. La sincronización
automática tiene `prune` y `selfHeal` activos. Se ignora `/spec/replicas` del Deployment para que
Argo CD no revierta las réplicas que gestiona el HPA.

## Acceso

```bash
minikube service web-app -n taller-argocd --url
```

## Prueba de carga (HPA)

```bash
kubectl run load-generator -n taller-argocd --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://web-app; done"
kubectl get hpa web-app -n taller-argocd --watch
kubectl delete pod load-generator -n taller-argocd
```
