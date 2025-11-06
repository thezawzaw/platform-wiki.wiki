Documentation on Useful, Miscellaneous Tips & Tricks.

## Enable or Disable IPv4 Packet Forwarding

```sh  
$ sysctl -w net.ipv4.ip_forward=1
```

(Or)

Add the following setting to the /etc/sysctl.conf file:
```
net.ipv4.ip_forward = 1
```
  
To apply the changes:
```sh
$ sudo sysctl -p /etc/sysctl.conf
```

## Create a Docker Registry Secret with kubectl

```sh
$ kubectl create secret docker-registry secret-harbor-io \
  --namespace argocd \                 
  --docker-server=harbor-dev-repo.example.io \ 
  --docker-username=<username> \          
  --docker-password=<your-password> \
  --dry-run=client -o yaml
```

## Disable TLS Verification for Insecured Container Registry in K3s

Create a YAML file in `/etc/rancher/k3s/registries.yaml` and add the following mirrors and configs.

```yaml
mirrors:
  "harbor-dev-repo.ops.io":
    endpoint:
      - "https://harbor-dev-repo.ops.io"
configs:
  "harbor-dev-repo.ops.io":
    tls:
      insecure_skip_verify: true
```

## Disable TLS Verification for Insecured Container Registry in the Argo CD Image Updater

Edite the ConfigMap **argocd-image-updater-config** file in the **argocd** namespace.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-image-updater-config
  namespace: argocd
data:
 kube.events: 'false'
 log.level: info
 registries.conf: |
   registries:
     - name: insecure-registry
       api_url: https://harbor-dev-repo.example.io
       credentials: pullsecret:argocd/secret-registry-harbor
       defaultns: library
       insecure: true
```
