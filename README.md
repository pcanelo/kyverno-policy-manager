# Kyverno como Policy Manager en el Admission Controller de Kubernetes

Guía práctica para que el equipo aprenda a instalar Kyverno y a escribir políticas que actúan como Admission Controller en Kubernetes, con foco en clústeres de Amazon EKS y Google GKE.

## Objetivo

Capacitar al equipo para:

1. Instalar Kyverno con Helm en modo High Availability sobre EKS y GKE.
2. Comprender cómo Kyverno se registra como Admission Controller mediante `ValidatingWebhookConfiguration` y `MutatingWebhookConfiguration`.
3. Escribir y aplicar políticas que validan, mutan o generan recursos en el momento de su creación o actualización, usando la API moderna `policies.kyverno.io/v1`.
4. Revisar los resultados de las políticas mediante `PolicyReport`.

## Qué es Kyverno

Kyverno es un motor de políticas nativo de Kubernetes. Sus políticas se gestionan como recursos del clúster y el Admission Controller las evalúa cada vez que alguien crea o modifica un recurso. Según el tipo de política, Kyverno puede:

- **Validar**: aceptar o rechazar un recurso (`ValidatingPolicy`).
- **Mutar**: modificar un recurso antes de persistirlo (`MutatingPolicy`).
- **Generar**: crear recursos adicionales a partir de un evento (`GeneratingPolicy`).
- **Verificar imágenes**: validar firmas y atestaciones de imágenes de contenedor (`ImageValidatingPolicy`).

## Versión de la API

Esta guía utiliza la API moderna de Kyverno, basada en CEL (Common Expression Language):

- Grupo y versión: `policies.kyverno.io/v1`.
- Compatibilidad: Kyverno **1.20 o superior**.
- Los tipos `ClusterPolicy` y `CleanupPolicy` del motor antiguo fueron retirados en Kyverno 1.20. Esta guía no los utiliza.

## ¿Por qué Kyverno y no Gatekeeper o JSPolicy?

Se eligió Kyverno como punto de partida para implementar Policy-Based Access Control (PBAC) por las siguientes razones prácticas:

- Las políticas se escriben en YAML nativo de Kubernetes, sin necesidad de aprender un lenguaje adicional (como Rego en OPA/Gatekeeper o JavaScript en JSPolicy).
- Se integra de forma nativa como recurso del clúster y actúa directamente como Admission Controller.
- Reduce la fricción de adopción inicial para equipos que ya trabajan con manifiestos de Kubernetes.
- Permite comenzar con validaciones, mutaciones y generaciones de forma incremental y visible.

Una vez que la cultura de políticas esté consolidada en la organización, se puede evaluar una eventual migración o coexistencia con OPA/Gatekeeper si se requieren capacidades más avanzadas de expresión.

## Índice

| Documento | Contenido |
|-----------|-----------|
| [docs/01-instalacion.md](docs/01-instalacion.md) | Instalación con Helm en modo High Availability y notas para EKS y GKE. |
| [docs/02-admission-controller.md](docs/02-admission-controller.md) | Cómo Kyverno se registra como Admission Controller y qué ocurre en un `kubectl apply`. |
| [docs/03-validating-policy.md](docs/03-validating-policy.md) | `ValidatingPolicy`: label `team` obligatorio y bloqueo de contenedores privilegiados. |
| [docs/04-mutating-policy.md](docs/04-mutating-policy.md) | `MutatingPolicy`: agregar `managed-by: kyverno` a los Deployments. |
| [docs/05-generating-policy.md](docs/05-generating-policy.md) | `GeneratingPolicy`: crear una NetworkPolicy por defecto al crear un Namespace. |
| [docs/06-image-validating-policy.md](docs/06-image-validating-policy.md) | `ImageValidatingPolicy`: verificación de firma de imagen con Cosign. |
| [docs/07-policy-reports.md](docs/07-policy-reports.md) | Revisión de resultados con `PolicyReport`. |
| [docs/08-mejores-practicas.md](docs/08-mejores-practicas.md) | Recomendaciones de operación en producción. |

## Estructura del repositorio

```
kyverno-policy-manager/
├── README.md
├── PLAN.md
├── docs/                      Documentación paso a paso
├── examples/                  Manifiestos de prueba por tipo de política
│   ├── validating/
│   ├── mutating/
│   ├── generating/
│   └── image-validating/
├── install/                   values de Helm por plataforma
│   ├── helm-values-eks.yaml
│   └── helm-values-gke.yaml
└── policies/                  Políticas listas para aplicar
    ├── validating/
    ├── mutating/
    ├── generating/
    └── image-validating/
```

## Consideraciones por plataforma

### Amazon EKS

- El API server es gestionado por AWS. El plano de control debe alcanzar el webhook de Kyverno (puerto 9443 de los pods del admission controller). Con Security Groups restrictivos en subredes privadas, permita ese tráfico.
- Para verificar imágenes de Amazon ECR con `ImageValidatingPolicy`, use `credentials.providers: [amazon]` y otorgue permisos mediante IRSA (`ecr:GetAuthorizationToken`, `ecr:BatchGetImage`).
- Distribuya los nodos en varias Zonas de Disponibilidad para que la anti-afinidad reparta las réplicas.

### Google GKE

- En clústeres privados debe crear una regla de firewall que permita el tráfico desde el rango del plano de control hacia el puerto 9443 del admission controller; de lo contrario los webhooks fallan por timeout.
- Para verificar imágenes de Artifact Registry con `ImageValidatingPolicy`, use `credentials.providers: [google]` y habilite Workload Identity en la ServiceAccount del admission controller.
- En GKE Autopilot ajuste `requests`/`limits` a las clases de cómputo permitidas.
- Use clústeres regionales (multi-zona) para disponibilidad real.

## Inicio rápido

```bash
# 1. Instalar Kyverno en HA (ejemplo EKS)
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno \
  -n kyverno --create-namespace \
  -f install/helm-values-eks.yaml

# 2. Aplicar las políticas de ejemplo
kubectl apply -f policies/validating/
kubectl apply -f policies/mutating/
kubectl apply -f policies/generating/

# 3. Probar con los manifiestos de examples/
kubectl apply -f examples/validating/pod-sin-team-label.yaml   # debe ser rechazado
```

Las versiones citadas (Kyverno 1.20) corresponden a la documentación oficial de Kyverno. Contenido reformulado para cumplir con las restricciones de licencia. Fuente: [Kyverno Policy Types](https://kyverno.io/docs/policy-types/).


## Autoría

Repositorio creado y mantenido por Patricio Canelo para uso publico de equipos que usen K8s.