### Konsep FTP Server

Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut. Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client. Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.

### Instalasi FTP Server

> Instalasi FTP Server

`apt-get install proftpd`

`apt-get install pure-ftpd`

`apt-get install vsftpd`


> Masuk FTP Server

Download software FTP client seperti Winscp atau Filezilla

FTP Secara Default Login Menggunakan Linux Account


> Membuat FTP Account

Secara default semua user pada linux mempunya FTP account, untuk menambahkan user bisa menggunakan perintah seperti dibawah

`adduser username`

Lalu akan diminta memasukkan password dan identitas lainnya, setelah itu directory user tersebut ada di `cd /home/username`

> Cara Remote Menggunakan FTP

Dengan menggunakan aplikasi Puty Client dapat me remote server berbasis CLI, hanya dengan memasukan IP Server dan Port FTP nya diaplikasi Puty dan Server pun dapat diremote oleh Client.

Contoh Masukan IP Server 192.168.5.5 Port 22 diaplikasi Puty -> untuk FTP port yang dipake 22