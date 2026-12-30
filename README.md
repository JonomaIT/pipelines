# pipelines

What turns an app's values into a running app. Apps never write Terraform: they bring `deploy/app.hcl` and `deploy/env/<account>.tfvars` (and `deploy/data.hcl` when they keep data), and the runners do the rest.

```
pipelines/
├── .github/workflows/
│   ├── terraform-ci.yml       reusable: fmt, validate, terraform test of every root
│   ├── terraform-deploy.yml   reusable: plan (PR) / apply (main, manual) per component × account × region
│   ├── dependabot-auto-merge.yml  reusable: Dependabot patch/minor merge themselves, major waits
│   ├── build-push.yml         reusable: app image build + Trivy scan (PR); also push to ECR (main)
│   ├── build-static.yml       reusable: static site lint, typecheck, test, build + Trivy (PR); also keeps the site (main)
│   ├── deploy-app.yml         reusable: an app's data, app per region (or site) and smoke tests in one account
│   └── ci.yml                 this repo's own checks (actionlint + terraform-ci)
├── .github/actions/
│   ├── contract-check/        the app contract (contract/check.py) before anything runs
│   └── deploy-app/            the deploy itself (deploy.sh), with the runners of the same tag
├── contract/                  schema.json, check.py (contract) and app.py (how an app deploys)
└── terraform-runner/
    ├── ecs/                   generic root for every ECS app: ecs-service + app-dns
    ├── cloudfront/            generic root for every static site: cloudfront-site + app-dns
    └── data/                  generic root for every app's data (deploy/data.hcl): tables, topics, queues, buckets
```

**All the logic lives here.** Other repos keep a caller of a few lines that says *when* to run and passes data (like the apply order), always pinned to a tag of this repo:

```yaml
jobs:
  terraform:
    uses: JonomaIT/pipelines/.github/workflows/terraform-ci.yml@v1.0.0
```

| Repo | Calls |
|---|---|
| `terraform-modules` | `terraform-ci` |
| `organization` | `terraform-ci` + `terraform-deploy` (`global/github`, with `github-app`) |
| `infrastructure` | `terraform-ci` + `terraform-deploy` |
| every repo with Dependabot | `dependabot-auto-merge` |
| apps with an image (`svc-*`) | `build-push` + `deploy-app` |
| static sites (`web-*`) | `build-static` + `deploy-app` |

## terraform-ci

Two jobs, no cloud access:

| Job | Does |
|---|---|
| `fmt · validate · test` | every folder with a `versions.tf` is a root: `terraform fmt -check`, `init -backend=false`, `validate` and, when it has `tests/`, `terraform test` (mocked providers), once per `env/**/*.tfvars` when there are any |
| `security scan` | **gitleaks** (secrets in the code and the history), **TFLint** (Terraform mistakes), **Trivy** (insecure configuration, HIGH and CRITICAL) |

An accepted finding is an exception **annotated in the code, with the reason**, right above the resource: `#trivy:ignore:<id>` or `# tflint-ignore: <rule>`. Scanner images are pinned by version.

## dependabot-auto-merge

Dependabot PRs whose updates are all **patch or minor** merge themselves (squash) once the repo's required checks pass; a **major** (or an update type it cannot read) gets the label `dependabot:manual` and waits. The types come from the `updated-dependencies` metadata in Dependabot's commit message. A merge through `GITHUB_TOKEN` would start no deploy or release on `main`, so a GitHub App merges:

| main of the repo | App | How |
|---|---|---|
| needs no review (platform, sites) | `jonomait-release` | auto-merge on; GitHub merges when the checks pass |
| needs a review (apps, code owners) | `jonomait-dependabot` | waits for the required checks, then merges without the review: the app is a bypass actor of the `main` ruleset (`organization`, `global/github`, `dependabot_app_id`) |

Dependabot-triggered runs see only org **Dependabot** secrets: `RELEASE_APP_PRIVATE_KEY` there too, and `DEPENDABOT_APP_PRIVATE_KEY` **only** there, so no other workflow can use the bypass. `DEPENDABOT_APP_CLIENT_ID` is an org variable. A repo that needs a review and has no Dependabot app gets auto-merge on and merges after the approval.

## terraform-deploy

One job per **component × account × region**, found from the tfvars:

| tfvars | Type | State key |
|---|---|---|
| `<component>/env/<account>/<region>.tfvars` | regional | `<account>/<region>/<component>` |
| `global/<name>/env/<account>.tfvars` | global | `<account>/global/<name>` |
| `cross-region/<name>/env/<account>.tfvars` | cross-region | `<account>/cross-region/<name>` |

| Event | What runs |
|---|---|
| pull request | `plan` of what changed, in parallel, with the read-only role; the plans become **one PR comment** (updated on every push); **`Plan result`** fails if any plan fails: make it a required check |
| push to `main` | 1. `plan` of what changed, in parallel (read-only role), shown in the run summary · 2. **one approval per account** (its GitHub Environment), looking at those plans; an account with no changes asks none · 3. `apply` of **exactly those saved plans**, in `order` |
| manual | the same for a component, a tfvars or everything; `destroy: true` runs the reverse order |
| `drift: true` (schedule) | `plan` of everything **deployed** (empty states are skipped); changes or failures open or update the **"Terraform drift detected"** issue, a clean run closes it; never applies |

A target never deployed that cannot be planned alone (it reads something an earlier target creates) is **blocked** on pull requests and on `main`: not an error, it is planned at apply time. On `main`, a target whose plan needed an earlier target of the same run (e.g. `ecs-cluster` before its VPC exists) cannot be planned up front: it is planned at apply time, and that plan is written to the summary. Every other target applies the reviewed plan; if the state changed since, Terraform refuses it.

Roles: `github-actions-<repo>-plan` (read-only; pull requests and `main`) for plans and drift; `github-actions-<repo>` (write) only in the apply job, inside the account's GitHub Environment. Plan files are kept as artifacts for 1 day, only by runs that apply (never on pull requests).

*What changed*: a tfvars runs itself; a change in a component's code runs every tfvars of it. Within a component the primary region goes first (its ACM validation record serves the other regions).

*Only a manual run creates.* A push or a pull request changes what is deployed and leaves alone a component that is not (no state, e.g. the lab after a destroy): its plan says "not deployed: left as it is" and the apply skips it. Bringing an environment up is a deliberate act (Actions → Deploy → Run workflow), never a side effect of a merge that touched its code.

Needs the platform's identity in **org variables** and a GitHub Environment per account. Components with Cloudflare receive `CLOUDFLARE_API_TOKEN`.

*Components that manage GitHub* (`github-app: true`, caller with `secrets: inherit`): every plan runs with an installation token of the read-only app (repo variable `SETTINGS_PLAN_APP_CLIENT_ID`, secret `SETTINGS_PLAN_APP_PRIVATE_KEY`; Administration: read), the apply with one of the write app (`SETTINGS_APP_CLIENT_ID`, `SETTINGS_APP_PRIVATE_KEY`, **only in the account's Environment**; Administration: read and write), as `GITHUB_TOKEN`. A pull request never reaches the write app.

| Org variable | Example | Used for |
|---|---|---|
| `PROJECT_PREFIX` | `jonomait` | `TF_VAR_prefix` of every component and runner: names `<prefix>-<env>-…`, parameters `/<prefix>/<env>/…`, tags `<prefix>:*`; state bucket `<prefix>-<account>-tfstate` |
| `STATE_REGION` | `us-east-1` | region of the state buckets |
| `PRIMARY_REGION` | `us-east-1` | default region of the AWS calls, applied first; an app that lists no regions runs here |
| `AWS_ACCOUNT_ID_<ACCOUNT>` | `AWS_ACCOUNT_ID_PRODUCTION`, `AWS_ACCOUNT_ID_SHARED_SERVICES` | one per account (`-` becomes `_`); an account without one is skipped. The older `AWS_ACCOUNT_IDS` JSON is still read, and the per-account variable wins |
| `TERRAFORM_VERSION` | `1.14.1` | Terraform of every job |

A new platform (another name, another domain) is these variables, the bootstrap of `organization` and the zone in `infrastructure` `global/platform`: no code changes. The only literal left is the GitHub organization in `uses:` and module `source` (GitHub and Terraform do not take variables there).

## Versions

Released by **release-please** (`.github/workflows/release.yml`): every merge to `main` with a `feat:` or `fix:` commit updates one release PR (next version, `CHANGELOG.md`, the self references); patch and minor releases merge themselves when CI passes and create the tag `vX.Y.Z`; a breaking change (`feat!:`) waits with the label `release:manual`. From `v2.11.0` on, the notes are in [CHANGELOG.md](CHANGELOG.md); the table below is the history before it.

| Tag | Change |
|---|---|
| `v2.10.0` | `terraform-deploy`: `github-app` input, for components that manage GitHub itself (`organization` `global/github`, the org's settings standard). Plans and drift get a token of a **read-only** GitHub App (`SETTINGS_PLAN_APP_*`), the apply one of a **write** app whose key lives only in the account's Environment (`SETTINGS_APP_*`), the same split as the plan and write roles. The caller passes `secrets: inherit`. Nothing changes for callers without it. |
| `v2.9.2` | Runners on modules `v0.16.0`: every site issues its own certificate, so a site on a label of the platform zone (`english.joshuel.com.br`) no longer needs the lab's wildcard (`alb-shared`). Sites deployed before keep their certificates. |
| `v2.9.1` | **Fix:** `v2.8.0` and `v2.9.0` still called the repo's own actions at `v2.7.0` (`deploy-app` brings the runners, `contract-check` the contract), so they deployed with the `v2.7.0` runners and contract: no zone owners, no site APIs. Every self reference is now the release's own tag, and CI fails when one is older than the README's newest version. Use this one, not `v2.8.0`/`v2.9.0`. |
| `v2.9.0` | **APIs for sites.** A site's `deploy/app.hcl` may declare `api = { source_dir, handler, runtime?, memory?, timeout? }`: the CloudFront runner builds a Lambda function from that folder (modules `v0.15.0`, `lambda-function`) at `/api/*` of the site's own names, with the app's data (`deploy/data.hcl`, now allowed for sites: `TABLE_*` and the data-access policy, as the ECS runner does) and `SECRETS_PATH`, the SSM path of the app's secrets (`/<prefix>/<env>/<app>/secrets`, set outside Terraform, read at run time). Who may call what, the function decides. `deploy-app`: a site's data before the site, destroyed after it. Contract: `api` and `deploy/data.hcl` for sites, `app_dir` is the platform's. |
| `v2.8.0` | **Zones with an owner.** The CloudFront and ECS runners read `zone-owners` from the platform (`global/platform`, `zone=app,…`) and pass it to the modules (`v0.14.0` in every runner): the platform zone's apex, or a customer's whole zone, belongs to one app only. |
| `v2.7.1` | `terraform-deploy`: after *Re-run failed jobs* the PR comment, the apply and the drift report use each target's **latest** plan. The earlier attempt's artifacts stay in the run with the same name, and the comment showed a failed first attempt (`infrastructure#28`); the apply could take an older plan. Plan artifacts are now `plan-<target>-a<attempt>`. |
| `v2.7.0` | **The platform's identity in org variables, no name in the code.** `PROJECT_PREFIX`, `STATE_REGION`, `PRIMARY_REGION`: every component and runner gets `prefix` (names, parameters, tags, namespace), the state bucket is derived (`<prefix>-<account>-tfstate`: no more `backends/*.tfbackend`), the default region comes from the platform. **`hosts` may be labels** (`vendas` → `vendas.<zone>`) and `{zone}` works in `env`: an app's files hold no domain. **A push never creates a component**: what is not deployed (the lab, torn down) is left as it is; only a manual run brings it up. ECS runner: `regions` from the pipeline (no `us-east-1` default), the image pulled from the region of the run whatever region it was given with; modules `v0.13.0` in every runner. CloudFront runner: the platform's parameters read in its primary region. Contract: `prefix` and `platform_region` are the platform's. The Cloudflare secret is `CLOUDFLARE_API_TOKEN` everywhere. Same names and resources as `v2.6.0`: deployed components and sites plan no changes. |
| `v2.6.0` | **Customer domains and a platform that outlives the lab.** CloudFront runner on modules `v0.12.0`: a site may use the apex or a label of a zone the platform allows (`site-zones` parameter); such a name gets the site's own certificate, validated in Cloudflare. `deploy-app`: a site without a build (no `package.json`) is uploaded from `source_dir` in the repo (HTML/CSS/JS/JSON/XML/text revalidated, the rest cached 7 days, everything invalidated). `terraform-deploy`: `persistent` input, components a destroy of everything leaves alone. |
| `v2.5.1` | CloudFront runner: sites use every edge location (`PriceClass_All`), so users in South America are served from there. No fixed cost, a slightly higher price per GB. |
| `v2.5.0` | **Static sites survive their bucket's region.** CloudFront runner on modules `v0.11.0`: with two platform regions the site gets a copy of its bucket in the region other than `us-east-1`, and CloudFront fails over to it (origin group, 5xx or no answer). `deploy-app` uploads every build to both buckets and empties both on destroy. |
| `v2.4.1` | Data runner on modules `v0.10.1`: the standby queue is created after its dead-letter queue allows it (the first real apply of `standby` failed). |
| `v2.4.0` | **Active/active (ADR-013).** Data runner: a queue with `standby = true` (several regions) gets only its own region's topic, and `<queue>-standby` the other regions' copies; the app receives `QUEUE_<NAME>_STANDBY` and may consume it. Modules `v0.10.0`. |
| `v2.3.1` | `deploy-app`: smoke tests run with the Hurl container image; the `.deb` could not be installed on the current runner image (`libxml2` dependency). |
| `v2.3.0` | **`deploy-app` reusable workflow: the app's pipeline deploys.** One job per account (its GitHub Environment): data → the app in each region, primary first → `tests/smoke/*.hurl` against the public names (ecs); the site's infrastructure → the built files → invalidation (cloudfront); `destroy` runs the reverse, data last. Each step plans, shows the plan in the run summary and applies that plan. `contract/app.py` reads how an app deploys (runtime, regions, hosts, data, smoke tests). `build-push` no longer fails when the commit's image is already in the registry (a manual re-run). |
| `v2.2.0` | **Guardrails of self-service (ADR-014).** Values the platform decides (zone, regions, whether app data may be destroyed) are read from `/jonomait/<env>/platform/*` (written by `infrastructure` `global/dns-cloudflare`), never from the app's files: `zone` and `allow_destroy` are no longer variables. Limits per environment (`policies/limits.json`: CPU, memory, tasks, data resources per kind) with dated exceptions. Data of another app needs its owner's consent: `shares` in the owner's `deploy/data.hcl`, checked for `uses` and for subscriptions. `contract-check` action (in `build-static` and `build-push`): only contract fields in `deploy/`, none of the platform's, `name` = repo name. The CloudFront runner's modules now have `count` (`moved` blocks keep existing states). |
| `v2.1.0` | `build-static` reusable workflow: static sites (`web-*` with a `package.json`) are linted, type-checked, tested and built the same way, the `package.json` scripts being the interface; Trivy scans the lockfile; on `main` the built folder is kept as the `site` artifact. |
| `v2.0.0` | **Contract v2: every field in English** (breaking). In `deploy/app.hcl`: `slo = { availability, latency_p95_ms }` (was `disponibilidade`, `latencia_p95_ms`), `min_coverage` (was `cobertura_minima`); in `deploy/env/<account>.tfvars`: `off_hours` (was `fora_do_horario`). The old names are refused at plan time with a message giving the new one; they leave in `v3`. `slo` needs both objectives. |
| `v1.4.3` | ECS runner: "production needs an `slo`" and "the region must be in `regions`" now **stop the plan** (variable validations). They were `check` blocks, which Terraform only reports as warnings, so a deploy breaking them went through. Tests prove both refusals. |
| `v1.4.2` | `terraform-deploy`: the apply and drift jobs use `!cancelled()` instead of `always()`, so a cancelled run no longer leaves apply jobs waiting at the approval gate (they blocked the next run through `concurrency`). |
| `v1.4.1` | Data runner: parameters written as `insecure_value` (they are names, URLs and ARNs, not secrets), so plans show what the app will receive. |
| `v1.4.0` | **ADR-011, the app declares its data.** New data runner (`terraform-runner/data`, `deploy/data.hcl`). ECS runner: injects the app's data parameters as environment variables, attaches its data-access policy, passes `REGION_STATE_PARAMETER` (ADR-012) and refuses an `env` that shadows them; modules `v0.9.0`. |
| `v1.3.1` | `terraform-deploy`: with a single target, the downloaded plan was extracted without its folder, so the PR comment came out empty and the apply planned again instead of applying the reviewed plan. Plans now live in a folder named after the target. |
| `v1.3.0` | `build-push` reusable workflow; CloudFront runner; ECS runner pulls the image from its own region's replica; modules `v0.8.0`. |
| `v1.2.0` | ECS runner: the app creates its own public names (ADR-010, `app-dns`), only in the primary region's run; modules `v0.7.0`. |
| `v1.1.2` | `terraform-deploy`: a target with no state file yet (never applied) no longer stops the plan step. |
| `v1.1.1` | `terraform-deploy`: a plan with changes is no longer reported as failed (bash `-e` vs `-detailed-exitcode`); a never-deployed target that cannot be planned alone is **blocked**, not failed, and is planned at apply time. |
| `v1.1.0` | `terraform-ci`: `security scan` job (gitleaks, TFLint, Trivy). `terraform-deploy`: plan of everything first, **one approval per account** looking at the saved plans, apply of those plans; PR comment and `Plan result` check; `drift` mode with an issue. Needs the plan role trusting `main` (organization bootstrap). |
| `v1.0.0` | `terraform-ci` and `terraform-deploy` reusable workflows; ECS runner. |

## ECS runner

```bash
cd terraform-runner/ecs
export AWS_PROFILE=jonomait-production TF_VAR_prefix=jonomait
terraform init -reconfigure \
  -backend-config=bucket=$TF_VAR_prefix-production-tfstate -backend-config=region=us-east-1 \
  -backend-config=key=production/us-east-1/apps/svc-sales-api
terraform plan \
  -var-file=../../../svc-sales-api/deploy/app.hcl \
  -var-file=../../../svc-sales-api/deploy/env/production.tfvars \
  -var environment=production -var region=us-east-1 -var 'regions=["us-east-1","sa-east-1"]' \
  -var image=<image>
```

| From | Fields |
|---|---|
| the pipeline | `prefix` (`PROJECT_PREFIX`), `environment` (GitHub Environment), `region` (one job per region in `regions`), `regions`, `image` (built once, promoted) |
| `deploy/app.hcl` | `runtime`, `name`, `port`, `health_check_path`, `env`, `secrets`, `slo` (`availability`, `latency_p95_ms`), `min_coverage` |
| the data runner | the app's data variables and data-access policy (when it has `deploy/data.hcl`) |
| `deploy/env/<account>.tfvars` | `regions`, `hosts`, `cpu`, `memory`, `min_capacity`, `max_capacity`, `cpu_target`, `off_hours` |

**Public names (ADR-010):** a host is a **label** (`hosts = ["vendas"]` → `vendas.<platform zone>`), so an app never writes the domain; a full name is for a customer's zone (`site-zones`). In `env`, `{zone}` is the platform's zone (`ALLOWED_ORIGINS = "https://vendas.{zone}"`). The run of the primary region (first in `regions`) creates each `hosts` entry as a proxied CNAME to the environment's entry (`ingress.<zone>` in production, `ingress-<env>.<zone>` elsewhere), with the `app-dns` pattern: owner in the record comment, reserved names and names owned by another app refused. Needs `CLOUDFLARE_API_TOKEN` (in the app pipeline: a token that can only edit DNS).

Checks at plan time: `runtime = "ecs"`, production with `min_capacity >= 2` and an `slo`, the region listed in `regions`, every secret existing in Secrets Manager (`<prefix>/<env>/<name>/<secret>`), `env` not shadowing a variable the platform injects. Staging runs on Fargate Spot, production on Fargate.

**What the app receives besides its own `env`:**

| Variable | From |
|---|---|
| `TABLE_*`, `TOPIC_*`, `QUEUE_*`, `BUCKET_*` | its data, published by the data runner in this region (`/<prefix>/<env>/<name>/env/*`); the task role gets the `…-data-access` policy (`/<prefix>/<env>/<name>/iam/*`) |
| `REGION_STATE_PARAMETER` | the platform: parameter holding `ACTIVE` or `PASSIVE` for this region (ADR-012); the task role may read it |

State key: `<env>/<region>/apps/<name>`, in the bucket of the account being deployed.

## Data runner

`terraform-runner/data`: the data an app keeps, declared in `deploy/data.hcl` by logical name (ADR-011). One state per app and account, **apart from the app's** (`<env>/cross-region/data/<name>`): recreating or removing the app never touches its data. Every resource is created in every region of the app by the data modules of `terraform-modules`, replication included.

```hcl
# deploy/data.hcl of a worker
tables = {
  idempotency = { hash_key = "id", ttl_attribute = "expires_at" }
}
queues = {
  pedidos = { subscribe = ["svc-pedidos/pedido-criado"] } # another app's topic, every region
}
buckets = {
  notas = {} # replicated both ways
}
uses = {
  "svc-pedidos/table/pedidos" = "read-write" # another app's table
}
```

```bash
cd terraform-runner/data
terraform init -backend-config=<account backend> -backend-config=key=production/cross-region/data/svc-faturamento
terraform plan -var-file=../../../svc-faturamento/deploy/data.hcl -var prefix=jonomait \
  -var environment=production -var name=svc-faturamento -var 'regions=["us-east-1","sa-east-1"]'
```

| The app declares | It gets, in every region | Access |
|---|---|---|
| `tables` | DynamoDB global table, on demand, PITR, deletion protection | read-write |
| `topics` | SNS topic | publish |
| `queues` | SQS queue + DLQ, subscribed to `subscribe` (own `"<topic>"` or `"<app>/<topic>"`) of every region | consume and send |
| `queues` with `standby = true` | Active/active (ADR-013): each region's queue gets only its own region's topic, and `<queue>-standby` the other regions' copies (`QUEUE_<NAME>_STANDBY`), to consume while another region is out | consume and send, both queues |
| `buckets` | S3 bucket `<name>-<region>`, replicated both ways | read-write |
| `uses` | nothing new: access to another app's resource, which must exist | `read`, `write` or `read-write` |

Names are `<prefix>-<env>-<app>-<logical name>`. The **`…-data-access`** policy lists only those actions on those ARNs (no wildcards, no `Scan`), and the plan shows it in the `permissions` output. Each resource is published as `/jonomait/<env>/<app>/env/<KIND>_<NAME>` and injected by the ECS runner (`TABLE_IDEMPOTENCY`, `QUEUE_PEDIDOS`, `BUCKET_NOTAS`, `TABLE_PEDIDOS`).

Refused at plan time, with a message saying what to fix: two resources giving the same variable, a queue subscribing to an own topic not in `topics`, `uses` naming the app itself or a resource that does not exist, malformed names.

**Another app's data needs its owner's consent** (ADR-014). The owner lists who may use each resource in its own `deploy/data.hcl`, and its data runner publishes it (`/<prefix>/<env>/<app>/shares/<kind>/<name>/<consumer>`). A consumer's `uses`, and a queue's `subscribe` to another app's topic (a read), work only with a share of at least that access:

```hcl
# deploy/data.hcl of the owner (svc-pedidos)
shares = {
  "table/pedidos"       = { "svc-faturamento" = "read-write" }
  "topic/pedido-criado" = { "svc-faturamento" = "read" }
}
```

Data protection follows the platform, not the app: only the parameter `/<prefix>/<env>/platform/allow-destroy` (`true` in labs, written by `infrastructure`) turns deletion protection off and lets buckets with objects be destroyed. Order: the data of an app before the app; a producer's data (and its shares) before its consumers'; on destroy, the reverse.

## Guardrails (ADR-014)

Self-service with limits: the app declares values, the platform decides what is safe. What an app may never change, it cannot change from its files; what is risky or expensive fails the plan with what to do.

| Guardrail | Where | What happens |
|---|---|---|
| Platform values out of reach | runners read `/<prefix>/<env>/platform/{zone,regions,allow-destroy,site-zones}` (from `infrastructure` `global/platform`); `prefix` or `zone` set in an app's files is refused by the contract check | an app cannot move its names to another zone, use a region the platform does not run, or turn its data protection off; missing parameters stop the plan ("apply global/dns-cloudflare first") |
| Contract fields only | `contract-check` action (`contract/check.py`, `contract/schema.json`), first step of `build-static` and `build-push` | a field outside the contract (`cpus = 4`), a platform field (`zone`, `allow_destroy`) or `name` ≠ repo fails the pull request with the fix. Terraform alone would only warn and ignore them |
| Limits per environment | `policies/limits.json`, checked by the ECS and data runners | above the limit of CPU, memory, tasks or data resources per kind, the plan fails: use less or ask for an exception |
| Consent for shared data | `shares` in the owner's `deploy/data.hcl` | `uses` and cross-app `subscribe` need the owner's share |

**Exceptions** live next to the limits, by app and environment, with the reason, who approved it and a review date; past that date the plan fails until the platform team renews or removes it:

```json
"exceptions": {
  "svc-relatorios": {
    "production": { "memory": 8192 },
    "reason": "monthly report builds a 6 GB dataset in memory",
    "approved_by": "gh-infra",
    "review_by": "2027-03-31"
  }
}
```

## build-static

Static sites (`runtime = "cloudfront"`, `web-*`). The repo's `package.json` is the interface: whatever the framework, the site provides the scripts `lint`, `typecheck`, `test` and `build`, Node comes from `.nvmrc` and dependencies only from the lockfile (`npm ci`).

| Step | Fails when |
|---|---|
| Trivy on `package-lock.json` | a HIGH or CRITICAL vulnerability with a fix |
| `npm run lint`, `typecheck`, `test` | the script fails |
| `npm run build` | it fails or writes no `<output-dir>/index.html` (`dist` by default = `source_dir` in `deploy/app.hcl`) |

On `main` the built folder is kept as the **`site`** artifact (7 days): the deploy uploads exactly what was tested. Starting point for a new site: [`template-web-react`](https://github.com/JonomaIT/template-web-react).

## build-push

Builds the repo's `Dockerfile`, scans the image with **Trivy** (HIGH/CRITICAL with a fix fail) and, on `main`, pushes it to the platform registry (ECR in shared-services, created by `infrastructure/ecr`) as `<registry>/<repo>:<sha>` with the `github-actions-ecr-push` role. Pull requests only build and scan. The registry replicates every image to the other regions; the ECS runner swaps the region in the image address, so each region pulls from its own copy.

## deploy-app

The app's own pipeline deploys it, with nothing but its `deploy/` files. The caller (in `ci.yml`, after the image or the site is built in the same run):

```yaml
  deploy:
    needs: image
    if: github.ref == 'refs/heads/main' && github.event_name != 'pull_request'
    uses: JonomaIT/pipelines/.github/workflows/deploy-app.yml@v2.7.0
    with:
      environment: production
    secrets:
      CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
```

| Runtime | Order | State keys |
|---|---|---|
| `ecs` | `deploy/data.hcl` (all regions in one state) → the app in each region of `regions`, primary first → smoke tests | `<account>/cross-region/data/<app>`, `<account>/<region>/apps/<app>` |
| `cloudfront` | the site's bucket, distribution and name → `aws s3 sync` of the `site` artifact (hashed `assets/` cached for a year, the rest revalidated) → invalidation of `/index.html` and `/config.json` | `<account>/global/apps/<app>` |

- **Image:** `<registry>/<app>:<commit sha>`, from each region's replica. Built once by `build-push`; a manual run of the same commit reuses it.
- **Data between apps:** the owner deploys first (its `shares` must exist before the consumer's `uses`).
- **Destroy** (`destroy: true`): regions from last to first, data last, and only where the platform allows destroying data. The site bucket is emptied first.
- **Role:** `github-actions-<repo>` in the account (organization bootstrap), assumable only inside the account's GitHub Environment.
- **Not yet (ADR-014, step 3):** a role that trusts only this workflow (`job_workflow_ref`), the plan shown *before* the approval, production approved by a second person, a permissions boundary.

## CloudFront runner

`terraform-runner/cloudfront`: static sites (`runtime = "cloudfront"`). Creates the private bucket and the distribution (`cloudfront-site`) and the site's public names pointing at it (`app-dns`). Global: one run per account, in us-east-1 (CloudFront only takes certificates from there: an AWS rule), state key `<env>/global/apps/<name>`; the platform's parameters are read in `PRIMARY_REGION`. The files are uploaded afterwards (S3 sync with long cache, HTML/CSS/JS with `no-cache`, CloudFront invalidation). A site that is not an app (`spa = false`, no `api`) shows its own `404.html` for a missing path, with status 404; without that file the answer is a plain 404.

## Next

- `deploy-app`, step 3 of ADR-014: deploy role restricted to this workflow, plan before approval, second approver in production, permissions boundary; staging before production; rollback (deploy the previous SHA).
- Regions in parallel in `terraform-deploy` (today one target at a time per account, in order).
- Infracost (cost of each PR): needs a free Infracost API key.
- The kit of workflows each app repo receives (`callers/ecs`).
- Runners for `lambda`, `cloudfront` and `eks`.
