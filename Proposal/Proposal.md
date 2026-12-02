# PROPOSAL FINAL PROJECT SISTEM OPERASI

## MEMBANGUN MAIL SERVER
### (POSTFIX + DOVECOT + ROUNDCUBE)

**Kelompok:** 9

**Mata Kuliah:** Sistem Operasi

### BAB I. PENDAHULUAN

#### 1.1 Latar Belakang

Email merupakan salah satu layanan komunikasi digital yang banyak digunakan untuk bertukar informasi. Dalam sistem operasi Linux, layanan email dapat dibangun menggunakan beberapa perangkat lunak server yang memiliki fungsi berbeda.

Project ini membahas pembangunan Mail Server menggunakan Postfix, Dovecot, dan Roundcube. Postfix digunakan untuk layanan pengiriman email (SMTP), Dovecot digunakan untuk layanan pengambilan email (IMAP), sedangkan Roundcube digunakan sebagai antarmuka webmail.

#### 1.2 Rumusan Masalah

1. Bagaimana cara membangun Mail Server menggunakan Linux?
2. Bagaimana konfigurasi Postfix sebagai layanan SMTP?
3. Bagaimana konfigurasi Dovecot sebagai layanan IMAP?
4. Bagaimana mengintegrasikan Roundcube sebagai webmail?
5. Bagaimana melakukan pengujian pengiriman dan penerimaan email?

#### 1.3 Tujuan Project

1. Memahami konsep dan cara kerja Mail Server.
2. Menginstal dan mengonfigurasi Postfix.
3. Menginstal dan mengonfigurasi Dovecot.
4. Mengimplementasikan Roundcube sebagai webmail.
5. Melakukan pengujian pengiriman dan penerimaan email lokal.

### BAB II. PERANCANGAN SISTEM

#### 2.1 Deskripsi Sistem

Sistem yang dibangun merupakan layanan Mail Server berbasis Linux dengan menggunakan Postfix, Dovecot, dan Roundcube.

Sistem dirancang agar pengguna dapat mengirim dan menerima email melalui layanan webmail dengan dukungan protokol SMTP dan IMAP.

#### 2.2 Komponen Sistem

1. **Postfix:** Bertugas menangani pengiriman email menggunakan SMTP.
2. **Dovecot:** Bertugas menyediakan layanan IMAP untuk mengakses mailbox.
3. **Roundcube:** Menyediakan antarmuka webmail bagi pengguna.
4. **Linux Ubuntu:** Digunakan sebagai sistem operasi server.

#### 2.3 Alur Kerja Sistem

1. Pengguna membuka webmail melalui browser.
2. Pengguna melakukan autentikasi.
3. Roundcube terhubung dengan layanan Dovecot untuk mengakses email.
4. Ketika pengguna mengirim email, Roundcube meneruskan pesan ke Postfix.
5. Postfix menangani proses pengiriman email.

### BAB III. METODE PELAKSANAAN

Tahapan pengerjaan project meliputi:

1. Persiapan lingkungan Linux Ubuntu.
2. Instalasi Postfix dan Mailutils.
3. Instalasi serta konfigurasi Dovecot.
4. Konfigurasi mailbox dan autentikasi.
5. Instalasi dan konfigurasi Roundcube.
6. Pengujian pengiriman dan penerimaan email.
7. Dokumentasi hasil implementasi.

### BAB IV. JADWAL PELAKSANAAN

| Kegiatan | Tanggal |
|---|---|
| Progres 1: Proposal dan persiapan | 2 Desember 2026 |
| Progres 2: Instalasi awal sistem | 9 Desember 2026 |
| Progres 3: Implementasi fitur utama | 16 Desember 2026 |
| Progres 4: Pengujian dan troubleshooting | 23 Desember 2026 |
| Final: Demo dan laporan akhir | 28 Desember 2026 |

### BAB V. HASIL YANG DIHARAPKAN

Hasil yang diharapkan dari project ini adalah:

1. Mail Server berhasil dibangun dan dikonfigurasi.
2. Layanan SMTP dan IMAP dapat berjalan.
3. Webmail Roundcube dapat digunakan.
4. Pengiriman dan penerimaan email lokal berhasil diuji.
5. Tersedia dokumentasi dan laporan hasil project.

### PENUTUP

Melalui project ini, diharapkan mahasiswa dapat memahami proses pembangunan dan konfigurasi Mail Server pada sistem operasi Linux serta mengetahui fungsi Postfix, Dovecot, dan Roundcube dalam mendukung layanan email.
