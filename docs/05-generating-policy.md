# 05 · GeneratingPolicy

Una `GeneratingPolicy` crea o clona recursos de Kubernetes como consecuencia de un evento disparador (trigger). Usa expresiones CEL y la función `generator.Apply()` para producir los recursos derivados (downstream).

## Conceptos

| Término | Descripción |
|---------|-------------|
| Trigger | Recurso que inicia la generación; se define en `matchConstraints`. |
| Downstream | Recursos generados por la política a partir del trigger. |
| Source | Recurso existente usado como plantilla para clonar (con `resource.Get`/`resource.List`). |

Hay dos modos de generación:

- **Data source**: los recursos downstream se definen dentro de la propia política (como en este ejemplo).
- **Clone source**: se clona un recurso existente de otro namespace.

## Estructura básica

```yaml
apiVersion: policies.kyverno.io/v1
kind: GeneratingPolicy
metadata:
  name: ejemplo
spec:
  evaluation:
    synchronize:
      enabled: true          # mantiene el downstream en sincronía con la política
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE']
        resources: ['namespaces']
  variables:
    - name: nsName
      expression: 'object.metadata.name'
  generate:
    - template:               # alternativa YAML-first a generator.Apply()
        interpolate: cel
        value: |
          <manifiesto YAML con placeholders (( ... ))>
```

## Ejemplo: NetworkPolicy por defecto al crear un Namespace

Al crear un nuevo Namespace, genera una NetworkPolicy `default-deny-all` que bloquea todo el tráfico de ingreso y egreso hasta que se definan reglas explícitas.

Archivo: [`policies/generating/default-networkpolicy.yaml`](../policies/generating/default-networkpolicy.yaml)

```yaml
apiVersion: policies.kyverno.io/v1
kind: GeneratingPolicy
metadata:
  name: default-deny-networkpolicy
spec:
  evaluation:
    synchronize:
      enabled: true
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE']
        resources: ['namespaces']
  matchConditions:
    - name: excluir-namespaces-del-sistema
      expression: >-
        !object.metadata.name.startsWith('kube-') &&
        object.metadata.name != 'kyverno'
  variables:
    - name: nsName
      expression: 'object.metadata.name'
  generate:
    - template:
        interpolate: cel
        value: |
          apiVersion: networking.k8s.io/v1
          kind: NetworkPolicy
          metadata:
            name: default-deny-all
            namespace: (( variables.nsName ))
          spec:
            podSelector: {}
            policyTypes:
              - Ingress
              - Egress
```

Explicación:

- **Trigger**: la creación de un `Namespace` (`operations: ['CREATE']`).
- `matchConditions` excluye los namespaces del sistema (`kube-*`) y el de Kyverno, para no dejarlos aislados por accidente.
- `variables.nsName` captura el nombre del Namespace recién creado.
- El bloque `generate[].template` describe el downstream como YAML con `interpolate: cel`. El placeholder `(( variables.nsName ))` inserta el nombre del Namespace en `metadata.namespace`, de modo que la NetworkPolicy se crea dentro del Namespace disparador.
- Una NetworkPolicy con `podSelector: {}` y `policyTypes: [Ingress, Egress]` sin reglas `ingress`/`egress` deniega todo el tráfico (patrón default-deny).
- `evaluation.synchronize.enabled: true` hace que Kyverno mantenga el downstream: si alguien borra o altera la NetworkPolicy generada, Kyverno la recrea o la revierte.

### Cómo probarlo

```bash
kubectl apply -f policies/generating/default-networkpolicy.yaml

# Crear un Namespace nuevo (trigger)
kubectl apply -f examples/generating/namespace-nuevo.yaml
```

Respuesta del Admission Controller al crear el Namespace:

```
namespace/equipo-pagos created
```

La generación del downstream es asíncrona (la ejecuta el `backgroundController`), por lo que puede tardar unos segundos. Verifique:

```bash
kubectl get networkpolicy -n equipo-pagos
# Resultado esperado:
# NAME               POD-SELECTOR   AGE
# default-deny-all   <none>         5s
```

Pruebe la sincronización borrando la NetworkPolicy generada; Kyverno la recrea:

```bash
kubectl delete networkpolicy default-deny-all -n equipo-pagos
kubectl get networkpolicy -n equipo-pagos   # vuelve a aparecer
```

## Generar para namespaces existentes

Por defecto la política solo actúa sobre namespaces creados **después** de aplicarla. Para aplicarla también a los namespaces ya existentes, agregue:

```yaml
spec:
  evaluation:
    generateExisting:
      enabled: true
```

Kyverno hará un escaneo inicial y generará la NetworkPolicy en todos los namespaces que ya cumplían el `matchConstraints`.

## Siguiente paso

Continúe con [06-image-validating-policy.md](06-image-validating-policy.md).

---

Contenido reformulado para cumplir con las restricciones de licencia. Fuente: [Kyverno GeneratingPolicy](https://kyverno.io/docs/policy-types/generating-policy/).
