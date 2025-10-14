This page describes how to setup Cert-manager and generate TLS/SSL certificates automatically using Cert-manager on Kubernetes.

## Prerequisites

 - Kubernetes
 - Helm Package Manager Tool

## Installation

Add the Cert-manager Helm repository:

```sh
$ helm repo add cert-manager https://charts.jetstack.io
```

Install the Cert-manager Helm chart:

```sh
$ helm install \
  cert-manager cert-manager/cert-manager \
  --set crds.enabled=true
  --create-namespace --namespace cert-manager
```

## Automate Generating Selfsigned TLS/SSL Certs

Create a YAML manifest file named `selfsigned-clusterissuer.yaml` to install Cert-manager clusterissuer on the Kubernetes cluster.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-clusterissuer
spec:
  selfSigned: {}
```

Then, install it with the `kubectl` command-line tool.

```sh
$ kubectl apply -f selfsigned-clusterissuer.yaml
```

Then, use this cert-manager `selfsigned-clusterissuer` in your Ingress annotations to generate TLS/SSL secret automatically.

For example,

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: podinfo-dev
  namespace: dev
  annotations:
    # Required:
    # Use cert-manager clusterissuer you created previously.
    cert-manager.io/cluster-issuer: selfsigned-clusterissuer
    # Optional:
    # This is optional annotations to set common name and org name.
    cert-manager.io/common-name: podinfo-dev.example.io
    cert-manager.io/subject-organizations: "Org or Company Name"
spec:
  ingressClassName: nginx
  rules:
    - host: podinfo-dev.example.io
      http:
        paths:
          - path: /
            pathType: ImplementationSpecific
            backend:
              service:
                name: podinfo-dev
                port:
                  name: http
  tls:
    - hosts:
        - podinfo-dev.example.io
      # Just need to set the secret name
      # and then, cert-manager will automatically generate and manage this TLS secret.
      secretName: tls-secret-selfsigned-podinfo-io
```

Install this Ingress manifest with `kubectl` command-line tool. Then, Cert-manager will create the TLS secret you set automatically.

```sh
$ kubectl apply -f ingress-podinfo-dev.yaml
```

```sh
Successfully created Certificate "tls-secret-selfsigned-podinfo-io"
```

Certificate Information:
```
Common Name (CN): podinfo-dev.example.io
Issuer: podinfo-dev.example.io
Serial Number: 1f8d3d5523c1ff08ccb07435af1761d2
Not before: 2025-09-22T09:21:55+08:00
Expires: In 89d (2025-12-21T09:21:55+08:00)
```

## How it Works

You just need to set the TLS secret name in Ingress and set your Cert-manager clusterissuer.

Then, Cert-manager will automatically generate and manage the TLS `tls-secret-selfsigned-podinfo-io` secret. And before expires, Cert-manager will renew the certificate automatically.
