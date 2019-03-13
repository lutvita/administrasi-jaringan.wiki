### Konsep SFTP

SFTP (Secure File Transfer Protocol), SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.

Ini suatu pembaruan yang sangat bagus dari pendahulunya yaitu FTP (File Transfer Protocol), yang digunakan hanya untuk melakukan transfer file atau data saja. Dan dibandingkan dengan protocol sebelumnya yaitu SCP, SFTP ini memungkinkan kita dapat melakukan remote file atau dapat dikatakan protocol transfer file jarak jauh dengan metode ssh.

Sedangkan SCP (Secure Copy) ini adalah sebuah protocol dan didalamnya juga terdapat program untuk melakukan penyalinan yang aman.

Jadi dengan adanya kombinasi antara FTP dan SCP ini kita dapat melakukan transfer file dengan terjamin keamanannya, dan juga kita dapat memungkinkan melakukan remote file atau dapat dikatakan transfer file jarak jauh. Jadi SFTP ini merupakan sebagai penyedia layanan yang menyediakan akses file, transfer file, dan fungsi manajemen diatas data yang terpercaya dan bahkan manipulasi file. Sedangkan SCP ini digunakan untuk memberikan transfer data yang kedap dari gangguan, karena SCP mempunyai program yang dapat melakukan penyalinan aman.

### Instalasi SFTP Server

`sudo apt-get install proftpd`

Pilih “stand alone” ketika muncul pilihan saat installasi.

Setelah terinstall, pastikan kita sudah masuk sebagai akun root, edit file `/etc/proftpd/proftpd.conf`

`nano /etc/proftpd/proftpd.conf`

Ubah ServerName dengan domain atau IP server.

`ServerName "domain/IP"`

Hilangkan # pada DefaultRoot

Save konfigurasinya


> Konfgurasi SFTP Access With ProFTPd

Buat file konfigurasi untuk dapat mengaktifkan SFTP pada folder conf.d/ :

`nano /etc/proftpd/conf.d/sftp.conf`

Konfigurasinya hampir sama dengan Apache, kalau sudah terbiasa mengkonfigurasi Apache maka ini akan jadi sangat mudah, kalau belum pernah pun juga akan mudah.

