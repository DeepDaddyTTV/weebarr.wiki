# Weebarr Wiki

The complete documentation is also published on the [Weebarr documentation site](https://deepdaddyttv.github.io/weebarr/).

This wiki is the repo-side reference set for Weebarr. It is meant to explain what the app does, how to deploy it, how each settings area behaves, and what the API surface looks like.

## Pages

- [Backends](Backends)
- [Feature Reference](Feature-Reference)
- [Settings Reference](Settings-Reference)
- [API Reference](API-Reference)
- [Docker Desktop on Windows](Deployment-Docker-Desktop-Windows)
- [Docker Desktop on Linux](Deployment-Docker-Desktop-Linux)
- [Native Desktop Installers](Deployment-Native-Installers)
- [Other Deployment Options](Deployment-Other-Options)
- [Update Container](Update-Container)
- [Troubleshooting](Troubleshooting)

## What Weebarr Is

Weebarr is a seasonal anime dashboard for self-hosted libraries. It combines:

- AniList seasonal metadata
- Request and availability state from either Seerr or Sonarr Direct
- Backend-specific request controls that still fit the same Weebarr workflow
- Single-admin access with local auth, Plex auth, or both
- Theming and automation for recurring seasonal workflows

## Core Concepts

- `Seasonal`: Browse seasonal anime grouped into `S-Tier`, `Canon`, `Bingeable`, and `Filler`.
- `Requests`: See only requests created through Weebarr.
- `Backends`: Choose the Seerr flow or the Sonarr Direct flow and understand what each one changes.
- `Settings`: Configure Weebarr behavior, automation, authentication, and request-backend settings.
- `Availability`: Weebarr classifies anime with backend-aware states such as `Available`, `Partially Available`, `Requested`, `In Library`, `Missing`, `Season Missing`, `No Seerr match`, or `No Sonarr match`.
- `Automation`: Optionally auto-request selected seasonal buckets on a schedule.

## Recommended Reading Order

1. [Backends](Backends)
2. [Feature Reference](Feature-Reference)
3. [Settings Reference](Settings-Reference)
4. One deployment guide:
   - [Docker Desktop on Windows](Deployment-Docker-Desktop-Windows)
   - [Docker Desktop on Linux](Deployment-Docker-Desktop-Linux)
   - [Native Desktop Installers](Deployment-Native-Installers)
   - [Other Deployment Options](Deployment-Other-Options)
   - [Update Container](Update-Container)
5. [Troubleshooting](Troubleshooting)
