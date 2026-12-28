# 04 · MutatingPolicy

Una `MutatingPolicy` modifica un recurso en la etapa de mutación del Admission Controller, antes de que se valide y se persista. Se usa para aplicar valores por defecto, inyectar labels o anotaciones, o normalizar configuraciones.

La `MutatingPolicy` extiende el tipo nativo `MutatingAdmissionPolicy` de Kubernetes con las funciones adicionales de Kyverno.

## Estructura básica

```yaml
apiVersion: policies.kyverno.io/v1
kind: MutatingPolicy
metadata:
  name: ejemplo
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE']
        resources: ['pods']
  mutations:
    - patchType: ApplyConfiguration
      applyConfiguration:
        expression: >
          Object{ ... }     # describe el parche en formato apply configuration
```

Campos clave:

- `matchConstraints.resourceRules`: a qué recursos y operaciones aplica.
- `mutations[].patchType`: `ApplyConfiguration` usa una expresión CEL que devuelve la porción del objeto a fusionar (server-side apply).
- `applyConfiguration.expression`: expresión CEL que construye el fragmento de objeto a aplicar con los constructores `Object{ ... }`.

## Ejemplo: agregar `managed-by: kyverno` a los Deployments

Agrega el label `managed-by: kyverno` a los Deployments que no lo tengan.

Archivo: [`policies/mutating/add-managed-by-label.yaml`](../policies/mutating/add-managed-by-label.yaml)

```yaml
apiVersion: policies.kyverno.io/v1
kind: MutatingPolicy
metadata:
  name: add-managed-by-label
spec:
  matchConstraints:
    resourceRules:
      - apiGroups: ['apps']
        apiVersions: ['v1']
        operations: ['CREATE', 'UPDATE']
        resources: ['deployments']
  matchConditions:
    - name: label-managed-by-ausente
      expression: >-
        !has(object.metadata.labels) ||
        !('managed-by' in object.metadata.labels)
  mutations:
    - patchType: ApplyConfiguration
      applyConfiguration:
        expression: >
          Object{
            metadata: Object.metadata{
              labels: Object.metadata.labels{
                "managed-by": "kyverno"
              }
            }
          }
```

Explicación:

- `matchConstraints` limita la política a Deployments (`apps/v1`).
- `matchConditions` restringe la ejecución a los Deployments donde el label `managed-by` **no existe**. Así la política no interfiere con Deployments que ya lo definen y evita mutaciones innecesarias.
- `mutations[].patchType: ApplyConfiguration` con el constructor `Object{ ... }` describe la porción del recurso a fusionar: solo se agrega la clave `managed-by: kyverno` dentro de `metadata.labels`, preservando el resto de labels.

> La mutación agrega el label al objeto `Deployment`. Si también quisiera propagarlo al template del pod, debería declararlo dentro de `spec.template.metadata.labels`. Este ejemplo se enfoca en el label del Deployment, según el requerimiento.

### Cómo probarlo

```bash
kubectl apply -f policies/mutating/add-managed-by-label.yaml

# Deployment sin el label -> admitido y mutado
kubectl apply -f examples/mutating/deployment-sin-managed-by.yaml
```

Respuesta del Admission Controller cuando **se cumple** (la mutación no bloquea, siempre admite):

```
deployment.apps/web created
```

Verifique que el label fue agregado por Kyverno:

```bash
kubectl get deployment web -n default -o jsonpath='{.metadata.labels}'
# Resultado esperado (incluye managed-by: kyverno):
# {"app":"web","managed-by":"kyverno","team":"plataforma"}
```

Si vuelve a aplicar un Deployment que **ya** tiene `managed-by`, el `matchConditions` evita la mutación: el recurso se admite sin cambios adicionales.

## Nota para usuarios de Argo CD

Si gestiona los Deployments con Argo CD, las mutaciones de Kyverno pueden aparecer como diferencias (drift) frente al manifiesto en Git. Habilite el server-side diff incluyendo la mutación del webhook:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/compare-options: ServerSideDiff=true,IncludeMutationWebhook=true
```

Como alternativa, configure `ignoreDifferences` en la `Application` para el label que Kyverno agrega.

## Siguiente paso

Continúe con [05-generating-policy.md](05-generating-policy.md).

---

Contenido reformulado para cumplir con las restricciones de licencia. Fuente: [Kyverno MutatingPolicy](https://kyverno.io/docs/policy-types/mutating-policy/).
