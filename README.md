![Awesome Artifact Caching Proxy Banner](assets/banner.svg)

# Awesome Artifact Caching Proxy

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

## Best Artifact Caching Proxies, Pull-Through Container Registries & Package Mirrors

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  

*Focused on Pull-Through Container Registries, Package Mirroring (npm, PyPI, Maven, Go, Cargo, NuGet, APT/RPM), AI Model Weight Caching & Distributed CI/CD Build Cache Acceleration*  

**Last updated: January 2027**

This repository tracks the top **SaaS platforms** and **open-source projects** for **Artifact Caching & Pull-Through Proxies**. These tools cache and proxy upstream Docker/OCI container images, language packages (npm, PyPI, Maven, Go, Cargo, RubyGems, NuGet, APT/RPM), AI model weights, and compiler/build artifacts locally or at the edge—eliminating Docker Hub rate limits, accelerating CI/CD pipelines, guaranteeing reproducible builds during upstream outages, and enforcing software supply-chain security policies.



**Examples** include JFrog Caching and Proxy Services, Sonatype Nexus, Cloudsmith, Cloudflare Cache, Fastly, Verdaccio, Athens Go Proxy, DevPI, ProGet, and Harbor (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-format package proxying, pull-through OCI/Docker container caches, distributed build caches (Bazel/Gradle/Turborepo/sccache), and air-gapped Linux package mirrors — ideal for DevOps engineers, platform architects, CI/CD maintainers, and SRE teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📚 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 🌐 Sector Overview & Market Dynamics

The global artifact management, pull-through caching proxy, and software supply-chain infrastructure market is estimated at **$4.5B+ in 2027**, driven by cloud-native CI/CD acceleration, container registry sprawl, and AI model distribution. The sector is **moderately fragmented**: hyperscalers (AWS, GCP, Cloudflare) and enterprise leaders (JFrog, Sonatype) capture large enterprise budgets, while specialized startups and open-source proxies thrive across language-specific ecosystems and self-hosted build-cache workloads.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[AWS CodeArtifact](https://amazon.com)** | Managed AWS artifact repository service acting as an upstream caching proxy for public registries (npm, PyPI, Maven, NuGet, Cargo) with IAM access controls and VPC endpoint isolation. | `$0.05/GB/mo` storage + `$0.09/GB` transfer | `2 GB storage/mo and 100,000 requests/mo free` | `$100B+ ARR (AWS)` |
| **[Google Cloud Artifact Registry (Remote Repositories)](https://google.com)** | Fully managed GCP registry supporting pull-through caching and virtual repositories for Docker images, Maven, npm, Python, APT, and Yum packages. | `$0.10/GB/mo` storage + `$0.12/GB` egress | `0.5 GB storage/mo free forever` | `$40B+ ARR (GCP)` |
| **[Cloudflare Cache (CDN & R2 Edge Caching)](https://cloudflare.com)** | Global edge caching network accelerating static binaries, container layers, and release artifacts with tiered caching, custom cache keys, and zero-egress R2 storage integration. | `$20/mo` (Pro) + `$0.015/GB/mo` R2 | `Unlimited CDN bandwidth (Free plan); 10 GB/mo R2 storage` | `$1.7B+ ARR` |
| **[Fastly](https://fastly.com)** | Real-time edge cloud and programmable CDN powering package registries (including PyPI, RubyGems, and npm) with instant cache purging and VCL-based origin shielding. | `$50/mo` (Starter) | `$50/mo free credit, up to 100 GB/mo bandwidth` | `$540M+ ARR` |
| **[JFrog Caching and Proxy Services (Artifactory)](https://jfrog.com)** | Enterprise universal artifact repository manager offering smart remote repositories, edge caching nodes, pull-through proxies for 30+ package formats, and integrated Xray security curation. | `$150/mo` (Pro) | `10 GB storage, 10 GB/mo transfer, 10 users` | `$430M+ ARR` |
| **[Sonatype Nexus Repository (Pro & Cloud)](https://sonatype.com)** | Enterprise binary and artifact repository manager providing high-speed proxy caching, repository grouping, cleanup policies, and firewall gating across Maven, npm, Docker, PyPI, and NuGet. | `$160/mo` (Cloud) | `14-day free trial (Cloud); Nexus OSS free forever (self-hosted)` | `$150M+ est. ARR` |
| **[Cloudsmith](https://cloudsmith.com)** | Cloud-native, multi-tenant universal artifact management platform featuring global edge CDN caching, upstream package proxying, provenance verification, and fine-grained entitlement tokens. | `$49/mo` (Core) | `2 GB storage, 2 GB/mo bandwidth, 1 user` | `$25M+ est. ARR` |
| **[BuildBuddy (Remote Build Cache)](https://buildbuddy.io)** | Managed and enterprise remote build caching and execution platform accelerating Bazel and build-system artifact reuse across distributed engineering teams. | `$25/user/mo` (Team) | `100 GB cache, 200 GB/mo transfer, up to 5 users` | `$10M+ est. ARR` |
| **[Inedo ProGet](https://inedo.com)** | Self-hosted and cloud-ready universal package manager supporting proxy feeds, package caching, license/vulnerability filtering, and connector rules for NuGet, npm, Docker, PyPI, and Maven. | `$208/mo` (`$2,495/yr` Basic) | `Free forever edition: 1 server, unlimited packages & feeds` | `$5M+ est. rev` |
| **[Depot (Managed Container & Build Cache)](https://depot.dev)** | Cloud-accelerated container build and remote caching service offering persistent multi-architecture layer caches and fast registry push/pull performance. | `$20/mo` (Developer) | `50 GB cache storage, 200 build minutes/mo` | `$3M+ est. ARR` |



## 🛠️ Open-Source GitHub Projects

- **[Gitea Package Registry](https://github.com/go-gitea/gitea)** [![GitHub_Stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers)  
  Lightweight self-hosted Git and package registry supporting 20+ package managers (npm, PyPI, Cargo, Maven, NuGet, Go, OCI) out of the box.

- **[nginx Proxy Cache](https://github.com/nginx/nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  High-throughput HTTP reverse-proxy caching for static releases, GitHub assets, and binary mirrors.

- **[Harbor](https://github.com/goharbor/harbor)** [![GitHub_Stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source OCI registry featuring native pull-through proxy caching for Docker Hub, Quay, GHCR, and ECR alongside Trivy vulnerability scanning and Cosign verification.

- **[Verdaccio](https://github.com/verdaccio/verdaccio)** [![GitHub_Stars](https://img.shields.io/github/stars/verdaccio/verdaccio?style=social&color=white)](https://github.com/verdaccio/verdaccio/stargazers)  
  Lightweight, zero-config open-source private npm proxy registry that caches downloaded packages locally, hosts private packages, and integrates with custom auth plugins.

- **[sccache (Mozilla)](https://github.com/mozilla/sccache)** [![GitHub_Stars](https://img.shields.io/github/stars/mozilla/sccache?style=social&color=white)](https://github.com/mozilla/sccache/stargazers)  
  Open-source shared compilation cache wrapper (`ccache`-like) supporting Rust, C/C++, and CUDA with distributed S3, Redis, GCS, and Azure Blob storage backends.

- **[CNCF Distribution (Docker Registry)](https://github.com/distribution/distribution)** [![GitHub_Stars](https://img.shields.io/github/stars/distribution/distribution?style=social&color=white)](https://github.com/distribution/distribution/stargazers)  
  Official open-source OCI Distribution specification reference implementation configurable as a pull-through mirror cache for Docker Hub and upstream container registries.

- **[Dragonfly (CNCF)](https://github.com/dragonflyoss/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflyoss/dragonfly?style=social&color=white)](https://github.com/dragonflyoss/dragonfly/stargazers)  
  CNCF P2P-based intelligent file and container image distribution system accelerating large AI model weight and image pulls across massive clusters with local peer caching.

- **[Athens (Go Module Proxy)](https://github.com/gomods/athens)** [![GitHub_Stars](https://img.shields.io/github/stars/gomods/athens?style=social&color=white)](https://github.com/gomods/athens/stargazers)  
  Open-source Go module proxy server implementing the `GOPROXY` protocol to cache upstream public modules, protect against deleted upstream tags, and serve private VCS modules.

- **[Squid Proxy (Artifact & Package Caching)](https://github.com/squid-cache/squid)** [![GitHub_Stars](https://img.shields.io/github/stars/squid-cache/squid?style=social&color=white)](https://github.com/squid-cache/squid/stargazers)  
  Battle-tested open-source HTTP/HTTPS forward caching proxy frequently deployed with TLS Bump and large disk caches to accelerate OS updates, tarballs, and binary downloads.

- **[Zot Registry](https://github.com/project-zot/zot)** [![GitHub_Stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Vendor-neutral, OCI-native open-source container and artifact registry featuring built-in upstream synchronization, pull-through caching, and inline Trivy/Cosign extensions.

- **[Bazel Remote Cache (`bazel-remote`)](https://github.com/buchgr/bazel-remote)** [![GitHub_Stars](https://img.shields.io/github/stars/buchgr/bazel-remote?style=social&color=white)](https://github.com/buchgr/bazel-remote/stargazers)  
  High-performance open-source HTTP/1.1 and gRPC remote build artifact cache for Bazel, Buck2, and Pants featuring LRU disk eviction and S3/GCS cloud proxying.

- **[Spegel](https://github.com/spegel-org/spegel)** [![GitHub_Stars](https://img.shields.io/github/stars/spegel-org/spegel?style=social&color=white)](https://github.com/spegel-org/spegel/stargazers)  
  Stateless, peer-to-peer open-source OCI registry mirror for Kubernetes that enables nodes to share and pull cached container image layers locally without external registry round-trips.

- **[Sonatype Nexus Repository OSS](https://github.com/sonatype/nexus-public)** [![GitHub_Stars](https://img.shields.io/github/stars/sonatype/nexus-public?style=social&color=white)](https://github.com/sonatype/nexus-public/stargazers)  
  Widely deployed open-source universal repository manager supporting proxy, hosted, and group repositories for Maven, npm, PyPI, Docker, NuGet, APT, Yum, and Raw artifacts.

- **[Reposilite](https://github.com/dzikoysk/reposilite)** [![GitHub_Stars](https://img.shields.io/github/stars/dzikoysk/reposilite?style=social&color=white)](https://github.com/dzikoysk/reposilite/stargazers)  
  Lightweight, low-footprint open-source repository manager for Maven and JVM artifacts featuring remote repository proxying, caching, and a modern web dashboard.

- **[Turborepo Remote Cache (Open-Source Server)](https://github.com/ducktors/turborepo-remote-cache)** [![GitHub_Stars](https://img.shields.io/github/stars/ducktors/turborepo-remote-cache?style=social&color=white)](https://github.com/ducktors/turborepo-remote-cache/stargazers)  
  Self-hosted open-source remote caching API implementation enabling monorepo teams to share compiled JavaScript/TypeScript build artifacts across CI runners and developer machines.

- **[devpi](https://github.com/devpi/devpi)** [![GitHub_Stars](https://img.shields.io/github/stars/devpi/devpi?style=social&color=white)](https://github.com/devpi/devpi/stargazers)  
  Feature-rich open-source PyPI server and caching proxy supporting index inheritance, fast local wheel caching, private package uploads, and automated `tox` test result attachment.

- **[Pypi-server (`pypiserver`)](https://github.com/pypiserver/pypiserver)** [![GitHub_Stars](https://img.shields.io/github/stars/pypiserver/pypiserver?style=social&color=white)](https://github.com/pypiserver/pypiserver/stargazers)  
  Minimal, ultra-lightweight local Python package server with upstream PyPI fallback redirects.

- **[Pulp Project](https://github.com/pulp/pulpcore)** [![GitHub_Stars](https://img.shields.io/github/stars/pulp/pulpcore?style=social&color=white)](https://github.com/pulp/pulpcore/stargazers)  
  Scalable open-source artifact and content repository manager supporting pull-through caching, mirroring, and atomic versioning for RPM, DEB, PyPI, Container, Ansible, and File repositories.

- **[kellnr](https://github.com/kellnr/kellnr)** [![GitHub_Stars](https://img.shields.io/github/stars/kellnr/kellnr?style=social&color=white)](https://github.com/kellnr/kellnr/stargazers)  
  Self-hosted Rust Cargo crate registry and `crates.io` caching proxy written in Rust.

- **[Harmonia (Nix Binary Cache)](https://github.com/nix-community/harmonia)** [![GitHub_Stars](https://img.shields.io/github/stars/nix-community/harmonia?style=social&color=white)](https://github.com/nix-community/harmonia/stargazers)  
  Fast Nix binary cache server written in Rust for serving and proxying Nix store paths across distributed build fleets.

- **[Apt-Cacher NG](https://www.unix-ag.uni-kl.de/~bloch/acng/)**  
  Dedicated open-source caching proxy specialized for Debian/Ubuntu (`apt`) and Linux distribution package repositories to eliminate redundant WAN downloads across build fleets.

- **[GitLab Package Registry / Dependency Proxy](https://gitlab.com/gitlab-org/gitlab)**  
  Built-in pull-through caching of Docker Hub and Maven artifacts inside self-hosted GitLab instances.



**Frameworks for building custom systems**: Combine **Harbor** or **Zot** (pull-through container/OCI proxy) with **Verdaccio + devpi + Athens** (language package caches), **Dragonfly** (P2P cluster layer distribution), and **bazel-remote / sccache** (distributed build artifact caching) for an end-to-end self-hosted artifact caching and proxy infrastructure.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Artifact-Caching-Proxy&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Artifact-Caching-Proxy&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Artifact Caching Proxy**! If you found this curated list helpful for your DevOps, CI/CD, or platform engineering workflows, please **star, fork, and share** this repository with your team.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
