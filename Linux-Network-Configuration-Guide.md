## Configure a Static IP address and DNS using `nmcli`

Modify the connection to use a manual IPv4 method:
```sh
$ nmcli con mod <eth0> ipv4.method manual
```

Set the IP address and subnet mask:
```sh
$ nmcli con mod <eth0> ipv4.addresses 192.168.1.100/24
```

Set the Gateway:
```sh
$ nmcli con mod <eth0> ipv4.gateway 192.168.1.1
```

Set the DNS server IP addresses:
```sh
$ nmcli con mod <eth0> ipv4.dns "8.8.8.8,8.8.4.4"
```

Reload or restart the Network Manager service:
```sh
$ sudo systemctl reload NetworkManager
```
(or)
```sh
$ sudo systemctl restart NetworkManager
```

---

## Check the current DNS IP addresses of a Linux system

Using the resolvectl command:
```sh
$ resolvectl status
```

(or) Using the nmcli command:
```sh
$ nmcli device show <eth0> | grep IP4.DNS
```

(or) Checking the /etc/resolv.conf file with cat
```sh
$ cat /etc/resolv.conf
```
