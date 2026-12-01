# HARI 4 — FTP, PACKET FILTERING/NAT & ZIMBRA
### Topik 35–51 | 08.00–16.30 | Host: `srv-app`, `gw-lab`, `mail`

> **Prasyarat:** snapshot `H3-end`; `srv-app` punya vsftpd; `gw-lab` siap
> dikonfigurasi sebagai firewall/NAT; VM `mail` (Ubuntu **24.04 LTS**) tersedia
> untuk sesi Zimbra.

**Hasil akhir hari 4**

| Layanan | Alamat | Keterangan |
|---|---|---|
| FTP lokal (FTPS) | `ftps://192.168.10.10` | user `budi`, chroot |
| FTP virtual | `vuser1` | root `/srv/ftp/virtual/vuser1` |
| Firewall gateway | `gw-lab` | policy DROP, stateful |
| NAT | `192.168.10.0/24 → WAN` | MASQUERADE |
| Port forwarding | `192.168.10.1:8080 → srv-app:80` | DNAT |
| Zimbra | `https://mail.lab.local` + `:7071` | mail + admin console |
| Backup Zimbra | `zmbackup`/snapshot | sesuai edisi |

---

# BAGIAN A — FILE TRANSFER PROTOCOL (TOPIK 35–39)

# TOPIK 35 — FTP SERVER DAN KLIEN

> **Tujuan:** memahami cara kerja FTP (dua kanal, mode aktif/pasif) dan
> memasang vsftpd.
> **Estimasi:** 40 menit · **Lab:** LAB-4.1

## 35.1 Konsep

FTP memakai **dua koneksi**:

```
Kontrol : klien → server:21   (perintah, autentikasi)
Data    : tergantung mode
```

| Mode | Arah pembukaan data | Masalah |
|---|---|---|
| **Aktif** (PORT) | server → klien (port acak) | diblokir firewall/NAT klien |
| **Pasif** (PASV) | klien → server (port acak) | butuh rentang port dibuka di server |

Karena hampir semua klien berada di balik NAT, **mode pasif** adalah default
praktis. Rentang port pasif harus dibuka di firewall dan dideklarasikan
(`pasv_min_port`, `pasv_max_port`, `pasv_address`).

FTP vs alternatif:

| Aspek | FTP | FTPS | SFTP |
|---|---|---|---|
| Enkripsi | tidak | TLS (eksplisit/implisit) | SSH |
| Port | 21 + data | 21 + data (TLS) | 22 |
| Firewall | rumit (pasif) | rumit | mudah (satu port) |
| Autentikasi | user/password | user/password + sertifikat | kunci/SSH |
| Rekomendasi | legacy saja | bila aplikasi butuh FTP | default modern |

## 35.2 Langkah Praktik

### LAB-4.1a — Instalasi

```bash
sudo apt update
sudo apt install -y vsftpd ftp lftp
vsftpd -v
sudo systemctl status vsftpd --no-pager
sudo ss -tlnp | grep :21
```

### LAB-4.1b — Konfigurasi dasar (lokal user, FTPS)

Backup, lalu tulis konfigurasi:

```bash
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.orig
```

`/etc/vsftpd.conf`:

```ini
# --- Umum ---
listen=YES
listen_ipv6=NO
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
file_open_mode=0666
dirmessage_enable=YES
use_localtime=YES
xferlog_enable=YES
xferlog_file=/var/log/vsftpd.log
connect_from_port_20=YES
ftpd_banner=Selamat datang di FTP Lab (srv-app)
banner_file=/etc/vsftpd/banner.txt

# --- Chroot ---
chroot_local_user=YES
allow_writeable_chroot=YES
secure_chroot_dir=/var/run/vsftpd/empty

# --- PAM ---
pam_service_name=vsftpd
check_shell=NO

# --- Batas & timeout ---
max_clients=50
max_per_ip=5
idle_session_timeout=300
data_connection_timeout=120
ls_recurse_enable=NO

# --- Pasif ---
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
pasv_address=192.168.10.10

# --- FTPS ---
ssl_enable=YES
allow_anon_ssl=NO
force_local_logins_ssl=YES
force_local_data_ssl=YES
ssl_tlsv1_2=YES
ssl_tlsv1_3=YES
require_ssl_reuse=NO
ssl_ciphers=HIGH:!aNULL:!MD5
rsa_cert_file=/etc/ssl/certs/vsftpd.crt
rsa_private_key_file=/etc/ssl/private/vsftpd.key
```

> `ssl_tlsv1_3` hanya dikenal pada vsftpd ≥ 3.0.4. Bila service menolak
> parameter itu, hapus barisnya (periksa dengan `vsftpd -v` dan
> `man vsftpd.conf`).

Buat banner & sertifikat:

```bash
echo 'FTP Lab — akses tercatat. Dilarang mengunggah data sensitif.' | \
  sudo tee /etc/vsftpd/banner.txt

sudo openssl req -x509 -nodes -newkey rsa:2048 -days 825 \
  -keyout /etc/ssl/private/vsftpd.key \
  -out /etc/ssl/certs/vsftpd.crt \
  -subj "/C=ID/O=LAB Training/CN=ftp.lab.local" \
  -addext "subjectAltName=DNS:ftp.lab.local,DNS:srv-app.lab.local,IP:192.168.10.10"
sudo chmod 600 /etc/ssl/private/vsftpd.key
```

```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd --no-pager
sudo tail -n 20 /var/log/vsftpd.log
```

### LAB-4.1c — Siapkan user & direktori

```bash
sudo useradd -m -s /bin/bash budi 2>/dev/null || true
echo 'budi:Ftp#2026' | sudo chpasswd
sudo mkdir -p /home/budi/upload
sudo chown -R budi:budi /home/budi
sudo chmod 750 /home/budi
```

### LAB-4.1d — Uji dengan klien

```bash
# klien teks
ftp -p 192.168.10.10        # -p = mode pasif
# Name: budi / Password: Ftp#2026
# ftp> ls ; put /etc/hostname ; get hostname ; bye

# lftp (lebih nyaman)
lftp -u budi,Ftp#2026 ftp://192.168.10.10
# lftp> ls ; put /etc/hostname ; bye

# curl FTPS eksplisit
curl -k --ftp-ssl -u budi:Ftp#2026 -T /etc/hostname ftp://192.168.10.10/
curl -k --ftp-ssl -u budi:Ftp#2026 -l ftp://192.168.10.10/
```

### LAB-4.1e — Firewall port FTP

```bash
sudo ufw allow from 192.168.10.0/24 to any port 21 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 40000:40100 proto tcp
sudo ufw status numbered
```

## 35.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `ss -tlnp \| grep :21` | listening |
| 2 | login `budi` | `230 Login successful` |
| 3 | `put`/`get` | file berpindah |
| 4 | `curl --ftp-ssl` | berhasil (TLS) |
| 5 | tanp TLS | ditolak (`534 Policy requires SSL`) |
| 6 | log | mencatat transfer |

## 35.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `500 OOPS: vsftpd: refusing to run with writable root inside chroot` | chroot writable | `allow_writeable_chroot=YES` |
| `530 Login incorrect` | PAM/shell/user | `check_shell=NO`, cek `/etc/passwd`, `journalctl -u vsftpd` |
| `425 Failed to establish connection` | port pasif diblokir | buka 40000–40100, set `pasv_address` |
| Timeout saat `ls` | mode aktif + NAT | gunakan `ftp -p`, `lftp` |
| `522 SSL connection failed` | cert/key salah | cek path & permission key |
| Tidak bisa menulis | permission home | `chown`, `chmod 750` |

---

# TOPIK 36 — ANONYMOUS USERS

> **Tujuan:** mengaktifkan akses anonim secara terkontrol dan memahami
> risikonya.
> **Estimasi:** 30 menit · **Lab:** LAB-4.2

## 36.1 Konsep

Anonymous FTP mengizinkan login tanpa akun (`anonymous` / email sebagai
password). Berguna untuk repositori publik unduhan; **berbahaya** bila
diaktifkan tanpa batas (bisa jadi tempat distribusi malware).

| Parameter | Fungsi |
|---|---|
| `anonymous_enable=YES` | aktifkan |
| `anon_root=/srv/ftp` | direktori root anonim |
| `anon_upload_enable=YES` | izinkan unggah |
| `anon_mkdir_write_enable=YES` | izinkan buat direktori |
| `anon_other_write_enable=NO` | larang hapus/rename (default NO) |
| `anon_umask=022` | permission file baru |
| `no_anon_password=YES` | tidak minta password |
| `deny_email_enable=YES` + `banned_email_file` | blokir email tertentu |

> ⚠️ Direktori root anonim **tidak boleh** writable oleh user `ftp`, jika tidak
> vsftpd menolak start. Buat subdirektori `upload` yang writable.

## 36.2 Langkah Praktik

### LAB-4.2a — Siapkan direktori

```bash
sudo mkdir -p /srv/ftp/pub /srv/ftp/upload
sudo chown root:root /srv/ftp
sudo chmod 755 /srv/ftp /srv/ftp/pub
sudo chown ftp:ftp /srv/ftp/upload
sudo chmod 733 /srv/ftp/upload
echo 'Berkas contoh publik.' | sudo tee /srv/ftp/pub/readme.txt
```

### LAB-4.2b — Konfigurasi anonim

Tambahkan/ubah di `/etc/vsftpd.conf`:

```ini
anonymous_enable=YES
anon_root=/srv/ftp
anon_upload_enable=YES
anon_mkdir_write_enable=YES
anon_other_write_enable=NO
anon_umask=022
no_anon_password=YES
deny_email_enable=YES
banned_email_file=/etc/vsftpd.banned_emails
```

```bash
printf 'spam@example.com\n' | sudo tee /etc/vsftpd.banned_emails
sudo systemctl restart vsftpd
sudo systemctl status vsftpd --no-pager
```

### LAB-4.2c — Uji

```bash
lftp -u anonymous, ftp://192.168.10.10
# lftp> ls ; cd upload ; put /etc/hostname ; bye

curl -s ftp://192.168.10.10/pub/readme.txt
curl -T /etc/hostname ftp://192.168.10.10/upload/anon-uji.txt
ls -l /srv/ftp/upload
```

### LAB-4.2d — Kembalikan ke aman (wajib sebelum lanjut)

```bash
sudo sed -i 's/^anonymous_enable=YES/anonymous_enable=NO/' /etc/vsftpd.conf
sudo systemctl restart vsftpd
curl -s ftp://192.168.10.10/pub/readme.txt     # harus 530
```

## 36.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | login `anonymous` | berhasil |
| 2 | unduh `pub/readme.txt` | isi benar |
| 3 | unggah ke `upload/` | berhasil |
| 4 | hapus file (anon) | ditolak |
| 5 | setelah dinonaktifkan | login gagal |

## 36.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `500 OOPS: vsftpd: ... writable` | root anonim writable | `chown root:root /srv/ftp`, writable hanya `upload` |
| Tidak bisa unggah | `anon_upload_enable`/permission | aktifkan + `chown ftp` |
| `550 Permission denied` saat hapus | `anon_other_write_enable=NO` | memang disengaja |
| Login ditolak | `anonymous_enable` belum diubah | restart service |

---

# TOPIK 37 — DOWNLOAD DAN UPLOAD PERMISSIONS

> **Tujuan:** mengatur hak baca/tulis secara granular dan membatasi dampak
> penyalahgunaan.
> **Estimasi:** 30 menit · **Lab:** LAB-4.2

## 37.1 Konsep

| Lapisan | Pengatur |
|---|---|
| Filesystem | `chmod`, `chown`, ACL |
| vsftpd | `write_enable`, `local_umask`, `file_open_mode`, `chmod_enable` |
| Per user | `user_config_dir`, `local_root`, `write_enable` |
| Quota | `quota`/`setquota`, `xfs_quota` |
| Batas sesi | `max_clients`, `max_per_ip`, `idle_session_timeout` |
| Bandwidth | `anon_max_rate`, `local_max_rate` (byte/detik) |

> Permission efektif = irisan antara permission filesystem dan kebijakan
> vsftpd. `chmod 777` bukan solusi.

## 37.2 Langkah Praktik

### LAB-4.2e — Direktori bersama (grup)

```bash
sudo groupadd -f ftpusers
sudo usermod -aG ftpusers budi
sudo usermod -aG ftpusers siti 2>/dev/null || true

sudo mkdir -p /srv/ftp/shared
sudo chgrp ftpusers /srv/ftp/shared
sudo chmod 2775 /srv/ftp/shared          # setgid: file baru ikut grup
```

Agar user melihat direktori ini, gunakan `local_root` global + chroot:

```ini
# vsftpd.conf
local_root=/srv/ftp
chroot_local_user=YES
```

> Bila memakai `local_root`, pastikan setiap user punya subdirektori sendiri
> (`/srv/ftp/budi`, dst.) atau akses `shared` sesuai kebutuhan.

### LAB-4.2f — Umask & mode file

| `local_umask` | File baru | Direktori baru |
|---|---|---|
| `022` | `644` | `755` |
| `027` | `640` | `750` |
| `077` | `600` | `700` |

```bash
sudo sed -i 's/^local_umask=.*/local_umask=027/' /etc/vsftpd.conf
sudo systemctl restart vsftpd
lftp -u budi,Ftp#2026 ftp://192.168.10.10 -e 'put /etc/hostname; ls; bye'
ls -l /srv/ftp/budi/
```

### LAB-4.2g — Batas laju & kuota (opsional)

```ini
local_max_rate=1048576      # 1 MB/s
anon_max_rate=524288
```

```bash
# kuota per user (bila filesystem mendukung)
sudo apt install -y quota
sudo quotacheck -cugm /
sudo quotaon /
sudo setquota -u budi 100000 120000 0 0 /
sudo repquota -u /
```

### LAB-4.2h — Larang tipe file berbahaya (kebijakan)

```bash
# contoh: tolak unggahan .php/.exe via hook (sederhana, bukan pengganti antivirus)
sudo tee /usr/local/bin/ftp-cek-unggahan.sh >/dev/null <<'EOF'
#!/bin/bash
# dijalankan manual/berkala: karantina file berbahaya
find /srv/ftp -type f \( -iname '*.php' -o -iname '*.exe' -o -iname '*.sh' \) \
  -exec mv -t /srv/ftp/karantina {} + 2>/dev/null
EOF
sudo chmod 750 /usr/local/bin/ftp-cek-unggahan.sh
sudo mkdir -p /srv/ftp/karantina
```

## 37.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | file baru | permission sesuai umask |
| 2 | `shared/` | grup `ftpusers`, setgid aktif |
| 3 | user di luar grup | tidak bisa tulis |
| 4 | `local_max_rate` | kecepatan turun |
| 5 | `repquota` | pemakaian tercatat |

## 37.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| File baru `600` padahal ingin `644` | `local_umask=077` | sesuaikan umask |
| Grup file salah | setgid tidak aktif | `chmod 2775` |
| `550 Could not change perms` | `chmod_enable=NO` | aktifkan bila perlu |
| Kuota tidak berlaku | `quotaon` belum | mount `usrquota`, `quotaon` |
| Transfer lambat | `local_max_rate` | naikkan/hapus |

---

# TOPIK 38 — FTP USER ACCESS

> **Tujuan:** membuat user virtual (bukan user OS) dan membatasi akses per
> user/direktori.
> **Estimasi:** 45 menit · **Lab:** LAB-4.3

## 38.1 Konsep

| Model | Keterangan | Kelebihan | Kekurangan |
|---|---|---|---|
| Local user | pakai akun `/etc/passwd` | sederhana | akun OS bisa login shell |
| Virtual user | akun hanya untuk FTP | tidak ada shell, mudah dikelola | butuh PAM + direktori |
| Backend DB/LDAP | skala besar | terpusat | kompleks |

vsftpd tidak punya database user sendiri; autentikasi dilakukan PAM.
Untuk virtual user, gunakan `pam_pwdfile` atau `pam_userdb`, lalu petakan
semua user virtual ke satu user OS (`guest_username`).

## 38.2 Langkah Praktik

### LAB-4.3a — Siapkan user OS pemanggung

```bash
sudo useradd -r -d /srv/ftp/virtual -s /usr/sbin/nologin vsftpdvirt
sudo mkdir -p /srv/ftp/virtual/{vuser1,vuser2}
sudo chown -R vsftpdvirt:vsftpdvirt /srv/ftp/virtual
sudo chmod 750 /srv/ftp/virtual
```

### LAB-4.3b — Basis data user virtual

```bash
sudo apt install -y libpam-pwdfile apache2-utils
sudo htpasswd -c /etc/vsftpd/virtual_users.passwd vuser1
sudo htpasswd /etc/vsftpd/virtual_users.passwd vuser2
sudo chmod 640 /etc/vsftpd/virtual_users.passwd
sudo chown root:root /etc/vsftpd/virtual_users.passwd
```

`/etc/pam.d/vsftpd_virtual`:

```
auth    required pam_pwdfile.so pwdfile=/etc/vsftpd/virtual_users.passwd
account required pam_permit.so
```

### LAB-4.3c — Konfigurasi vsftpd untuk virtual user

Tambahkan ke `/etc/vsftpd.conf`:

```ini
guest_enable=YES
guest_username=vsftpdvirt
virtual_use_local_privs=YES
user_sub_token=$USER
local_root=/srv/ftp/virtual/$USER
user_config_dir=/etc/vsftpd_user_conf
pam_service_name=vsftpd_virtual
```

```bash
sudo mkdir -p /etc/vsftpd_user_conf
sudo systemctl restart vsftpd
```

### LAB-4.3d — Konfigurasi per user

`/etc/vsftpd_user_conf/vuser1`:

```ini
write_enable=YES
local_root=/srv/ftp/virtual/vuser1
local_umask=027
```

`/etc/vsftpd_user_conf/vuser2`:

```ini
write_enable=NO
local_root=/srv/ftp/virtual/vuser2
```

```bash
sudo chown -R root:root /etc/vsftpd_user_conf
sudo chmod 644 /etc/vsftpd_user_conf/*
sudo systemctl restart vsftpd
```

### LAB-4.3e — Uji

```bash
lftp -u vuser1,Vftp#2026 ftp://192.168.10.10 -e 'ls; mkdir uji; put /etc/hostname; bye'
lftp -u vuser2,Vftp#2026 ftp://192.168.10.10 -e 'ls; put /etc/hostname; bye'   # gagal
ls -la /srv/ftp/virtual/vuser1
```

### LAB-4.3f — Chroot selektif (daftar pengecualian)

```ini
# vsftpd.conf
chroot_local_user=YES
chroot_list_enable=YES
chroot_list_file=/etc/vsftpd.chroot_list
```

```bash
# user di daftar ini TIDAK di-chroot (hati-hati!)
printf 'budi\n' | sudo tee /etc/vsftpd.chroot_list
sudo systemctl restart vsftpd
```

> Untuk keamanan, default-nya **semua** user di-chroot; daftar pengecualian
> hanya bila benar-benar perlu (mis. user butuh akses ke `/mnt`).

## 38.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | login vuser1 | berhasil, root di direktorinya |
| 2 | vuser1 bisa tulis | ya |
| 3 | vuser2 | hanya baca |
| 4 | `vuser1` tidak bisa keluar chroot | `cd ..` tetap di root virtual |
| 5 | `vsftpdvirt` | tidak punya shell login |

## 38.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `530 Login incorrect` | PAM/pwdfile | cek `/etc/pam.d/vsftpd_virtual`, `pam_service_name` |
| `500 OOPS: cannot change directory` | `local_root` tidak ada/permission | buat direktori, `chown vsftpdvirt` |
| `user_sub_token` tidak jalan | salah penempatan | harus di `[global]`, bukan per-user |
| Konfigurasi per user diabaikan | path salah | `user_config_dir` + nama file = username |
| `vsftpd: ... nologin` | shell tidak valid | `check_shell=NO` |

---

# TOPIK 39 — FTP SECURITY

> **Tujuan:** mengamankan FTP dengan TLS, pembatasan port, pemantauan, dan
> mempertimbangkan alternatif yang lebih aman.
> **Estimasi:** 45 menit · **Lab:** LAB-4.3

## 39.1 Konsep

FTP polos mengirim kredensial & data tanpa enkripsi. Checklist keamanan:

- [ ] TLS wajib untuk login & data (`force_local_logins_ssl`, `force_local_data_ssl`).
- [ ] TLS 1.2/1.3 saja; cipher kuat.
- [ ] Anonim **mati** di produksi (kecuali memang repositori publik).
- [ ] `chroot` semua user; `allow_writeable_chroot` hanya bila perlu.
- [ ] Rentang pasif dibatasi + firewall.
- [ ] `max_clients`/`max_per_ip`/timeout diatur.
- [ ] Log transfer aktif dan diputar.
- [ ] fail2ban untuk brute force.
- [ ] Antivirus/karantina untuk unggahan (ClamAV).
- [ ] Pertimbangkan SFTP/HTTPS sebagai pengganti.

## 39.2 Langkah Praktik

### LAB-4.3g — Verifikasi TLS

```bash
# koneksi tanpa TLS harus ditolak
lftp -u budi,Ftp#2026 ftp://192.168.10.10 -e 'ls; bye'

# dengan TLS eksplisit
lftp -u budi,Ftp#2026 -e 'set ssl:verify-certificate no; ls; bye' ftps://192.168.10.10

# detail sertifikat
openssl s_client -connect 192.168.10.10:21 -starttls ftp -servername ftp.lab.local </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -dates -ext subjectAltName
```

### LAB-4.3h — fail2ban

```bash
sudo apt install -y fail2ban
sudo tee /etc/fail2ban/jail.d/vsftpd.local >/dev/null <<'EOF'
[vsftpd]
enabled  = true
port     = ftp,ftp-data,ftps,ftps-data
filter   = vsftpd
logpath  = /var/log/vsftpd.log
maxretry = 5
findtime = 600
bantime  = 3600
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status vsftpd
```

### LAB-4.3i — Log & audit

```bash
sudo tail -f /var/log/vsftpd.log
sudo journalctl -u vsftpd -f
# ringkasan unggahan hari ini
sudo grep -i 'OK UPLOAD' /var/log/vsftpd.log | tail -20
```

### LAB-4.3j — Alternatif: SFTP (SSH)

```bash
sudo tee -a /etc/ssh/sshd_config >/dev/null <<'EOF'

# --- SFTP terkunci untuk grup sftponly ---
Subsystem sftp internal-sftp
Match Group sftponly
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PasswordAuthentication yes
EOF

sudo groupadd -f sftponly
sudo useradd -m -G sftponly -s /usr/sbin/nologin sftpuser 2>/dev/null || true
echo 'sftpuser:Sftp#2026' | sudo chpasswd
sudo mkdir -p /srv/sftp/sftpuser/upload
sudo chown root:root /srv/sftp/sftpuser
sudo chmod 755 /srv/sftp/sftpuser
sudo chown sftpuser:sftpuser /srv/sftp/sftpuser/upload

sudo sshd -t && sudo systemctl reload ssh
sftp sftpuser@192.168.10.10
```

> Chroot SFTP mewajibkan **root memiliki** direktori chroot dan tidak boleh
> group/other-writable.

### LAB-4.3k — ClamAV untuk unggahan (opsional)

```bash
sudo apt install -y clamav
sudo systemctl stop clamav-freshclam
sudo freshclam || echo "Definisi tidak dapat diunduh (lab tertutup)"
sudo clamscan -r --infected /srv/ftp
```

## 39.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | login tanpa TLS | ditolak |
| 2 | FTPS | berhasil, sertifikat valid |
| 3 | `fail2ban-client status vsftpd` | jail aktif |
| 4 | 5 login gagal | IP diblokir |
| 5 | SFTP | user terkurung di direktorinya |
| 6 | log | mencatat login/transfer |

## 39.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `SSL: ... wrong version number` | klien memakai FTP polos | gunakan `ftps://` atau `--ftp-ssl` |
| Sertifikat tidak dipercaya | self-signed | impor CA/abaikan di lab |
| fail2ban tidak memblokir | logpath/filter salah | `fail2ban-client -d`, cek `/var/log/vsftpd.log` |
| SFTP `Write failed` | chroot bukan milik root | `chown root:root`, writable hanya subdir |
| `Connection refused` setelah fail2ban | IP terblokir | `fail2ban-client set vsftpd unbanip <ip>` |

---

# BAGIAN B — PACKET FILTERING & NAT (TOPIK 40–45)

# TOPIK 40 — PACKET FILTERING

> **Tujuan:** memahami cara kerja filtering di Linux (netfilter/nftables) dan
> perbedaan stateless vs stateful.
> **Estimasi:** 45 menit · **Lab:** LAB-4.4

## 40.1 Konsep

Linux memfilter paket di kernel melalui **netfilter**, dengan hook:

```
PREROUTING → (routing) → INPUT → proses lokal
                     └→ FORWARD → POSTROUTING
OUTPUT → POSTROUTING
```

| Tabel | Hook | Fungsi |
|---|---|---|
| `filter` | INPUT/FORWARD/OUTPUT | izinkan/tolak |
| `nat` | PREROUTING/POSTROUTING/OUTPUT | ubah alamat/port |
| `mangle` | semua | ubah header (TTL, MARK) |
| `raw` | PREROUTING/OUTPUT | bypass conntrack |
| `security` | — | MAC (jarang) |

### Ubuntu 26.04: iptables = nftables

```bash
iptables -V                 # iptables v1.8.x (nf_tables)
update-alternatives --display iptables
nft list ruleset | head
```

- `iptables` masih tersedia, tetapi **backend-nya nf_tables** (bukan legacy).
- `iptables-legacy` tidak dipakai lagi.
- `ufw` dan `firewalld` juga menulis ke nftables. **Jangan mencampur** ufw dan
  aturan iptables manual tanpa memahami konsekuensinya.
- Native nftables (`nft`) lebih disarankan untuk konfigurasi baru.

### Stateless vs stateful

| Model | Contoh | Kelemahan |
|---|---|---|
| Stateless | izinkan port 80 masuk & keluar | harus buka port balasan |
| Stateful | izinkan `ESTABLISHED,RELATED` | butuh conntrack (default aktif) |

Praktisnya selalu **stateful**.

## 40.2 Langkah Praktik

### LAB-4.4a — Orientasi (tanpa mengubah apa pun)

```bash
sudo iptables -L -n -v
sudo iptables -t nat -L -n -v
sudo nft list ruleset
sudo ss -tunap | head -20
```

> Di Ubuntu Server, `ufw` biasanya belum aktif (`inactive`). Periksa dengan
> `sudo ufw status verbose` sebelum menambah aturan manual.

### LAB-4.4b — Uji konsep dengan aturan sementara

```bash
# tolak ping (icmp echo) - uji di gw-lab
sudo iptables -I INPUT -p icmp --icmp-type echo-request -j DROP
ping -c2 192.168.10.1          # dari klien: timeout
sudo iptables -D INPUT -p icmp --icmp-type echo-request -j DROP
ping -c2 192.168.10.1          # kembali normal
```

### LAB-4.4c — Simpan & pulihkan

```bash
sudo apt install -y iptables-persistent
sudo netfilter-persistent save
sudo cat /etc/iptables/rules.v4 | head -20
sudo netfilter-persistent reload
```

## 40.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `iptables -V` | `nf_tables` |
| 2 | `nft list ruleset` | menampilkan aturan |
| 3 | DROP sementara | ping gagal |
| 4 | aturan dihapus | ping normal |
| 5 | `netfilter-persistent save` | berkas `rules.v4` terisi |

## 40.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Aturan hilang setelah reboot | belum disimpan | `netfilter-persistent save` |
| `iptables: command not found` | paket belum ada | `apt install iptables` |
| UFW dan iptables bertabrakan | dua manajer | pilih satu; `ufw disable` bila memakai iptables manual |
| `nft` menampilkan aturan ganda | sisa percobaan | `iptables -F`, hapus chain kustom |
| Tidak bisa SSH setelah DROP | urutan aturan | **selalu** izinkan SSH lebih dulu |

---

# TOPIK 41 — IPTABLES

> **Tujuan:** menguasai sintaks, urutan, penyisipan/penghapusan, dan
> penyimpanan aturan.
> **Estimasi:** 45 menit · **Lab:** LAB-4.4

## 41.1 Sintaks

```
iptables [-t tabel] <perintah> <chain> <match> -j <target>
```

| Perintah | Fungsi |
|---|---|
| `-L` | daftar aturan |
| `-A` | tambah di akhir |
| `-I <n>` | sisipkan di posisi n |
| `-D` | hapus (nomor atau spesifikasi) |
| `-R` | ganti |
| `-F` | kosongkan chain |
| `-P` | policy default |
| `-N` | buat chain kustom |
| `-X` | hapus chain kustom |
| `-Z` | reset counter |

Match umum:

| Match | Contoh |
|---|---|
| `-p` | `-p tcp`, `-p udp`, `-p icmp` |
| `-s`/`-d` | `-s 192.168.10.0/24` |
| `-i`/`-o` | `-i enp0s8` (masuk), `-o enp0s3` (keluar) |
| `--dport`/`--sport` | `--dport 443` (butuh `-p tcp/udp`) |
| `-m multiport` | `--dports 80,443` |
| `-m conntrack` | `--ctstate NEW,ESTABLISHED` |
| `-m limit` | `--limit 5/min` |
| `-m recent` | anti brute force |
| `-m comment` | `--comment "web"` |

## 41.2 Langkah Praktik

### LAB-4.4d — Latihan dasar di `gw-lab`

```bash
# lihat dengan nomor baris
sudo iptables -L INPUT -n -v --line-numbers

# tambah aturan
sudo iptables -A INPUT -p tcp --dport 22 -s 192.168.10.0/24 -j ACCEPT
sudo iptables -A INPUT -p tcp --dport 3128 -s 192.168.10.0/24 -j ACCEPT
sudo iptables -L INPUT -n -v --line-numbers

# sisipkan di posisi 1
sudo iptables -I INPUT 1 -i lo -j ACCEPT

# hapus berdasarkan nomor
sudo iptables -D INPUT 3
sudo iptables -L INPUT -n --line-numbers
```

### LAB-4.4e — Policy & pengosongan

```bash
sudo iptables -P INPUT ACCEPT
sudo iptables -P FORWARD ACCEPT
sudo iptables -P OUTPUT ACCEPT

sudo iptables -F
sudo iptables -t nat -F
sudo iptables -t mangle -F
sudo iptables -X
sudo iptables -Z
```

### LAB-4.4f — Aturan lengkap gateway (LAB-4.4 inti)

> ⚠️ **Peringatan lockout.** Aturan ini menetapkan `INPUT DROP`. Jalankan dari
> konsol VM atau siapkan rollback:
> ```bash
> sudo at now + 10 minutes <<< "iptables -P INPUT ACCEPT; iptables -F"
> ```

`/usr/local/sbin/firewall-lab.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

WAN=enp0s3
LAN=enp0s8
LANNET=192.168.10.0/24
IPT=iptables

# --- bersihkan ---
$IPT -F
$IPT -t nat -F
$IPT -t mangle -F
$IPT -X

# --- policy ---
$IPT -P INPUT   DROP
$IPT -P FORWARD DROP
$IPT -P OUTPUT  ACCEPT

# --- loopback & stateful ---
$IPT -A INPUT   -i lo -j ACCEPT
$IPT -A INPUT   -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
$IPT -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
$IPT -A INPUT   -m conntrack --ctstate INVALID -j DROP

# --- ICMP (rate limited) ---
$IPT -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/s --limit-burst 10 -j ACCEPT

# --- SSH (LAN + WAN lab) ---
$IPT -A INPUT -p tcp -s "$LANNET"     --dport 22 -j ACCEPT
$IPT -A INPUT -p tcp -s 10.0.2.0/24   --dport 22 -j ACCEPT

# --- layanan di gateway ---
$IPT -A INPUT -p tcp -s "$LANNET" --dport 3128 -j ACCEPT          # Squid
$IPT -A INPUT -p tcp -s "$LANNET" --dport 80   -j ACCEPT          # NGINX
$IPT -A INPUT -p tcp -s "$LANNET" --dport 443  -j ACCEPT
$IPT -A INPUT -p udp -s "$LANNET" --dport 53   -j ACCEPT
$IPT -A INPUT -p tcp -s "$LANNET" --dport 53   -j ACCEPT

# --- forwarding LAN -> WAN ---
$IPT -A FORWARD -i "$LAN" -o "$WAN" -s "$LANNET" \
     -m conntrack --ctstate NEW,ESTABLISHED,RELATED -j ACCEPT

# --- NAT keluar ---
$IPT -t nat -A POSTROUTING -o "$WAN" -s "$LANNET" -j MASQUERADE

# --- DNAT: publikasi web srv-app di gw:8080 ---
$IPT -t nat -A PREROUTING -i "$LAN" -p tcp --dport 8080 \
     -j DNAT --to-destination 192.168.10.10:80
$IPT -A FORWARD -i "$LAN" -o "$LAN" -p tcp -d 192.168.10.10 --dport 80 \
     -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT

# --- log paket yang ditolak (rate limited) ---
$IPT -A INPUT -m limit --limit 5/min -j LOG --log-prefix "IPT-INPUT-DROP: " --log-level 4

echo "Firewall diterapkan."
$IPT -L -n -v --line-numbers
```

```bash
sudo chmod 750 /usr/local/sbin/firewall-lab.sh
sudo sysctl -w net.ipv4.ip_forward=1
sudo /usr/local/sbin/firewall-lab.sh
sudo netfilter-persistent save
```

### LAB-4.4g — Uji

```bash
# dari client-win/client-linux
ping -c2 192.168.10.1                 # boleh
curl -sI http://192.168.10.1:3128      # Squid (407 bila auth aktif)
curl -s  http://192.168.10.1:8080/     # DNAT → srv-app:80
curl -s  https://example.com           # lewat NAT (bukan proxy) — boleh
nc -vz 192.168.10.1 3306               # harus gagal (tidak dibuka)
```

## 41.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `iptables -L -n -v` | aturan sesuai skrip |
| 2 | `iptables -t nat -L -n -v` | MASQUERADE + DNAT |
| 3 | `sysctl net.ipv4.ip_forward` | `1` |
| 4 | SSH tetap bisa | ya (jangan sampai terkunci) |
| 5 | port tak diizinkan | ditolak |
| 6 | `netfilter-persistent save` | tersimpan |

## 41.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Terkunci dari SSH | `INPUT DROP` tanpa izin 22 | konsol VM, `iptables -P INPUT ACCEPT` |
| DNAT tidak jalan | `ip_forward=0` / FORWARD DROP | aktifkan forwarding, izinkan FORWARD |
| NAT tidak jalan | `-o` interface salah | `ip route`, sesuaikan `WAN` |
| Aturan hilang setelah reboot | belum disimpan | `netfilter-persistent save` |
| `iptables: No chain/target/match` | modul belum dimuat | `modprobe nf_nat` dsb. (biasanya otomatis) |
| UFW konflik | dua manajer | `ufw disable` atau pakai ufw saja |

---

# TOPIK 42 — CHAINS

> **Tujuan:** menyusun aturan dalam chain bawaan & kustom agar mudah dibaca
> dan dirawat.
> **Estimasi:** 30 menit · **Lab:** LAB-4.4

## 42.1 Konsep

### Chain bawaan

| Chain | Tabel | Kapan |
|---|---|---|
| `PREROUTING` | nat, mangle, raw | sebelum routing |
| `INPUT` | filter, mangle | paket untuk host ini |
| `FORWARD` | filter, mangle | paket melewati host |
| `OUTPUT` | filter, nat, mangle | paket dari host ini |
| `POSTROUTING` | nat, mangle | setelah routing, sebelum keluar |

### Chain kustom

```
INPUT
 ├─ 1 ACCEPT lo
 ├─ 2 ESTABLISHED,RELATED ACCEPT
 ├─ 3 -p tcp -j TCP_SERVICES      ← lompat ke chain kustom
 └─ 4 DROP (policy)

TCP_SERVICES
 ├─ 1 --dport 22 ACCEPT
 ├─ 2 --dport 80 ACCEPT
 └─ 3 RETURN                      ← kembali ke INPUT
```

- `-j CHAIN` : lompat; jika tidak ada keputusan → `RETURN` otomatis.
- `RETURN` : kembali ke chain pemanggil (di chain bawaan = pakai policy).
- Urutan penting: aturan pertama yang **cocok & menetapkan target final**
  (ACCEPT/DROP/REJECT) mengakhiri evaluasi chain itu.

### Praktik terbaik

1. Satu chain per fungsi (`TCP_IN`, `UDP_IN`, `ICMP_IN`, `LOG_DROP`).
2. Selalu izinkan `ESTABLISHED,RELATED` lebih awal.
3. Log sebelum DROP, dengan rate limit.
4. Simpan skrip pembangun aturan di git, bukan mengetik manual.

## 42.2 Langkah Praktik

### LAB-4.4h — Refaktor ke chain kustom

```bash
sudo iptables -N TCP_IN
sudo iptables -N UDP_IN
sudo iptables -N LOG_DROP

sudo iptables -A TCP_IN -p tcp -s 192.168.10.0/24 --dport 22 -j ACCEPT
sudo iptables -A TCP_IN -p tcp -s 192.168.10.0/24 --dport 80 -j ACCEPT
sudo iptables -A TCP_IN -p tcp -s 192.168.10.0/24 --dport 443 -j ACCEPT
sudo iptables -A TCP_IN -p tcp -s 192.168.10.0/24 --dport 3128 -j ACCEPT

sudo iptables -A UDP_IN -p udp -s 192.168.10.0/24 --dport 53 -j ACCEPT

sudo iptables -A LOG_DROP -m limit --limit 5/min -j LOG --log-prefix "DROP: "
sudo iptables -A LOG_DROP -j DROP

sudo iptables -A INPUT -p tcp -j TCP_IN
sudo iptables -A INPUT -p udp -j UDP_IN
sudo iptables -A INPUT -j LOG_DROP

sudo iptables -L -n -v --line-numbers
```

Uji `RETURN`:

```bash
sudo iptables -A TCP_IN -p tcp --dport 9999 -j RETURN
sudo iptables -L TCP_IN -n --line-numbers
```

### LAB-4.4i — Simpan ke skrip

```bash
sudo iptables-save | sudo tee /etc/iptables/rules.v4 >/dev/null
sudo iptables-restore < /etc/iptables/rules.v4
```

## 42.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `iptables -L` | chain kustom tampil |
| 2 | trafik ke 22 | diterima |
| 3 | trafik ke port tak terdaftar | DROP + log |
| 4 | `iptables -L LOG_DROP -v` | counter bertambah |
| 5 | restore | aturan sama |

## 42.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Chain kustom tidak dieksekusi | tidak ada `-j CHAIN` | tambahkan lompatan dari INPUT |
| Semua ditolak | `RETURN` sebelum aturan | urutkan aturan |
| `iptables: Chain already exists` | `-N` dobel | hapus (`-F`, `-X`) atau pakai `-N` bersyarat |
| Log banjir | tanpa `-m limit` | tambahkan limit |
| `-X` gagal | chain masih dirujuk | hapus aturan yang melompat dulu |

---

# TOPIK 43 — RULE TARGETS

> **Tujuan:** memilih target yang tepat (ACCEPT, DROP, REJECT, LOG, NAT,
> REDIRECT, MARK).
> **Estimasi:** 30 menit · **Lab:** LAB-4.4

## 43.1 Tabel Target

| Target | Tabel | Efek | Kapan dipakai |
|---|---|---|---|
| `ACCEPT` | filter | loloskan | izin |
| `DROP` | filter | buang diam-diam | keamanan (klien timeout) |
| `REJECT` | filter | tolak + kirim ICMP/TCP reset | umpan balik cepat |
| `LOG` | filter | catat ke kernel log | audit (tidak menghentikan) |
| `NFLOG` | filter | kirim ke userspace | ulogd/nft |
| `SNAT` | nat | ubah source | NAT statis |
| `MASQUERADE` | nat | SNAT otomatis ke IP interface | uplink DHCP |
| `DNAT` | nat | ubah destination | port forwarding |
| `REDIRECT` | nat | arahkan ke host lokal | transparent proxy |
| `MARK` | mangle | tandai paket | routing policy/QoS |
| `RETURN` | semua | kembali ke pemanggil | sub-chain |
| `QUEUE`/`NFQUEUE` | filter | serahkan ke userspace | IDS/IPS |

Varian `REJECT`:

```bash
-j REJECT --reject-with icmp-port-unreachable   # default
-j REJECT --reject-with tcp-reset
-j REJECT --reject-with icmp-admin-prohibited
```

## 43.2 Langkah Praktik

### LAB-4.4j — Bandingkan DROP vs REJECT

```bash
# DROP: klien timeout
sudo iptables -I INPUT 1 -p tcp --dport 8081 -j DROP
time curl -s -m 3 http://192.168.10.1:8081/ || echo "timeout (DROP)"

sudo iptables -D INPUT -p tcp --dport 8081 -j DROP

# REJECT: klien langsung ditolak
sudo iptables -I INPUT 1 -p tcp --dport 8081 -j REJECT --reject-with tcp-reset
curl -s -m 3 http://192.168.10.1:8081/ || echo "reset (REJECT)"
sudo iptables -D INPUT -p tcp --dport 8081 -j REJECT --reject-with tcp-reset
```

### LAB-4.4k — REDIRECT (transparent proxy)

```bash
sudo iptables -t nat -A PREROUTING -i enp0s8 -p tcp --dport 8082 \
     -j REDIRECT --to-port 3128
# uji: permintaan ke gw:8082 masuk ke Squid
sudo iptables -t nat -D PREROUTING -i enp0s8 -p tcp --dport 8082 \
     -j REDIRECT --to-port 3128
```

### LAB-4.4l — MARK & routing policy (konsep)

```bash
sudo iptables -t mangle -A PREROUTING -s 192.168.10.101 -j MARK --set-mark 10
sudo ip rule add fwmark 10 table 100
sudo ip route add default via 192.168.10.20 table 100
ip rule show
# bersihkan
sudo ip rule del fwmark 10 table 100
sudo ip route flush table 100
```

### LAB-4.4m — Log dengan prefix

```bash
sudo iptables -I INPUT 1 -p tcp --dport 9999 \
  -m limit --limit 3/min -j LOG --log-prefix "PORT9999: " --log-level 4
sudo dmesg | tail -5
sudo journalctl -k | grep PORT9999 | tail
sudo iptables -D INPUT -p tcp --dport 9999 -m limit --limit 3/min \
  -j LOG --log-prefix "PORT9999: " --log-level 4
```

## 43.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | DROP | klien timeout |
| 2 | REJECT | koneksi ditolak cepat |
| 3 | LOG | entri kernel dengan prefix |
| 4 | REDIRECT | trafik masuk ke Squid |
| 5 | MARK | `ip rule` menampilkan aturan |
| 6 | SNAT/MASQUERADE | IP sumber berubah (`tcpdump`) |

## 43.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `REJECT` tidak cocok | target hanya di tabel filter | pindahkan ke chain filter |
| Log tidak muncul | `dmesg`/rsyslog level | cek `journalctl -k`, `rsyslog` |
| MARK hilang | tabel mangle tidak dipakai | pastikan `-t mangle` |
| REDIRECT tidak jalan | paket tidak melewati PREROUTING lokal | uji dari host lain, bukan localhost |
| SNAT tidak berlaku | ditimpa MASQUERADE | urutan & `-o` interface |

---

# TOPIK 44 — CONNECTION TRACKING

> **Tujuan:** memanfaatkan conntrack untuk firewall stateful dan mendiagnosis
> koneksi.
> **Estimasi:** 30 menit · **Lab:** LAB-4.5

## 44.1 Konsep

| State | Arti |
|---|---|
| `NEW` | paket pertama koneksi |
| `ESTABLISHED` | bagian dari koneksi yang sudah terlihat dua arah |
| `RELATED` | koneksi turunan (FTP data, ICMP error) |
| `INVALID` | tidak cocok dengan state mana pun (buang) |
| `UNTRACKED` | di-bypass (`raw`/`notrack`) |

Perintah & berkas:

```bash
conntrack -L
conntrack -L -p tcp --dport 3128
conntrack -E                 # event stream
cat /proc/sys/net/netfilter/nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max
```

## 44.2 Langkah Praktik

### LAB-4.5a — Amati state

```bash
sudo apt install -y conntrack
# buka koneksi dari klien
curl -sI http://192.168.10.1:8080/ >/dev/null
sudo conntrack -L | grep -E '3128|8080' | head
sudo conntrack -E -p tcp --dport 8080 &
sleep 5; kill %1
```

### LAB-4.5b — Aturan stateful minimal

```bash
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

### LAB-4.5c — FTP melalui NAT (RELATED)

FTP aktif/pasif memakai koneksi data turunan. Kernel butuh helper:

```bash
# cek helper
cat /proc/sys/net/netfilter/nf_conntrack_helper      # biasanya 0 (aman)
sudo modprobe nf_conntrack_ftp
sudo sysctl net.netfilter.nf_conntrack_helper=1      # aktifkan helper otomatis (lab)

# atau izinkan helper secara eksplisit
sudo iptables -A FORWARD -p tcp -m helper --helper ftp -j ACCEPT

sudo conntrack -L | grep ftp
```

> Biarkan `nf_conntrack_helper=0` di produksi dan gunakan aturan eksplisit
> (`-m helper`) atau FTPS/SFTP untuk menghindari risiko keamanan helper.

### LAB-4.5d — Kapasitas conntrack

```bash
sysctl net.netfilter.nf_conntrack_max
# naikkan bila perlu (server sibuk)
echo 'net.netfilter.nf_conntrack_max = 262144' | \
  sudo tee /etc/sysctl.d/99-conntrack.conf
sudo sysctl --system
```

## 44.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `conntrack -L` | entri `ESTABLISHED` |
| 2 | `conntrack -E` | event `NEW`/`DESTROY` |
| 3 | INVALID drop | counter bertambah |
| 4 | FTP lewat NAT | koneksi data berhasil |
| 5 | `nf_conntrack_count` < max | tidak penuh |

## 44.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Operation not permitted` | bukan root | `sudo` |
| Tabel penuh (`nf_conntrack: table full`) | max kecil/Serangan | naikkan max, aktifkan limit |
| FTP data gagal | helper tidak aktif | `modprobe nf_conntrack_ftp`, aturan `-m helper` |
| Koneksi "nyangkut" | timeout lama | turunkan `nf_conntrack_tcp_timeout_established` |
| Aturan ESTABLISHED tidak bekerja | conntrack dimatikan (`raw`) | periksa tabel `raw`/`notrack` |

---

# TOPIK 45 — NETWORK ADDRESS TRANSLATION (NAT)

> **Tujuan:** membangun NAT keluar (masquerade), port forwarding (DNAT), dan
> memahami hairpin NAT.
> **Estimasi:** 45 menit · **Lab:** LAB-4.5

## 45.1 Konsep

| Jenis | Arah | Contoh |
|---|---|---|
| **SNAT** | ubah source | kantor → internet dengan IP publik tetap |
| **MASQUERADE** | SNAT otomatis | uplink DHCP/PPPoE |
| **DNAT** | ubah destination | publikasi server internal |
| **PAT/NAPT** | ubah port juga | banyak klien satu IP |
| **Hairpin/NAT loopback** | klien internal akses IP publik sendiri | butuh SNAT tambahan |

Syarat NAT: `net.ipv4.ip_forward=1` + aturan `FORWARD` yang mengizinkan.

## 45.2 Langkah Praktik

### LAB-4.5e — Aktifkan forwarding permanen

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward
```

### LAB-4.5f — NAT keluar (sudah ada di skrip Topik 41)

```bash
sudo iptables -t nat -A POSTROUTING -o enp0s3 -s 192.168.10.0/24 -j MASQUERADE
sudo iptables -t nat -L POSTROUTING -n -v
```

Uji & bukti:

```bash
# dari client-linux
curl -s https://ifconfig.me || curl -s http://checkip.amazonaws.com
# dari gw, lihat terjemahan alamat
sudo conntrack -L | grep -m3 192.168.10.102
sudo tcpdump -ni enp0s3 -c 5 'tcp port 443'
```

### LAB-4.5g — DNAT / port forwarding

Publikasi web `srv-app` melalui gateway port 8080 (sudah di skrip):

```bash
sudo iptables -t nat -A PREROUTING -i enp0s8 -p tcp --dport 8080 \
     -j DNAT --to-destination 192.168.10.10:80
sudo iptables -A FORWARD -i enp0s8 -o enp0s8 -p tcp -d 192.168.10.10 \
     --dport 80 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
```

```bash
# dari klien
curl -sI http://192.168.10.1:8080/ | head -3
# dari gw
sudo conntrack -L -p tcp --dport 80 | grep 192.168.10.10
```

Publikasi SSH server internal (contoh, hati-hati):

```bash
sudo iptables -t nat -A PREROUTING -i enp0s8 -p tcp --dport 2222 \
     -j DNAT --to-destination 192.168.10.10:22
sudo iptables -A FORWARD -p tcp -d 192.168.10.10 --dport 22 \
     -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
ssh -p 2222 student@192.168.10.1
```

### LAB-4.5h — Hairpin NAT

Bila klien internal mengakses `IP-publik:8080` (bukan IP gateway langsung),
paket DNAT perlu di-SNAT agar balasannya kembali lewat gateway:

```bash
sudo iptables -t nat -A POSTROUTING -s 192.168.10.0/24 -d 192.168.10.10 \
     -p tcp --dport 80 -j MASQUERADE
```

### LAB-4.5i — Ekuivalen nftables (opsional)

```bash
sudo nft add table ip nat
sudo nft 'add chain ip nat postrouting { type nat hook postrouting priority 100; }'
sudo nft add rule ip nat postrouting oifname "enp0s3" masquerade
sudo nft add table ip filter
sudo nft 'add chain ip filter forward { type filter hook forward priority 0; policy drop; }'
sudo nft add rule ip filter forward ct state established,related accept
sudo nft list ruleset
```

### LAB-4.5j — Uji akhir menyeluruh

| Uji | Perintah (dari klien) | Harapan |
|---|---|---|
| Internet | `curl -sI https://example.com` | 200 |
| Proxy | `curl -x http://192.168.10.1:3128 ...` | 407/200 |
| Web publik | `curl -I http://192.168.10.1:8080/` | 200 |
| DNS | `dig @192.168.10.10 lab.local` | NOERROR |
| Port tertutup | `nc -vz 192.168.10.1 3306` | gagal |
| SSH internal | `ssh -p 2222 student@192.168.10.1` | prompt login |

## 45.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `sysctl net.ipv4.ip_forward` | 1 |
| 2 | `iptables -t nat -L -n -v` | MASQUERADE & DNAT |
| 3 | klien dapat internet | ya |
| 4 | DNAT 8080 | halaman Apache |
| 5 | hairpin | berhasil dari klien internal |
| 6 | `iptables-save` | aturan tersimpan |

## 45.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Klien tanpa internet | forwarding 0 | `sysctl -w net.ipv4.ip_forward=1` |
| NAT tidak aktif | `-o` interface salah | cek `ip route get 1.1.1.1` |
| DNAT tidak menjawab | FORWARD DROP | tambahkan aturan FORWARD |
| Balasan asimetris | rute server internal salah | gateway server harus `192.168.10.1` |
| Hairpin gagal | tanpa SNAT | tambahkan aturan POSTROUTING |
| Aturan hilang | belum disimpan | `netfilter-persistent save` |

---

# BAGIAN C — ZIMBRA MAIL SERVER (TOPIK 46–51)

> ⚠️ **Batas dukungan versi.** Zimbra Collaboration 10.1.x mendukung Ubuntu
> 18.04, 20.04, 22.04, dan 24.04 LTS (GA sejak 10.1.17). **Ubuntu 26.04 belum
> didukung.** Karena itu VM `mail` di lab memakai **Ubuntu 24.04 LTS**. Jangan
> memaksa instalasi di 26.04 untuk produksi.

# TOPIK 46 — ARSITEKTUR ZIMBRA

> **Tujuan:** memahami komponen Zimbra dan persyaratan server sebelum instalasi.
> **Estimasi:** 45 menit

## 46.1 Konsep

Zimbra adalah paket kolaborasi lengkap: email, kalender, kontak, tugas, chat,
drive (edisi tertentu). Semua komponen berjalan di `/opt/zimbra` dengan user
`zimbra`.

| Komponen | Isi | Port |
|---|---|---|
| **LDAP** (OpenLDAP) | direktori akun, domain, COS, konfigurasi global | 389, 636 |
| **Mailbox (store)** | `mailboxd` (Java/Jetty), MySQL per mailbox, Lucene index | 8080, 8443 |
| **MTA** | Postfix + Amavis + ClamAV + SpamAssassin + OpenDKIM | 25, 465, 587 |
| **Proxy** | NGINX + memcached (IMAP/POP3/HTTP) | 80, 443, 143, 993, 110, 995, 7110, 7143 |
| **Logger** | rsyslog + log aggregation | 514 (internal) |
| **Spell** | Aspell | — |
| **SNMP** | monitoring | 161 |
| **LMTP** | pengantaran ke mailbox | 7025 |

### Single-server vs multi-server

```
Single-server (lab):
┌───────────────────────────────────────────┐
│ mail.lab.local                            │
│ LDAP + Store + MTA + Proxy + Logger       │
└───────────────────────────────────────────┘

Multi-server (produksi):
┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
│ LDAP    │  │ MTA     │  │ Mailbox │  │ Proxy   │
│ (2x)    │  │ (2x)    │  │ Store   │  │ (2x)    │
└─────────┘  └─────────┘  └─────────┘  └─────────┘
                    └─────── Logger ───────┘
```

### Persyaratan DNS untuk mail

| Record | Contoh | Fungsi |
|---|---|---|
| `A` | `mail.lab.local → 192.168.10.20` | host mail |
| `MX` | `lab.local MX 10 mail.lab.local.` | tujuan email domain |
| `PTR` | `20 → mail.lab.local.` | reverse (anti-spam) |
| `TXT` SPF | `"v=spf1 mx -all"` | otorisasi pengirim |
| `TXT` DKIM | `default._domainkey...` | tanda tangan email |
| `TXT` DMARC | `_dmarc...` | kebijakan |

## 46.2 Persiapan (checklist)

| Item | Perintah/verifikasi |
|---|---|
| OS | `lsb_release -a` → Ubuntu 24.04 LTS |
| RAM | `free -h` → ≥ 8 GB |
| Disk | `df -h /opt` → ≥ 30 GB bebas |
| FQDN | `hostname -f` → `mail.lab.local` |
| `/etc/hosts` | `192.168.10.20 mail.lab.local mail` |
| DNS | `dig mx lab.local`, `dig -x 192.168.10.20` |
| Port bebas | `ss -tlnp \| grep -E ':25\|:80\|:443'` |
| Tanpa MTA/web server lain | `systemctl status postfix apache2` |
| AppArmor | `systemctl status apparmor` (Zimbra minta dimatikan) |
| Waktu | `timedatectl` sinkron |
| `nc` | `apt install -y netcat-openbsd` |

## 46.3 Verifikasi

```bash
hostname -f
dig +short mx lab.local
dig +short -x 192.168.10.20
free -h | head -2
df -h /opt
ss -tlnp | grep -E ':25|:80|:443|:389|:3306' || echo "port bersih"
```

---

# TOPIK 47 — INSTALASI DAN KONFIGURASI ZIMBRA

> **Tujuan:** memasang Zimbra Collaboration single-server dengan benar.
> **Estimasi:** 60 menit · **Lab:** LAB-4.6 (demo terpandu)

## 47.1 Persiapan sistem (Ubuntu 24.04)

```bash
# 1. hostname & hosts
sudo hostnamectl set-hostname mail.lab.local
sudo tee /etc/hosts >/dev/null <<'EOF'
127.0.0.1       localhost
127.0.1.1       mail.lab.local mail
192.168.10.20   mail.lab.local mail
192.168.10.10   srv-app.lab.local srv-app
192.168.10.1    gw.lab.local gw
EOF

# 2. DNS resolver ke BIND lab
sudo rm -f /etc/resolv.conf
printf 'nameserver 192.168.10.10\nsearch lab.local\n' | sudo tee /etc/resolv.conf
sudo chattr +i /etc/resolv.conf

# 3. matikan layanan yang bertabrakan
sudo systemctl disable --now postfix apache2 2>/dev/null || true
sudo apt remove --purge -y postfix apache2 2>/dev/null || true

# 4. AppArmor (diminta dokumentasi Zimbra untuk Ubuntu)
sudo systemctl disable --now apparmor 2>/dev/null || true

# 5. firewall: matikan atau buka port
sudo ufw disable 2>/dev/null || true

# 6. prasyarat dasar
sudo apt update
sudo apt install -y netcat-openbsd rsync sudo sqlite3 libgmp10 libpcre2-8-0 \
                    libstdc++6 libxml2 libidn12 curl wget
```

> Bila installer melaporkan pustaka yang kurang, **ikuti pesannya** — daftar
> prasyarat dapat berubah antar patch Zimbra. Jangan menebak.

```bash
# 7. verifikasi
hostname -f                     # mail.lab.local
dig +short mail.lab.local       # 192.168.10.20
dig +short mx lab.local         # 10 mail.lab.local.
ip -4 addr show | grep 192.168.10.20
```

## 47.2 Unduh & ekstrak

```bash
cd /tmp
# Open Source Edition (contoh nama berkas; sesuaikan versi terbaru)
# wget https://files.zimbra.com/downloads/10.1.0_GA/zcs-10.1.0_GA_XXXX.UBUNTU24_64.tgz
ls -lh zcs-*.tgz
tar xzf zcs-*.tgz
cd zcs-*/
ls
```

> Untuk Network Edition (dengan `zmbackup`), gunakan paket berlisensi/trial dari
> portal Zimbra. Tanpa lisensi, fitur backup NE tidak aktif.

## 47.3 Jalankan installer

```bash
sudo ./install.sh --help | head -40
sudo ./install.sh
```

Alur menu (ringkas):

1. **License Agreement** → `y`.
2. **Select the packages**: minimal `zimbra-core`, `zimbra-ldap`,
   `zimbra-logger`, `zimbra-mta`, `zimbra-snmp`, `zimbra-store`,
   `zimbra-apache`, `zimbra-spell`, `zimbra-proxy`, `zimbra-memcached`.
   (Angka dapat berbeda antar versi — baca daftar yang tampil.)
3. **Install system jar files** → `y`.
4. **Store configuration**:
   - `1) Common Configuration` → hostname `mail.lab.local`, domain `lab.local`,
     password LDAP (biarkan dibuat otomatis), timezone `Asia/Jakarta`.
   - `3) zimbra-store` → **Admin Password** (gunakan `Zimbra#2026` untuk lab),
     "Create Domain: yes", "Create Admin User: yes".
   - `r` untuk kembali, `a` untuk apply.
5. **Save configuration** → `y` (tersimpan di `/opt/zimbra/conf/zcs.conf`).
6. **The system will be modified. Continue?** → `y`.
7. Tunggu 5–15 menit.

Bila sistem operasi tidak dikenali (mis. memaksa di 26.04):

```bash
sudo ./install.sh --platform-override    # TIDAK didukung untuk produksi
```

## 47.4 Pasca-instalasi

```bash
su - zimbra
zmcontrol status
zmcontrol -v
zmprov gs mail.lab.local | grep -Ei 'Hostname|Version'
zmprov gacf | grep -i 'zimbraMailMode' | head
exit
```

Status yang diharapkan:

```
amavis               Running
antispam             Running
antivirus            Running
ldap                 Running
logger               Running
mailbox              Running
memcached            Running
mta                  Running
opendkim             Running
proxy                Running
snmp                 Running
spell                Running
stats                Running
zmconfigd            Running
```

Uji cepat:

```bash
dig +short mx lab.local
nc -vz 192.168.10.20 25
curl -kI https://mail.lab.local/ | head -3
curl -kI https://mail.lab.local:7071/ | head -3
```

## 47.5 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `hostname -f` | `mail.lab.local` |
| 2 | `zmcontrol status` | semua `Running` |
| 3 | port 25/443/7071 | terbuka |
| 4 | webmail | halaman login |
| 5 | admin console | halaman login admin |
| 6 | `zmprov gs` | data server benar |

## 47.6 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Installer berhenti di cek DNS | MX/A/PTR salah | perbaiki zona, `dig` ulang |
| `no such file libidn11.so` | prasyarat | pasang paket yang diminta installer |
| `Port 25 already in use` | postfix sistem | `apt remove postfix`, `ss -tlnp` |
| `LDAP failed to start` | hostname tidak konsisten | `/etc/hosts`, `hostname -f` |
| `mailboxd` mati | RAM kurang | tambah RAM ≥ 8 GB, cek `mailbox.log` |
| Admin console 404 | proxy belum jalan | `zmcontrol restart`, cek `nginx.log` |
| Jam tidak sinkron | TLS/otentikasi gagal | `timedatectl`, chrony |

---

# TOPIK 48 — ZIMBRA COLLABORATION SUITE

> **Tujuan:** mengelola domain, akun, alias, distribusi, COS, dan kuota lewat
> CLI.
> **Estimasi:** 45 menit · **Lab:** LAB-4.7

## 48.1 Konsep

| Objek | Perintah |
|---|---|
| Domain | `zmprov cd`, `zmprov gd`, `zmprov gald` |
| Akun | `zmprov ca`, `zmprov ma`, `zmprov da`, `zmprov gaa` |
| Alias | `zmprov aal`, `zmprov raal` |
| Distribution list | `zmprov cdl`, `zmprov adlm`, `zmprov gdlm` |
| COS (Class of Service) | `zmprov gc`, `zmprov mc`, `zmprov ccos` |
| Kuota | `zmprov ma ... zimbraMailQuota`, `zmprov gqu` |
| Password | `zmprov sp` |
| Admin | `zmprov ma ... zimbraIsAdminAccount TRUE` |

Semua perintah dijalankan sebagai user `zimbra`:

```bash
su - zimbra
zmprov ga budi@lab.local
```

## 48.2 Langkah Praktik

### LAB-4.7a — Domain & akun

```bash
su - zimbra

zmprov cd lab.local
zmprov gd lab.local | grep -Ei 'domainName|zimbraMailStatus'

zmprov ca budi@lab.local 'Mail#2026' cn 'Budi Santoso' displayName 'Budi Santoso'
zmprov ca siti@lab.local 'Mail#2026' cn 'Siti Aminah' displayName 'Siti Aminah'
zmprov ca dewi@lab.local 'Mail#2026' cn 'Dewi Lestari' displayName 'Dewi Lestari'

zmprov gaa
zmprov ga budi@lab.local | grep -Ei 'mail|displayName|quota'
```

### LAB-4.7b — Alias & distribution list

```bash
zmprov aal budi@lab.local budisantoso@lab.local
zmprov aal budi@lab.local helpdesk@lab.local

zmprov cdl it@lab.local
zmprov adlm it@lab.local budi@lab.local
zmprov adlm it@lab.local dewi@lab.local
zmprov gdlm it@lab.local

# kirim ke DL
echo "Uji distribusi" | mail -s "Test IT" it@lab.local
```

### LAB-4.7c — Kuota & COS

```bash
zmprov gc default | grep -i quota
zmprov mc default zimbraMailQuota 1073741824      # 1 GB

zmprov ma siti@lab.local zimbraMailQuota 536870912 # 512 MB

zmprov gqu mail.lab.local
```

### LAB-4.7d — Reset password & nonaktifkan akun

```bash
zmprov sp dewi@lab.local 'Baru#2026'
zmprov ma dewi@lab.local zimbraAccountStatus closed     # nonaktif
zmprov ma dewi@lab.local zimbraAccountStatus active     # aktifkan

zmprov da dewi@lab.local                                 # hapus (hati-hati)
```

### LAB-4.7e — Uji kirim/terima

```bash
# dari mail server
su - zimbra -c "echo 'Halo dari Zimbra' | mail -s 'Uji' siti@lab.local"

# cek antrean
su - zimbra -c "postqueue -p"

# cek mailbox via CLI
su - zimbra -c "zmmailbox -z -m siti@lab.local search -l 10 'in:inbox'"
su - zimbra -c "zmmailbox -z -m siti@lab.local getAllFolders"
```

Atau login webmail `https://mail.lab.local` sebagai `siti@lab.local`.

## 48.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `zmprov gaa` | 3 akun |
| 2 | alias | `zmprov ga budi@lab.local \| grep -i alias` |
| 3 | DL | `zmprov gdlm it@lab.local` |
| 4 | kuota | `zmprov gqu` menampilkan limit |
| 5 | kirim email | masuk inbox |
| 6 | password baru | login berhasil |

## 48.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `ERROR: account.INVALID_ATTR_NAME` | atribut salah | `zmprov desc -a <attr>` |
| `account.NO_SUCH_DOMAIN` | domain belum dibuat | `zmprov cd lab.local` |
| Email tidak terkirim | MTA/DNS | `postqueue -p`, cek `/var/log/zimbra.log` |
| Login webmail gagal | password/akun closed | `zmprov sp`, cek status |
| Kuota tidak berubah | COS vs akun | set di akun (`zmprov ma`) |

---

# TOPIK 49 — ZIMBRA ADMIN CONSOLE

> **Tujuan:** mengelola Zimbra lewat GUI dan memahami setelan global penting.
> **Estimasi:** 30 menit · **Lab:** LAB-4.7

## 49.1 Akses

```
https://mail.lab.local:7071
```

Login: `admin@lab.local` / `Zimbra#2026`.

> Sertifikat self-signed → browser memperingatkan. Terima untuk lab, atau
> pasang CA internal (lihat Topik 50).

## 49.2 Menu utama

| Menu | Fungsi |
|---|---|
| **Home** | ringkasan server, mailbox, antrean |
| **Configure → Class of Service** | kebijakan default per kelas user |
| **Configure → Domains** | domain, GAL, virtual host |
| **Configure → Servers** | layanan per server, MTA, proxy |
| **Configure → Global Settings** | setelan seluruh sistem |
| **Manage → Accounts** | tambah/edit/hapus akun, kuota, aliases |
| **Manage → Distribution Lists** | milis internal |
| **Manage → Resources** | ruang rapat, peralatan |
| **Tools & Migration** | import/export, cert, backup (NE) |
| **Monitor** | statistik, antrean, log |

## 49.3 Langkah Praktik

### LAB-4.7f — Eksplorasi terpandu

1. **Manage → Accounts** → cari `budi@lab.local` → lihat tab *General*,
   *Mail*, *Aliases*, *Member Of*.
2. Ubah kuota via GUI (Mail tab) → bandingkan dengan `zmprov gqu`.
3. **Configure → Class of Service → default** → periksa *Advanced → Quota*.
4. **Monitor → Server Statistics** → lihat grafik message count/volume.
5. **Configure → Global Settings → MTA** → periksa `zimbraMtaMyHostname`.
6. **Tools → Certificates** (NE) atau `zmcertmgr` (CLI).

### LAB-4.7g — Bandingkan GUI vs CLI

```bash
# GUI mengubah → verifikasi via CLI
su - zimbra -c "zmprov ga budi@lab.local | grep -i quota"
su - zimbra -c "zmprov gcf zimbraMailQuota"
```

## 49.4 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | login admin | berhasil |
| 2 | daftar akun | 3 akun tampil |
| 3 | ubah kuota | tercermin di CLI |
| 4 | statistik | grafik muncul |
| 5 | logout | sesi berakhir |

## 49.5 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| 7071 tidak bisa dibuka | service mailboxd/proxy | `zmcontrol status` |
| Login admin gagal | bukan admin / password | `zmprov ma admin@lab.local zimbraIsAdminAccount TRUE` |
| Halaman kosong | sertifikat/JS diblokir | terima sertifikat, coba mode incognito |
| Perubahan tidak tersimpan | sesi kedaluwarsa | login ulang |

---

# TOPIK 50 — ZIMBRA COLLABORATION SYSTEM

> **Tujuan:** mengoperasikan Zimbra sehari-hari: layanan, log, antrean,
> sertifikat, dan pemeliharaan.
> **Estimasi:** 30 menit · **Lab:** LAB-4.7

## 50.1 Konsep

| Area | Perintah/Path |
|---|---|
| Layanan | `zmcontrol status\|start\|stop\|restart` |
| Mailbox | `zmmailboxdctl status\|restart` |
| MTA | `postfix status`, `postqueue -p`, `postsuper` |
| LDAP | `ldap status` (via `zmcontrol`), `zmslapcat` |
| Log | `/opt/zimbra/log/mailbox.log`, `/var/log/zimbra.log`, `audit.log` |
| Antrean | `postqueue -p`, `qmHandle` (NE) |
| Trace | `zmmsgtrace -s pengirim -r penerima` |
| Sertifikat | `zmcertmgr viewdeployedcrt`, `zmcertmgr deploycrt` |
| Config | `zmprov gs`, `zmprov gacf`, `zmlocalconfig` |
| Versi | `zmcontrol -v` |

## 50.2 Langkah Praktik

### LAB-4.7h — Operasi layanan

```bash
su - zimbra
zmcontrol status
zmmailboxdctl status
postfix status
zmcontrol restart          # hati-hati: semua layanan berhenti sesaat
zmcontrol status
```

### LAB-4.7i — Log & antrean

```bash
su - zimbra
tail -50 /opt/zimbra/log/mailbox.log
tail -50 /var/log/zimbra.log | grep -i -E 'postfix|amavis|error'
tail -20 /opt/zimbra/log/audit.log

postqueue -p
# hapus pesan tertentu (hati-hati)
# postsuper -d <QUEUE_ID>
# kosongkan seluruh antrean (HATI-HATI)
# postsuper -d ALL

zmmsgtrace -s budi@lab.local -r siti@lab.local | tail -20
```

### LAB-4.7j — Konfigurasi & sertifikat

```bash
su - zimbra
zmprov gs mail.lab.local | grep -Ei 'zimbraMtaMyHostname|zimbraSmtpHostname'
zmlocalconfig | grep -Ei 'smtp|mysql' | head -10

zmcertmgr viewdeployedcrt
# ganti sertifikat self-signed dengan CA internal (contoh alur):
# 1) siapkan cert + key + chain
# 2) zmcertmgr verifycrt comm /opt/zimbra/ssl/zimbra/commercial/commercial.key cert.pem chain.pem
# 3) zmcertmgr deploycrt comm cert.pem chain.pem
# 4) zmcontrol restart
```

### LAB-4.7k — Pemeliharaan rutin (checklist)

| Tugas | Perintah | Frekuensi |
|---|---|---|
| Cek layanan | `zmcontrol status` | harian |
| Cek antrean | `postqueue -p` | harian |
| Cek disk `/opt/zimbra` | `df -h` | harian |
| Cek log error | `grep -i error /var/log/zimbra.log` | harian |
| Update patch | installer/patch Zimbra | bulanan |
| Backup | lihat Topik 51 | harian |
| Uji restore | `zmrestore` / snapshot | kuartal |
| Cek sertifikat | `zmcertmgr viewdeployedcrt` | bulanan |

## 50.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `zmcontrol status` | semua Running |
| 2 | `postqueue -p` | antrean kosong |
| 3 | log terbaru | kegiatan terekam |
| 4 | `zmmsgtrace` | jejak pesan |
| 5 | `zmcertmgr viewdeployedcrt` | sertifikat & masa berlaku |

## 50.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Layanan `Stopped` | RAM/disk/konfigurasi | `mailbox.log`, `df -h`, `dmesg` |
| Antrean menumpuk | DNS/MTA tujuan | `postqueue -p`, cek `zimbra.log` |
| Email ditolak (spam) | SPF/DKIM/DNSBL | periksa TXT, `amavis` log |
| Sertifikat kedaluwarsa | belum diperbarui | `zmcertmgr deploycrt`, restart |
| Disk penuh | log/mailbox | bersihkan log lama, tambah disk |

---

# TOPIK 51 — BACKUP & RESTORE ZIMBRA

> **Tujuan:** memahami perbedaan backup Network Edition vs Open Source, lalu
> melakukan backup dan restore yang teruji.
> **Estimasi:** 60 menit · **Lab:** LAB-4.8

## 51.1 Konsep

| Edisi | Alat backup | Keterangan |
|---|---|---|
| **Network Edition (NE)** | `zmbackup`, `zmschedulebackup`, `zmrestore` | backup online (auto-group), full/incremental |
| **Open Source Edition (OSE)** | tidak ada alat bawaan | gunakan snapshot VM/LVM + salinan `/opt/zimbra` (offline) |

> ⚠️ `zmbackup` **hanya** tersedia di Network Edition (butuh lisensi; tersedia
> trial 30 hari untuk lab).

Jenis backup NE:

| Jenis | Isi | Ukuran |
|---|---|---|
| **Full** | semua mailbox + metadata | besar |
| **Incremental** | perubahan sejak backup terakhir | kecil |
| **Auto-group** | pengelompokan incremental di antara full | menengah |

Lokasi default: `/opt/zimbra/backup/sessions/`. Log: `/opt/zimbra/log/`.

## 51.2 Langkah Praktik — Network Edition

### LAB-4.8a — Jadwal default

```bash
su - zimbra
zmschedulebackup -q          # query: tampilkan jadwal aktif
zmschedulebackup -s          # simpan jadwal ke berkas teks
zmschedulebackup -h | head -30

# default: full Sabtu 01:00, incremental Minggu–Jumat 01:00,
# penghapusan sesi lama harian 00:00 (retensi 1 bulan)
# kembalikan ke jadwal default bila berantakan:
# zmschedulebackup -D
```

### LAB-4.8b — Backup manual

```bash
su - zimbra
zmbackup -f -a all -s mail.lab.local          # full semua akun
zmbackup -i -a all -s mail.lab.local          # incremental
zmbackupquery                                  # daftar sesi backup
zmbackupquery -v                               # detail
```

### LAB-4.8c — Simulasi kehilangan data & restore

```bash
# 1. hapus beberapa email di mailbox budi (via webmail/CLI)
su - zimbra -c "zmmailbox -z -m budi@lab.local emptyFolder /Inbox"

# 2. restore AMAN: buat akun baru berprefix, akun asli tidak disentuh
su - zimbra
zmrestore -a budi@lab.local -ca -pre restore_ -s mail.lab.local
zmrestorestatus
zmprov gaa | grep restore

# 3. verifikasi isi akun hasil restore
zmmailbox -z -m restore_budi@lab.local search -l 10 'in:inbox'

# 4. bila data lama memang harus kembali ke akun asli,
#    lakukan restore in-place (TANPA -ca) setelah yakin:
# zmrestore -a budi@lab.local -s mail.lab.local
```

| Opsi `zmrestore` | Arti |
|---|---|
| `-a` | akun target (`all` untuk semua) |
| `-ca` | buat akun **baru** dengan nama berprefix; akun asli tidak ditimpa |
| `-pre` | prefix nama akun hasil restore (mis. `restore_` → `restore_budi@lab.local`) |
| tanpa `-ca` | restore **in-place** ke akun asli (menimpa isi saat ini) |
| `-s` | server sumber backup |
| `-lb` | last backup sebelum tanggal |
| `-rf` | restore full |

### LAB-4.8d — Retensi

```bash
su - zimbra
zmbackup -del 30d        # hapus sesi backup > 30 hari
zmbackupquery
```

## 51.3 Langkah Praktik — Open Source Edition (alternatif)

### LAB-4.8e — Backup offline + snapshot

> Lakukan pada jendela maintenance.

```bash
# 1. hentikan layanan (konsisten)
su - zimbra -c "zmcontrol stop"
zmcontrol status

# 2. dump LDAP (opsional, untuk restore granular)
su - zimbra -c "zmslapcat /opt/zimbra/backup/ldap-$(date +%F)"

# 3. snapshot LVM (lebih disarankan daripada tar hidup)
sudo lvcreate -L 10G -s -n zimbradata /dev/ubuntu-vg/ubuntu-lv
sudo mkdir -p /mnt/zsnap
sudo mount -o ro /dev/ubuntu-vg/zimbradata /mnt/zsnap
sudo tar -czf /backup/zimbra-$(date +%F).tar.gz -C /mnt/zsnap opt/zimbra
sudo umount /mnt/zsnap
sudo lvremove -y /dev/ubuntu-vg/zimbradata

# 4. snapshot VM dari hypervisor (langkah kedua)
# 5. jalankan kembali
su - zimbra -c "zmcontrol start"
su - zimbra -c "zmcontrol status"
```

### LAB-4.8f — Restore OSE (uji di VM klon)

```bash
# di VM uji dengan versi Zimbra sama
su - zimbra -c "zmcontrol stop"
sudo mv /opt/zimbra /opt/zimbra.rusak
sudo tar -xzf /backup/zimbra-YYYY-MM-DD.tar.gz -C /
sudo chown -R zimbra:zimbra /opt/zimbra
su - zimbra -c "zmcontrol start"
su - zimbra -c "zmcontrol status"
su - zimbra -c "zmprov gaa"
```

> Restore ke versi Zimbra berbeda **tidak didukung**; samakan versi/patch
> terlebih dahulu.

## 51.4 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `zmbackupquery` | sesi backup terdaftar |
| 2 | ukuran backup | wajar, bertambah |
| 3 | restore akun | akun baru `restore_budi@lab.local` berisi email lama |
| 4 | `zmrestorestatus` | `completed` |
| 5 | OSE: `zmcontrol status` setelah restore | semua Running |
| 6 | login webmail | email tersedia |

## 51.5 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `zmbackup: command not found` | edisi OSE | gunakan snapshot (51.3) |
| `license` error | lisensi NE tidak valid | pasang lisensi/trial |
| Backup lambat | I/O/disk penuh | cek `df`, `iostat`, jadwalkan malam |
| Restore tidak menemukan sesi | `-s`/tanggal salah | `zmbackupquery -v` |
| Restore menimpa data asli | dijalankan tanpa `-ca` (in-place) | uji dulu dengan `-ca -pre`, bandingkan, baru restore in-place |
| OSE restore gagal start | permission/versi | `chown -R zimbra:zimbra`, samakan versi |
| Disk penuh saat backup | retensi | `zmbackup -del`, hapus sesi lama |

---

# LAB HARIAN & PENILAIAN HARI 4

## Daftar Lab

| Kode | Judul | Bukti |
|---|---|---|
| LAB-4.1 | vsftpd + FTPS dasar | `curl --ftp-ssl`, log transfer |
| LAB-4.2 | Anonymous, permission, umask | uji upload/hapus, `ls -l` |
| LAB-4.3 | Virtual user, TLS wajib, fail2ban, SFTP | `lftp` per user, status jail |
| LAB-4.4 | iptables: chain, target, aturan gateway | `iptables -L -n -v`, uji port |
| LAB-4.5 | Conntrack + NAT + DNAT + hairpin | `conntrack -L`, `curl :8080` |
| LAB-4.6 | Instalasi Zimbra + `zmcontrol status` | status semua Running |
| LAB-4.7 | `zmprov`, admin console, sistem | akun, DL, kuota, log |
| LAB-4.8 | Backup & restore Zimbra | `zmbackupquery`, hasil restore |

## Kuis Hari 4 (5 soal)

1. Mengapa FTP pasif membutuhkan rentang port yang dibuka di firewall?
2. Apa perbedaan `DNAT` dan `REDIRECT` pada tabel `nat`?
3. Mengapa aturan `ESTABLISHED,RELATED` diletakkan di awal chain?
4. Mengapa `zmbackup` tidak tersedia di Zimbra Open Source Edition?
5. Apa risiko menjalankan `iptables -P INPUT DROP` tanpa aturan SSH?

<details>
<summary>Kunci jawaban (untuk instruktur)</summary>

1. Pada mode pasif, server membuka port data acak dan klien menghubunginya;
   tanpa rentang port yang diizinkan (dan `pasv_address` yang benar), koneksi
   data gagal/timeout.
2. `DNAT` mengubah alamat tujuan (bisa ke host lain) sehingga paket diteruskan;
   `REDIRECT` mengubah tujuan ke **host lokal** (port lain di mesin yang sama),
   dipakai untuk transparent proxy.
3. Agar paket balasan dari koneksi yang diizinkan otomatis lolos, sehingga
   tidak perlu membuka port balasan secara statis; ini inti firewall stateful.
4. Fitur backup online (auto-group, incremental, restore granular) adalah fitur
   berlisensi Network Edition; OSE hanya menyediakan perangkat dasar tanpa
   `zmbackup`.
5. Semua koneksi masuk, termasuk SSH, akan diblokir → server tidak bisa diakses
   dari jaringan; harus ada aturan `--dport 22` (dan akses konsol) sebelum
   menerapkan policy DROP.

</details>

## Checklist Kompetensi Hari 4

- [ ] Dapat memasang vsftpd dengan FTPS dan chroot.
- [ ] Dapat membedakan anonymous vs local vs virtual user.
- [ ] Dapat menulis aturan iptables stateful dari nol.
- [ ] Dapat menjelaskan alur chain dan memilih target yang tepat.
- [ ] Dapat membangun NAT keluar + DNAT + hairpin.
- [ ] Dapat menyiapkan server Zimbra (DNS, hosts, port).
- [ ] Dapat mengelola akun/domain/COS lewat `zmprov` dan Admin Console.
- [ ] Dapat melakukan backup dan **menguji restore**.

## Ringkasan Perintah Hari 4

```bash
# FTP
sudo apt install -y vsftpd lftp
sudo systemctl restart vsftpd
curl -k --ftp-ssl -u budi:Ftp#2026 -T file ftp://192.168.10.10/

# iptables / NAT
sudo iptables -L -n -v --line-numbers
sudo iptables -t nat -A POSTROUTING -o enp0s3 -s 192.168.10.0/24 -j MASQUERADE
sudo iptables -t nat -A PREROUTING -i enp0s8 -p tcp --dport 8080 \
     -j DNAT --to-destination 192.168.10.10:80
sudo netfilter-persistent save

# Zimbra
su - zimbra -c "zmcontrol status"
su - zimbra -c "zmprov ca budi@lab.local 'Mail#2026'"
su - zimbra -c "zmprov gqu mail.lab.local"
su - zimbra -c "zmbackup -f -a all -s mail.lab.local"
su - zimbra -c "zmrestore -a budi@lab.local -ca -pre restore_"
```

---

# PENUTUP PELATIHAN

## Rekap 51 Topik

| Hari | Topik | Fokus |
|---|---|---|
| 1 | 1–6 | Web server (Apache, HTTPS) + basis data (MySQL, phpMyAdmin) |
| 2 | 7–17 | Proxy (Squid, NGINX) + file sharing (Samba) |
| 3 | 18–34 | DNS (BIND9) + backup/recovery + automation |
| 4 | 35–51 | FTP aman + firewall/NAT + Zimbra |

## Final Project

Kerjakan sesuai README bagian 7 pada VM bersih (`BASE`):

1. Gateway: NAT + Squid (auth + blokir) + NGINX reverse proxy.
2. App: Apache HTTPS, MySQL + user, phpMyAdmin terbatas, Samba, FTPS, BIND9.
3. Backup: dump DB harian, tar konfigurasi mingguan, rsync bulanan, retensi
   7/4/12, log terpusat.
4. Bukti uji: `curl`, `dig`, `smbclient`, `lftp`, `mysql`, `iptables -L`,
   `zmcontrol status` (bila Zimbra disertakan).

## Langkah Setelah Pelatihan

- Ganti seluruh kredensial lab; jangan pakai password contoh.
- Terapkan HTTPS dengan CA nyata (Let's Encrypt) bila ada domain publik.
- Pisahkan layanan ke VM/container sesuai beban.
- Tambahkan monitoring (Prometheus/Zabbix), central logging, dan uji restore
  berkala.
- Dokumentasikan inventaris IP, port, dan jadwal backup di wiki tim.
