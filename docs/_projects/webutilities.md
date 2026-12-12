---
layout: default
title: Web Utilities
---

# Web Utilities

The following are simple utilities that are helpful with web development.

## Documentation

[jwks-catalog](https://github.com/UnitVectorY-Labs/jwks-catalog): A catalog of JWKS endpoints and OAuth/OpenID discovery metadata for popular websites.

[jwks-observer](https://github.com/UnitVectorY-Labs/jwks-observer): Observes and records changes to public OIDC metadata and JWKS for services listed in the jwks-catalog.

[dns-caa-catalog](https://github.com/UnitVectorY-Labs/dns-caa-catalog): Tracks CAA DNS configurations across top websites to surface insights on certificate issuance policies.

[post-quantum-observatory](https://github.com/UnitVectorY-Labs/post-quantum-observatory): Surveys TLS post-quantum key exchange and signature algorithm adoption across popular domains on the Internet.

## Tools

[cert-observatory](https://github.com/UnitVectorY-Labs/cert-observatory): Fetches the TLS certificate chain presented by a domain and renders each certificate in an easy-to-inspect format with decoded details and raw PEM.

[certsummary](https://github.com/UnitVectorY-Labs/certsummary): A tool for securely decoding and inspecting SSL/TLS certificates directly in your web browser.

[domobs](https://github.com/UnitVectorY-Labs/domobs): Inspect TLS capabilities, X.509 certificate chains, and post-quantum readiness for a domain.

[oidcfinder](https://github.com/UnitVectorY-Labs/oidcfinder): Automates the discovery of OpenID Connect configuration URLs across list of domains.

[oidc-hunter](https://github.com/UnitVectorY-Labs/oidc-hunter): An autonomous agent that discovers public OpenID Connect endpoints, verifies them, and maintains a reviewable candidate set for catalog inclusion.

## Applications

[gowebshot](https://github.com/UnitVectorY-Labs/gowebshot): Simple command line application for capturing screen shots of webpages.

[gologhttpbinary](https://github.com/UnitVectorY-Labs/gologhttpbinary): A lightweight HTTP server that logs HTTP requests, including the body encoded in base64, enabling logging of binary payloads.

[gologhttpjson](https://github.com/UnitVectorY-Labs/gologhttpjson): A lightweight HTTP server that logs HTTP requests containing JSON payloads, with optional header logging and environment-based metadata.

[goenvecho](https://github.com/UnitVectorY-Labs/goenvecho): Simple app that responds to GET requests with a JSON payload listing all environment variables.

[hellorest](https://github.com/UnitVectorY-Labs/hellorest): A minimal Go API returning {"hello": "world"} on a GET / request deployed using a container

## Containers

[docker-caddy-acmeproxy](https://github.com/UnitVectorY-Labs/docker-caddy-acmeproxy): Multi-architecture Docker image for Caddy built with the caddy-dns/acmeproxy DNS-01 provider module.
