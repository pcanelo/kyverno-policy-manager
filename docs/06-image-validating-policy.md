# 06 · ImageValidatingPolicy

Una `ImageValidatingPolicy` verifica firmas y atestaciones de imágenes de contenedor antes de admitir el Pod. Permite asegurar que solo se ejecuten imágenes firmadas por una autoridad de confianza (cadena de suministro segura).

La `ImageValidatingPolicy` extiende la `ValidatingPolicy` con campos específicos para verificación de imágenes.

## Conceptos

- `matchImageReferences`: define qué imágenes evalúa la política (por `glob` o por expresión CEL).
- `attestors`: declara las autoridades de firma de confianza (Cosign por clave, Cosign keyless, o Notary).
- `attestations`: metadatos adicionales a validar (por ejemplo, un SBOM o un escaneo de vulnerabilidades).
- `validations`: expresiones CEL que usan funciones como `verifyImageSignatures(...)` para comprobar las firmas.

## Requisito previo

La verificación de firmas conecta con el registro de imágenes. Para registros públicos no se necesitan credenciales. Para registros privados en la nube, configure el proveedor de credenciales correspondiente (ver sección por plataforma al final).

## Ejemplo: verificación de firma con Cosign (clave pública)

Exige que las imágenes de un registro determinado estén firmadas con la clave pública Cosign de la organización.

Archivo: [`policies/image-validating/verify-cosign-signature.yaml`](../policies/image-validating/verify-cosign-signature.yaml)

```yaml
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: verify-cosign-signature
spec:
  validationActions:
    - Deny
  webhookConfiguration:
    timeoutSeconds: 15
  evaluation:
    background:
      enabled: false
  matchConstraints:
    resourceRules:
      - apiGroups: ['']
        apiVersions: ['v1']
        operations: ['CREATE', 'UPDATE']
        resources: ['pods']
  matchImageReferences:
    - glob: 'ghcr.io/mi-organizacion/*'
  attestors:
    - name: cosign
      cosign:
        key:
          data: |
            -----BEGIN PUBLIC KEY-----
            MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE6QsNef3SKYhJVYSVj+ZfbPwJd0pv
            DLYNHXITZkhIzfE+apcxDjCCkDPcJ3A3zvhPATYOIsCxYPch7Q2JdJLsDQ==
            -----END PUBLIC KEY-----
  validations:
    - expression: >-
        images.containers.map(image,
          verifyImageSignatures(image, [attestors.cosign])).all(e, e > 0)
      message: "La imagen no supera la verificación de firma Cosign."
```

Explicación:

- `matchImageReferences[].glob` limita la política a las imágenes del registro de la organización. Ajuste el patrón a su registro real.
- `attestors[].cosign.key.data` contiene la clave pública Cosign con la que se verifican las firmas. **Reemplace la clave de ejemplo por la de su organización.**
- `evaluation.background.enabled: false` desactiva la evaluación de fondo porque la verificación de firmas requiere acceso al registro y tiene costo; solo se evalúa en admisión.
- `webhookConfiguration.timeoutSeconds: 15` da margen a la consulta al registro y a la verificación criptográfica.
- La validación recorre todas las imágenes de los contenedores (`images.containers`), verifica la firma de cada una con `verifyImageSignatures(...)` y exige que todas (`all`) tengan al menos una firma válida (`e > 0`).

### Alternativa: Cosign keyless (OIDC)

Para pipelines de CI/CD que firman sin clave gestionada (por ejemplo, GitHub Actions con Sigstore), reemplace el `attestor` por uno keyless:

```yaml
  attestors:
    - name: cosign
      cosign:
        keyless:
          identities:
            - subject: 'https://github.com/mi-organizacion/mi-repo/.github/workflows/*'
              issuer: 'https://token.actions.githubusercontent.com'
        ctlog:
          url: 'https://rekor.sigstore.dev'
```

### Cómo probarlo

```bash
kubectl apply -f policies/image-validating/verify-cosign-signature.yaml

# Pod con imagen del registro vigilado
kubectl apply -f examples/image-validating/pod-imagen-firmada.yaml
```

Respuesta del Admission Controller cuando la imagen **está firmada** correctamente:

```
pod/app-firmada created
```

Respuesta cuando la imagen **no está firmada** o la firma no coincide con la clave:

```
Error from server: error when creating "examples/image-validating/pod-imagen-firmada.yaml":
admission webhook "ivpol.validate.kyverno.svc-fail" denied the request:

resource Pod/default/app-firmada was blocked due to the following policies:

verify-cosign-signature:
  La imagen no supera la verificación de firma Cosign.
```

> Para generar firmas de prueba use la herramienta `cosign`. Consulte la documentación oficial de Cosign para firmar imágenes con clave o con firma keyless.

## Credenciales por plataforma

La verificación necesita leer el manifiesto de la imagen desde el registro. Para registros privados en la nube:

### Amazon EKS (Amazon ECR)

1. Cree una IAM Role con permisos `ecr:GetAuthorizationToken` y `ecr:BatchGetImage`.
2. Asóciela a la ServiceAccount del admission controller mediante IRSA (anotación `eks.amazonaws.com/role-arn` en `install/helm-values-eks.yaml`).
3. En la política, agregue el proveedor de credenciales:

```yaml
spec:
  credentials:
    providers:
      - amazon
  matchImageReferences:
    - glob: '123456789.dkr.ecr.us-east-1.amazonaws.com/*'
```

### Google GKE (Artifact Registry)

1. Habilite Workload Identity en el clúster y en la ServiceAccount del admission controller (anotación `iam.gke.io/gcp-service-account` en `install/helm-values-gke.yaml`).
2. Otorgue a esa cuenta permisos de lectura sobre Artifact Registry.
3. En la política, agregue el proveedor:

```yaml
spec:
  credentials:
    providers:
      - google
  matchImageReferences:
    - glob: 'us-docker.pkg.dev/mi-proyecto/*'
```

> Limitación: `ImageValidatingPolicy` no toma automáticamente los `imagePullSecrets` del Pod. Para registros privados con Secret, el Secret de tipo `kubernetes.io/dockerconfigjson` debe existir en el namespace de Kyverno y declararse en `spec.credentials.secrets`.

## Siguiente paso

Continúe con [07-policy-reports.md](07-policy-reports.md).

---

Contenido reformulado para cumplir con las restricciones de licencia. Fuente: [Kyverno ImageValidatingPolicy](https://kyverno.io/docs/policy-types/image-validating-policy/).
