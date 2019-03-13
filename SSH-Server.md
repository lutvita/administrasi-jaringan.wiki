### Konsep SSH Server

Jika saat ini Anda menggunakan Linux atau Mac, maka bukan perkara yang sulit saat menggunakan SSH. Bilamana Anda menggunakan Windows, maka Anda perlu memiliki SSH client untuk membuka koneksi SSH. SSH client yang paling banyak digunakan adalah PuTTY. Informasi selengkapnya bisa Anda baca di sini. Untuk pengguna Mac dan Linux, buka program terminal dan kemudian ikuti prosedurnya di bawah ini: SSH command terdiri atas 3 bagian berbeda:
ssh {user}@{host}

Command SSH key memberi perintah pada sistem Anda bahwa Anda ingin membuka Koneksi Secure Shell yang dienkripsi. {user} merujuk pada akun yang ingin Anda akses. Misalnya, Anda ingin mengakses pengguna root, yang pada dasarnya sama untuk administrator sistem dengan hak lengkap untuk memodifikasi apa pun pada sistem. {host} merujuk pada komputer yang ingin Anda akses. Bisa jadi ini adalah alamat IP (misalnya, 244.235.23.19) atau nama domain (misalnya, www.xyzdomain.com).

Pada saat Anda menekan tombol Enter, Anda akan diminta untuk memasukkan password untuk akun yang diminta. Ketika Anda mengetikkan password, Anda tidak akan melihat apa pun di layar. Padahal, password Anda sedang ditransmisikan. Setelah memasukkan password, tekan tombol Enter sekali lagi. Jika password yang Anda masukkan sudah benar, maka akan muncul jendela terminal remote.

> Instalasi SSH Server

`$ sudo apt-get install ssh`

`$ sudo nano /etc/ssh/sshd_config`

sudah berhasil masuk ke ssh server, namun masih menggunakan port yang default (22), biasanya para administrator system mengubah no port yang agak susah untuk ditebak misalkan port 4012

> Mengubah port default ssh server

`nano /etc/ssh/sshd_config`

Port 4012 #baris 5 PermitRootLogin no #baris 28

tujuan dari itu adalah supaya user root tidak diperbolehkan login pada ssh

kemudian restart ssh nya

`/etc/init.d/ssh restart`

setelah itu langsung dicoba dari sis klien