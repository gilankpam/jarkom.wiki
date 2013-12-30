Install NTP pada debian

`sudo apt-get install ntp`

***

### Setting ntp sebagai server

Edit konfigurasi /etc/ntp.conf
Tambahkan baris dibawah

```
server 127.127.1.0
fudge 127.127.1.0 stratum 10
restrict 192.168.10.0 mask 255.255.255.0
```

192.168.10.0 adalah network yang memakai service ntp server.

Restart ntp

### Sebagai Client

***

Tambahkan baris dibawah pada /etc/ntp.conf


```
server 0.id.pool.ntp.org iburst
server 1.id.pool.ntp.org iburst
server 2.id.pool.ntp.org iburst
server 3.id.pool.ntp.org iburst
```

Restart ntp

### Perintah pendukung

***

**ntpq - Standard NTP query**

```
ntpq -p
```

**Melihat daftar peer / server ntp.**

```
ntpdc -p
```

**Ntpdate**

```
apt-get install ntpdate
```

Berfungsi untuk mengupdate waktu sesuai waktu server (tidak berjalan sebagai service).

Contoh penggunaan

```
sudo ntpdate id.pool.ntp.org
```

Berjalan lewat protokol ntp, jadi jika ntp service sedang berjalan akan terjadi konflik.