---
title: HomeStack
date: 2026-03-26
weight: 0
description: An introduction to my service-oriented architecture for side projects.
tags: [home-stack]
---

# HomeStack

I thoroughly enjoy creating software. I would classify myself as a full-stack
developer, with a preference for back-end development, but I also enjoy tackling
front-end challenges.

Around 2015, I started working with containers. Before that, I had a more
classic approach of developing on provisioned servers or VMs. As soon as I
started working with containers, specifically Docker, I knew I wanted my
HomeStack to follow a service-oriented architecture.

HomeStack is what I refer to as the tech stack I use for my side projects. I
think of it as similar to a mechanic's home garage. It has just enough tools to
handle most operations, but it isn't scaled to the level of their day job shop.

Before embracing SOA, I used to host each site or service on a subdomain of my
main domain. For example, my web-utils service was on utils.nickhedberg.com.
However, with my current HomeStack, everything is on a single domain and the
services are differentiated by path using a central router.

In this series, I will write about how I have implemented various infrastructure
components in my HomeStack.

## Posts

[1. Site-Router](/blog/home-stack/site-router.md)

The brains of the operation. Originally, I used
[https://hub.docker.com/r/jwilder/nginx-proxy](https://hub.docker.com/r/jwilder/nginx-proxy),
but I have since moved on to fully embracing [Traefik](https://traefik.io/).

[2. Secrets](/blog/home-stack/secrets.md)

I leverage [SOPS](https://github.com/getsops/sops) with a post-quantum
[age](https://github.com/FiloSottile/age) recipient for committing encrypted
secrets to my git repos.

[3. Authentication](/blog/home-stack/authentication.md)

I use the free version of [Auth0](https://auth0.com/) for authentication, along
with the [NextJS SDK](https://github.com/auth0/nextjs-auth0).

[4. MySQL](/blog/home-stack/mysql.md)

I don't use a managed MySQL service; instead, it is another container running on
my server. A key unlock for me was managing schema changes with
[Skeema](https://www.skeema.io/).

[5. Development and Utilities](/blog/home-stack/development-and-utilities.md)

I'm a [vim/screen](https://github.com/photodialectic/tilde) user, mainly because
I like playing in the terminal still. I do have
[CoPilot](https://github.com/github/copilot.vim) installed, and also a modified
[vim-ai](https://github.com/photodialectic/vim-ai) plugin for AI Chat.
