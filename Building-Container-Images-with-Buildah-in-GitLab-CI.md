This page contains how to configure Buildhah to build and push the container images automatically in GitLab CI.

[Buildah](https://github.com/containers/buildah) is a tool that facilitates building [Open Container Initiative (OCI)](https://www.opencontainers.org/) Container images.

Buildah is designed to run in **Userspace**, also known as **Rootless mode** and does not require a root-privileged daemon like traditional Docker daemon. This is one of its primary advantages, especially in secured and automated CI environments.

## Installation

For testing locally, you can install Buildah on Linux systems.

For example, on Fedora Linux,

```sh
sudo dnf -y install buildah
```

More detials on installation: [https://github.com/containers/buildah/blob/main/install.md](https://github.com/containers/buildah/blob/main/install.md)

## General Usage

You can build the container images locally using Buildah.

For example, go to your project and run the following `buildah build` command.

```sh
$ cd ~/gitlab/podinfo-sample
$ buildah build -f Dockerfile -t <image-name> .
```

## Configuring Buildah in GitLab CI

### Simple Usage in GitLab CI

Add a GitLab CI environment variable in the Project Settings > CI/CD > Variables to store the Docker registry host name.

For Example,
 - Key: `REGISTRY_HOST`
 - Value: `harbor-dev-repo.example.io`

Add a GitLab CI environment variable in the Project Settings > CI/CD > Variables to store the Docker registry server credentials.

For Example,
 - Key: `DOCKER_CFG`
 - Value: `{"auths": {"harbor-dev-repo.example.io": {"auth": "emF3emF3OiRhZktyPTplcEgzWjYpcw=="}}}`

Configure a GitLab CI job to build and push the Container images using Buildah.

```yaml
#
# GitLab CI Configuration
#
stages:
  - build

build-image-dev:
  stage: build
  image: quay.io/buildah/stable
  variables:
    STORAGE_DRIVER: vfs
    BUILDAH_FORMAT: docker
    IMAGE_REPO: "${REGISTRY_HOST}/library/${CI_PROJECT_NAME}"
    TARGET_IMAGE_TAG: "dev-test" 
  script:
    - echo ${DOCKER_CFG} > /home/build/config.json
    - export REGISTRY_AUTH_FILE=/home/build/config.json
    - echo "Building Docker container image [ $IMAGE_REPO:$TARGET_IMAGE_TAG ]..."
    - >-
      buildah build
      --file ${CI_PROJECT_DIR}/Dockerfile
      --layers
      --cache-to ${IMAGE_REPO}/cache
      --cache-from ${IMAGE_REPO}/cache
      --tls-verify=false
      --tag ${IMAGE_REPO}:${TARGET_IMAGE_TAG} .
    - buildah push --tls-verify=false ${IMAGE_REPO}:${TARGET_IMAGE_TAG}
    - buildah rmi -f ${IMAGE_REPO}:${TARGET_IMAGE_TAG}
```

### Add Support for Build Template for Dynamic Configuration

For Example,

```yaml
#
# GitLab CI Configuration
#

#
# Define the CI stages here.
#
stages:
  - build

# Define global variables here.
variables:
  IMAGE_REPO: "${REGISTRY_HOST}/library/${CI_PROJECT_NAME}"

###################################################################################
#                                                                                 #
# GitLab CI Templates                                                             #
#                                                                                 #
###################################################################################

# Template ---> template_build
# to build and push the Docker container images to the Container Registry server.
.template_build: &template_build
  stage: build
  image: quay.io/buildah/stable
  variables:
    STORAGE_DRIVER: vfs
    BUILDAH_FORMAT: docker
    TARGET_IMAGE_TAG: ""
  script:
    - echo ${DOCKER_CFG} > /home/build/config.json
    - export REGISTRY_AUTH_FILE=/home/build/config.json
    - echo "Building Docker container image [ $IMAGE_REPO:$TARGET_IMAGE_TAG ]..."
    - >-
      buildah build
      --file ${CI_PROJECT_DIR}/Dockerfile
      --layers
      --cache-to ${IMAGE_REPO}/cache
      --cache-from ${IMAGE_REPO}/cache
      --tls-verify=false
      --tag ${IMAGE_REPO}:${TARGET_IMAGE_TAG} .
    - buildah push --tls-verify=false ${IMAGE_REPO}:${TARGET_IMAGE_TAG}
    - buildah rmi -f ${IMAGE_REPO}:${TARGET_IMAGE_TAG}

##########################################################################################
#                                                                                        #
# GitLab CI Jobs                                                                         #
#                                                                                        #
##########################################################################################

#
# Build CI Job ---> build-image-dev
# to build the Docker container image with the Git branch name as image tag name in only 'develop' branch.
#
build-image-dev:
  <<: *template_build
  variables:
    TARGET_IMAGE_TAG: "${CI_COMMIT_REF_SLUG}"
  only:
    refs:
      - develop

#
# Build CI Job ---> build-image-main
# to build the Docker container image with latest image tag name in only 'main' branch.
#
build-image-main:
  <<: *template_build
  variables:
    TARGET_IMAGE_TAG: "latest"
  only:
    refs:
      - main
```
