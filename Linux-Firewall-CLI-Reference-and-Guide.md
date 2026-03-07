## Using the `firewall-cmd` CLI on RedHat-based systems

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

***

## Using the `ufw` CLI on Debian-based systems

Enable and Disable:
```sh
$ sudo ufw disable
$ sudo ufw enable
```

Using IPv6:
```sh
$ File Path: /etc/default/ufw
$ Configuration: IPV6=yes
```

Set Up Defaults:
```sh
$ sudo ufw default allow incoming
$ sudo ufw default allow outgoing
```

Allow Incoming Connections:
```sh
$ sudo ufw allow ssh
$ sudo ufw allow 2222/tcp
```

Examples:
```sh
$ sudo ufw allow www
$ sudo ufw allow 80/tcp
$ sudo ufw allow ftp 
$ sudo ufw allow 21/tcp
```
For UDP:
```sh
$ sudo ufw allow 21/udp
$ sudo ufw allow 80/udp

Allow Incoming Connections with Specific IP Address:

Examples:
```sh
$ sudo ufw allow from 10.1.1.231 to any port 443 proto tcp
$ sudo ufw allow from 10.1.1.0/8 to any port 53 proto udp
```

Port Ranges:
```sg
$ sudo ufw allow 1000:2000/tcp
$ sudo ufw allow from 192.168.255.255
```

Check Firewall Status:
```
$ sudo ufw status
```

Check Firewall Rules Status:
```
$ sudo ufw status numbered
```
