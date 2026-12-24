---
title: Site Router
date: 2025-07-20
weight: 1
description: The heart of my HomeStack - single-domain, path-based routing with Traefik.
tags: [home-stack, traefik, routing]
---

# Site Router

The site router is the heart of my HomeStack infrastructure - it's what makes
the single-domain, path-based routing architecture possible. After starting with
nginx-proxy, I migrated to Traefik and haven't looked back.

## Why Traefik?

Traefik excels at dynamic service discovery and automatic SSL certificate
management. Unlike nginx-proxy which required manual configuration, Traefik
automatically discovers services through Docker labels and configures routing
rules on the fly.

The key advantages that sold me on Traefik:

- **Automatic service discovery**: No config files to maintain - just Docker
  labels
- **Built-in Let's Encrypt integration**: SSL certificates are automatically
  obtained and renewed
- **Path-based routing**: Multiple services can share a single domain with
  different paths
- **Zero-downtime deployments**: Services can be updated without affecting the
  router

## Configuration

My Traefik setup uses Docker Compose with configuration passed as command-line
arguments. Here's the core `site-router` service:

```yaml
site-router:
  container_name: site-router
  image: traefik:v3.6.2
  command:
    - --providers.docker
    - --providers.docker.network=mono_default
    - --providers.docker.exposedbydefault=false
    - --entryPoints.web.address=:80
    - --entryPoints.web.http.redirections.entrypoint.to=websecure
    - --entrypoints.web.http.redirections.entrypoint.scheme=https
    - --entryPoints.websecure.address=:443
    - --accesslog=true
  ports:
    - 80:80
    - 443:443
  volumes:
    - /var/run/docker.sock:/var/run/docker.sock
    - ./letsencrypt:/letsencrypt
```

Key configuration points:

- **Docker provider**: Traefik watches Docker events to discover services
- **Expose by default disabled**: Services must opt-in with labels
- **HTTP to HTTPS redirect**: All traffic automatically upgraded to SSL
- **Access logging**: Request logs go to stdout (shipped to Loki)

### Certificate Resolvers

The certificate resolvers live in the environment-specific compose files
(`docker-compose-prod.yml`, `docker-compose-stage.yml`), appended to the
site-router command:

```yaml
# docker-compose-prod.yml
site-router:
  command:
    - --certificatesresolvers.wwwresolver.acme.httpchallenge=true
    - --certificatesresolvers.wwwresolver.acme.httpchallenge.entrypoint=web
    - --certificatesresolvers.wwwresolver.acme.email=nhedberg@me.com
    - --certificatesresolvers.wwwresolver.acme.storage=/letsencrypt/acme.json
    - --certificatesresolvers.wildcardresolver.acme.dnschallenge=true
    - --certificatesresolvers.wildcardresolver.acme.dnschallenge.provider=digitalocean
    - --certificatesresolvers.wildcardresolver.acme.dnschallenge.delayBeforeCheck=30
    - --certificatesresolvers.wildcardresolver.acme.email=nhedberg@me.com
    - --certificatesresolvers.wildcardresolver.acme.storage=/letsencrypt/acme.json
  environment:
    DO_AUTH_TOKEN: ${DO_AUTH_TOKEN}
```

The **wwwresolver** handles standard certificates via the Let's Encrypt HTTP
challenge, while the **wildcardresolver** issues wildcard certificates using the
DigitalOcean DNS challenge - the DNS provider API token is passed via the
`DO_AUTH_TOKEN` environment variable. The wildcard resolver backs per-tenant
subdomain routing (e.g. `*.mvm.dev.nickhedberg.com` for my MicroVMs service).

## Service Integration

Each service in my stack integrates with Traefik using Docker labels. Here's a
typical example from my chat-gpt service:

```yaml
chat-gpt:
  labels:
    - traefik.enable=true
    - traefik.http.services.chat-gpt.loadbalancer.server.port=${DEFAULT_SERVER_PORT}
    - traefik.http.routers.chat-gpt.rule=Host(`${SUBDOMAIN}.${DOMAIN_ROOT}`) &&
      PathPrefix(`/chat-gpt`)
    - traefik.http.routers.chat-gpt.entrypoints=websecure
    - traefik.http.routers.chat-gpt.tls=true
```

This configuration:

- Enables Traefik routing for the service
- Defines the internal port Traefik should proxy to (`${DEFAULT_SERVER_PORT}`,
  injected from the environment)
- Sets up path-based routing (`/chat-gpt` routes to this service)
- Configures HTTPS; the certificate resolver is attached in the
  environment-specific overlays

The `${SUBDOMAIN}.${DOMAIN_ROOT}` host rule keeps a single service definition
working across environments - `dev.nickhedberg.com` in dev,
`www.nickhedberg.com` in prod - without per-environment label rewrites.

## Advanced Features

### Strip Prefix Middleware

Some services need URL path modification. For example, my blog API expects
requests without the `/blog-api` prefix:

```yaml
blog-api:
  labels:
    - traefik.http.routers.blog-api.middlewares=blog-api-stripprefix
    - traefik.http.middlewares.blog-api-stripprefix.stripprefix.prefixes=/blog-api
```

### Domain Redirects

My main site handles both `nickhedberg.com` and `www.nickhedberg.com`, with
automatic redirects:

```yaml
nickhedberg_com:
  labels:
    # in docker-compose-prod.yml:
    - traefik.http.routers.nickhedberg_com.middlewares=addwww-nickhedberg_com
    - traefik.http.middlewares.addwww-nickhedberg_com.redirectregex.regex=^https?://nickhedberg\.com(.*)
    - traefik.http.middlewares.addwww-nickhedberg_com.redirectregex.replacement=https://www.nickhedberg.com$$1
    - traefik.http.middlewares.addwww-nickhedberg_com.redirectregex.permanent=true
```

## Benefits in Practice

This setup has transformed how I deploy and manage services:

1. **New services are instantly routable** - just add the labels
2. **SSL is completely automated** - certificates appear and renew without
   intervention
3. **No service downtime** during Traefik updates or configuration changes
4. **Clean URLs** - everything lives under `www.nickhedberg.com/service-name`
5. **Development parity** - same routing logic works locally and in production

The router handles all the networking complexity, letting me focus on building
features instead of managing infrastructure. It's the foundation that makes my
service-oriented HomeStack architecture practical and maintainable.
