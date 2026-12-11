# argo-cd

Despliegues GitOps en Kubernetes con **Argo CD**. Este repositorio es la fuente de verdad: Argo CD
detecta cada cambio en la rama `main` y sincroniza automáticamente los recursos con el clúster.

```
k8s/                       # Taller 1: Deployment + Service + HPA
rollouts/
  canary/                  # Taller 2: Rollout Canary + Service
  bluegreen/               # Taller 2: Rollout Blue-Green + Services activo y preview
argocd/
  application.yml          # Application del taller 1 (k8s/)
  rollouts-canary.yml      # Application del taller 2 (rollouts/canary)
  rollouts-bluegreen.yml   # Application del taller 2 (rollouts/bluegreen)
```

## Taller 1: aplicación con Deployment, Service y HPA

### Estructura

```
k8s/
  deployment.yml   # Deployment web-app: 2 réplicas, requests/limits de CPU y memoria, puerto 80
  service.yml      # Service NodePort: 80 -> 80, nodePort 30080
  hpa.yml          # HPA: mínimo 2, máximo 5 réplicas, objetivo 50 % de CPU
argocd/
  application.yml  # Application de Argo CD que apunta a k8s/ con Automated Sync
```

### Aplicación

Imagen `registry.k8s.io/hpa-example` (Apache + PHP). Cada petición ejecuta un cálculo que consume
CPU, lo que permite observar el escalado del HPA.

### Requisitos

- Clúster Kubernetes (probado en minikube) con **Metrics Server**
  (`minikube addons enable metrics-server`).
- Argo CD instalado en el namespace `argocd`.

### Despliegue

```bash
kubectl apply -f argocd/application.yml
```

Argo CD crea el namespace `taller-argocd` y aplica los manifiestos de `k8s/`. La sincronización
automática tiene `prune` y `selfHeal` activos. Se ignora `/spec/replicas` del Deployment para que
Argo CD no revierta las réplicas que gestiona el HPA.

### Acceso

```bash
minikube service web-app -n taller-argocd --url
```

### Prueba de carga (HPA)

```bash
kubectl run load-generator -n taller-argocd --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://web-app; done"
kubectl get hpa web-app -n taller-argocd --watch
kubectl delete pod load-generator -n taller-argocd
```

## Taller 2: despliegue progresivo con Argo Rollouts

Los Deployments se sustituyen por recursos **Rollout** de Argo Rollouts, con dos estrategias:

| Estrategia | Rollout | Services (NodePort) | Promoción |
|---|---|---|---|
| Canary | `rollouts-canary` (5 réplicas) | `rollouts-canary` (30081) | 20 % → pausa indefinida → promote manual → 40/60/80 % con pausas de 2 min → 100 % |
| Blue-Green | `rollouts-bluegreen` (2 réplicas) | `rollouts-bluegreen-active` (30082), `rollouts-bluegreen-preview` (30083) | `autoPromotionEnabled: false` → promote manual |

### Versiones

Imagen `argoproj/rollouts-demo`: su página dibuja con el color de la versión cada petición atendida.

| Versión | Imagen | Uso |
|---|---|---|
| v1 | `argoproj/rollouts-demo:blue` | Versión inicial |
| v2 | `argoproj/rollouts-demo:yellow` | Nueva versión, promovida manualmente |
| v3 | `argoproj/rollouts-demo:bad-red` | Versión defectuosa (devuelve errores) para simular el rollback |

Cada cambio de versión es un commit que modifica la línea `image:` del `rollout.yml` correspondiente.

### Requisitos

- Argo Rollouts instalado en el namespace `argo-rollouts`:

  ```bash
  kubectl create namespace argo-rollouts
  kubectl apply --server-side -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/download/v1.11.0/install.yaml
  ```

- Plugin `kubectl argo rollouts` ([releases](https://github.com/argoproj/argo-rollouts/releases)).

### Despliegue

```bash
kubectl apply -f argocd/rollouts-canary.yml -f argocd/rollouts-bluegreen.yml
```

### Operación

```bash
kubectl argo rollouts get rollout rollouts-canary -n taller-rollouts --watch
kubectl argo rollouts promote rollouts-canary -n taller-rollouts   # promoción manual
kubectl argo rollouts abort rollouts-canary -n taller-rollouts     # rollback inmediato a la versión estable
kubectl argo rollouts dashboard                                    # http://localhost:3100
```

El rollback se completa con `git revert` del commit defectuoso, para que Git vuelva a coincidir con
lo desplegado. No se usa `kubectl argo rollouts undo`, porque Argo CD (`selfHeal`) lo revertiría.

### Acceso

```bash
minikube service rollouts-canary -n taller-rollouts --url
minikube service rollouts-bluegreen-active -n taller-rollouts --url
minikube service rollouts-bluegreen-preview -n taller-rollouts --url
```
