This page describes how to use Trivy to scan and find vulnerability of the container image, and how to fix them.

[Trivy](https://trivy.dev) is all-in-one security scanner to find vulnerabilities (CVE) & misconfigurations across code repositories, binary artifacts, container images, Kubernetes clusters, and more. We can use Trivy to scan and find vulnerabilities of the container image.

## Installation

**Using the Docker container image:**

```sh
docker pull aquasec/trivy
docker run aquasec/trivy image {your-image-name}:{tag}
```

(OR)

**On the Debian-based Linux Systems:**
```sh
sudo apt-get install wget gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update
sudo apt-get install trivy
```

**On the RedHat-based Linux Systems:**
```sh
cat << EOF | sudo tee -a /etc/yum.repos.d/trivy.repo
[trivy]
name=Trivy repository
baseurl=https://aquasecurity.github.io/trivy-repo/rpm/releases/\$basearch/
gpgcheck=1
enabled=1
gpgkey=https://aquasecurity.github.io/trivy-repo/rpm/public.key
EOF
```

```sh
sudo dnf -y update
sudo dnf -y install trivy
```

More details on installation on the Trivy official website: [https://trivy.dev/latest/getting-started/installation](https://trivy.dev/latest/getting-started/installation)

## General Usage

**Scan an image locally with specific image source:**

```sh
trivy image --image-src {image-source} {image-name}:{tag}
```

For example, _Docker_
```sh
trivy image --image-src docker podinfo-sample:latest
```

For example, _Podman_
```sh
trivy image --image-src podman localhost/podinfo-sample:latest
```

Example Logs

```table
2025-10-17T16:38:42+08:00       INFO    [vuln] Vulnerability scanning is enabled                                                                                                                                    
2025-10-17T16:38:42+08:00       INFO    [secret] Secret scanning is enabled                                                                                                                                         
2025-10-17T16:38:42+08:00       INFO    [secret] If your scanning is slow, please try '--scanners vuln' to disable secret scanning                                                                                  
2025-10-17T16:38:42+08:00       INFO    [secret] Please see also https://trivy.dev/dev/docs/scanner/secret#recommendation for faster secret detection                                                               
2025-10-17T16:38:42+08:00       INFO    Detected OS     family="debian" version="13.1"                                                                                                                              
2025-10-17T16:38:42+08:00       INFO    [debian] Detecting vulnerabilities...   os_version="13" pkg_num=87                                                                                                          
2025-10-17T16:38:42+08:00       INFO    Number of language-specific files       num=1                                                                                                                               
2025-10-17T16:38:42+08:00       INFO    [python-pkg] Detecting vulnerabilities...                                                                                                                                   
2025-10-17T16:38:42+08:00       WARN    Using severities from other vendors for some vulnerabilities. Read https://trivy.dev/dev/docs/scanner/vulnerability#severity-selection for details.                         
2025-10-17T16:38:42+08:00       INFO    Table result includes only package filenames. Use '--format json' option to get the full path to the package file.                                                          
                                                                                                                                                                                                                    
Report Summary                                                                                                                                                                                                      

Python (python-pkg)

Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 1, HIGH: 0, CRITICAL: 0)

┌────────────────┬───────────────┬──────────┬──────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────┐
│    Library     │ Vulnerability │ Severity │  Status  │ Installed Version │ Fixed Version │                        Title                        │
├────────────────┼───────────────┼──────────┼──────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────┤
│ pip (METADATA) │ CVE-2025-8869 │ MEDIUM   │ affected │ 25.2              │               │ pip: pip missing checks on symbolic link extraction │
│                │               │          │          │                   │               │ https://avd.aquasec.com/nvd/cve-2025-8869           │
└────────────────┴───────────────┴──────────┴──────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────┘
```

**Scan an image from the remote Container registry:**

```sh
$ trivy image --image-src remote --format table docker.io/alpine:stable
```

**Scan an image from the insecured remote Container registry:**

```sh
$ trivy image --image-src remote --insecure --format table {REGISTRY_HOST}/alpine:stable
```

**If you want to output with the JSON format:**

```sh
$ trivy image --image-src remote --insecure --format json {REGISTRY_HOST}/alpine:stable
```

## Using Trivy in GitLab CI

Configure a GitLab CI job to scan and find vulnerabilities of the Container image automaticlaly.

```yaml
#
# GitLab CI Configuration
#

#
# Define the CI stages here.
#
stages:
  - build
  - scan

# Define global variables here.
variables:
  IMAGE_REPO: "${REGISTRY_HOST}/library/${CI_PROJECT_NAME}"

#
# Place holder
# Configure the "image build CI job" configuration here.
#

# Template ---> template_trivy_scan
# to scan and find vulnerabilities of the Docker container images.
.template_trivy_scan: &template_trivy_scan
  stage: scan
  image:
    name: docker.io/aquasec/trivy:0.67.2
    entrypoint: [""]
  variables:
    TRIVY_SEVERITY: "HIGH,CRITICAL"
    TRIVY_EXIT_CODE: "1"
    TRIVY_CACHE_DIR: "${CI_PROJECT_DIR}/.trivycache/"
    TARGET_IMAGE_TAG: ""
  script:
    - echo "Scanning Docker container image [ $IMAGE_REPO:$TARGET_IMAGE_TAG ]..."
    - trivy image --image-src remote --insecure ${IMAGE_REPO}:${TARGET_IMAGE_TAG}
  cache:
    paths:
      - "${CI_PROJECT_DIR}/.trivycache/"

#
# Scan CI Job ---> trivy-scan-dev
# to scan and find vulnerabilities of the container image in only 'develop' branch.
#
trivy-scan-dev:
  <<: *template_trivy_scan
  variables:
    TARGET_IMAGE_TAG: "${CI_COMMIT_REF_SLUG}"
  only:
    refs:
      - develop

#
# Scan CI Job ---> trivy-scan-main
# to scan and find vulnerabilities of the container image in only 'main' branch.
#
trivy-scan-main:
  <<: *template_trivy_scan
  variables:
    TARGET_IMAGE_TAG: "latest"
  only:
    refs:
      - main
```
