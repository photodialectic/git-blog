---
title: Development and Utilities
date: 2026-03-26
weight: 5
description: Tooling that streamlines my workflow - a custom CLI and Dagu-driven continuous deployment.
tags: [home-stack, tooling, ci]
---

# Development and Utilities

A productive HomeStack requires tooling that streamlines common operations and
automates repetitive tasks. My development workflow centers around a custom CLI
tool and a Dagu-triggered deployment pipeline, making it easy to manage the
complexity of a multi-service monorepo.

## NHDC CLI: HomeStack Command Center

The cornerstone of my development workflow is the NHDC CLI (Nick Hedberg Dot Com
CLI) - a Go-based command-line tool that abstracts away the complexity of
managing a Docker Compose monorepo.

### Why Build a Custom CLI?

While Make commands provide basic automation, a dedicated CLI offers several
advantages:

- **Contextual help**: Built-in documentation for all operations
- **Input validation**: Prevents common mistakes before they happen
- **Template system**: Scaffolds new services with consistent structure
- **Environment awareness**: Seamlessly switches between dev/prod configurations
- **Cross-platform**: Works identically on macOS, Linux, and Windows

### Core Functionality

The CLI wraps common operations with a consistent interface:

```bash
# Service lifecycle
nhdc create -t next-js myservice     # Create new service from template
nhdc up myservice                    # Start specific services
nhdc restart myservice              # Restart services
nhdc logs -f myservice              # Follow service logs

# Database operations
nhdc db migrate                      # Run schema migrations
nhdc db shell -u root               # Open MySQL shell

# Secrets management
nhdc secrets edit                 # Edit and encrypt secrets
nhdc secrets render dev           # Render an environment's secrets to .env

# Development utilities
nhdc dev bash myservice             # Interactive shell in container
nhdc dev fmt-js src/                # Format JavaScript code
nhdc dev fmt-py myservice/          # Format Python code
```

### Service Templates

New services are created from templates, ensuring consistency across the
monorepo:

- **next-js**: NextJS applications with Auth0 integration
- **tornado**: Python API services with standard structure
- **go**: Go services with health endpoints and proper structure

Templates include:

- Dockerfile with multi-stage builds
- Docker Compose integration with Traefik labels
- Basic application structure and dependencies
- Standard health endpoints and logging
- Authentication integration when requested

### Configuration Management

The CLI uses a YAML configuration file for environment-specific settings:

```yaml
# ~/.nhdc/config.yaml
default_env: dev

docker_compose:
  base: "docker-compose.yml"
  dev: "docker-compose-dev.yml"
  prod: "docker-compose-prod.yml"

domains:
  dev: "dev.nickhedberg.com"
  prod: "www.nickhedberg.com"

traefik:
  resolver: "wwwresolver"
```

This allows the CLI to automatically configure services for different
environments without manual intervention.

## Continuous Deployment via Dagu

Continuous deployment is handled through a Dagu webhook, providing automatic
deployments when code is pushed to the main branch.

### Deployment Pipeline

Rather than giving GitHub Actions SSH access to my production server, a minimal
GitHub Actions workflow just pings a Dagu webhook, and Dagu (running on the
server) executes the deployment:

```yaml
# .github/workflows/dagu-webhook.yml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Dagu deploy webhook
        run: |
          curl -X POST \
            -H "Authorization: Bearer ${{ secrets.DAGU_WEBHOOK_TOKEN }}" \
            https://www.nickhedberg.com/dagu/api/v1/webhooks/deploy
```

The webhook triggers a Dagu workflow that runs the equivalent of `nhdc deploy`
on the server.

### Deployment Process

When code is pushed to main:

1. **GitHub Actions sends a webhook** to Dagu's webhook API - no SSH credentials
   or server access granted to CI
2. **Dagu pulls latest code** and decrypts the environment's secrets into `.env`
   (via SOPS with the age identity on the server)
3. **`nhdc deploy`** builds and restarts only the services whose packages
   changed, bringing the stack up with the new code

This keeps the pipeline simple and auditable: CI holds a single webhook token
rather than SSH keys, and all deployment logic lives in versioned Dagu workflows
next to everything else.

### Security Considerations

The deployment pipeline uses:

- **A Dagu webhook token** for authenticating the CI trigger
- **No SSH access from CI** - CI can only request a deploy, never touch the
  server directly
- **SOPS with age** for secrets decryption on the server

## Development Scripts and Utilities

Beyond the CLI, I maintain a collection of development scripts for common
operations:

### Code Formatting

Consistent code formatting is handled through Docker-based formatters:

```bash
# JavaScript/TypeScript formatting
./scripts/fmtjs src/
# Uses: docker run --rm -v $(pwd):/work tmknom/prettier --write $1

# Python formatting
./scripts/fmtpy service-name/
# Uses: docker run --rm --volume $(pwd)/$1:/src pyfound/black:latest_release black .
```

These scripts ensure consistent code style without requiring developers to
install formatters locally.

### Health Check Management

My HomeStack includes a centralized health monitoring system that provides both
human-readable dashboards and machine-readable status for external monitoring.

#### Health Configuration

Services are defined in a YAML configuration file:

```yaml
# nickhedberg_com/health.yml
sites:
  - name: AI API
    path: /ai-api/health
    description: AI Gateway for inference
  - name: Chat GPT
    path: /chat-gpt
    description: Chat UI for OpenAI
  - name: Code Editor
    path: /code-editor
    description: Code editor for JS, HTML, CSS widgets
  # ... more services
```

#### Health Check Handler

The main site is a Go service that includes a health endpoint (`/health`) that
checks all configured services concurrently:

```go
// nickhedberg_com/internal/server/handlers/health.go (simplified)
func (h *Handler) Health(w http.ResponseWriter, r *http.Request) {
    sites := h.loadHealthSites() // parses health.yml

    proto := forwardedProto(r)
    host := forwardedHost(r)

    results := make([]siteStatus, len(sites))
    var wg sync.WaitGroup
    for i, site := range sites {
        wg.Add(1)
        go func(idx int, site healthSite) {
            defer wg.Done()
            url := fmt.Sprintf("%s://%s%s", proto, host, site.Path)
            results[idx] = siteStatus{
                Name: site.Name, Path: site.Path,
                Status: h.checkHealthURL(r.Context(), url),
            }
        }(i, site)
    }
    wg.Wait()

    // Return worst status as overall status
    // (HEAD returns just the status code; GET returns HTML or JSON)
}
```

Because each check runs in its own goroutine, a slow service doesn't delay
checks against the healthy ones.

#### Key Features

- **Parallel health checks**: All services are checked concurrently (goroutine
  per site) for fast response
- **Fail-fast status**: Overall status reflects the worst individual service
  status
- **Multiple response formats**: HTML dashboard for humans, JSON for monitoring
  systems
- **Dynamic routing**: Automatically uses the current domain and protocol
- **External monitoring integration**: DigitalOcean monitoring hits this
  endpoint

#### DigitalOcean Integration

The health endpoint is registered with DigitalOcean's monitoring service, which:

- **Pings the health endpoint regularly** from multiple geographic locations
- **Alerts on failures** when any service reports non-200 status
- **Provides uptime statistics** and historical monitoring data
- **Integrates with notifications** for immediate failure alerts

### API Documentation Service

My HomeStack includes a dedicated documentation service that provides
centralized API documentation for all services through Swagger UI and Redoc
interfaces.

#### Documentation Architecture

The docs service is a Vite + React Router application backed by an Express
server that serves OpenAPI specifications for each service:

```bash
docs/
├── src/                 # React app
│   ├── OasViewer.jsx     # Swagger UI page
│   ├── OasPreview.jsx    # Raw spec preview
│   ├── RedocViewer.jsx   # Redoc page
│   └── components/       # Navigation and layout
├── server/
│   ├── index.js          # Express server (static bundle + helpers)
│   └── api/
│       ├── specs.js       # streams spec files from /spec
│       └── proxy.js       # proxies requests honoring x-target-url
└── vite.config.js
```

#### OpenAPI Specification Management

Each service has its own OpenAPI spec file (`docs/openapi.yml`) that is mounted
into the docs container under `/spec`:

```yaml
# ai-api/docs/openapi.yml
openapi: 3.1.0
info:
  title: AI API
  description: Unified AI gateway
  version: 2.0.0
servers:
  - url: http://dev.nickhedberg.com/ai-api
    description: Dev
  - url: https://www.nickhedberg.com/ai-api
    description: Prod
security:
  - bearerAuth: []
```

#### Multiple Documentation Interfaces

The docs service provides two different documentation viewers:

**Swagger UI Interface** (`/docs/oas/ai-api.yml`):

```jsx
// src/OasViewer.jsx (simplified)
export default function OasViewer() {
  return <SwaggerUI deepLinking={true} url={`/docs/api/specs/${spec}`} />;
}
```

**Redoc Interface** (`/docs/redoc/ai-api.yml`):

- Alternative documentation viewer with different UI/UX
- Better for documentation-heavy APIs
- Enhanced navigation and search capabilities

#### Dynamic Spec Serving

Specification files are served dynamically from the mounted `/spec` directory
through an API endpoint:

```javascript
// server/api/specs.js (simplified)
router.get("/docs/api/specs/:file", (req, res) => {
  // streams from the mounted /spec directory, traversal-safe
});
```

This allows the documentation interfaces to load specifications dynamically
without requiring static file hosting.

#### Benefits

This centralized documentation approach provides:

- **Single source of truth** for all API documentation
- **Multiple viewing options** (Swagger UI vs Redoc) based on preference
- **Environment-specific documentation** with correct server URLs
- **Interactive testing** through Swagger UI's "Try it out" feature
- **Version tracking** through Git-managed spec files

The docs service transforms API documentation from an afterthought into a
first-class citizen of the HomeStack, making it easy for developers (including
future me) to understand and integrate with all available services.
