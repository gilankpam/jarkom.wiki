Install dhcp server debian

`sudo apt-get install ics-dhcp-server`

Configurasi DHCP

contoh network 192.168.1.0/24 IP yang akan didistribusikan antara 192.168.10.10 - 192.168.10.20

Tambahkan pada `/etc/dhcp/dhcp.conf`

```
subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.10 192.168.10.20;
    option domain-name-servers 192.168.10.1; #DNS server untuk client
    option routers 192.168.10.1; #Default gateway untuk client
    option broadcast-address 192.168.10.255;
    default-lease-time 600;
    max-lease-time 7200;
}

```
