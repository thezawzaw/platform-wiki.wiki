![gitops-argocd-featured-image](https://raw.githubusercontent.com/thezawzaw/kubernetes-gitops-guide/refs/heads/main/docs/images/img_k8s_gitops_cicd_drawio.png)

This page describes how to set up and configure Argo CD Image Updater for checking and updating the Container images of the Argo CD-managed applications.

The Argo CD Image Updater is a tool that is automatically checking and updating new versions of the Container images of the applications that are deployed and managed by Argo CD.

Documentation: [https://argocd-image-updater.readthedocs.io/en/stable/](https://argocd-image-updater.readthedocs.io/en/stable/)

## Example Use Case

 - When a developer pushes the changes into the Git repository of the application source code, CI builds and pushes the container image to the container registry server.
 - Then, you need to restart the Kubernetes pod or update the image tag manually. That's why we need to use Argo CD Image Updater to check and update automatically the container image of the application.

## Installation

I will use the official Helm Chart of the Argo CD Image Updater to install it on Kubernetes.

Argo CD Image Updater Helm Chart: [https://artifacthub.io/packages/helm/argo/argocd-image-updater](https://artifacthub.io/packages/helm/argo/argocd-image-updater)

Add the Helm repository:

```sh
$ helm repo add argo https://argoproj.github.io/argo-helm
```

Install the Helm Chart:
```sh
helm install argocd-image-updater argo/argocd-image-updater --namespace argocd
```

## Configuring Argo CD Image Updater for an Argo CD Application

The Argo CD Image Updater now supported the most of the container registries.

 - Docker Hub (docker.io)
 - Docker Registry v2 reference implementation (on-premise)
 - Red Hat Quay (quay.io and on-premise)
 - JFrog Artifactory (jfrog.io and on-premise)
 - GitHub Container Registry (ghcr.io)
 - GitHub Packages Registry (docker.pkg.github.com)
 - GitLab Container Registry (registry.gitlab.com)
 - Google Container Registry (gcr.io)
 - Azure Container Registry (azurecr.io)

Please, see more details on container registries: [https://argocd-image-updater.readthedocs.io/en/stable/configuration/registries/](https://argocd-image-updater.readthedocs.io/en/stable/configuration/registries/).

Before you configure Argo CD Image Updater in your Argo CD application, make sure you configure the secrets for your container registry.

You will need to configure the container image pull secret and install first in the `argocd` namespace.

_For Example,_

```
apiVersion: v1
kind: Secret
metadata:
  name: secret-registry-harbor
  namespace: argocd
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: ewoJImF1dGhzIjogewoJCSJoYXJib3ItZGV2LXJlcG8ub3BzLm...
```

Then, configure the container registry in the `values.yaml` file of the Argo CD Image Updater. *(Make sure you configure your credentials if you are using the private container registry.)*

 - Download the original `values.yaml` file: https://github.com/argoproj/argo-helm/blob/main/charts/argocd-image-updater/values.yaml

 - Then, configure the container registry credentials in the `values.yaml` in the `registries` section. For example, for Harbor conainer registry. *(Replace with your actual image pull secret name in `credentials: pullsecret:<namespace>/<image-pull-secret-name>`).*

   ```yaml
   # -- Argo CD Image Updater registries list configuration. More information [here](https://argocd-image-updater.readthedocs.io/en/stable/configuration/registries/).
   registries:
     - name: harbor-registry
       prefix: harbor-dev-repo.ops.io
       api_url: https://harbor-dev-repo.example.io
       credentials: pullsecret:argocd/secret-registry-harbor # Make sure you replace with your actual credentials.
       defaultns: library
       insecure: true
   ```

 - Then, upgrade the Argo CD Image Updater Helm Chart.

   ```sh
   $ helm upgrade argocd-image-updater argo/argocd-image-updater --values ./values.yaml --namespace argocd
   ```

The Argo CD Image Updater now supports two _**write-back**_ methods:

 - `argocd`: The _argocd_ write-back method directly modifies the Argo CD application using Kubernetes API.

 - `git`: The _git_ write-back method creates a Git commit in the GitOps repository that stores the information about the container image to update to. By default, the Argo CD Image Updater will store a file named `.argocd-source-<appName>.yaml` in the path used by the Argo CD application. For example, `helm/podinfo-app/.argocd-source-podinfo-app-dev.yaml`. Then, Argo CD will pick up parameters in this file, when rendering manifests for the Argo CD application.

In this guide, I will use the `git` write-back method to follow the GitOps approach, instead of modifiying the Argo CD application directly.

Usage is simple, you just need to use Annotations in your Argo CD application.

_For Example:_ `argocd/apps/templates/podinfo-app.yaml`.

_Sample GitOps Repository:_ [https://github.com/thezawzaw/kubernetes-gitops-guide](https://github.com/thezawzaw/kubernetes-gitops-guide)

```sh
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: podinfo-app-dev
  labels:
    app: podinfo-app
    env: dev
  annotations:
    # Set the image tag that you want to update.
    # (e.g., develop, latest)
    argocd-image-updater.argoproj.io/image-list: myapp=harbor-dev-repo.ops.io/library/podinfo-sample:develop

    # Set the image update strategy for alias "myapp."
    argocd-image-updater.argoproj.io/myapp.update-strategy: digest

    # Set the image tag Helm parameter that's defined in your Helm chart values file.
    argocd-image-updater.argoproj.io/myapp.helm.image-tag: image.tag

    # Set the write-back method. It can be 'argocd' or 'git'.
    argocd-image-updater.argoproj.io/write-back-method: git:repocreds
...
```

 - `argocd-image-updater.argoproj.io/image-list`: Set the image tag that you want to update. For example, `develop`, `latest`.

 - `argocd-image-updater.argoproj.io/myapp.update-strategy`: Set the image update strategy for alias "myapp." The Argo CD Image Updater now supported `semver`, `latest/newest-build`, `digest`, and `name/alphabetical`.
   
   > In this guide, I will use `digest` image update strategy because I used same image tag `develop` for the Dev environment. If you want o use another strategy, please see [https://argocd-image-updater.readthedocs.io/en/stable/basics/update-strategies/](https://argocd-image-updater.readthedocs.io/en/stable/basics/update-strategies/)

 - `argocd-image-updater.argoproj.io/myapp.helm.image-tag`: Set the image tag Helm parameter that's defined in your Helm chart values file. For example, `image.tag`.

 - `argocd-image-updater.argoproj.io/write-back-method`: Set the write-back method. It can be 'argocd' or 'git'. I've already mentioned about that and please see in the above section.
   
   > To access the GitOps repository, if you've already added the SSH private key on the Argo CD UI's repository settings, you can this SSH private key. By default, the Argo CD Image Updater re-uses these credentials. So, you just need to set `git:repocreds` to authenticate to the Git repository.
   > If you want to configure specific Git credentials, please see [https://argocd-image-updater.readthedocs.io/en/stable/basics/update-methods/#specifying-git-credentials](https://argocd-image-updater.readthedocs.io/en/stable/basics/update-methods/#specifying-git-credentials).
