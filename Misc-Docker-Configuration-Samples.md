### Docker Daemon Configuration

To configure and set up the default Docker network and insecure registries, create a JSON configuration file under `/etc/docker/`.

For example,

Path: ```/etc/docker/daemon.json```
```sh
  {
    "bip": "172.30.x.x/16",
    "default-address-pools": [
        {"base":"172.32.x.x/16","size":24}
    ],
    "insecure-registries": [
        "container-registry.example.com"
    ]
  }
```
