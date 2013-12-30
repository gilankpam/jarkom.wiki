Secara default ssh sudah terinstall di debian, jika belum install dengan perintah

`apt-get install openssh-server`

Cara login ssh kalau dilinux 

`ssh user@host -p [port]`

## Meningkatkan keamanan SSH server

File konfigurasi : `/etc/ssh/sshd_config`

### Disable root login 

`PermitRootLogin no`

### Ganti port default

`Port 8942`

### Dengan public key

copy isi file `~/.ssh/id_dsa.pub` pada komputer lokal

paste pada `~/.ssh/authorized_keys` pada komputer server

Sekarang login gak perlu password

### Hanya untuk user tertentu saja

`AllowUsers user1 user2 user3`