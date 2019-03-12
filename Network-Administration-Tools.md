Nama : Idad Ganteung (Best Frend). <br>
NIM  : D11161048

# **Network Administration Tools**
1. Ubuntu Server 16.04
2. Intallasi Ubuntu Server 16.04 
<br>
Langkah pertama adalah memasukan DVD installer Ubuntu Server 16.04 kedalam komputer.
Ubah setting bios anda supaya prioritas device boot memilih DVD lebih dulu dibandingkan harddisk.
Apabila anda menggunakan VM, anda bisa menggunakan file iso yang sudah anda unduh tanpa harus menuliskan terlebih dahulu ke DVD.Beberapa sistem virtualisasi memiliki opsi tambahan untuk mengaktifkan file ISO yang sudah anda pilih agar dimount oleh VM.
<br>
<br>
<b>1. Pilihan Installasi </b><br>
<b>2. Pilih Bahasa Untuk Intallasi</b> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Langkah berikutnya adalah pemilihan bahasa untuk instalasi. Kita akan menggunakan Bahasa Inggris untuk tutorial ini.<br>
<b>3. Pilihan Lokasi </b><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Menu selanjutnya adalah pemilihan lokasi. Karena Indonesia tidak ada di daftar utama saya akan memilih <b>Other - Asia - Indonesia </b> <br>
<b>4. Locale</b> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pilihan berikutnya adalah Locale. Saya akan menggunakan locale English (US).<br>
<b>5. Konfigurasi Keyboard</b> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Menu berikutnya meminta kita untuk mengkonfigurasi keyboard. Kita meminta installer Ubuntu untuk tidak mendeteksi Keyboard yang kita gunakan dengan memilih <b>No.</b> Asal keyboard kita pilih <b> English (US).</b>Layout keyboard kita pilih <b>English (US)</b> <br>
<b>6. Deteksi Hardware</b> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Installer ubuntu melakukan deteksi hardware <br>
<b>7. Konfigurasi Hostname</b> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sekarang kita akan mengkonfigurasi hostname untuk server Ubuntu kita. Anda bisa memasukkan nama yang akan anda gunakan untuk server ini.<br>
<b>8. Memasukkan Informasi User</b> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sekarang kita akan memasukkan informasi user pertama di server Ubuntu kita. User pertama ini adalah akan memiliki akses setara root lewat sudo.

User ini bisa melakukan command apapun lewat sudo.
<b>9. Nama Lengkap Pengguna</b> <br>
<b>10. Username</b> <br>
<b>11. Password</b> <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Masukkan username yang akan anda gunakan. Anda bisa menggunakan username admin / administrator atau user lain.<br>
<b>12. Konfirmasi Password</b> <br>
<b>13. Enkripsi Direktori Home</b> <br><b>14. Konfigurasi Timezone</b> <br><b>15. Partisi </b> <br>
Untuk partisi disk kita akan menggunakan seluruh disk yang dibantu oleh installer (guided) dan menggunakan LVM. Pilih <b>Guided – Use entire disk and set up LVM -Pilih disk yang akan dipartisi.-yes-Masukkan space disk yang ingin anda gunakan untuk instalasi ini, saya menggunakan seluruh disk. Anda bisa memilih untuk menggunakan ukuran lebih kecil dari ukuran total disk anda jika dibutuhkan.- Yes </b> <br>
<b>16. Konfigurasi Proxy </b> <br><b>17. Log instalasi </b> <br><b>18. Konfigurasi Update </b> <br><b>19. Memilih Software Yang Akan Di Install </b> <br>
Anda bisa memilih berbagai macam group paket server untuk di install di server ini. Di tutorial ini kita hanya akan melakukan instalasi <b>standard system utilities dan OpenSSH Server </b><br>
<b>20. Instalasi Boot Loader </b> <br>
<b>21. Instalasi Selesai </b> <br>Instalasi selesai, keluarkan DVD installer Ubuntu Server atau unmount ISO dari VM Ubuntu Server anda. Pilih continue.<br>installer akan melakukan kegiatan bersih-bersih file installer sebelum reboot.<br>
<b>22. Menu Boot Loader </b> <br>Komputer akan boot dari harddisk setelah DVD / iso kita unmount. Anda bisa membiarkan menu boot loader untuk memilih opsi default.<br>
<b>23. Login Prompt Ubuntu Server 16.04 </b> <br>
<b>24. Update package </b> <br> Untuk Update package gunakan printah <b>apt-get update</b>



