# Using Trivy to Scan Container Images and Fix Vulnerabilities

This document explains how to use [Trivy](https://trivy.dev/) to scan Docker/container images for vulnerabilities and how to fix the findings safely.

Trivy is a vulnerability scanner. It detects issues in container images, OS packages, language dependencies, secrets, licenses, and misconfigurations. It does not automatically fix vulnerabilities; the usual workflow is to scan, update the affected image or package, rebuild, and scan again.

## Table of Contents

- [Install Trivy](#install-trivy)
- [Basic Image Scanning](#basic-image-scanning)
- [Useful Trivy Commands](#useful-trivy-commands)
- [Understanding Scan Results](#understanding-scan-results)
- [How to Fix Vulnerabilities](#how-to-fix-vulnerabilities)
- [Handling Unfixed Vulnerabilities](#handling-unfixed-vulnerabilities)
- [Ignoring Accepted Risks](#ignoring-accepted-risks)
- [CI/CD Example](#cicd-example)
- [Recommended Workflow](#recommended-workflow)

## Install Trivy

### macOS or Linux with Homebrew

```bash
brew install trivy
```

### Ubuntu/Debian Using the Official Install Script

```bash
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
```

### Run Trivy as a Docker Container

If you do not want to install Trivy locally, you can run it as a container:

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$HOME/Library/Caches:/root/.cache/" \
  aquasec/trivy image nginx:latest
```

For Linux, you may prefer:

```bash
docker run --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$HOME/.cache:/root/.cache/" \
  aquasec/trivy image nginx:latest
```

## Basic Image Scanning

Scan a public image:

```bash
trivy image nginx:latest
```

Build and scan your own image:

```bash
docker build -t myapp:latest .
trivy image myapp:latest
```

Scan an image from a private registry:

```bash
docker login registry.example.com
trivy image registry.example.com/team/myapp:latest
```

## Useful Trivy Commands

### Scan Only Vulnerabilities

By default, Trivy may scan for vulnerabilities and secrets. To scan only vulnerabilities:

```bash
trivy image --scanners vuln myapp:latest
```

### Scan Only High and Critical Vulnerabilities

```bash
trivy image --severity HIGH,CRITICAL myapp:latest
```

### Show Only Vulnerabilities That Have Fixes

```bash
trivy image --ignore-unfixed myapp:latest
```

### Fail the Command When Vulnerabilities Are Found

This is useful in CI/CD pipelines:

```bash
trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  myapp:latest
```

### Generate a JSON Report

```bash
trivy image \
  --format json \
  --output trivy-report.json \
  myapp:latest
```

### Generate a CycloneDX SBOM Report

```bash
trivy image \
  --format cyclonedx \
  --output result.cdx \
  myapp:latest
```

### Scan for a Specific Platform

Use this when scanning multi-architecture images:

```bash
trivy image --platform linux/amd64 myapp:latest
```

or:

```bash
trivy image --platform linux/arm64 myapp:latest
```

## Understanding Scan Results

A Trivy vulnerability scan usually shows fields like:

```text
Library / Package
Vulnerability ID
Severity
Installed Version
Fixed Version
Title
```

Example:

```text
openssl | CVE-XXXX-YYYY | HIGH | 1.1.1k | 1.1.1w | Example vulnerability title
```

This means:

- The vulnerable package is `openssl`.
- The installed version is `1.1.1k`.
- The vulnerability is fixed in `1.1.1w`.
- The image should be rebuilt with `openssl` version `1.1.1w` or later.

The most important column for remediation is usually `Fixed Version`.

## How to Fix Vulnerabilities

### 1. Update the Base Image

Most container image vulnerabilities come from the base image.

Before:

```dockerfile
FROM ubuntu:20.04
```

After:

```dockerfile
FROM ubuntu:24.04
```

Another example:

```dockerfile
FROM node:20-bookworm
```

After changing the base image, rebuild and rescan:

```bash
docker build --no-cache -t myapp:fixed .
trivy image myapp:fixed
```

### 2. Upgrade OS Packages

For Debian/Ubuntu-based images:

```dockerfile
RUN apt-get update \
  && apt-get upgrade -y \
  && rm -rf /var/lib/apt/lists/*
```

For Alpine-based images:

```dockerfile
RUN apk upgrade --no-cache
```

For RHEL/CentOS/UBI-based images:

```dockerfile
RUN yum update -y && yum clean all
```

For newer RHEL/UBI images that use `dnf`:

```dockerfile
RUN dnf update -y && dnf clean all
```

After upgrading packages, rebuild and test the application because package updates can change runtime behavior.

### 3. Upgrade Application Dependencies

Trivy can also detect vulnerabilities in application dependencies such as Node.js, Python, Java, Go, Ruby, and other package ecosystems.

#### Node.js

```bash
npm audit fix
npm update
```

Then rebuild:

```bash
docker build -t myapp:latest .
trivy image myapp:latest
```

#### Python

Upgrade the vulnerable package:

```bash
pip install --upgrade package-name
```

If using `requirements.txt`, update the version there:

```text
package-name>=fixed.version
```

Then rebuild and rescan.

#### Java / Maven

Check available dependency updates:

```bash
mvn versions:display-dependency-updates
```

Update the vulnerable dependency in `pom.xml`, then rebuild and rescan.

#### Gradle

Update vulnerable dependency versions in `build.gradle` or `build.gradle.kts`, then rebuild and rescan.

#### Go

```bash
go get package-name@latest
go mod tidy
```

Then rebuild the image and scan again.

### 4. Use Smaller or Safer Base Images

Smaller runtime images usually contain fewer packages and therefore fewer vulnerabilities.

Common options:

```dockerfile
FROM alpine:3.20
FROM debian:bookworm-slim
FROM ubuntu:24.04
FROM gcr.io/distroless/base-debian12
```

Distroless images can significantly reduce the attack surface because they contain only the packages needed to run the application.

### 5. Remove Unnecessary Packages

Avoid leaving build tools and debugging utilities in production images unless they are required.

Examples of packages to avoid in runtime images:

- `curl`
- `wget`
- `git`
- compilers
- package manager caches
- test tools
- development dependencies

Use multi-stage builds to keep build dependencies out of the final image.

Example for a Node.js application:

```dockerfile
FROM node:20-bookworm AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-bookworm-slim
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/package*.json ./
RUN npm ci --omit=dev
CMD ["node", "dist/index.js"]
```

### 6. Rebuild Without Cache

Sometimes Docker build cache keeps old vulnerable packages.

Use:

```bash
docker build --no-cache -t myapp:latest .
trivy image myapp:latest
```

## Handling Unfixed Vulnerabilities

Some findings may not have a fixed version. This usually means the OS or package vendor has not released a patch yet.

To hide vulnerabilities that do not currently have fixes:

```bash
trivy image --ignore-unfixed myapp:latest
```

Other options:

- Move to a newer base image.
- Move to a different distribution where a fix is available.
- Remove the affected package if it is not needed.
- Accept the risk temporarily with documentation.
- Add compensating controls if the vulnerable component is not reachable or not exploitable in your environment.

## Ignoring Accepted Risks

Only ignore vulnerabilities after review. Do not use ignores to hide real issues without justification.

Create a `.trivyignore` file:

```text
# Not exploitable in our runtime configuration, reviewed on 2026-05-04
CVE-2024-XXXX

# Accepted temporarily. Revisit before 2026-06-30
CVE-2024-YYYY exp:2026-06-30
```

Run Trivy with the ignore file:

```bash
trivy image --ignorefile .trivyignore myapp:latest
```

To show suppressed results:

```bash
trivy image --ignorefile .trivyignore --show-suppressed myapp:latest
```

## CI/CD Example

Use this command to fail a pipeline when fixable high or critical vulnerabilities are found:

```bash
trivy image \
  --scanners vuln \
  --severity HIGH,CRITICAL \
  --ignore-unfixed \
  --exit-code 1 \
  myapp:latest
```

### GitHub Actions Example

```yaml
name: Container Image Scan

on:
  push:
    branches:
      - main
  pull_request:

jobs:
  trivy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .

      - name: Install Trivy
        run: |
          curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin

      - name: Scan image with Trivy
        run: |
          trivy image \
            --scanners vuln \
            --severity HIGH,CRITICAL \
            --ignore-unfixed \
            --exit-code 1 \
            myapp:${{ github.sha }}
```

## Recommended Workflow

1. Build the image.

   ```bash
   docker build -t myapp:latest .
   ```

2. Run a full scan.

   ```bash
   trivy image myapp:latest
   ```

3. Focus on high and critical vulnerabilities.

   ```bash
   trivy image --severity HIGH,CRITICAL myapp:latest
   ```

4. Check whether fixes are available.

   ```bash
   trivy image --severity HIGH,CRITICAL --ignore-unfixed myapp:latest
   ```

5. Fix by updating the base image, OS packages, or application dependencies.

6. Rebuild without cache.

   ```bash
   docker build --no-cache -t myapp:latest .
   ```

7. Rescan.

   ```bash
   trivy image \
     --scanners vuln \
     --severity HIGH,CRITICAL \
     --ignore-unfixed \
     --exit-code 1 \
     myapp:latest
   ```

8. Commit the Dockerfile and dependency changes.

## Best Practices

- Prefer supported and actively maintained base images.
- Keep base images updated regularly.
- Pin image versions intentionally, but update them frequently.
- Use multi-stage builds.
- Remove package manager caches.
- Do not install unnecessary runtime tools.
- Rebuild images regularly even if application code has not changed.
- Treat `CRITICAL` and `HIGH` vulnerabilities as priority fixes.
- Use `.trivyignore` only with documented risk acceptance.
- Run Trivy in CI/CD before pushing images to production registries.

## References

- [Trivy Container Image Scanning](https://trivy.dev/docs/v0.58/guide/target/container_image/)
- [Trivy Installation](https://trivy.dev/latest/getting-started/installation/)
- [Trivy Vulnerability Scanning](https://trivy.dev/docs/latest/guide/scanner/vulnerability/)
- [Trivy Filtering](https://trivy.dev/docs/dev/docs/configuration/filtering/)
