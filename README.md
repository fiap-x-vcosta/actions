# actions

Reusable workflows de CI/CD da org [`fiap-x-vcosta`](https://github.com/fiap-x-vcosta).

Os repositórios consumidores ficam só com callers finos apontando para `@main`. Um push nesta `main` atualiza todos. Este repositório **não** entra em `ci_repositories` (sem WIF próprio) e **não** expõe `tf-apply` / `tf-destroy` para o `infra-bootstrap` (apply do bootstrap continua só local, por owner).

Canon de produto: [`docs`](https://github.com/fiap-x-vcosta/docs).

## CI automático × CD manual (custo)

| Workflow | Gatilho típico | Automático? |
|----------|----------------|-------------|
| `ci-dotnet` / `ci-terraform` | PR; Sonar do `ci-dotnet` também no `push` da `main` se o caller disparar | **Sim** |
| `build-push` | Merge em `main` do serviço | **Sim** |
| `deploy` / `tf-apply` / `tf-destroy` / `publish-gcs` | `workflow_dispatch` no caller | **Manual** |

GKE, Cloud SQL e LBs só sobem na janela de demo. Não há apply/deploy em todo merge de propósito — evita custo GCP no trabalho contínuo.

## Workflows

| Arquivo | Uso |
|---------|-----|
| [`ci-dotnet.yml`](.github/workflows/ci-dotnet.yml) | No PR: lint (InspectCode), unitários (gate 80% line/branch), integração e SonarCloud. Fora de PR: só SonarCloud |
| [`ci-terraform.yml`](.github/workflows/ci-terraform.yml) | `fmt` / `validate`; `plan` opcional em PR |
| [`build-push.yml`](.github/workflows/build-push.yml) | Build e push da imagem no Artifact Registry, com cópia no GHCR |
| [`deploy.yml`](.github/workflows/deploy.yml) | Deploy no GKE (manifests em `k8s/`, Secret, rollout, smoke HTTPS) |
| [`tf-apply.yml`](.github/workflows/tf-apply.yml) | `terraform apply` manual (`workflow_dispatch` no caller) |
| [`tf-destroy.yml`](.github/workflows/tf-destroy.yml) | `terraform destroy` manual (`workflow_dispatch` no caller) |
| [`publish-gcs.yml`](.github/workflows/publish-gcs.yml) | Build Vite + sync GCS + invalidação Cloud CDN (front [`web`](https://github.com/fiap-x-vcosta/web)) |

Pin padrão do Terraform: **1.16.1**. Working directory padrão: **`terraform`**. Namespace K8s padrão do deploy: **`fiap-x`**.

## Exemplos de caller

### CI .NET (serviço)

```yaml
name: CI

on:
  pull_request:

jobs:
  ci:
    uses: fiap-x-vcosta/actions/.github/workflows/ci-dotnet.yml@main
    permissions:
      contents: read
      packages: read
    with:
      sonar_project_key: fiap-x-vcosta_autenticacao-service
      enable_github_packages: true
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

Lint, unitários e integração rodam só em `pull_request`. Para atualizar o SonarCloud da `main` após o merge, o caller acrescenta:

```yaml
on:
  pull_request:
  push:
    branches: [main]
```

Nesse `push`, o reusable executa apenas o job SonarCloud (build + unitários com cobertura + scanner).

Com `enable_github_packages: true`, o caller precisa de `packages: read` no job. O reusable exporta `NUGET_AUTH_TOKEN=${{ github.token }}` nos jobs .NET para o `%NUGET_AUTH_TOKEN%` do `nuget.config` do serviço.

### CI Terraform (com plan em PR)

```yaml
name: CI

on:
  push:
  pull_request:

permissions:
  contents: read
  id-token: write

jobs:
  terraform:
    uses: fiap-x-vcosta/actions/.github/workflows/ci-terraform.yml@main
    with:
      run_plan: true
```

### CI Terraform (só fmt/validate — bootstrap)

```yaml
jobs:
  terraform:
    uses: fiap-x-vcosta/actions/.github/workflows/ci-terraform.yml@main
    with:
      run_plan: false
```

### build-push

O reusable faz `docker build` com BuildKit e monta o secret `nuget_token` a partir de `GITHUB_TOKEN`, para o restore do pacote `building-blocks` no GitHub Packages. O `Dockerfile` do serviço precisa seguir este contrato:

```dockerfile
# syntax=docker/dockerfile:1
RUN --mount=type=secret,id=nuget_token \
    dotnet nuget update source github \
      --username github \
      --password-stdin \
      --store-password-in-clear-text < /run/secrets/nuget_token \
 && dotnet restore
```

```yaml
name: build-push

on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write
  packages: write

jobs:
  build-push:
    uses: fiap-x-vcosta/actions/.github/workflows/build-push.yml@main
    with:
      image_name: autenticacao-service
```

A imagem é publicada em dois registries, com as tags `<sha curto>` e `latest`:

- **Artifact Registry**: usado pelo `deploy` no GKE.
- **GHCR** (`ghcr.io/fiap-x-vcosta/<image_name>`, pacote público): usado pelo CI e pelo compose do [`e2e`](https://github.com/fiap-x-vcosta/e2e), sem custo de egress na GCP.

O caller precisa de `packages: write`; com `packages: read` o workflow não inicia. Falha no GHCR não derruba o job: gera um aviso, e o `e2e` segue com a versão anterior até o workflow ser reexecutado. O pacote nasce privado no primeiro push; torne-o público em **Package settings → Change visibility**.

### deploy

O reusable aplica `k8s/namespace.yaml`, `serviceaccount.yaml`, sincroniza o **Secret Kubernetes** da app, depois `configmap.yaml` (envsubst `DD_SITE`), `deployment.yaml` (envsubst `IMAGE` / `DD_VERSION`), `service.yaml`, `hpa.yaml`, `httproute.yaml`, `gcpbackendpolicy.yaml`, `healthcheckpolicy.yaml`, `triggerauthentication.yaml` e `scaledobject.yaml` quando existirem; faz rollout e smoke (`smoke_mode`: `https` no runner ou `in-cluster` via pod `curl` no namespace).

Por padrão (`sync_app_secret: true`) o Secret no cluster fica com:

| Key | Origem |
|-----|--------|
| `DD_API_KEY` | org/repo secret `DD_API_KEY` |
| `ServiceAuth__Key` | org/repo secret `SERVICE_AUTH_KEY` |
| Demais (ex. `ConnectionStrings__DefaultConnection`, `Jwt__SigningKeyPem`) | JSON no Secret Manager (`app_config_sm_secret`), chaves literais ASP.NET |

```yaml
name: deploy

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  deploy:
    uses: fiap-x-vcosta/actions/.github/workflows/deploy.yml@main
    with:
      image_name: autenticacao-service
      deployment_name: autenticacao-service
      smoke_url: http://autenticacao-service.fiap-x.svc.cluster.local/autenticacao/health
      smoke_mode: in-cluster
      app_config_sm_secret: autenticacao-service-app-config
    secrets:
      DD_API_KEY: ${{ secrets.DD_API_KEY }}
      SERVICE_AUTH_KEY: ${{ secrets.SERVICE_AUTH_KEY }}
```

Serviços internos (sem HTTPRoute) usam `smoke_mode: in-cluster`. O path público `/bff` continua com o default `https`.

### publish-gcs

Build Node (`.nvmrc`) → `npm run build` com `VITE_BFF_BASE_URL` → `gsutil rsync` no bucket → metadados de cache (`assets/` longo; `index.html` no-cache) → `gcloud compute url-maps invalidate-cdn-cache` (opcional).

```yaml
name: publish-gcs

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  publish:
    uses: fiap-x-vcosta/actions/.github/workflows/publish-gcs.yml@main
    with:
      bucket_name: fiap-x-web-static
      vite_bff_base_url: https://api.vcosta-fiap.online/bff
      url_map_name: fiap-x-web-https
```

O caller **não** usa `build-push` / `deploy` de imagem. Exige TF do `web` já aplicado (bucket + URL map).

### tf-apply / tf-destroy

A **concurrency fica no caller** (não no reusable). O mesmo grupo no caller e no reusable deadlocka o job `uses:` — o reusable nunca sobe.

`infra-bootstrap` **não** consome estes workflows (apply local por owner). Passos extras do `infra-k8s` (Gateway pós-apply, cleanup pré-destroy) ficam em **jobs do caller**, cobertos pelo mesmo `concurrency` do workflow.

```yaml
name: tf-apply

on:
  workflow_dispatch:

concurrency:
  group: terraform-infra-events
  cancel-in-progress: false

permissions:
  contents: read
  id-token: write

jobs:
  apply:
    uses: fiap-x-vcosta/actions/.github/workflows/tf-apply.yml@main
```

```yaml
name: tf-destroy

on:
  workflow_dispatch:

concurrency:
  group: terraform-infra-events
  cancel-in-progress: false

permissions:
  contents: read
  id-token: write

jobs:
  destroy:
    uses: fiap-x-vcosta/actions/.github/workflows/tf-destroy.yml@main
```

## Inputs principais

### `ci-dotnet`

| Input | Default | Obrigatório |
|-------|---------|-------------|
| `sonar_project_key` | — | sim |
| `solution` | `FiapX.sln` | não |
| `unit_project` | `tests/UnitTests/UnitTests.csproj` | não |
| `integration_project` | `tests/IntegrationTests/IntegrationTests.csproj` | não |
| `coverage_threshold` | `80` | não |
| `global_json_file` | `global.json` | não |
| `enable_github_packages` | `false` | não |

Secret: `SONAR_TOKEN`. Lint, unitários e integração só em `pull_request`; SonarCloud em qualquer evento do caller.

### `ci-terraform` / `tf-apply` / `tf-destroy`

| Input | Default | Notas |
|-------|---------|-------|
| `terraform_version` | `1.16.1` | |
| `working_directory` | `terraform` | |
| `run_plan` | `true` | só `ci-terraform`, e só em `pull_request` |
| `require_k8s_vars` | `false` | checa projeto/região/cluster e exporta `TF_VAR_*` |

Concurrency de apply/destroy: declarar no workflow caller, não nestes reusables.

### `build-push` / `deploy`

| Input | Obrigatório | Default |
|-------|-------------|---------|
| `image_name` | sim | — |
| `deployment_name` | só deploy | — |
| `smoke_url` | só deploy | — |
| `smoke_mode` | não | `https` (`in-cluster` = pod curl no namespace) |
| `k8s_namespace` | não | `fiap-x` |
| `image_tag` | não | `latest` |
| `app_config_sm_secret` | não | vazio (só org secrets) |

Secrets do `deploy`: `DD_API_KEY`, `SERVICE_AUTH_KEY`.

### `publish-gcs`

| Input | Obrigatório | Default |
|-------|-------------|---------|
| `bucket_name` | sim | — |
| `vite_bff_base_url` | não | `https://api.vcosta-fiap.online/bff` |
| `dist_directory` | não | `dist` |
| `node_version_file` | não | `.nvmrc` |
| `url_map_name` | não | `fiap-x-web-https` |
| `invalidate_cdn` | não | `true` |
| `cdn_invalidation_path` | não | `/*` |

### Contrato JSON (`app_config_sm_secret`)

Objeto JSON no Secret Manager; cada chave vira literal no Secret K8s. Exemplo (`autenticacao`):

```json
{
  "ConnectionStrings__DefaultConnection": "Host=...;Database=...;Username=...;Password=...",
  "Jwt__SigningKeyPem": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
}
```

Demais serviços: tipicamente só `ConnectionStrings__DefaultConnection`. O JSON é criado no TF do serviço, não neste repo.

## Deploy — secrets (resumo)

- **Org secrets (GitHub):** `DD_API_KEY`, `SERVICE_AUTH_KEY`.
- **Secret Manager (GCP):** um JSON por serviço (TF do serviço), chaves literais ASP.NET.

## Fora de escopo

- Apply/destroy do `infra-bootstrap`
- CI próprio do pacote `building-blocks` (não usa estes reusables)
- Código de aplicação, Terraform de nuvem e manifests dos serviços
