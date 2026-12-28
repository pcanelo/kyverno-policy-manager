# PLAN de trabajo

Orden de construcción del repositorio para enseñar el uso de Kyverno como Policy Manager en el Admission Controller de Kubernetes (Amazon EKS y Google GKE).

## Alcance técnico
- API moderna de Kyverno: `policies.kyverno.io/v1` (compatible con Kyverno 1.20 o superior).
- Tipos CEL-first: `ValidatingPolicy`, `MutatingPolicy`, `GeneratingPolicy`, `ImageValidatingPolicy`.
- Instalación con Helm en modo High Availability.
- Plataformas objetivo: Amazon EKS y Google GKE.

## Orden de trabajo
1. `PLAN.md` — este documento.
2. `README.md` — objetivo, índice y consideraciones por plataforma.
3. `docs/`
   - `01-instalacion.md` — instalación con Helm en HA, notas EKS y GKE.
   - `02-admission-controller.md` — registro como Admission Controller (webhooks) y flujo de `kubectl apply`.
   - `03-validating-policy.md` — label `team` obligatorio y bloqueo de contenedores privilegiados.
   - `04-mutating-policy.md` — agregar label `managed-by: kyverno` a Deployments.
   - `05-generating-policy.md` — crear NetworkPolicy por defecto al crear un Namespace.
   - `06-image-validating-policy.md` — verificación de firma de imagen (Cosign).
   - `07-policy-reports.md` — revisión de resultados con `PolicyReport`.
   - `08-mejores-practicas.md` — recomendaciones de operación.
4. `examples/` — manifiestos de prueba por tipo de política.
   - `validating/`, `mutating/`, `generating/`, `image-validating/`
5. `install/` — `helm-values-eks.yaml`, `helm-values-gke.yaml`.
6. `policies/` — políticas listas para aplicar.

## Verificación
- Validar coherencia de `apiVersion`/`kind` en todos los YAML.
- Confirmar que cada ejemplo incluye comando `kubectl` de prueba y la respuesta esperada del Admission Controller.
