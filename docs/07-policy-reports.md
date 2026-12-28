# 07 · PolicyReport

Kyverno registra el resultado de la evaluación de políticas en recursos `PolicyReport` (ámbito de namespace) y `ClusterPolicyReport` (ámbito de clúster). Son recursos estándar de la Policy WG Reports API de Kubernetes y permiten auditar el cumplimiento sin bloquear nada.

## Cuándo se generan

- **Modo `Audit`**: cuando una política usa `validationActions: [Audit]`, el recurso se admite igual y la violación queda registrada en un `PolicyReport`. Es ideal para evaluar el impacto de una política antes de activarla en `Deny`.
- **Background scans**: el `reportsController` reevalúa periódicamente los recursos existentes y actualiza los reportes, incluso para recursos creados antes de aplicar la política.
- **Modo `Deny`**: los resultados de las evaluaciones en admisión también se reflejan en los reportes.

## Dónde viven los reportes

- `PolicyReport`: uno por namespace, agrupa los resultados de los recursos de ese namespace.
- `ClusterPolicyReport`: para recursos de ámbito de clúster (por ejemplo, namespaces).

## Revisar los resultados

```bash
# Reportes por namespace
kubectl get policyreport -A

# Reporte de ámbito de clúster
kubectl get clusterpolicyreport

# Detalle de un reporte específico
kubectl get policyreport -n default -o yaml
```

Cada reporte contiene un `summary` con los conteos y una lista de `results` con el detalle por recurso y política:

```yaml
apiVersion: wgpolicyk8s.io/v1alpha2
kind: PolicyReport
metadata:
  name: <nombre-del-reporte>
  namespace: default
summary:
  pass: 3
  fail: 1
  warn: 0
  error: 0
  skip: 0
results:
  - policy: require-team-label
    result: fail
    severity: medium
    message: "El Pod debe incluir el label 'team'."
    resources:
      - apiVersion: v1
        kind: Pod
        name: pod-sin-team
        namespace: default
  - policy: disallow-privileged-containers
    result: pass
    resources:
      - apiVersion: v1
        kind: Pod
        name: pod-con-team
        namespace: default
```

Interpretación del campo `result`:

| Valor | Significado |
|-------|-------------|
| `pass` | El recurso cumple la política. |
| `fail` | El recurso incumple la política. |
| `warn` | Advertencia (según configuración). |
| `error` | Error al evaluar la política. |
| `skip` | La política no aplicó al recurso. |

## Consultas útiles

```bash
# Solo los resultados fallidos de un namespace
kubectl get policyreport -n default -o json \
  | jq '.items[].results[] | select(.result=="fail")'

# Resumen agregado por namespace
kubectl get policyreport -A \
  -o custom-columns=NS:.metadata.namespace,PASS:.summary.pass,FAIL:.summary.fail
```

## Enriquecer los reportes

Una `ValidatingPolicy` puede agregar metadatos a los resultados con `auditAnnotations`, útil para incluir severidad o el equipo responsable:

```yaml
spec:
  auditAnnotations:
    - key: team
      valueExpression: "'plataforma'"
```

Estos valores quedan disponibles en el `PolicyReport` para quienes consuman los resultados.

## Flujo recomendado: de Audit a Deny

1. Publique la política en `validationActions: [Audit]`.
2. Revise los `PolicyReport` durante un período para medir cuántos recursos incumplen.
3. Corrija los recursos en falta o defina `PolicyException` donde corresponda.
4. Cuando el reporte muestre un nivel de cumplimiento aceptable, cambie a `validationActions: [Deny]`.

## Siguiente paso

Continúe con [08-mejores-practicas.md](08-mejores-practicas.md).
