---
title: "Docs: Interactive API Documentation Platform"
date: 2026-03-31
description: Interactive API documentation for all HomeStack microservices.
tags: [docs, api]
---

# [Docs: Interactive API Documentation Platform](/docs)

A Vite + Express service that provides comprehensive, interactive API
documentation for all HomeStack microservices using OpenAPI specifications and
modern documentation tooling.

## Overview

As my microservices architecture grew, maintaining accurate and accessible API
documentation became crucial. This documentation platform centralizes all API
specifications while providing interactive testing capabilities and seamless
integration with development workflows.

![Docs Screenshot](https://www.nickhedberg.com/images/eglgNtM4KDfs9wb_2vcjXFewmKk=/fit-in/1200x1200/nhdc.nyc3.cdn.digitaloceanspaces.com/img%2F1526%3A3024%2F682a0e9ba304b2da4fa5514de90ef29bf81f1c5c.png)

## Key Features

### Unified Documentation Hub

- **Multi-Service Support**: Single platform for all microservice APIs
- **OpenAPI Integration**: Standards-based documentation using OpenAPI 3.0
- **Interactive Interface**: Live API testing directly from documentation
- **Per-service ownership**: Each service owns its spec in `docs/openapi.yml`,
  mounted into the Docs service

### Developer Experience

- **Redoc + Swagger UI**: Clean, modern documentation interfaces
- **Code Examples**: Auto-generated code samples in multiple languages
- **Try It Out**: Interactive endpoint testing via a proxy
- **Preview Mode**: Upload a spec in-browser to preview without committing

## Technical Architecture

### Vite + Express Platform

```
src/
├── OasViewer.jsx                  # Swagger UI renderer
├── OasPreview.jsx                # In-browser spec preview
├── RedocViewer.jsx               # Redoc renderer
├── pages/
│   └── Home.jsx                   # Documentation landing page
└── components/
    ├── Navigation.jsx            # Service navigation
    └── PageWrapper.jsx           # Consistent page layout

server/
├── index.js                     # Express server (serves built bundle)
└── api/
    ├── specs.js                 # Serves mounted specs from /spec
    └── proxy.js                 # Live API proxy for Try-It-Out
```

### Specification Management (Mounted per Service)

Each microservice keeps its OpenAPI spec in-repo at `docs/openapi.yml`. The Docs
service mounts those files read-only under `/spec` inside the container. Example
from `docker-compose.yml`:

```yaml
docs:
  build: ./docs
  volumes:
    - ./ai-api/docs/openapi.yml:/spec/ai-api.yml:ro
    - ./ai-agent-api/docs/openapi.yml:/spec/ai-agent-api.yml:ro
    - ./blog-api/docs/openapi.yml:/spec/blog-api.yml:ro
    - ./chat-gpt/docs/openapi.yml:/spec/chat-gpt.yml:ro
    - ./chores/docs/openapi.yml:/spec/chores-api.yml:ro
    - ./code-editor/docs/openapi.yml:/spec/code-editor.yml:ro
    - ./mc-admin-api/docs/openapi.yml:/spec/mc-admin-api.yml:ro
    - ./mc-skins/docs/openapi.yml:/spec/mc-skins.yml:ro
    - ./mvm/docs/openapi.yml:/spec/mvm.yml:ro
    - ./tokens/docs/openapi.yml:/spec/tokens.yml:ro
    - ./tools/docs/openapi.yml:/spec/tools.yml:ro
    - ./user-api/docs/openapi.yml:/spec/user-api.yml:ro
```

## Implementation Details

### Spec Serving Endpoint

Specs are served from the mounted `/spec` directory through an Express helper
endpoint (during development, the same logic is injected into the Vite dev
server as middleware):

```javascript
// server/api/specs.js (simplified)
const fs = require("fs");

router.get("/docs/api/specs/:file", (req, res) => {
  // streams the requested spec from the mounted /spec directory,
  // with traversal protection on the filename
});
```

### Interactive Documentation

The platform supports both Redoc and Swagger UI:

- **Responsive Design**: Mobile-friendly documentation interfaces
- **Syntax Highlighting**: Code examples with proper syntax coloring
- **Deep Linking**: Direct links to endpoints and operations
- **Preview Upload**: In-browser spec preview without committing

### API Proxy Integration

```javascript
// server/api/proxy.js (simplified)
router.post("/docs/api/proxy", (req, res) => {
  const targetUrl = req.headers["x-target-url"];
  if (!targetUrl) {
    return res.status(400).json({ error: "Target URL is required" });
  }
  // http-proxy-middleware forwards to targetUrl with CORS handling
});
```
