# 03 · ValidatingPolicy

Una `ValidatingPolicy` acepta o rechaza recursos en la etapa de validación del Admission Controller. Usa expresiones CEL que deben evaluar a `true` para que el recurso sea admitido.

La `ValidatingPolicy` extiende el tipo nativo `ValidatingAdmissionPolicy` de Kubernetes con las funciones adicionales de Kyverno.

## Estructura básica

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: ejemplo
spec:
  validationActions:
    - Deny                  # Deny rechaza; Audit solo registra en PolicyReport
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE', 'UPDATE']
        resources: ['pods']
  validations:
    - expression: "<expresión CEL que debe ser true>"
      message: "Mensaje mostrado si la expresión es false"
```

Campos clave:

- `validationActions`: `Deny` rechaza el recurso que incumple; `Audit` lo admite y solo registra la violación en un `PolicyReport`.
- `matchConstraints.resourceRules`: a qué recursos y operaciones aplica.
- `validations[].expression`: expresión CEL evaluada sobre `object` (el recurso entrante). Si es `false`, la validación falla.
- `validations[].message`: mensaje que recibe el usuario cuando la validación falla.

## Ejemplo 1: exigir el label `team` en todos los Pods

Archivo: [`policies/validating/require-team-label.yaml`](../policies/validating/require-team-label.yaml)

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: require-team-label
spec:
  validationActions:
    - Deny
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE', 'UPDATE']
        resources: ['pods']
  validations:
    - expression: "'team' in object.metadata.?labels.orValue({})"
      message: "El Pod debe incluir el label 'team'."
```

Explicación:

- `object.metadata.?labels.orValue({})` lee `metadata.labels` de forma segura; si no existe, devuelve un mapa vacío. Esto evita errores cuando el Pod no tiene ningún label.
- `'team' in ...` verifica que la clave `team` esté presente. Si no lo está, la expresión es `false` y el recurso se rechaza.

### Cómo probarlo

Aplique la política y luego los manifiestos de prueba:

```bash
kubectl apply -f policies/validating/require-team-label.yaml

# Caso que CUMPLE (tiene label team) -> admitido
kubectl apply -f examples/validating/pod-con-team-label.yaml

# Caso que VIOLA (sin label team) -> rechazado
kubectl apply -f examples/validating/pod-sin-team-label.yaml
```

Respuesta del Admission Controller cuando **se cumple**:

```
pod/pod-con-team created
```

Respuesta cuando **se viola**:

```
Error from server: error when creating "examples/validating/pod-sin-team-label.yaml":
admission webhook "validate.kyverno.svc-fail" denied the request:

resource Pod/default/pod-sin-team was blocked due to the following policies:

require-team-label:
  El Pod debe incluir el label 'team'.
```

## Ejemplo 2: bloquear contenedores privilegiados

Archivo: [`policies/validating/disallow-privileged-containers.yaml`](../policies/validating/disallow-privileged-containers.yaml)

```yaml
apiVersion: policies.kyverno.io/v1
kind: ValidatingPolicy
metadata:
  name: disallow-privileged-containers
spec:
  validationActions:
    - Deny
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE', 'UPDATE']
        resources: ['pods']
  autogen:
    podControllers:
      controllers:
        - deployments
        - statefulsets
        - daemonsets
        - jobs
        - cronjobs
        - replicasets
  validations:
    - expression: >-
        !object.spec.containers.exists(c,
          c.?securityContext.?privileged.orValue(false) == true)
      message: "No se permiten contenedores con securityContext.privileged: true."
    - expression: >-
        !object.spec.?initContainers.orValue([]).exists(c,
          c.?securityContext.?privileged.orValue(false) == true)
      message: "No se permiten initContainers con securityContext.privileged: true."
    - expression: >-
        !object.spec.?ephemeralContainers.orValue([]).exists(c,
          c.?securityContext.?privileged.orValue(false) == true)
      message: "No se permiten ephemeralContainers con securityContext.privileged: true."
```

Explicación:

- `object.spec.containers.exists(c, ...)` recorre la lista de contenedores y detecta si **alguno** tiene `securityContext.privileged == true`. Se niega con `!` porque la política se cumple cuando **ninguno** es privilegiado.
- `c.?securityContext.?privileged.orValue(false)` navega el campo de forma segura: si `securityContext` o `privileged` no están definidos, asume `false`.
- Se repite la verificación para `initContainers` y `ephemeralContainers`, que pueden contener contenedores con permisos elevados.
- El campo `autogen.podControllers` hace que Kyverno genere automáticamente reglas equivalentes para Deployments, StatefulSets, DaemonSets, Jobs, CronJobs y ReplicaSets, de modo que la política también se evalúe sobre el template de pod de esos controladores.

### Cómo probarlo

```bash
kubectl apply -f policies/validating/disallow-privileged-containers.yaml

# Pod privilegiado -> rechazado
kubectl apply -f examples/validating/pod-privilegiado.yaml
```

Respuesta cuando **se viola**:

```
Error from server: error when creating "examples/validating/pod-privilegiado.yaml":
admission webhook "validate.kyverno.svc-fail" denied the request:

resource Pod/default/pod-privilegiado was blocked due to the following policies:

disallow-privileged-containers:
  No se permiten contenedores con securityContext.privileged: true.
```

Un Pod sin `privileged: true` (por ejemplo `examples/validating/pod-con-team-label.yaml`) es admitido con normalidad.

## Mensajes dinámicos (opcional)

Para mensajes más específicos puede usar `messageExpression`, que construye el texto con CEL y tiene prioridad sobre `message`:

```yaml
  validations:
    - expression: "'team' in object.metadata.?labels.orValue({})"
      messageExpression: >-
        "El Pod " + object.metadata.name + " no declara el label 'team'."
      message: "El Pod debe incluir el label 'team'."
```

Si `messageExpression` falla o produce un texto inválido, Kyverno usa el `message` estático.

## Siguiente paso

Continúe con [04-mutating-policy.md](04-mutating-policy.md).
