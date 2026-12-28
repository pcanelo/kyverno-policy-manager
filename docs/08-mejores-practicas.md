# 08 · Mejores prácticas

Recomendaciones para operar Kyverno como Policy Manager en producción sobre EKS y GKE.

## Despliegue y disponibilidad

- **Ejecute siempre en High Availability** en producción. Con `failurePolicy: Fail`, la indisponibilidad del admission controller puede bloquear operaciones del clúster. Varias réplicas con anti-afinidad reducen ese riesgo.
- **Distribuya réplicas entre zonas**. En EKS use varias Zonas de Disponibilidad; en GKE use clústeres regionales.
- **Defina un PodDisruptionBudget** para que las operaciones de mantenimiento del clúster no dejen al admission controller sin réplicas.
- **Dimensione recursos** (`requests`/`limits`) según la carga de admisión. En GKE Autopilot, ajuste a las clases de cómputo permitidas.

## Diseño de políticas

- **Empiece en `Audit`, promueva a `Deny`.** Mida el impacto con `PolicyReport` antes de bloquear. Ver `docs/07-policy-reports.md`.
- **Acote el `matchConstraints`.** Mientras más específico sea (grupos, versiones, recursos, operaciones), menos solicitudes intercepta el webhook y menor es la latencia de admisión.
- **Excluya namespaces del sistema** (`kube-system`, `kube-public`, el namespace de Kyverno) cuando la política pueda afectarlos de forma indeseada.
- **Use `matchConditions`** para filtros finos y evitar mutaciones o evaluaciones innecesarias (por ejemplo, mutar solo cuando falta un label).
- **Aproveche `autogen.podControllers`** para que una política sobre `pods` cubra también Deployments, StatefulSets, Jobs y CronJobs, sin duplicar reglas.
- **Escriba mensajes claros** en `message` o `messageExpression`. El mensaje es lo que ve quien recibe el rechazo; debe indicar qué corregir.

## Rendimiento del Admission Controller

- **Controle `webhookConfiguration.timeoutSeconds`.** El rango es 1 a 30 segundos (por defecto 10). Tiempos muy altos con `failurePolicy: Fail` aumentan el riesgo de bloqueo; tiempos muy bajos pueden causar falsos rechazos por timeout.
- **Desactive el background donde no aporte** (`evaluation.background.enabled: false`), especialmente en `ImageValidatingPolicy`, cuya verificación tiene costo de red y criptográfico.
- **Prefiera `ImageValidatingPolicy` con `glob` específico** en `matchImageReferences`, para no verificar imágenes de registros que no lo requieren.

## Excepciones

- Use **`PolicyException`** para permitir que recursos puntuales omitan una política, sin modificar la política ni debilitarla para todo el clúster.
- Documente cada excepción (motivo, responsable, vigencia) y revíselas periódicamente.

## Seguridad de la cadena de suministro

- Combine `ImageValidatingPolicy` con firma en el pipeline de CI/CD (Cosign keyless) para garantizar procedencia.
- Habilite `validationConfigurations.mutateDigest: true` para fijar las imágenes a su dígito (`digest`) y evitar tags mutables.
- Mantenga las credenciales del registro con el mínimo privilegio: en EKS vía IRSA, en GKE vía Workload Identity.

## Gestión como código

- **Versione las políticas en Git** y aplíquelas con GitOps (Argo CD, Flux). Son recursos declarativos del clúster.
- Con **Argo CD**, habilite `ServerSideDiff=true,IncludeMutationWebhook=true` para que las mutaciones de Kyverno no aparezcan como drift. Ver `docs/04-mutating-policy.md`.
- **Pruebe las políticas** antes de desplegarlas con la Kyverno CLI (pruebas unitarias) y Chainsaw (pruebas end-to-end).

## Actualizaciones de Kyverno

- Antes de actualizar a una versión que retire APIs, **complete la migración** a los tipos CEL de `policies.kyverno.io/v1`. Los tipos `ClusterPolicy` y `CleanupPolicy` del motor antiguo fueron retirados en Kyverno 1.20.
- Revise las notas de la versión y pruebe en un clúster de staging antes de producción.

## Observabilidad

- Integre los `PolicyReport` con su herramienta de monitoreo para alertar sobre incrementos de `fail`.
- Supervise la latencia y los errores de los webhooks de admisión; son un indicador temprano de problemas de capacidad o de red (por ejemplo, reglas de firewall faltantes en GKE privado).

---

Contenido reformulado para cumplir con las restricciones de licencia. Fuentes: [Kyverno Policy Types](https://kyverno.io/docs/policy-types/) y [Upgrading Kyverno](https://kyverno.io/docs/installation/upgrading/).
