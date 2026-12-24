---
title: "MicroVM Control Plane"
date: 2026-12-24
description: The admin service for ordering and operating MicroVMs across providers.
tags: [go, htmx, digitalocean]
---

# MicroVM Control Plane

`mono/mvm` is the admin service for my mono stack: a small REST API plus an
htmx-driven HTML UI behind a single stdlib routing layer. It's the control plane
for ordering MicroVMs across providers (currently DigitalOcean via
[`godo`](https://github.com/digitalocean/godo)), and it proxies browser and
console access to those MicroVMs.

## Overview

The core idea is one service layer stretched thin behind two presentation
layers. `api` is a REST API returning JSON (spec at
[docs/oas/mvm.yml](https://www.nickhedberg.com/docs/oas/mvm.yml)); `web` renders
HTML for a browser. Authorization, ownership, and provider selection live once
in `internal/microvms`, so the two surfaces can never disagree about who may see
or change a MicroVM.

MicroVM management is provider-neutral end to end. The service routes every
request against a name→provider registry; today only DigitalOcean is registered.
Adding a vendor means implementing the `provider.Provider` interface, not
touching handlers or templates.

```mermaid
graph LR
    subgraph Clients
        A["browser + htmx"]
        B["curl / REST clients"]
    end

    subgraph mvm["mvm (one http.ServeMux)"]
        API["api.Routes<br/>REST (JSON) endpoints"]
        WEB["web.Routes<br/>HTML + htmx endpoints"]
        CORE["internal/microvms<br/>(shared service layer)"]
    end

    A --> WEB
    B --> API
    API --> CORE
    WEB --> CORE
    CORE --> DO["provider/digitalocean (godo)"]
    CORE --> STORE["ownership overlay (MySQL)"]
    CORE --> AUTH["session proxy → auth service"]
```

## Key Features

### Ordering and lifecycle

- **Inventory** — list MicroVMs across providers, with per-row
  pause/resume/destroy that polls only while a VM is mid-transition.
- **Order form** — `GET /mvm/microvms/new` is populated from provider options
  (sizes, regions, account limits); changing the provider re-renders just the
  placement fields.
- **Templates** — named presets (`microvm_template` table) so a common VM shape
  is one click instead of a form.
- **Lifecycle** — create, pause, resume, and destroy, with ownership checked on
  every mutation.

### Proxy, exec, and console

The DigitalOcean MicroVM endpoint is not a URL you can open in a browser — every
request needs an API token and can't be scoped to one VM. So the detail page
carries the tools to reach it without leaving the UI:

- **Request panel** (`/mvm/microvms/{provider}/{id}/proxy`) — method, path,
  headers, body in; status, headers, body, duration, and a token-safe copyable
  `curl` out. It's the answer to "is this MicroVM serving?".
- **Run command** (`…/exec`) — one-shot command in the workload container
  showing stdout, stderr, and exit code. Direct argv by default, with an
  explicit "run in shell" checkbox.
- **Console** (`…/console`) — a WebSocket upgrade to an interactive PTY
  (xterm.js on the browser side), authorized before the socket opens.
- **Browse** (`/mvm/browse/{provider}/{id}/{path...}`) — a transparent reverse
  proxy for browsing a MicroVM by subdomain.

## Technical Architecture

Two presentation layers over one service keeps authorization rules in exactly
one place:

```
mono/mvm/
├── main.go                  # builds the mux, wires the service, serves
├── handlers/                # single route-registration point (mux.go)
├── internal/microvms/       # service layer: identity, ownership, provider selection, validation
├── api/                     # REST (JSON) endpoints (only this package produces JSON)
├── provider/                # provider-neutral MicroVM abstraction + Provider interface
├── provider/digitalocean/   # godo / DO API adapter (all vendor knowledge lives here)
├── providers/               # registry that constructs and selects the active provider
├── internal/auth/           # caller identity via session-cookie proxy to the auth service
├── internal/store/          # ownership overlay keyed by caller uuid
├── internal/proxy/          # transport mechanics for HTTP probing
├── internal/console/        # WebSocket ↔ PTY bridge
├── web/                     # HTML/htmx endpoints, templates, embedded assets
└── database/                # DDL for the mvm schema (user, microvm, microvm_template)
```

### The Go + htmx UI

There's no client-side framework and no JSON fetched by the browser. Go renders
HTML server-side, and htmx swaps small fragments into the page. Every handler
ends in one of two render calls: `page` (full document wrapped in the layout) or
`partial` (a bare fragment). The same route answers a full page to a browser and
a fragment to htmx, chosen by the `HX-Request` header.

The one rule that bites everyone: htmx does not swap non-2xx responses by
default. So mutation handlers render their error banner into a fragment and
answer `200`, keeping the honest status code only for full-page requests.
