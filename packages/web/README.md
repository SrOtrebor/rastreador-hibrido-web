# Rastreador Híbrido Web

<!--Project specific badges here-->

[![CI](https://img.shields.io/github/actions/workflow/status/meshtastic/web/ci.yml?branch=main&label=actions&logo=github&color=yellow)](https://github.com/meshtastic/web/actions/workflows/ci.yml)
[![CLA assistant](https://cla-assistant.io/readme/badge/meshtastic/web)](https://cla-assistant.io/meshtastic/web)
[![Fiscal Contributors](https://opencollective.com/meshtastic/tiers/badge.svg?label=Fiscal%20Contributors&color=deeppink)](https://opencollective.com/meshtastic/)
[![Vercel](https://img.shields.io/static/v1?label=Powered%20by&message=Vercel&style=flat&logo=vercel&color=000000)](https://vercel.com?utm_source=meshtastic&utm_campaign=oss)

## Overview

Interfaz web oficial de Rastreador Híbrido, que puede ser alojada
o servida desde un nodo



## Stats

![Alt](https://repobeats.axiom.co/api/embed/e5b062db986cb005d83e81724c00cb2b9cce8e4c.svg "Repobeats analytics image")

## Self-host

The client can be self hosted using the precompiled container images with an OCI
compatible runtime such as [Docker](https://www.docker.com/) or
[Podman](https://podman.io/). The base image used is
[Nginx 1.27](https://hub.docker.com/_/nginx)

```bash
#With Podman
podman run -d -p 8080:8080 --restart always --name Rastreador-Hibrido-Web ghcr.io/meshtastic/web
```

## Release Schedule

Our release process follows these guidelines:

-   **Versioning:** We use Semantic Versioning (`Major.Minor.Patch`).
-   **Stable Releases:** Published around the beginning of each month (e.g.,
    `v2.6.1`).
-   **Pre-releases:** A pre-release is typically issued mid-month for testing and
    early adoption.
-   **Nightly Builds:** An experimental Docker image containing the latest
    cutting-edge features and fixes is automatically built nightly from the `main`
    branch.

### Nightly Builds

```bash
# With Docker
docker run -d -p 8080:8080 --restart always --name Rastreador-Hibrido-Web ghcr.io/meshtastic/web:nightly
#With Podman
podman run -d -p 8080:8080 --restart always --name Rastreador-Hibrido-Web ghcr.io/meshtastic/web:nightly
```

> [!WARNING]
>
> -   Nightly builds represent the latest development state and may contain
>     breaking changes
> -   These builds undergo automated testing but may be less stable than tagged
>     release versions
> -   Not recommended for production environments unless you are actively testing
>     new features
> -   No guarantee of backward compatibility between nightly builds

#### Version Information

Each nightly build is tagged with:

-   The nightly tag for the latest build
-   A specific SHA for build reproducibility

### Feedback

If you encounter any issues with nightly builds, please report them in our
[rastreador de incidencias]. Your feedback helps
improve the stability of future releases

## Development & Building

You'll need to download the package manager used with this repo. You can install
it by visiting [pnpm.io](https://pnpm.io/) and following the installation
instructions listed on the home page.

### Development

Install the dependencies.

```bash
cd packages/web &&
pnpm install
```

Start the development server:

```bash
pnpm run dev
```

### Building and Packaging

Build the project:

```bash
pnpm run build
```

GZip the output:

```bash
pnpm run package
```

### Why pnpm?

Rastreador Híbrido Web usa pnpm as its package manager for several compelling
reasons:

-   **Efficient Storage**: pnpm uses content-addressable storage, avoiding duplication
    of packages across projects and saving significant disk space.
-   **Fast Performance**: Faster package installation compared to other package
    managers through symlinks and efficient dependency resolution.
-   **Strict Dependency Management**: Prevents access to unlisted dependencies,
    ensuring better project reliability and security.
-   **Workspace Support**: Excellent monorepo support with workspaces for managing
    multiple packages efficiently.
-   **Reproducible Builds**: Lockfile ensures consistent builds across all
    environments.

### Contributing

We welcome contributions!

Please review our
[Contribution Guidelines](https://github.com/meshtastic/web/blob/main/packages/web/CONTRIBUTING.md)
before submitting a pull request. We appreciate your help in making the project
better!
