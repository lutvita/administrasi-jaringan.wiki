### Konsep Remote Connection

Server Remote adalah sebuah server yang didedikasikan untuk menangani pengguna yang tidak pada LAN tapi membutuhkan  akses jarak jauh untuk itu. Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi terpencil. Sebagai contoh, pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN  akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.
Kita dapat menggunakan misalnya perintah telnet untuk login secara remote ke sistem lain pada jaringan kita. Sistem ini dapat berada di jaringan area lokal atau melalui koneksi internet. Telnet beroperasi seolah-olah kita sedang log in ke sistem lain dari remote terminal. Kita akan diminta untuk menggunakan nama login dan password. Akibatnya, kita login ke akun lain pada sistem lain. Bahkan, 
jika kita memiliki akun di sistem lain, kita bisa menggunakan Telnet untuk masuk ke dalamnya.

### Contoh-contoh Remote Connection

Pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.

FTP Server ini merupakan server yang bertindak sebagai protokol pada internet untuk memungkinkan setiap pengguna agar bisa melakukan transfer dan pertukaran file dengan sebuah server dalam jaringan internet.

### Instalasi dan Konfigurasi Telnet

`#sudo apt-get update`

`#sudo apt-get -y install telnetd`

Jika installasi sudah selesai, kita sudah bisa meremote server dari client. Untuk meremote server, kita bisa menggunakan terminal jika sistem operasi client yang digunakan adalah linux. Namun jika sistem operasi client yang digunakan adalahwindows, kita bisa memanfaatkan aplikasi putty (silahkan download dari internet). Berikut pengujian saat menggunakan client linux ubuntu.

### Merubah Default Port Telenet

Secara default, telnet menggunakan port 23. Jika kita menggunakan port default tersebut, maka kemungkinan orang-orang yang tidak bertanggung jawab membobol server kita akan sangat besar, karena semua orang tahu pasti bahwa port default yang digunakan telnet adalah 23. Untuk itu, sangat disarankan merubah port default telnet dengan alasan keamanan.

Kita akan tetap menggunakan topologi yang sama dengan pembahasan sebelumnya, hanya saja kita akan mengganti port telnet menjadi 29. Namun sebelumnya, kita harus memastikan apakah port 29 digunakan oleh service lain atau. Jika port 29 ternyata telah digunakan oleh service lain, maka kita harus mencari port lain. Berikut langkah yang perlu dilakukan untuk merubah port telnet. #nano /etc/services Perintah pertama (nano /etc/services) digunakan untuk mengedit file /etc/services, pada file ini kita akan merubah port telnet dari 23 menjadi 29. Cari pada bagian yang ditunjukkan dengan teks warna hijau. Untuk mempercepat pencarian, gunakan fasilitas pencarian dengan menekan tombol kombinasi ctrl+w kemudian ketikkan kata kunci pencarian dengan telnet. Selanjutnya rubah angka 23 menjadi 29. Simpan perubahan yang dilakukan crtl+x yes, dan restart komputer dengan perintah kedua ( reboot ).

### Pengujian Telnet

`sudo /etc/init.d/xinetd status telnet server ip telnet 29/tcp `

`sudo /etc/init.d/xinetd restart`
