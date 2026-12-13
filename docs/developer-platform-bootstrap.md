# Bootstrapping Graph Lab on the Developer Platform

This guide assumes an **existing Developer Platform installation**. It deploys the Graph Lab web UI and API into a project and connects the API to a managed PostgreSQL database with Apache AGE. Neo4j, HugeGraph, and the local reference consoles in `docker/compose.yaml` are not part of this deployment. The API also serves the built web UI, so only one public image and one service component are required.

The authoritative platform contracts are described in the [developer guide](../../developer-platform/docs/developers/getting-started.md), the [declaration reference](../../developer-platform/docs/developers/application-spec.md), and the [store workflow](../../developer-platform/docs/operators/data-stores.md). The relative links work when `graph-lab` and `developer-platform` are checked out side by side.

## 1. Prerequisites

- Obtain a project slug, API URL, and deployment permission from the platform team. Project administrator access is required to create and bind stores and configure public access rules.
- Provide Python 3.12 or newer, `devplat`, Docker/Buildx, and write access to a **publicly readable** OCI registry. The platform does not support private image pull credentials.
- For CI, configure the OIDC token URL, client ID, and the one-time client secret as protected variables. For interactive work, a CLI profile created with `devplat auth login` can be used instead.
- The project needs sufficient quota for a service and the PostgreSQL store. The API executes arbitrary Cypher write queries, so grant public access only to trusted groups.

```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
python3 -m pipx install developer-platform-cli
devplat --help
```

In a new shell, set `PLATFORM_API_URL` and either use an interactive profile or set `PLATFORM_TOKEN_ENDPOINT`, `PLATFORM_CLIENT_ID`, and `PLATFORM_CLIENT_SECRET`. Secrets do not belong in the declaration, build arguments, or the repository. Check authentication with `devplat auth status`. `PLATFORM_ACCESS_TOKEN` is an alternative to the three deployment credential variables.

## 2. Build and publish the image

From the Graph Lab repository, build the [platform Dockerfile](../docker/platform/Dockerfile). It builds the API and Vite web UI and copies both outputs into a Node image. Fastify serves `/`, the Vite assets, and `/api/*` on port 3001. The process listens on all interfaces in the container and runs as UID/GID `10001` on the platform's read-only root filesystem.

The platform declaration sets `AGE_LOAD_LIBRARY=false` because the managed store provides AGE and bound users cannot run `LOAD 'age'`. The local Compose database uses the default value `true`.

```bash
docker buildx build --platform linux/amd64 \
  -f docker/platform/Dockerfile -t eseidinger/graph-lab:latest --push .
```

Adjust the target architecture if necessary. The application declaration references `docker.io/eseidinger/graph-lab:latest`. The platform resolves the tag to a specific digest during deployment. A local Docker build alone does not make the image available to the platform.

## 3. Bind the AGE store and application

A project administrator creates a named PostgreSQL store with `age`. Example `resource.json`:

```json
{"name":"graph-data","provider":"postgresql","quota_bytes":1073741824,"extensions":["age"]}
```

```bash
devplat stores create --project graph-lab --file resource.json
devplat stores get RESOURCE_UUID --output json
```

Take `RESOURCE_UUID` from the create response and wait until `observed_state` is `active`. Then request a read-write binding **only for the application component**. Example `binding.json`:

```json
{"resource_id":"RESOURCE_UUID","component":"web","mode":"read-write"}
```

```bash
devplat stores bindings request --project graph-lab --file binding.json
```

Replace `RESOURCE_UUID` in `binding.json` with the actual resource UUID and obtain the active binding UUID from the response or store view. If the resource belongs to another project, its administrators must also approve the binding. The platform store injects `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, and `PGSSLMODE` into `web`; Graph Lab already uses these values through `pg`.

## 4. Graph migration

The local Compose container creates `graph_lab` using [`10-graph-lab.sql`](../docker/infra/age/10-graph-lab.sql). A new platform store does not contain this graph yet. On startup, the API runs [`001-initialize-graph.ts`](../apps/api/src/migrations/001-initialize-graph.ts): it checks the graph catalog and creates `graph_lab` only if needed. A transaction lock prevents concurrent initialization. If the migration fails, the service does not start and the rollout does not become ready. After deployment, the AGE examples from the [graph tutorial](use-cases/graph-tutorial.md) can be loaded.

If needed, the migration can be run separately with `npm run build` followed by `npm run migrate -w @graph-lab/api`, provided the same `PG*` variables or `DATABASE_URL` are set. This manual step is not necessary in a normal deployment. Direct Cypher writes are suitable for experiments. For recoverable production data, the platform requires an authoritative source and an AGE rebuild; see the [AGE projection example](../../developer-platform/examples/postgresql-graph/README.md).

## 5. Declare and deploy the application

`metadata.name` must match the actual project slug. The following file is a **template**: replace the binding ID with the actual value. If using a different project slug, also adjust `--project` in all commands.

```json
{
  "apiVersion": "platform.eseidinger.de/v1",
  "kind": "Application",
  "metadata": {"name": "graph-lab"},
  "spec": {
    "configuration": {"values": {"AGE_LOAD_LIBRARY": "false"}},
    "components": [
      {
        "name": "web",
        "type": "service",
        "runtime": {"type": "container", "image": "docker.io/eseidinger/graph-lab:latest"},
        "ports": [{"name": "http", "protocol": "http", "port": 3001}],
        "bindings": [{"bindingId": "BINDING_UUID", "envPrefix": ""}],
        "exposure": "public",
        "health": {"readiness": {"path": "/api/graphs"}}
      }
    ]
  }
}
```

Replace the binding UUID with the actual value and save the file as `application.json`. Then validate and apply it:

```bash
devplat deploy validate --project graph-lab --file application.json
devplat deploy apply --project graph-lab --file application.json --wait
devplat components list --project graph-lab --output json
```

`--wait` checks the durable operation and workload readiness. The readiness path `/api/graphs` also checks the AGE connection. After rollout, check `/api/graphs` through the web URL; `graph_lab` should appear there. If errors occur, use `devplat logs --project graph-lab --component api --tail 50 --output json` and the operations view to investigate.

## 6. Enable browser access

A `public` service is initially blocked by the platform. A project administrator creates a group, assigns authorized users, and enables a separate `ApplicationAccessPolicy`. Graph Lab requires at least `GET` for the web UI and `/api/graphs`, and `POST` for `/api/query`. Example `access-policy.json`:

```json
{
  "component": "web",
  "defaultDecision": "deny",
  "identityAttributes": {"displayName": false, "email": false},
  "routes": [
    {
      "name": "read-ui",
      "match": {"pathPrefix": "/", "methods": ["GET"]},
      "authentication": {"mode": "browser-session"},
      "authorization": {"anyOfGroups": ["graph-users"]}
    },
    {
      "name": "run-query",
      "match": {"pathPrefix": "/api/query", "methods": ["POST"]},
      "authentication": {"mode": "browser-session"},
      "authorization": {"anyOfGroups": ["graph-users"]}
    }
  ]
}
```

```bash
devplat access groups create --project graph-lab --name graph-users \
  --display-name 'Graph Lab users' --idempotency-key graph-lab-users
devplat access policy apply --project graph-lab --application graph-lab \
  --file access-policy.json --wait
```

Project administrators approve group membership after the first login. Deployment permission does not grant access to the application. The URL follows the pattern `https://web-graph-lab.<apps-domain>`. For browser POSTs, the platform also requires its CSRF cookie/header and the same HTTPS origin. The Graph Lab client copies the readable platform CSRF cookie into the required header for query POSTs. Once access is enabled, open the graph list and run a query in the browser.

## Updating

Publish a new `latest` image and apply the **complete** declaration again with `devplat deploy apply ... --wait`. The platform resolves the tag to a digest again. For concurrent editing, read the current revision with `devplat deploy get --project graph-lab` and specify `--if-match REVISION` when applying. Rolling back an application does not roll back database changes or secrets.

## Build and deployment from GitHub Actions

The [build workflow](../.github/workflows/build.yml) checks pull requests with `npm ci`, lint, TypeScript, API and web unit tests, an integration test against a short-lived Apache AGE container, a Chromium browser test, a web/API build, and a Docker build. The browser test mocks API responses and checks the web UI's operation. After a push to `main`, it publishes the tested image as `eseidinger/graph-lab:latest` and also as `sha-<commit>`.

The [deployment workflow](../.github/workflows/deploy.yml) then runs in the GitHub environment `production`: it validates the complete [`application.json`](../docker/platform/application.json), compares the `latest` digest resolved by the platform with the image just published, and waits for workload readiness after applying. Releases on `main` run sequentially so their `latest` tags do not overtake one another.

Before the first run, configure these GitHub settings:

| Location | Name | Value |
| --- | --- | --- |
| Repository Secret | `DOCKERHUB_USERNAME` | Docker Hub user with push access to `eseidinger/graph-lab` |
| Repository Secret | `DOCKERHUB_TOKEN` | Docker Hub access token, not an account password |
| `production` Variable | `PLATFORM_API_URL` | `https://platform.eseidinger.de` |
| `production` Variable | `PLATFORM_TOKEN_ENDPOINT` | `https://identity.eseidinger.de/realms/platform/protocol/openid-connect/token` |
| `production` Secret | `PLATFORM_CLIENT_ID` | Client ID of a deployment credential for `graph-lab` |
| `production` Secret | `PLATFORM_CLIENT_SECRET` | Its one-time secret |

The deployment credential must be restricted to `graph-lab`; a personal CLI login from a local shell is not available to GitHub Actions. If a CI run fails, the previously deployed revision and the last published digest remain traceable through the platform diagnostics.
