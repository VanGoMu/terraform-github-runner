# Prueba: Terraform desde un runner de GitHub

Despliega una EC2 pequeña en **una cuenta de AWS**. Terraform corre en las máquinas que pone GitHub (`ubuntu-24.04`), que entran en la
cuenta con OIDC: no se guarda ninguna clave de AWS en GitHub. Cada `apply` espera a que alguien lo apruebe y aplica exactamente el plan
aprobado.

Es la opción más sencilla: no hay nada que mantener dentro de la cuenta salvo el bucket de state y dos roles. El precio es que el runner
está en Internet, así que solo llega a las APIs públicas de AWS: **no sirve para recursos privados** (una base de datos sin endpoint
público, un clúster de EKS privado). Desplegar una EC2 sí es una llamada a la API pública.

```mermaid
sequenceDiagram
  actor P as Persona
  participant G as GitHub Actions
  participant I as IAM (OIDC)
  participant S as Bucket S3
  participant A as APIs de AWS
  P->>G: merge a main
  Note over G: job plan
  G->>I: pide el rol terraform-plan
  I-->>G: credenciales de solo lectura
  G->>A: terraform plan
  G->>S: guarda tfplan
  Note over G: anota la huella SHA-256
  G-->>P: pide aprobación
  Note over P,G: en espera, sin runner encendido
  alt aprueba
    P->>G: Approve and deploy
    Note over G: job apply
    G->>I: pide el rol terraform-apply
    I-->>G: credenciales de despliegue
    S->>G: descarga tfplan
    Note over G: comprueba la huella
    G->>A: terraform apply tfplan
    G-->>P: resultado
  else rechaza
    P->>G: Reject
    Note over G: termina sin aplicar nada
  end
```

**Coste:** casi nada.

| Pieza | Precio |
|---|---|
| Runner de GitHub | gratis en repos públicos; en privados, dentro de los minutos incluidos en el plan de la cuenta (2.000 al mes en Free) |
| EC2 `t4g.micro` | 0,0092 USD por hora mientras exista |
| Bucket de state | céntimos |

No hace falta NAT ni VPC propia.

## Qué hay en el repositorio

| Ruta | Qué es |
|---|---|
| `bootstrap/account-baseline.yaml` | lo que tiene que existir antes: proveedor OIDC de GitHub, bucket de state y roles `terraform-plan` y `terraform-apply` |
| `stacks/app/` | la prueba: una EC2 sin IP pública ni puertos abiertos |
| `accounts/dev.*` | los valores de la cuenta |
| `.github/workflows/app.yml` | plan en cada pull request; en `main`, plan, aprobación y apply |

## Requisitos

- **AWS:** credenciales de administrador en la AWS CLI v2, con la región configurada. Cualquier subred de la cuenta; vale la de la VPC
  por defecto.
- **No puede haber otra prueba de Terraform en la misma cuenta.** Si hiciste alguna de las de CodeBuild o CodePipeline, sigue antes su
  apartado de limpieza. Todas usan el mismo stack `terraform-baseline`, el mismo bucket de state, los mismos roles y el mismo state de la
  EC2.
- **GitHub:** la aprobación obligatoria funciona en **repos públicos** con cualquier plan y en **privados con Enterprise**. Con un repo
  privado en Free, Pro o Team, la prueba funciona igual, pero el `apply` no se detiene a esperar a nadie. Para saber cuál es el tuyo:
  `gh repo view --json visibility --jq .visibility`.
- **Herramientas:** `git` y `gh` con sesión iniciada. Terraform 1.17.3 solo hace falta en local para limpiar.

Todos los comandos se lanzan desde la raíz del repositorio, que ya está clonado de GitHub.

## 1. Crear la base en la cuenta

El rol solo se puede asumir desde este repositorio. El identificador exacto se lee de GitHub:

```bash
REPO=$(gh repo view --json nameWithOwner --jq .nameWithOwner)
SUB=$(gh api "repos/$REPO/actions/oidc/customization/sub" --jq .sub_claim_prefix)
echo "$SUB"    # repo:ORG/REPO, o un formato con IDs en repos nuevos
```

¿La cuenta ya tiene el proveedor OIDC de GitHub? Solo puede haber uno:

```bash
aws iam list-open-id-connect-providers --output text | grep -c token.actions.githubusercontent.com
```

Si sale `0`, crea la base así. Si sale `1`, añade `CreateOidcProvider=false` al final del comando:

```bash
aws cloudformation deploy --stack-name terraform-baseline \
  --template-file bootstrap/account-baseline.yaml --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides GitHubSubject="$SUB"
```

Crea dos roles:

- **`terraform-plan`** es de solo lectura y lo pueden usar los pull requests y `main`.
- **`terraform-apply`** puede desplegar, pero solo desde `main` y desde un job con el environment `dev`, el que pide la aprobación.

## 2. Rellenar los valores de la cuenta

Elige una subred. Esta lista las de la cuenta:

```bash
aws ec2 describe-subnets --query 'Subnets[].[SubnetId,VpcId,AvailabilityZone]' --output text
```

Cambia `SUBNET_ID` por la tuya:

```bash
SUBNET_ID=subnet-0aaaaaaaaaaaaaaaa
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=$(aws configure get region)

sed -i \
  -e "s|__ACCOUNT_ID__|$ACCOUNT_ID|g" -e "s|__REGION__|$REGION|g" -e "s|__SUBNET_ID__|$SUBNET_ID|g" \
  accounts/* .github/workflows/app.yml

grep -rn __ accounts .github    # no debe salir nada
```

## 3. Crear el environment de aprobación

**En un repo público, o privado con Enterprise**, con un aprobador. `prevent_self_review` queda a `false` para que puedas aprobar tú
mismo en la prueba:

```bash
USER_ID=$(gh api user --jq .id)
gh api -X PUT "repos/$REPO/environments/dev" --input - <<JSON
{"reviewers": [{"type": "User", "id": $USER_ID}], "prevent_self_review": false}
JSON
```

Después, en *Settings → Environments → dev*, desmarca *Allow administrators to bypass configured protection rules*.

**En un repo privado sin Enterprise**, el environment sin aprobador:

```bash
gh api -X PUT "repos/$REPO/environments/dev"
```

## 4. Subir el código y desplegar la EC2

```bash
git add -A && git commit -m "Terraform desde GitHub" && git push
```

En *Actions → app*:

1. Mira el job `plan`. Abajo debe decir `Plan: 1 to add`.
2. Pulsa *Review deployments*, marca `dev` y *Approve and deploy*. El job `apply` comprueba la huella del plan y lo aplica.
3. Comprueba la instancia:

   ```bash
   aws ec2 describe-instances --filters Name=tag:Name,Values=terraform-test Name=instance-state-name,Values=running \
     --query 'Reservations[].Instances[].[InstanceId,SubnetId,PrivateIpAddress]' --output text
   ```

Para ver qué rol usó cada job, busca `AssumeRoleWithWebIdentity` en *CloudTrail → Event history*: el plan entra como `terraform-plan` y
el apply como `terraform-apply`.

## 5. Probar el flujo con un pull request

Protege `main` para que todo cambio pase por un pull request:

```bash
gh api -X PUT "repos/$REPO/branches/main/protection" --input - <<'JSON'
{"required_pull_request_reviews": {"required_approving_review_count": 0},
 "enforce_admins": true, "required_status_checks": null, "restrictions": null}
JSON
```

En un repo privado, esto necesita Pro, Team o Enterprise. Si no lo tienes, sáltalo y sigue igual.

Cambia el nombre de la instancia y abre un pull request:

```bash
git switch -c rename
sed -i 's/Name = "terraform-test"/Name = "terraform-test-2"/' stacks/app/main.tf
git commit -am "Renombra la EC2" && git push -u origin rename
gh pr create --fill
```

En el pull request solo corre `plan`, con el rol de solo lectura, y debe mostrar `1 to change`. Mézclalo con `gh pr merge --squash`:
`main` vuelve a calcular el plan, espera tu aprobación y lo aplica.

**Prueba también el rechazo.** Lanza `gh workflow run app.yml --ref main` y pulsa *Reject*: el job `apply` no llega a arrancar y no se
aplica nada.

## Si algo falla

| Síntoma | Causa probable |
|---|---|
| `Not authorized to perform sts:AssumeRoleWithWebIdentity` en `plan` | el `sub` no coincide: repite el paso 1 con el valor que devuelve `gh api` |
| `plan` funciona y `apply` falla con ese mismo error | el job no tiene el environment `dev`, o no viene de `main` |
| `Could not load credentials` | falta `id-token: write` en `permissions` del workflow |
| `AccessDenied` en un `.tflock` | el bucket de `accounts/dev.s3.tfbackend` no es el de la base (paso 2) |
| `Saved plan is stale` | algo cambió el state después del plan: relanza el workflow |
| `sha256sum` dice `FAILED` | el plan de S3 no es el que se aprobó: no se aplica, y está bien que falle |
| `Unsupported` o `InsufficientInstanceCapacity` al crear la EC2 | esa zona no tiene `t4g.micro`: elige una subred de otra zona |
| El `apply` se lanza sin esperar | el repo es privado sin Enterprise, o el environment no tiene aprobador |
| Un pull request desde un fork falla al pedir credenciales | GitHub no da token OIDC a los forks: es lo esperado |

## Limpiar

Con las credenciales de administrador, desde `main` y con las variables del paso 2:

```bash
terraform -chdir=stacks/app init -backend-config="$PWD/accounts/dev.s3.tfbackend"
terraform -chdir=stacks/app destroy -var-file="$PWD/accounts/dev.tfvars"

aws cloudformation delete-stack --stack-name terraform-baseline
aws cloudformation wait stack-delete-complete --stack-name terraform-baseline
```

Si la base creó el proveedor OIDC, se borra con el stack. El bucket `tfstate-<cuenta>-<región>` se conserva a propósito para no perder el
state. Para borrarlo, en la consola de S3 elígelo, pulsa *Empty* y luego *Delete*.
