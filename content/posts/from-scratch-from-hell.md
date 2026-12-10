---
title: "Why My FROM scratch Nginx Spike Turned Into a Slim OS Franken-Image"
date: 2026-12-05T12:00:00Z
draft: false
author: "James"
tags: ["devsecops", "containers", "distroless", "docker", "kubernetes", "appsec"]
categories: ["Security Engineering"]
description: "Trying to build an Nginx container FROM scratch for a strict government security spike, why chasing libraries and utilities backfired, and where distroless images actually fit."
cover:
  image: "images/posts/from-scratch-from-hell/distroless.jpeg"
  alt: "Minimalist dark slate container box with a warm amber outline beside a wrench icon"
  relative: false
---

When you work in a strict government security environment, "reduce the attack surface" isn't just a slide deck buzzword—it's part of daily life. Every extra binary, shell, or package manager in a production container is another thing an auditor asks about and another thing an attacker can poke at if they ever get code execution.

So when a project manager dropped a spike into our sprint backlog to research and build a `FROM scratch` container POC for our next release, I jumped in with good intentions. How hard could it be to get something super lean running?

Spoiler: trying to run **Nginx** `FROM scratch`—while also needing Python bits and basic utilities—was one of the most frustrating builds I've ever touched.

## The `FROM scratch` Nginx Whack-a-Mole

In Docker, `FROM scratch` doesn't give you a tiny Linux distro. It gives you **nothing**. Literally an empty filesystem. No `libc`, no `/etc/passwd`, no CA certificates, no shell, no `ls`, no `curl`, no package manager.

That's fine if you're shipping a self-contained static binary (like a static Go or Rust binary compiled with `CGO_ENABLED=0`). Nginx is not that. Nginx is a C program dynamically linked against shared libraries, expecting a real Linux filesystem layout, config directories, log/temp paths, and user/group plumbing.

My sprint POC quickly turned into a game of dependency whack-a-mole:

1. **Missing shared libraries (`ldd` pain):** Copy the `nginx` binary over, run the container, and watch it immediately complain about missing `.so` libraries (`libc`, `libpcre`/`libpcre2`, OpenSSL, `zlib`, and friends). Copy those over, only to hit the next transitively linked library.
2. **Filesystem & runtime assumptions:** Nginx wants directories and paths to exist before it starts cleanly—config files, PID/temp/cache paths, MIME types, `/etc/passwd` or `/etc/group` entries if you're running non-root, and CA certs if anything talks over TLS.
3. **Bolting on Python and basic utilities:** Once you start pulling in Python or basic CLI tools to help run, glue, or inspect things, you're no longer building a pure static micro-image. You're manually hand-assembling OS components.

By the time I had copied in enough shared libraries, config files, Python bits, and basic utilities just to get Nginx serving traffic without falling over, the irony was hard to miss: **I had spent hours rebuilding something that basically looked like a DIY slim OS image—except harder to maintain and patch.** Eventually, I called time on the POC rather than shipping a fragile Frankenstein image into a strict environment.

## Enter Distroless: Minimalism Without Rebuilding an OS from Zero

That experience is exactly why **distroless** images exist.

A distroless image (popularised by Google's distroless project and joined by ecosystems like Chainguard/Wolfi and Ubuntu Chiseled) keeps **only your application and the minimal runtime dependencies it actually needs**—stripping out shells (`/bin/sh`, `/bin/bash`), package managers (`apt`, `apk`, `dpkg`), and general CLI utilities.

### Would distroless have solved my problem?

Partially—and it would have saved me a ton of plumbing pain, with a couple of caveats:

- **It gives you the boring basics out of the box:** Instead of starting from a blank void like `scratch`, distroless base/runtime images typically include essentials like `glibc` (when needed), CA root certificates, timezone data, and a non-root user entry—the exact things people forget or struggle to wire up manually.
- **It still doesn't magically make "Nginx + Python + shell tools" minimal:** If you cram Python and extra utilities into a runtime container, you're still carrying extra surface area. The cleaner pattern is **multi-stage builds** (build/stage artifacts in a fuller build image, copy only what's needed into the minimal runtime image) and keeping troubleshooting tools out of the production image—using **ephemeral debug containers** (`kubectl debug`) in Kubernetes when you actually need a shell to inspect a pod.

### What they look like and how they perform

In a `Dockerfile`, a multi-stage distroless build looks much cleaner than hand-copying half of `/lib`:

```dockerfile
# Stage 1: build or prepare artifacts
FROM debian:12-slim AS builder
WORKDIR /app
# ... build binary or prepare static web/config assets ...

# Stage 2: lean runtime (no shell, no package manager)
FROM gcr.io/distroless/base-debian12:nonroot
COPY --from=builder /app/service /app/service
USER nonroot:nonroot
ENTRYPOINT ["/app/service"]

```

In terms of performance and footprint:

- **Image size & pull times:** Because there's no package manager or shell tooling, distroless images are dramatically smaller than full OS images—often tens of megabytes (or a few megabytes for static variants) rather than hundreds of megabytes. Smaller images pull faster in CI/CD and autoscaling.
- **Runtime speed:** Once the container is running, execution speed is essentially native Linux performance (there's no emulation layer). Using a `glibc`-based distroless image also avoids `musl` compatibility surprises for binaries built against standard Linux `glibc`.
- **Security & patch cadence:** Fewer installed packages means a smaller CVE footprint and no in-container shell or `apt`/`apk` for an attacker to use if RCE happens. The catch: you cannot `docker exec` into a shell or run `apt-get upgrade` inside a running container—when a base CVE drops, you rebuild and redeploy.

## Quick Comparison: `scratch` vs. Distroless vs. Alpine vs. Full OS

| Image Type | What's Inside | Attack Surface & CVEs | Debugging & Compatibility | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **`FROM scratch`** | Nothing at all (empty layer) | Tiny (only what you copy in) | Hardest to assemble/debug; only for static binaries | Pure static binaries (Go, Rust) with full control |
| **Distroless** | App + minimal runtime libs/certs/user; no shell or pkg mgr | Very low; no shell/package manager in prod | No interactive shell in image; use logs/metrics or `kubectl debug` | Production microservices & runtimes where you want minimal surface |
| **Alpine** | Minimal Linux (`musl` + BusyBox), has `/bin/sh` and `apk` | Low-to-moderate; small size, still has shell & tools | Fast & small, but `musl` can hit edge cases with `glibc`/DNS/Python wheels | Small services where a shell helps and `musl` is tested |
| **Full OS (Ubuntu / Debian)** | Full distro userland, shell, package manager, many libs | Highest; lots of packages & potential CVEs | Easiest to `exec` into and troubleshoot; broad compatibility | Legacy apps, complex OS dependencies, or heavy admin tooling |

## The Takeaway From My Failed Spike

Going `FROM scratch` is a rite of passage, and in a strict government security setting, the impulse to strip everything down is completely right. The trap is forcing `scratch` to do jobs it wasn't built for until you reinvent a half-baked OS by hand.

Start with the least you actually need: `scratch` for true static binaries, **distroless** when you want a clean minimal runtime without a shell or package manager, and a slim or standard distro only when compatibility or legacy dependencies genuinely demand it.