Untuk DNS server saya menggunakan bind9

## Installasi

`apt-get install bind9`

Tambahkan forwarder, supaya bind9 bisa query ke dns ISP

Edit `/etc/bind/named.conf.options`, tambahkan

```
forwarder {
    8.8.8.8; //Google public dns
    8.8.4.4;
}
```

Setting local dns resolver, edit `/etc/resolv.conf` menjadi

```
nameserver 127.0.0.1
```

## Membuat zone

Zone adalah semacam domain gitu lah, misalnya kita mau membuat zone "gilankpam.budi"

Edit `/etc/bind/named.conf.local`, tambahkan

```
zone "gilankpam.budi" {
    type master;
    file "/etc/bind/db.gilankpam.budi";
};
```

Buat file `/etc/bind/db.gilankpam.budi`

```
$TTL	86400
@	IN	SOA	gilankpam.budi. root.gilankpam.budi. (
			      1		; Serial
			 604800		; Refresh
			  86400		; Retry
			2419200		; Expire
			  86400 )	; Negative Cache TTL
;
@	IN	NS	localhost.
@	IN	A	192.168.10.10

```

Reload bind9 `/etc/init.d/bind9 reload`

Coba ping gilankpam.budi, jika gak bisa pasti ada yang salah hehe