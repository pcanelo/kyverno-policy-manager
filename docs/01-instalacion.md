# 01 · Instalación de Kyverno con Helm (High Availability)

Este documento describe la instalación recomendada de Kyverno mediante Helm en modo High Availability, con las notas específicas para Amazon EKS y Google GKE.

## Requisitos previos

- Un clúster de Kubernetes compatible con la versión de Kyverno a instalar.
- `kubectl` configurado contra el clúster.
- `helm` 3.x instalado.
- Permisos de `cluster-admin` para la instalación inicial (Kyverno crea CRDs y webhooks).

## Versión

Esta guía requiere **Kyverno 1.20 o superior**, que incluye los tipos CEL de la API `policies.kyverno.io/v1` (`ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy`).

## Agregar el repositorio de Helm

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
```

## Instalación en modo High Availability

El modo High Availability ejecuta varias réplicas de cada controlador de Kyverno y las reparte entre nodos con anti-afinidad, de modo que la caída de un nodo (o de una zona) no deje al clúster sin Admission Controller.

Kyverno se compone de cuatro controladores:

| Controlador | Función |
|-------------|---------|
| `admissionController` | Atiende las solicitudes de admisión (webhooks). Es el componente crítico. |
| `backgroundController` | Ejecuta mutaciones y generaciones sobre recursos existentes (background scans). |
| `reportsController` | Produce los `PolicyReport` y `ClusterPolicyReport`. |
| `cleanupController` | Ejecuta la limpieza programada de recursos. |

Este repositorio incluye archivos `values` listos para cada plataforma en la carpeta `install/`.

### Amazon EKS

```bash
helm install kyverno kyverno/kyverno \
  -n kyverno --create-namespace \
  -f install/helm-values-eks.yaml
```

Notas EKS:

- El API server es gestionado por AWS y debe alcanzar el webhook de Kyverno en el puerto `9443` de los pods del admission controller. Con Security Groups restrictivos en subredes privadas, permita ese tráfico de entrada.
- Distribuya los nodos en varias Zonas de Disponibilidad para que la anti-afinidad reparta las réplicas y tolere la caída de una zona.
- Solo si usará `ImageValidatingPolicy` contra Amazon ECR, configure IRSA en la ServiceAccount del admission controller (ver `docs/06-image-validating-policy.md`).

### Google GKE

```bash
helm install kyverno kyverno/kyverno \
  -n kyverno --create-namespace \
  -f install/helm-values-gke.yaml
```

Notas GKE:

- En **clústeres privados**, cree una regla de firewall que permita el tráfico desde el rango del plano de control hacia el puerto `9443` del admission controller. Sin esta regla, los webhooks fallan por timeout y las operaciones del clúster pueden quedar bloqueadas según la `failurePolicy`.
- En **GKE Autopilot**, ajuste `requests`/`limits` a las clases de cómputo permitidas.
- Use **clústeres regionales** (multi-zona) para disponibilidad real.
- Solo si usará `ImageValidatingPolicy` contra Artifact Registry, habilite Workload Identity en la ServiceAccount del admission controller.

## Verificar la instalación

```bash
# Pods de los cuatro controladores en estado Running
kubectl get pods -n kyverno

# CRDs de la API moderna
kubectl get crd | grep policies.kyverno.io

# Debe listar, entre otros:
#   validatingpolicies.policies.kyverno.io
#   mutatingpolicies.policies.kyverno.io
#   generatingpolicies.policies.kyverno.io
#   imagevalidatingpolicies.policies.kyverno.io
```

Verifique que las réplicas del admission controller estén repartidas en distintos nodos:

```bash
kubectl get pods -n kyverno -l app.kubernetes.io/component=admission-controller \
  -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName
```

## Desinstalación

```bash
helm uninstall kyverno -n kyverno
```

> Advertencia: al desinstalar Kyverno se eliminan sus webhooks. Las políticas dejan de aplicarse de inmediato. Elimine primero las políticas si desea una transición controlada.

## Siguiente paso

Continúe con [02-admission-controller.md](02-admission-controller.md) para entender cómo Kyverno se registra como Admission Controller.
