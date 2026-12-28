# 02 · Kyverno como Admission Controller

Este documento explica cómo Kyverno se registra como Admission Controller en Kubernetes y qué ocurre, paso a paso, cuando alguien ejecuta un `kubectl apply` o crea un recurso.

## Qué es un Admission Controller

El API server de Kubernetes procesa cada solicitud de creación, actualización o eliminación de recursos en varias etapas. Dos de esas etapas admiten webhooks externos:

1. **Mutating admission**: webhooks que pueden **modificar** el recurso antes de validarlo y persistirlo.
2. **Validating admission**: webhooks que pueden **aceptar o rechazar** el recurso, sin modificarlo.

Kyverno se inserta en ambas etapas mediante webhooks. El API server le envía la solicitud, Kyverno la evalúa contra las políticas vigentes y responde si se admite, se rechaza o se mutó.

## Cómo se registra Kyverno

Cuando se instala Kyverno y se aplican políticas, Kyverno crea y mantiene de forma automática dos objetos a nivel de clúster:

- `MutatingWebhookConfiguration`: registra el endpoint de Kyverno para la etapa de mutación. Lo usan las `MutatingPolicy` y la mutación de dígito de imagen de `ImageValidatingPolicy`.
- `ValidatingWebhookConfiguration`: registra el endpoint de Kyverno para la etapa de validación. Lo usan las `ValidatingPolicy` y `ImageValidatingPolicy`.

Puede inspeccionarlos:

```bash
kubectl get validatingwebhookconfigurations | grep kyverno
kubectl get mutatingwebhookconfigurations | grep kyverno

# Detalle de un webhook (reglas, recursos, failurePolicy, timeout)
kubectl get validatingwebhookconfigurations \
  kyverno-resource-validating-webhook-cfg -o yaml
```

### Webhooks dinámicos

Kyverno ajusta estos webhooks dinámicamente según las políticas instaladas. Si ninguna política afecta a `pods`, el webhook no interceptará operaciones sobre `pods`. Esto reduce la carga: el API server solo llama a Kyverno para los recursos y operaciones que alguna política realmente evalúa. Al aplicar o eliminar una política, Kyverno actualiza el `rules` del webhook correspondiente.

### `failurePolicy`: qué pasa si Kyverno no responde

Cada webhook tiene una `failurePolicy`:

- `Fail` (por defecto en reglas de enforcement): si Kyverno no responde dentro del `timeoutSeconds`, la operación se **rechaza**. Prioriza la seguridad sobre la disponibilidad.
- `Ignore`: si Kyverno no responde, la operación se **admite** sin evaluar. Prioriza la disponibilidad.

Por eso la instalación en High Availability es importante: evita que la indisponibilidad de Kyverno bloquee operaciones del clúster cuando la `failurePolicy` es `Fail`.

El campo `webhookConfiguration.timeoutSeconds` de una política ajusta el tiempo máximo de espera (por defecto 10 segundos, rango 1 a 30). Kyverno refleja ese valor en el webhook generado.

## Flujo de un `kubectl apply`

Cuando un usuario ejecuta `kubectl apply -f recurso.yaml`, ocurre lo siguiente:

```
Usuario
  │  kubectl apply -f pod.yaml
  ▼
API server de Kubernetes
  │  1. Autenticación y autorización (RBAC)
  │  2. Mutating admission  ──────────────►  Kyverno (MutatingWebhookConfiguration)
  │                                          evalúa MutatingPolicy
  │  ◄── recurso posiblemente modificado ──
  │  3. Validación del esquema del objeto
  │  4. Validating admission ─────────────►  Kyverno (ValidatingWebhookConfiguration)
  │                                          evalúa ValidatingPolicy / ImageValidatingPolicy
  │  ◄── admitido o rechazado (Deny) ──────
  │  5. Si fue admitido: se persiste en etcd
  ▼
Recurso creado (o error devuelto al usuario)
```

Detalle de cada etapa relevante para Kyverno:

1. **Mutating admission**. El API server envía el recurso a Kyverno. Las `MutatingPolicy` cuyo `matchConstraints` coincide pueden modificar el objeto (por ejemplo, agregar un label). El objeto modificado sigue al resto del flujo.
2. **Validating admission**. El API server envía el recurso (ya mutado) a Kyverno. Las `ValidatingPolicy` e `ImageValidatingPolicy` cuyo `matchConstraints` coincide lo evalúan:
   - Si todas las validaciones pasan, Kyverno responde `allowed: true` y el recurso continúa.
   - Si alguna validación con `validationActions: [Deny]` falla, Kyverno responde `allowed: false` con el mensaje de la política, y el API server devuelve el error al usuario. El recurso **no se crea**.
   - Si la validación usa `validationActions: [Audit]`, el recurso se admite igual y la violación se registra en un `PolicyReport` (ver `docs/07-policy-reports.md`).

## Respuesta del Admission Controller

Cuando una política de tipo `Deny` rechaza un recurso, el usuario ve un error similar a:

```
Error from server: error when creating "pod.yaml": admission webhook
"validate.kyverno.svc-fail" denied the request:

resource Pod/default/pod-sin-team was blocked due to the following policies:

require-team-label:
  El Pod debe incluir el label 'team'.
```

Cuando el recurso cumple, el `kubectl apply` reporta la creación normalmente:

```
pod/pod-con-team created
```

## Enforcement vs. background

Los tipos CEL de Kyverno pueden evaluar recursos en dos momentos:

- **Admission (enforcement)**: en el momento del `apply`, a través del webhook. Es lo que bloquea o muta en tiempo real.
- **Background**: Kyverno reevalúa periódicamente los recursos ya existentes en el clúster y actualiza los `PolicyReport`, sin bloquear nada. Útil para detectar incumplimientos de recursos creados antes de aplicar la política.

El campo `spec.evaluation` de cada política controla si la evaluación de admisión y la de fondo están habilitadas.

## Siguiente paso

Continúe con [03-validating-policy.md](03-validating-policy.md) para escribir su primera `ValidatingPolicy`.
