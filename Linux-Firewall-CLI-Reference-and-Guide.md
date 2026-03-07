## Using the firewall-cmd on RedHat-based systems

List or check all active rules:
```sh
$ sudo firewall-cmd --zone=public --list-all
```

List or check only allowed TCP and UDP ports:
```
$ sudo firewall-cmd --zone=public --list-ports
```

Allow a service permanently:
```sh
$ sudo firewall-cmd --zone=public --add-service=http --permanent
$ sudo firewall-cmd --reload
```

Allow a TCP or UDP port permanently:
```sh
$ sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
$ sudo firewall-cmd --zone=public --add-port=51820/udp --permanent
$ sudo firewall-cmd --reload
```

Allow a range of TCP or UDP ports permanently:
```sh
$ sudo firewall-cmd --zone=public --add-port=4990-4999/tcp --permanent
$ sudo firewall-cmd --reload
```

Add the subnets to firewalld's trusted zone:
```sh
sudo firewall-cmd --permanent --zone=trusted --add-source=10.42.0.0/16
sudo firewall-cmd --permanent --zone=trusted --add-source=10.43.0.0/16
```
