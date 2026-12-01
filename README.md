# MODUL PELATIHAN ADMINISTRASI SERVER LINUX
## Berbasis Ubuntu 26.04 LTS (Resolute Raccoon) — Program 4 Hari

| Item | Keterangan |
|---|---|
| Nama program | Linux Server Administration & Network Services |
| Basis sistem operasi | Ubuntu Server 26.04 LTS (Resolute Raccoon) |
| Durasi | 4 hari × 8 jam pelajaran (08.00–16.30) |
| Level | Intermediate (peserta sudah mengenal perintah dasar Linux) |
| Bentuk | 30% presentasi, 30% demo instruktur, 40% praktik laboratorium |
| Jumlah topik | 51 topik (Apache, Database, Squid, Samba, DNS, Backup, Automation, FTP, Packet Filtering/NAT, Zimbra) |
| Prasyarat keras | Lab sesuai `00-skema-lab.md` sudah terbangun dan tersnapshot |

---

## 1. Deskripsi

Modul ini membekali administrator jaringan/sistem dengan kemampuan membangun,
mengamankan, dan merawat layanan server Linux yang dipakai di lingkungan
kantor: web server, basis data, proxy, file sharing lintas OS, DNS internal,
backup-recovery, otomasi pekerjaan rutin, layanan transfer file, firewall/NAT,
serta mail server kolaborasi (Zimbra).

Seluruh praktik dirancang **berjalan di laboratorium tertutup** (tanpa
ketergantungan domain publik), memakai satu domain latihan `lab.local` dan
jaringan `192.168.10.0/24`. Setiap topik memiliki: tujuan, konsep ringkas,
langkah praktik, cara verifikasi, dan penanganan masalah umum.

## 2. Tujuan Pembelajaran

Setelah menyelesaikan 4 hari pelatihan, peserta mampu:

1. Memasang dan mengonfigurasi Apache (virtual host, kontrol akses, HTTPS).
2. Memasang, mengonfigurasi, dan mengamankan server basis data MySQL/MariaDB
   serta mengelolanya lewat phpMyAdmin.
3. Membangun proxy server (Squid) beserta kontrol akses, autentikasi, dan
   filtering, serta reverse proxy dengan NGINX.
4. Menyediakan file sharing Samba antara Linux dan Windows, termasuk
   pengelolaan user Samba dan pemasangan share di sisi klien.
5. Membangun DNS server internal (BIND9) lengkap dengan zone, resource record,
   pengujian, dan konfigurasi klien.
6. Merancang dan menjalankan backup (file system, file, level dump, rotasi
   harian/mingguan/bulanan) serta strategi recovery.
7. Mengotomasi pekerjaan rutin dengan cron, anacron, at, batch, dan systemd timer.
8. Menyediakan layanan FTP aman (vsftpd + TLS) dan mengatur hak akses user.
9. Menerapkan packet filtering dengan iptables (chain, target, connection
   tracking) serta NAT untuk routing dan port forwarding.
10. Memahami arsitektur, instalasi, administrasi, dan backup-restore Zimbra
    Collaboration.

## 3. Pemetaan Topik ke Hari

| Hari | No. Topik | Kelompok materi | Berkas |
|---|---|---|---|
| 1 | 1–3 | Apache Web Server: instalasi/konfigurasi, access configuration, HTTPS | `hari-1-apache-database.md` |
| 1 | 4–6 | Database: instalasi/konfigurasi, MySQL, phpMyAdmin | `hari-1-apache-database.md` |
| 2 | 7–11 | Squid: proxy server, squid.conf, browser klien, security, NGINX reverse proxy | `hari-2-squid-samba.md` |
| 2 | 12–17 | Samba: Linux–Windows sharing, instalasi, user Samba, smbclient/smbstatus, Windows filesystem, akses share | `hari-2-squid-samba.md` |
| 3 | 18–25 | DNS: cara kerja, tipe server, name space, instalasi, named.conf & database, resource record, pengujian, klien | `hari-3-dns-backup-automation.md` |
| 3 | 26–30 | Backup & recovery: file system backup, file backup, dump level, jadwal harian/mingguan/bulanan, strategi | `hari-3-dns-backup-automation.md` |
| 3 | 31–34 | Automation: cron/anacron, at/batch, instalasi, konfigurasi jobs | `hari-3-dns-backup-automation.md` |
| 4 | 35–39 | FTP: server & klien, anonymous, permission, user access, security | `hari-4-ftp-nat-zimbra.md` |
| 4 | 40–45 | Packet filtering: konsep, iptables, chains, target, connection tracking, NAT | `hari-4-ftp-nat-zimbra.md` |
| 4 | 46–51 | Zimbra: arsitektur, instalasi, collaboration suite, admin console, sistem, backup & restore | `hari-4-ftp-nat-zimbra.md` |

## 4. Jadwal Pelaksanaan

### Hari 1 — Web Server & Basis Data

| Waktu | Kegiatan | Topik | Lab |
|---|---|---|---|
| 08.00–08.30 | Registrasi, pre-test, pengantar arsitektur lab | — | — |
| 08.30–10.00 | Apache: instalasi, direktori konfigurasi, virtual host | 1 | LAB-1.1 |
| 10.00–10.15 | Istirahat | | |
| 10.15–11.45 | Apache: kontrol akses, autentikasi dasar, .htaccess | 2 | LAB-1.2 |
| 11.45–13.00 | ISHOMA | | |
| 13.00–14.30 | Apache: HTTPS, hardening, redirect, header keamanan | 3 | LAB-1.3 |
| 14.30–14.45 | Istirahat | | |
| 14.45–15.15 | Database: instalasi & konfigurasi server | 4 | LAB-1.4 |
| 15.15–16.00 | MySQL: SQL dasar, user/grant, dump & restore | 5 | LAB-1.5 |
| 16.00–16.30 | phpMyAdmin: instalasi, pengamanan, penggunaan | 6 | LAB-1.6 |

### Hari 2 — Proxy & File Sharing

| Waktu | Kegiatan | Topik | Lab |
|---|---|---|---|
| 08.00–08.20 | Review hari 1 (kuis singkat) | — | — |
| 08.20–09.10 | Konsep proxy server & arsitektur Squid | 7 | — |
| 09.10–10.15 | Instalasi & konfigurasi `squid.conf`, cache, log | 8 | LAB-2.1 |
| 10.15–10.30 | Istirahat | | |
| 10.30–11.30 | Konfigurasi proxy di browser klien + PAC + transparent | 9 | LAB-2.2 |
| 11.30–13.00 | ISHOMA | | |
| 13.00–14.00 | Squid security: ACL, autentikasi, blokir, anti open-proxy | 10 | LAB-2.3 |
| 14.00–15.00 | NGINX proxy & reverse proxy, load balancing, TLS | 11 | LAB-2.4 |
| 15.00–15.15 | Istirahat | | |
| 15.15–15.45 | Samba: konsep SMB/CIFS, instalasi & `smb.conf` | 12–13 | LAB-2.5 |
| 15.45–16.30 | Samba user, `smbclient`, `smbstatus`, akses dari Windows/Linux | 14–17 | LAB-2.6 |

### Hari 3 — DNS, Backup, Automation

| Waktu | Kegiatan | Topik | Lab |
|---|---|---|---|
| 08.00–08.45 | DNS: cara kerja, tipe server, domain name space | 18–20 | — |
| 08.45–10.00 | Instalasi BIND9, `named.conf`, zone & database | 21–22 | LAB-3.1 |
| 10.00–10.15 | Istirahat | | |
| 10.15–11.15 | Resource record, reverse zone, secondary zone | 23 | LAB-3.2 |
| 11.15–13.00 | ISHOMA (11.15–12.00: pengujian DNS + klien) | 24–25 | LAB-3.3 |
| 13.00–13.45 | Backup: jenis, level dump, tools (`tar`, `rsync`, `dump`) | 26–28 | LAB-3.4 |
| 13.45–14.45 | Jadwal harian/mingguan/bulanan + strategi 3-2-1 | 29–30 | LAB-3.5 |
| 14.45–15.00 | Istirahat | | |
| 15.00–15.40 | Cron, anacron, at, batch | 31–33 | LAB-3.6 |
| 15.40–16.30 | Konfigurasi jobs: backup terjadwal & systemd timer | 34 | LAB-3.7 |

### Hari 4 — FTP, Firewall/NAT, Zimbra

| Waktu | Kegiatan | Topik | Lab |
|---|---|---|---|
| 08.00–08.40 | FTP: protokol, mode aktif/pasif, server & klien | 35 | LAB-4.1 |
| 08.40–09.30 | Anonymous user, permission download/upload | 36–37 | LAB-4.2 |
| 09.30–10.15 | FTP user access (virtual user) & keamanan (FTPS) | 38–39 | LAB-4.3 |
| 10.15–10.30 | Istirahat | | |
| 10.30–11.15 | Packet filtering: konsep, iptables, chain, target | 40–43 | LAB-4.4 |
| 11.15–12.00 | Connection tracking & NAT (MASQUERADE, DNAT) | 44–45 | LAB-4.5 |
| 12.00–13.00 | ISHOMA | | |
| 13.00–13.45 | Zimbra: arsitektur & persiapan server | 46 | — |
| 13.45–14.45 | Instalasi Zimbra Collaboration (demo terpandu) | 47–48 | LAB-4.6 |
| 14.45–15.00 | Istirahat | | |
| 15.00–15.30 | Admin Console & administrasi akun (`zmprov`) | 49–50 | LAB-4.7 |
| 15.30–16.30 | Backup & restore Zimbra, post-test, penutupan | 51 | LAB-4.8 |

> Catatan: Hari 4 padat. Bila waktu mepet, topik 46–51 dijalankan sebagai
> demo terpandu instruktur dengan VM Zimbra yang sudah terpasang, dan peserta
> mengerjakan LAB-4.7/4.8 pada VM tersebut. Rincian ada di berkas Hari 4.

## 5. Metode & Aturan Laboratorium

- Setiap topik diakhiri **verifikasi**: perintah uji + output yang diharapkan.
- Praktik dilakukan berpasangan (2 peserta/VM) bila jumlah peserta > jumlah VM.
- Sebelum setiap blok praktik, ambil snapshot VM (`H1-start`, `H2-start`, dst.).
- Jangan mengubah IP address/hostname yang sudah ditetapkan pada skema lab;
  semua materi mengacu pada IP tersebut.
- Kesalahan bersifat boleh: setiap modul menyediakan bagian **Troubleshooting**
  dan cara rollback (`snapshot`, `git`-like backup config: `cp file file.bak`).
- Kredensial di modul ini **hanya untuk lab**; wajib diganti di lingkungan nyata.

## 6. Penilaian

| Komponen | Bobot | Bentuk |
|---|---|---|
| Pre-test | 10% | 20 soal pilihan ganda (konsep dasar Linux/jaringan) |
| Lab harian | 40% | 30 lab terverifikasi (checklist per lab) |
| Kuis harian | 20% | 5 soal/hari, dikerjakan akhir hari |
| Final project | 30% | Membangun ulang infrastruktur lab secara mandiri + presentasi 10 menit |

**Nilai kelulusan:** 70. Peserta dengan nilai lab < 60 wajib remedial pada
topik yang tertinggal (didampingi instruktur, 1 sesi 60 menit).

## 7. Final Project (Hari 4, dikerjakan 60 menit + presentasi)

Bangun ulang di VM bersih (snapshot `BASE`):

1. `gw-lab` sebagai gateway NAT + Squid (autentikasi + blokir 2 domain) +
   NGINX reverse proxy `app.lab.local`.
2. `srv-app` dengan Apache HTTPS (self-signed), MySQL + user aplikasi,
   phpMyAdmin terbatas jaringan lab, Samba share untuk 2 user, vsftpd FTPS,
   BIND9 authoritative `lab.local`.
3. Backup otomatis: dump MySQL harian 01.00, tar konfigurasi mingguan,
   rsync data bulanan, retensi 7/4/12, log ke `/var/log/backup/`.
4. Bukti: `curl`, `dig`, `smbclient`, `lftp`, `mariadb`, `iptables -L`, log backup.

| Kriteria | Bobot |
|---|---|
| Layanan berjalan & dapat diakses dari klien | 40% |
| Keamanan (HTTPS, ACL, autentikasi, firewall) | 25% |
| Backup terjadwal & terverifikasi (restore test) | 20% |
| Dokumentasi & presentasi | 15% |

## 8. Konvensi Penulisan Modul

| Notasi | Arti |
|---|---|
| `$ ` | perintah dijalankan sebagai user `student` (dengan `sudo` bila perlu) |
| `# ` | perintah dijalankan sebagai root di dalam shell root |
| `zimbra> ` | perintah dijalankan sebagai user `zimbra` (`su - zimbra`) |
| `<...>` | placeholder yang harus diganti |
| `LAB-x.y` | kode latihan |
| ⚠️ | peringatan keamanan/data |
| 💡 | tips instruktur |

Semua perintah diasumsikan dijalankan di Ubuntu Server 26.04 LTS dengan
`sudo` (Ubuntu 26.04 memakai `sudo-rs`; sintaks `sudo` tetap sama).

## 9. Catatan Versi Ubuntu 26.04 LTS yang Mempengaruhi Materi

Hal-hal berikut **berbeda** dari modul Ubuntu 22.04/24.04 dan sudah
diperhitungkan dalam modul ini:

| Komponen | Versi di 26.04 | Dampak pada materi |
|---|---|---|
| PHP | 8.5.x | Ekstensi `php8.5-*`; kode lama (`mysql_*`) tidak jalan |
| MySQL | 8.4 LTS | `mysql_native_password` deprecated → akun bisa terkunci; gunakan `caching_sha2_password` |
| MariaDB | 11.x LTS | Alternatif drop-in; tidak bisa dipasang berdampingan dengan MySQL |
| Squid | 7.2 | `squidclient` dihapus → cache manager via `http://<proxy>:3128/squid-internal-mgr/`; ACL `ident` dihapus; `squid-openssl` kini addon |
| Samba | 4.23 | **NetBIOS mati secara default** → akses pakai `\\IP\share` (bukan nama NetBIOS), browsing "Network" tidak jalan |
| BIND | 9.20.x | Konfigurasi sama; `dnssec-validation auto` default |
| iptables | backend `nft` | `iptables` tetap ada tetapi memakai nf_tables; `iptables-legacy` tidak dipakai lagi |
| APT | 3.1 | `apt-key` dihapus; riwayat transaksi (`apt history-*`) tersedia |
| Chrony | default time daemon | Menggantikan `systemd-timesyncd` |
| Netplan | 1.2 | Format YAML tetap; dukungan `routing-policy` |
| Postfix | tanpa chroot default | Relevan saat menyiapkan Zimbra (lihat catatan di Hari 4) |

**Penting – Zimbra:** Zimbra Collaboration 10.1.x mendukung Ubuntu 18.04,
20.04, 22.04, dan 24.04 LTS (GA sejak 10.1.17). **Ubuntu 26.04 belum
didukung** pada saat modul ini disusun. Karena itu VM Zimbra di lab memakai
**Ubuntu Server 24.04 LTS**, sedangkan seluruh modul lain memakai 26.04.
Jangan memaksa instalasi di 26.04 untuk lingkungan produksi.

## 10. Struktur Berkas Modul

```
modul-training-server/
├── README.md                        ← berkas ini (silabus, jadwal, penilaian)
├── 00-skema-lab.md                  ← topologi, IP plan, spesifikasi VM, checklist
├── hari-1-apache-database.md        ← topik 1–6
├── hari-2-squid-samba.md            ← topik 7–17
├── hari-3-dns-backup-automation.md  ← topik 18–34
└── hari-4-ftp-nat-zimbra.md         ← topik 35–51
```

## 11. Referensi

- Ubuntu Server Documentation — https://documentation.ubuntu.com/server/
- Ubuntu 26.04 LTS Release Notes — https://documentation.ubuntu.com/release-notes/26.04/
- Apache HTTP Server 2.4 — https://httpd.apache.org/docs/2.4/
- MySQL 8.4 Reference Manual — https://dev.mysql.com/doc/refman/8.4/en/
- MariaDB Knowledge Base — https://mariadb.com/kb/en/
- Squid 7 Documentation — https://www.squid-cache.org/Doc/
- Samba 4.23 — https://www.samba.org/samba/docs/
- BIND 9 ARM — https://bind9.readthedocs.io/
- vsftpd — https://security.appspot.com/vsftpd.html
- nftables/iptables — https://netfilter.org/documentation/
- Zimbra Collaboration Docs — https://zimbra.github.io/documentation/
