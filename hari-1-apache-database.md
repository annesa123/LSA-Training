# HARI 1 — APACHE WEB SERVER & BASIS DATA
### Topik 1–6 | 08.00–16.30 | Host utama: `srv-app` (192.168.10.10)

> **Prasyarat hari ini:** lab pada `00-skema-lab.md` sudah berjalan; `srv-app`
> dapat `apt update`; entri `/etc/hosts` sudah benar; snapshot `H1-start` ada.

**Hasil akhir hari 1**

| Layanan | URL | Keterangan |
|---|---|---|
| Web utama | `http://www.lab.local` | vhost Apache |
| Web aman | `https://www.lab.local` | TLS self-signed, redirect dari 80 |
| Area terbatas | `https://www.lab.local/private/` | Basic auth |
| phpMyAdmin | `https://pma.lab.local` | hanya dari 192.168.10.0/24 |
| Basis data | `appdb` | user `appuser`, tabel `pegawai` |

---

# TOPIK 1 — INSTALASI DAN KONFIGURASI APACHE

> **Tujuan:** memasang Apache 2.4 di Ubuntu 26.04, memahami tata letak
> konfigurasi, membuat virtual host berbasis nama, dan membaca log.
> **Estimasi:** 90 menit · **Lab:** LAB-1.1

## 1.1 Konsep

Apache HTTP Server (httpd) adalah web server modular: hampir semua fitur
(SSL, rewrite, proxy, auth) berupa modul yang dapat diaktifkan/dimatikan.
Di Ubuntu, konfigurasi dipecah menjadi banyak berkas kecil dan diaktifkan
lewat symlink — bukan satu berkas raksasa seperti di RHEL.

| Path | Fungsi |
|---|---|
| `/etc/apache2/apache2.conf` | konfigurasi global (ServerRoot, Timeout, Include) |
| `/etc/apache2/ports.conf` | direktif `Listen` (80, 443, 8080) |
| `/etc/apache2/envvars` | variabel runtime (`APACHE_RUN_USER=www-data`, `APACHE_LOG_DIR`) |
| `/etc/apache2/sites-available/` | definisi virtual host (belum aktif) |
| `/etc/apache2/sites-enabled/` | symlink vhost aktif |
| `/etc/apache2/conf-available/`, `conf-enabled/` | potongan konfigurasi global |
| `/etc/apache2/mods-available/`, `mods-enabled/` | modul |
| `/var/www/` | DocumentRoot |
| `/var/log/apache2/` | `access.log`, `error.log`, log per-vhost |
| `/usr/sbin/apache2ctl` | kontrol & diagnosa (`-S`, `-t`, `-M`) |

Perintah kunci:

```bash
sudo a2ensite <nama>     # aktifkan vhost  (symlink sites-enabled)
sudo a2dissite <nama>    # nonaktifkan
sudo a2enmod <modul>     # aktifkan modul
sudo a2enconf <nama>     # aktifkan conf-available
sudo apache2ctl configtest   # uji sintaks (harus "Syntax OK")
sudo apache2ctl -S           # ringkasan vhost & listening port
sudo systemctl reload apache2    # muat ulang tanpa memutus koneksi
sudo systemctl restart apache2   # restart penuh (bila modul berubah)
```

> 💡 `reload` cukup untuk perubahan vhost/konfigurasi; `restart` diperlukan
> setelah `a2enmod`/`a2dismod` tertentu dan perubahan `ports.conf`.

## 1.2 Langkah Praktik

### 1.2.1 Instalasi

```bash
sudo apt update
sudo apt install -y apache2 apache2-utils
apache2 -v                     # Apache/2.4.x (Ubuntu)
sudo systemctl status apache2 --no-pager
sudo systemctl is-enabled apache2
```

Cek modul yang aktif:

```bash
apache2ctl -M | sort
sudo ss -tlnp | grep :80
```

### 1.2.2 Uji halaman default

```bash
curl -I http://127.0.0.1/
curl -s http://127.0.0.1/ | head -20
```

Halaman `Apache2 Ubuntu Default Page` muncul dari
`/var/www/html/index.html`.

### 1.2.3 LAB-1.1 — Virtual host `www.lab.local`

**a. Siapkan direktori & konten**

```bash
sudo mkdir -p /var/www/lab.local/public_html
sudo mkdir -p /var/www/lab.local/logs

sudo tee /var/www/lab.local/public_html/index.html >/dev/null <<'EOF'
<!doctype html>
<html lang="id">
<head><meta charset="utf-8"><title>LAB — www.lab.local</title></head>
<body>
  <h1>Selamat datang di www.lab.local</h1>
  <p>Web server Apache di Ubuntu 26.04 LTS — srv-app (192.168.10.10)</p>
  <p>Dibangun oleh: <strong>Peserta Pelatihan</strong></p>
</body>
</html>
EOF

sudo chown -R www-data:www-data /var/www/lab.local
sudo chmod -R 755 /var/www/lab.local
```

**b. Buat vhost**

`/etc/apache2/sites-available/lab.local.conf`:

```apache
<VirtualHost *:80>
    ServerName    www.lab.local
    ServerAlias   lab.local
    ServerAdmin   admin@lab.local
    DocumentRoot  /var/www/lab.local/public_html

    ErrorLog      /var/www/lab.local/logs/error.log
    CustomLog     /var/www/lab.local/logs/access.log combined

    <Directory /var/www/lab.local/public_html>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    # halaman error kustom (opsional)
    ErrorDocument 404 /404.html
</VirtualHost>
```

```bash
sudo a2ensite lab.local.conf
sudo apache2ctl configtest         # → Syntax OK
sudo systemctl reload apache2
sudo apache2ctl -S                 # lihat port 80 namevhost www.lab.local
```

Buat halaman 404:

```bash
echo '<h1>404 — Halaman tidak ditemukan (lab.local)</h1>' | \
  sudo tee /var/www/lab.local/public_html/404.html
```

**c. Uji tanpa DNS (penting!)**

Karena DNS internal baru dibangun di Hari 3, gunakan `--resolve` atau
`/etc/hosts`:

```bash
# dari srv-app
curl -s --resolve www.lab.local:80:192.168.10.10 http://www.lab.local/ | grep -i selamat

# dari client-win (PowerShell/CMD): entri hosts sudah ada, lalu
curl.exe -I http://www.lab.local/
```

Dari `client-win`, buka browser → `http://www.lab.local`.

### 1.2.4 Memahami log

```bash
sudo tail -f /var/www/lab.local/logs/access.log
sudo tail -f /var/log/apache2/error.log
```

Format `combined`:

```
192.168.10.101 - - [01/Dec/2026:09:12:44 +0700] "GET / HTTP/1.1" 200 412 "-" "Mozilla/5.0 ..."
```

| Field | Arti |
|---|---|
| `%h` | alamat klien |
| `%t` | waktu |
| `"%r"` | request line |
| `%>s` | status HTTP |
| `%O` | byte terkirim |
| `%{Referer}i` | asal halaman |
| `%{User-Agent}i` | browser |

Log rotation sudah otomatis lewat `/etc/logrotate.d/apache2`
(harian, simpan 14, `reload` Apache setelah rotasi). Periksa:

```bash
cat /etc/logrotate.d/apache2
sudo logrotate -d /etc/logrotate.d/apache2    # dry-run
```

### 1.2.5 Variabel dan tuning dasar

`/etc/apache2/conf-available/lab-tuning.conf`:

```apache
# identitas server (jangan bocorkan versi)
ServerTokens Prod
ServerSignature Off

# batas waktu & koneksi
Timeout 60
KeepAlive On
MaxKeepAliveRequests 100
KeepAliveTimeout 5

# sembunyikan jejak
TraceEnable Off
FileETag MTime Size
```

```bash
sudo a2enconf lab-tuning
sudo apache2ctl configtest && sudo systemctl reload apache2
curl -I http://www.lab.local | grep -i '^server'
# → Server: Apache   (tanpa versi/OS)
```

## 1.3 Verifikasi

| No | Perintah | Hasil yang diharapkan |
|---|---|---|
| 1 | `systemctl is-active apache2` | `active` |
| 2 | `apache2ctl configtest` | `Syntax OK` |
| 3 | `apache2ctl -S` | `namevhost www.lab.local` pada port 80 |
| 4 | `curl -I http://www.lab.local` | `HTTP/1.1 200 OK` |
| 5 | `curl -I http://www.lab.local/tidak-ada` | `404` + halaman kustom |
| 6 | `curl -I http://192.168.10.10/` (Host header default) | tetap 200 (vhost default) |
| 7 | `tail /var/www/lab.local/logs/access.log` | ada baris request Anda |

## 1.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Syntax error on line ...` | typo direktif | baca `apache2ctl configtest`, perbaiki baris |
| `Could not reliably determine FQDN` | `ServerName` global kosong | tambahkan `ServerName srv-app.lab.local` di `apache2.conf` |
| Membuka IP menampilkan situs lain | urutan vhost: yang pertama jadi default | pakai `000-default.conf` atau matikan dengan `a2dissite 000-default` |
| `403 Forbidden` | permission direktori / `Require` | cek `ls -ld`, `namei -l /var/www/...`, `Require all granted` |
| `404` padahal file ada | `DocumentRoot` salah / vhost tidak aktif | `apache2ctl -S`, cek symlink di `sites-enabled` |
| Perubahan tidak berefek | lupa reload / cache browser | `systemctl reload`, Ctrl+F5, uji dengan `curl` |
| Port 80 sudah dipakai | nginx/daemon lain | `sudo ss -tlnp \| grep :80` |

---

# TOPIK 2 — ACCESS CONFIGURATION

> **Tujuan:** mengatur siapa yang boleh mengakses direktori/URL, menambah
> autentikasi dasar, mengatur `.htaccess`, alias, redirect, dan status server.
> **Estimasi:** 90 menit · **Lab:** LAB-1.2

## 2.1 Konsep

Apache 2.4 memakai direktif **`Require`** (bukan `Order allow,deny` versi 2.2
yang sudah usang). Konteksnya: `<Directory>`, `<Location>`, `<Files>`,
`<Limit>`, dan bisa dibungkus `<RequireAll>` / `<RequireAny>` / `<RequireNone>`.

| Direktif | Arti |
|---|---|
| `Require all granted` | izinkan semua |
| `Require all denied` | tolak semua |
| `Require ip 192.168.10.0/24` | hanya subnet tersebut |
| `Require host .lab.local` | berdasarkan reverse DNS klien |
| `Require valid-user` | user terdaftar di AuthUserFile/DB |
| `Require user budi siti` | user tertentu |
| `Require group admins` | grup dari AuthGroupFile |
| `AllowOverride All/None` | izinkan `.htaccess` mengubah konfigurasi |

Hierarki keputusan: konfigurasi di `<Directory>` **menurun** ke subdirektori;
`.htaccess` hanya berlaku jika `AllowOverride` mengizinkannya.

> ⚠️ `AllowOverride All` di produksi memperlambat Apache dan membuka celah.
> Gunakan hanya bila aplikasi (mis. WordPress/.htaccess) membutuhkannya.

## 2.2 Langkah Praktik

### 2.2.1 Struktur direktori latihan

```bash
sudo mkdir -p /var/www/lab.local/public_html/{private,intranet,docs}
echo '<h1>Area publik</h1>'   | sudo tee /var/www/lab.local/public_html/index2.html
echo '<h1>AREA TERBATAS</h1>' | sudo tee /var/www/lab.local/public_html/private/index.html
echo '<h1>Intranet</h1>'      | sudo tee /var/www/lab.local/public_html/intranet/index.html
echo '<h1>Dokumen</h1>'       | sudo tee /var/www/lab.local/public_html/docs/index.html
sudo chown -R www-data:www-data /var/www/lab.local
```

### 2.2.2 LAB-1.2a — Batasi akses berdasarkan IP

Tambahkan ke vhost `lab.local.conf` di dalam `<VirtualHost>`:

```apache
    # intranet hanya untuk jaringan lab
    <Directory /var/www/lab.local/public_html/intranet>
        Require ip 192.168.10.0/24
        Options -Indexes
    </Directory>

    # docs: izinkan lab, tolak IP tertentu
    <Directory /var/www/lab.local/public_html/docs>
        <RequireAll>
            Require all granted
            Require not ip 192.168.10.101
        </RequireAll>
    </Directory>
```

```bash
sudo apache2ctl configtest && sudo systemctl reload apache2
curl -I http://www.lab.local/intranet/          # 200 dari srv-app
# dari client-win 192.168.10.101:
curl.exe -I http://www.lab.local/docs/          # 403
```

### 2.2.3 LAB-1.2b — Basic authentication

```bash
sudo apt install -y apache2-utils
sudo htpasswd -c /etc/apache2/.htpasswd budi      # buat berkas + user budi
sudo htpasswd /etc/apache2/.htpasswd siti        # tambah user
sudo chown root:www-data /etc/apache2/.htpasswd
sudo chmod 640 /etc/apache2/.htpasswd
```

Tambahkan ke vhost:

```apache
    <Directory /var/www/lab.local/public_html/private>
        AuthType Basic
        AuthName "Area Terbatas - Lab"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
        Options -Indexes
    </Directory>
```

```bash
sudo a2enmod auth_basic authn_file
sudo apache2ctl configtest && sudo systemctl reload apache2

curl -I http://www.lab.local/private/                 # 401 Unauthorized
curl -I -u budi:SALAH http://www.lab.local/private/   # 401
curl -I -u budi:PASSWORD http://www.lab.local/private/ # 200
```

### 2.2.4 LAB-1.2c — `.htaccess` dan override

```bash
sudo tee /var/www/lab.local/public_html/docs/.htaccess >/dev/null <<'EOF'
# hanya berlaku jika AllowOverride mengizinkan
AuthType Basic
AuthName "Dokumen Terbatas"
AuthUserFile /etc/apache2/.htpasswd
Require user budi
Options -Indexes
EOF
```

Pastikan `<Directory .../docs>` memiliki `AllowOverride AuthConfig` (atau
`All`). Uji: `curl -I http://www.lab.local/docs/` → `401`.

### 2.2.5 LAB-1.2d — Alias, redirect, status server

Potongan tambahan di vhost:

```apache
    # alias direktori di luar DocumentRoot
    Alias /manual "/usr/share/doc/apache2"
    <Directory "/usr/share/doc/apache2">
        Require ip 192.168.10.0/24
        Options -Indexes
    </Directory>

    # redirect permanen
    Redirect permanent /lama /intranet/

    # status server (hanya lokal)
    <Location /server-status>
        SetHandler server-status
        Require ip 127.0.0.1
    </Location>
```

```bash
sudo a2enmod status
sudo apache2ctl configtest && sudo systemctl reload apache2

curl -I http://www.lab.local/lama        # 301 → /intranet/
curl -s http://127.0.0.1/server-status?auto | head
```

### 2.2.6 Log akses lanjutan (access logging)

Buat `LogFormat` khusus (waktu respons + user):

```apache
LogFormat "%h %l %u %t \"%r\" %>s %O %Dus \"%{Referer}i\" \"%{User-Agent}i\"" labformat
CustomLog /var/www/lab.local/logs/access.log labformat
```

`%D` = durasi request dalam mikrodetik. Verifikasi dengan satu request lalu
`tail`.

### 2.2.7 Ringkasan perubahan yang harus ada

| Fitur | Lokasi | Uji |
|---|---|---|
| IP restriction | `<Directory intranet>` | 200 dari lab, 403 dari luar |
| Basic auth | `<Directory private>` | 401 tanpa kredensial |
| `.htaccess` | `docs/.htaccess` + `AllowOverride` | 401, hanya `budi` |
| Alias | `Alias /manual` | 200 daftar dokumen |
| Redirect | `Redirect permanent /lama` | 301 |
| Status | `/server-status` | 200 hanya localhost |

## 2.3 Verifikasi

```bash
apache2ctl -t -D DUMP_MODULES | grep -E 'auth_basic|status|rewrite'
for u in / /private/ /intranet/ /docs/ /lama /server-status; do
  printf '%-16s ' "$u"; curl -s -o /dev/null -w '%{http_code}\n' -u budi:PASSWORD "http://www.lab.local$u"
done
```

Harapan: `/` 200, `/private/` 200 (dengan auth) / 401 (tanpa), `/intranet/` 200,
`/docs/` 200 untuk budi, `/lama` 301, `/server-status` 403 dari IP non-lokal.

## 2.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Selalu 401 walau password benar | berkas htpasswd tak terbaca | `ls -l`, `chmod 640`, `chown root:www-data` |
| `.htaccess` diabaikan | `AllowOverride None` | set `AllowOverride All` pada `<Directory>` |
| `Require not ip` tidak bekerja | urutan/tanda kurung salah | bungkus dalam `<RequireAll>` |
| 500 setelah edit | direktif tidak dikenal | `apache2ctl configtest`, cek `error.log` |
| `server-status` 403 dari localhost | `Require ip 127.0.0.1` vs IPv6 | tambah `::1` |

---

# TOPIK 3 — SECURE APACHE (HTTPS)

> **Tujuan:** mengaktifkan TLS, memaksa HTTPS, menerapkan header keamanan, dan
> memverifikasi kualitas konfigurasi TLS.
> **Estimasi:** 90 menit · **Lab:** LAB-1.3

## 3.1 Konsep

| Istilah | Arti |
|---|---|
| TLS handshake | negosiasi versi/cipher, tukar sertifikat, buat session key |
| Sertifikat X.509 | identitas server + public key, ditandatangani CA |
| Self-signed | ditandatangani sendiri → browser memperingatkan (normal di lab) |
| CA (Certificate Authority) | penerbit sertifikat (Let's Encrypt, internal CA) |
| SNI | server memilih sertifikat berdasarkan nama host |
| HSTS | header agar browser selalu memakai HTTPS |
| Cipher suite | kombinasi algoritma enkripsi |

Di lab tidak ada domain publik, jadi **Let's Encrypt tidak bisa dipakai**
(butuh validasi DNS/HTTP publik). Kita memakai self-signed, dan opsional
**CA internal** agar klien tidak menampilkan peringatan.

## 3.2 Langkah Praktik

### 3.2.1 Aktifkan modul SSL

```bash
sudo a2enmod ssl headers rewrite
sudo systemctl restart apache2
sudo apache2ctl -M | grep -E 'ssl|headers'
```

### 3.2.2 Buat sertifikat self-signed dengan SAN

```bash
sudo openssl req -x509 -nodes -newkey rsa:3072 -days 825 \
  -keyout /etc/ssl/private/lab.local.key \
  -out /etc/ssl/certs/lab.local.crt \
  -subj "/C=ID/ST=DKI Jakarta/L=Jakarta/O=LAB Training/OU=IT/CN=www.lab.local" \
  -addext "subjectAltName=DNS:www.lab.local,DNS:lab.local,DNS:srv-app.lab.local,DNS:pma.lab.local,DNS:app.lab.local,IP:192.168.10.10" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
  -addext "extendedKeyUsage=serverAuth"

sudo chmod 600 /etc/ssl/private/lab.local.key
sudo chown root:root /etc/ssl/private/lab.local.key

openssl x509 -in /etc/ssl/certs/lab.local.crt -noout -subject -issuer -dates
openssl x509 -in /etc/ssl/certs/lab.local.crt -noout -ext subjectAltName
```

> 💡 SAN (`subjectAltName`) **wajib** — browser modern mengabaikan `CN`.

### 3.2.3 LAB-1.3a — Vhost HTTPS

`/etc/apache2/sites-available/lab.local-ssl.conf`:

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
    ServerName   www.lab.local
    ServerAlias  lab.local
    ServerAdmin  admin@lab.local
    DocumentRoot /var/www/lab.local/public_html

    ErrorLog  /var/www/lab.local/logs/ssl_error.log
    CustomLog /var/www/lab.local/logs/ssl_access.log combined

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/lab.local.crt
    SSLCertificateKeyFile /etc/ssl/private/lab.local.key

    # hanya TLS modern
    SSLProtocol             -all +TLSv1.2 +TLSv1.3
    SSLCipherSuite          ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305
    SSLHonorCipherOrder     off
    SSLSessionTickets       off

    # header keamanan
    Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
    Header always set Content-Security-Policy "default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'"

    <Directory /var/www/lab.local/public_html>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    <Directory /var/www/lab.local/public_html/private>
        AuthType Basic
        AuthName "Area Terbatas - Lab"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
</IfModule>
```

```bash
sudo a2ensite lab.local-ssl.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
sudo ss -tlnp | grep :443
```

### 3.2.4 LAB-1.3b — Paksa HTTP → HTTPS

Di vhost port 80 (`lab.local.conf`), **ganti** isi DocumentRoot dengan redirect:

```apache
<VirtualHost *:80>
    ServerName  www.lab.local
    ServerAlias lab.local

    RewriteEngine On
    RewriteCond %{HTTPS} off
    RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>
```

Alternatif tanpa `mod_rewrite`:

```apache
    Redirect permanent / https://www.lab.local/
```

```bash
sudo apache2ctl configtest && sudo systemctl reload apache2
curl -I http://www.lab.local/            # 301 Location: https://www.lab.local/
curl -IL http://www.lab.local/           # rangkaian sampai 200
```

⚠️ Jangan pasang HSTS sebelum yakin HTTPS stabil — browser akan menolak
akses HTTP untuk `max-age` tersebut.

### 3.2.5 LAB-1.3c — Verifikasi TLS

```bash
# 1. Sertifikat & chain
openssl s_client -connect 192.168.10.10:443 -servername www.lab.local </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# 2. Protokol yang ditolak
openssl s_client -connect 192.168.10.10:443 -tls1_1 </dev/null 2>&1 | grep -i -m1 'error\|alert'

# 3. Header keamanan
curl -kI https://www.lab.local/ | grep -Ei 'strict-transport|x-content|x-frame|content-security|referrer'

# 4. Redirect + konten
curl -kL https://www.lab.local/ | grep -i selamat
```

Keluaran yang diharapkan untuk poin 2: handshake gagal (`no protocols
available` / `alert protocol version`) — artinya TLS 1.0/1.1 ditolak.

### 3.2.6 Percayai sertifikat di klien Windows (opsional)

1. Salin `lab.local.crt` ke `client-win` (lewat Samba di Hari 2, atau
   `scp student@192.168.10.10:/etc/ssl/certs/lab.local.crt .`).
2. PowerShell **as Administrator**:

```powershell
certutil -addstore -f "ROOT" C:\Users\Public\lab.local.crt
```

3. Tutup & buka ulang browser → `https://www.lab.local` tanpa peringatan.

### 3.2.7 Hardening tambahan (ringkas)

| Item | Direktif / tindakan |
|---|---|
| Sembunyikan versi | `ServerTokens Prod`, `ServerSignature Off` |
| Matikan TRACE | `TraceEnable Off` |
| Batasi metode | `<LimitExcept GET POST HEAD> Require all denied </LimitExcept>` |
| Batasi ukuran upload | `LimitRequestBody 10485760` |
| Timeout lambat | `RequestReadTimeout header=20-40,MinRate=500` |
| Matikan listing | `Options -Indexes` |
| Cek ulang berkas | `sudo apache2ctl configtest` |
| Audit TLS | `testssl.sh`, `sslyze`, atau `nmap --script ssl-enum-ciphers -p443` |
| ModSecurity/WAF | `sudo apt install libapache2-mod-security2` (opsional, tidak dipakai di lab) |

## 3.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `curl -I http://www.lab.local` | `301` ke `https://` |
| 2 | `curl -kI https://www.lab.local` | `200`, ada `Strict-Transport-Security` |
| 3 | `openssl s_client -tls1_1 ...` | gagal handshake |
| 4 | `openssl s_client -tls1_3 ...` | berhasil |
| 5 | `curl -kI https://www.lab.local/private/` | `401` |
| 6 | `sudo grep -i 'ssl' /var/log/apache2/error.log` | tidak ada error fatal |
| 7 | Browser client-win | gembok hijau/abu, tanpa peringatan (jika CA dipasang) |

## 3.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `AH02572: Failed to configure at least one certificate` | path/berkas salah | cek `ls -l`, nama berkas di vhost |
| `SSL_ERROR_RX_RECORD_TOO_LONG` | mengakses port 443 dengan HTTP | pakai `https://` |
| Browser: `ERR_CERT_COMMON_NAME_INVALID` | SAN tidak memuat nama host | buat ulang sertifikat dengan `-addext subjectAltName` |
| Redirect loop | vhost 443 juga me-redirect | pastikan `RewriteCond %{HTTPS} off` |
| Situs HTTP tidak bisa diakses setelah HSTS | HSTS tersimpan di browser | hapus HSTS di `chrome://net-internals/#hsts` (lab) |
| `mod_headers` tidak dikenal | belum `a2enmod headers` | aktifkan lalu restart |
| phpMyAdmin error setelah paksa HTTPS | cookie `secure` + akses HTTP | akses selalu via HTTPS |

---

# TOPIK 4 — DATABASE: INSTALASI DAN KONFIGURASI

> **Tujuan:** memasang server basis data, mengamankan instalasi, mengatur
> parameter dasar, dan membuka akses terkontrol dari jaringan lab.
> **Estimasi:** 30 menit · **Lab:** LAB-1.4

## 4.1 Konsep

Ubuntu 26.04 menyediakan dua server SQL populer:

| Aspek | MySQL 8.4 LTS | MariaDB 11.x LTS |
|---|---|---|
| Asal | Oracle | fork komunitas MySQL |
| Autentikasi default | `caching_sha2_password` | `mysql_native_password`/`ed25519` |
| Root lokal | `auth_socket` (paket Ubuntu) | `unix_socket` |
| Tool dump | `mysqldump` | `mariadb-dump` |
| Replikasi | GTID, group replication | GTID, Galera |
| Catatan 26.04 | `mysql_native_password` **deprecated**, akun bisa terkunci | tersedia, tidak bisa berdampingan dengan MySQL |

> ⚠️ **Jangan** memasang `mysql-server` dan `mariadb-server` di VM yang sama —
> paketnya saling bertabrakan (port 3306, `/etc/mysql`). Untuk mencoba MariaDB,
> klon VM `srv-app` menjadi `srv-db2` (192.168.10.11) lalu pasang di sana.

Struktur penting (MySQL):

| Path | Isi |
|---|---|
| `/etc/mysql/my.cnf` | pintu masuk konfigurasi |
| `/etc/mysql/mysql.conf.d/mysqld.cnf` | konfigurasi server utama |
| `/var/lib/mysql/` | data (datadir) |
| `/var/log/mysql/error.log` | log error |
| `/var/run/mysqld/mysqld.sock` | socket lokal |
| `/etc/mysql/debian.cnf` | kredensial maintenance (jangan diedit sembarangan) |

## 4.2 Langkah Praktik

### LAB-1.4a — Instalasi MySQL 8.4

```bash
sudo apt update
sudo apt install -y mysql-server mysql-client
mysql --version
sudo systemctl status mysql --no-pager
sudo ss -tlnp | grep 3306
```

### LAB-1.4b — Amankan instalasi

```bash
sudo mysql_secure_installation
```

Jawaban yang dipakai di lab:

| Pertanyaan | Jawab |
|---|---|
| VALIDATE PASSWORD COMPONENT | `n` (lab) / `y` (produksi) |
| Change root password | `n` (root memakai auth_socket) |
| Remove anonymous users | `y` |
| Disallow root login remotely | `y` |
| Remove test database | `y` |
| Reload privilege tables | `y` |

Cek autentikasi root:

```bash
sudo mysql -e "SELECT user, host, plugin FROM mysql.user;"
```

Harapan: `root | localhost | auth_socket`.

### LAB-1.4c — Konfigurasi server

`/etc/mysql/mysql.conf.d/mysqld.cnf` (tambahkan/ubah pada `[mysqld]`):

```ini
[mysqld]
bind-address            = 127.0.0.1
mysqlx-bind-address     = 127.0.0.1
port                    = 3306
max_connections         = 100
innodb_buffer_pool_size = 512M
character-set-server    = utf8mb4
collation-server        = utf8mb4_0900_ai_ci
slow_query_log          = 1
slow_query_log_file     = /var/log/mysql/slow.log
long_query_time         = 2
```

```bash
sudo systemctl restart mysql
sudo systemctl status mysql --no-pager
sudo mysql -e "SHOW VARIABLES LIKE 'innodb_buffer_pool_size';"
sudo mysql -e "SHOW VARIABLES LIKE 'character_set_server';"
```

### LAB-1.4d — Buat database & user aplikasi

```bash
sudo mysql <<'SQL'
CREATE DATABASE appdb
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;

CREATE USER 'appuser'@'localhost' IDENTIFIED BY 'App#2026';
CREATE USER 'appuser'@'192.168.10.%' IDENTIFIED BY 'App#2026';

GRANT ALL PRIVILEGES ON appdb.* TO 'appuser'@'localhost';
GRANT SELECT, INSERT, UPDATE, DELETE ON appdb.* TO 'appuser'@'192.168.10.%';

FLUSH PRIVILEGES;
SQL

sudo mysql -e "SHOW DATABASES;"
sudo mysql -e "SHOW GRANTS FOR 'appuser'@'192.168.10.%';"
```

> Prinsip hak minimum: aplikasi tidak butuh `DROP`/`ALTER` di produksi.

### LAB-1.4e — Buka akses terkontrol dari labnet (opsional)

```bash
sudo sed -i 's/^bind-address.*/bind-address = 192.168.10.10/' /etc/mysql/mysql.conf.d/mysqld.cnf
sudo systemctl restart mysql
sudo ss -tlnp | grep 3306          # → 192.168.10.10:3306

# uji dari client-linux / srv-app
mysql -h 192.168.10.10 -u appuser -p -e "SELECT DATABASE(), USER();"
```

⚠️ Jangan gunakan `bind-address = 0.0.0.0` di lab ini. Firewall (Hari 4) akan
membatasi port 3306 hanya untuk `192.168.10.0/24`.

### LAB-1.4f — Log dan pemeliharaan dasar

```bash
sudo tail -n 30 /var/log/mysql/error.log
sudo mysql -e "SHOW ENGINE INNODB STATUS\G" | head -30
sudo mysql -e "SHOW STATUS LIKE 'Threads_connected'; SHOW STATUS LIKE 'Uptime';"
sudo mysqladmin -u root status        # via socket (jalankan dengan sudo)
sudo systemctl enable mysql
```

## 4.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `systemctl is-active mysql` | `active` |
| 2 | `sudo mysql -e "SELECT VERSION();"` | `8.4.x` |
| 3 | `sudo mysql -e "SHOW DATABASES;"` | ada `appdb` |
| 4 | `mysql -h 192.168.10.10 -u appuser -p ...` | berhasil (jika 4e dikerjakan) |
| 5 | `sudo ss -tlnp \| grep 3306` | sesuai `bind-address` |
| 6 | `mysqladmin ping` | `mysqld is alive` |

## 4.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Access denied for user 'root'@'localhost'` | root pakai auth_socket | jalankan `sudo mysql`, bukan `mysql -u root` |
| `Can't connect to local server through socket` | service mati / socket beda | `systemctl status mysql`, cek `socket=` |
| `ERROR 2003 (HY000)` dari klien | `bind-address` 127.0.0.1 / firewall | ubah bind, cek `ss -tlnp`, `ufw` |
| `ERROR 1045` untuk appuser | host grant tidak cocok (`%` vs IP) | buat user untuk host yang benar |
| Service gagal start setelah edit | typo konfigurasi | `journalctl -u mysql -n 50`, cek `mysqld --validate-config` |
| RAM habis / OOM | `innodb_buffer_pool_size` terlalu besar | turunkan ke ± 25–50% RAM VM |

---

# TOPIK 5 — MYSQL (SQL, USER, BACKUP)

> **Tujuan:** menguasai SQL dasar, manajemen user/hak, serta dump & restore
> yang nanti dipakai pada modul backup.
> **Estimasi:** 45 menit · **Lab:** LAB-1.5

## 5.1 Konsep

| Kelompok perintah | Contoh |
|---|---|
| DDL (struktur) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| DML (data) | `INSERT`, `UPDATE`, `DELETE`, `SELECT` |
| DCL (hak) | `GRANT`, `REVOKE`, `CREATE USER` |
| TCL (transaksi) | `START TRANSACTION`, `COMMIT`, `ROLLBACK` |
| Administrasi | `SHOW`, `EXPLAIN`, `FLUSH`, `SET GLOBAL` |

Tipe data umum: `INT`, `BIGINT`, `VARCHAR(n)`, `TEXT`, `DATE`, `DATETIME`,
`TIMESTAMP`, `DECIMAL(p,s)`, `BOOLEAN` (`TINYINT(1)`), `JSON`, `ENUM`.

## 5.2 Langkah Praktik

### LAB-1.5a — Skema & data contoh

```bash
sudo mysql appdb <<'SQL'
CREATE TABLE departemen (
  id        INT AUTO_INCREMENT PRIMARY KEY,
  nama      VARCHAR(50) NOT NULL UNIQUE
) ENGINE=InnoDB;

CREATE TABLE pegawai (
  id            INT AUTO_INCREMENT PRIMARY KEY,
  nip           VARCHAR(20) NOT NULL UNIQUE,
  nama          VARCHAR(100) NOT NULL,
  email         VARCHAR(100) UNIQUE,
  departemen_id INT,
  gaji          DECIMAL(12,2) DEFAULT 0,
  masuk         DATE NOT NULL,
  aktif         TINYINT(1) DEFAULT 1,
  dibuat        TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_dept FOREIGN KEY (departemen_id)
      REFERENCES departemen(id) ON DELETE SET NULL,
  INDEX idx_nama (nama)
) ENGINE=InnoDB;

INSERT INTO departemen (nama) VALUES ('IT'), ('Keuangan'), ('HRD');

INSERT INTO pegawai (nip, nama, email, departemen_id, gaji, masuk) VALUES
 ('2026001','Budi Santoso','budi@lab.local',1, 8500000,'2020-01-15'),
 ('2026002','Siti Aminah','siti@lab.local',2, 7200000,'2021-03-01'),
 ('2026003','Dewi Lestari','dewi@lab.local',1, 9100000,'2019-07-20');
SQL

sudo mysql appdb -e "SELECT * FROM pegawai;"
```

### LAB-1.5b — Query, join, index, EXPLAIN

```bash
sudo mysql appdb <<'SQL'
SELECT p.nama, d.nama AS departemen, p.gaji
FROM pegawai p JOIN departemen d ON d.id = p.departemen_id
WHERE p.aktif = 1
ORDER BY p.gaji DESC;

SELECT d.nama, COUNT(p.id) AS jumlah, AVG(p.gaji) AS rata
FROM departemen d LEFT JOIN pegawai p ON p.departemen_id = d.id
GROUP BY d.nama;

UPDATE pegawai SET gaji = gaji * 1.05 WHERE departemen_id = 1;
SELECT nama, gaji FROM pegawai WHERE departemen_id = 1;

EXPLAIN SELECT * FROM pegawai WHERE nama LIKE 'Budi%';
SQL
```

Perhatikan kolom `type`/`key` pada `EXPLAIN`: `ref`/`range` dengan `key`
`idx_nama` berarti index dipakai; `ALL` berarti full scan.

### LAB-1.5c — Hak akses & pencabutan

```bash
sudo mysql <<'SQL'
CREATE USER 'report'@'192.168.10.%' IDENTIFIED BY 'Report#2026';
GRANT SELECT ON appdb.* TO 'report'@'192.168.10.%';

REVOKE DELETE ON appdb.* FROM 'appuser'@'192.168.10.%';
SHOW GRANTS FOR 'appuser'@'192.168.10.%';

ALTER USER 'appuser'@'localhost' IDENTIFIED BY 'App#2026baru';
SQL
```

Uji dari klien: `DELETE` harus gagal dengan `ERROR 1142`.

### LAB-1.5d — Backup logis & restore

```bash
mkdir -p ~/backup
mysqldump --single-transaction --routines --triggers --events \
  -u appuser -p'App#2026baru' appdb > ~/backup/appdb-$(date +%F).sql
gzip -k ~/backup/appdb-$(date +%F).sql
ls -lh ~/backup/
head -30 ~/backup/appdb-$(date +%F).sql
```

Simulasi kerusakan & restore:

```bash
sudo mysql -e "DROP DATABASE appdb;"
sudo mysql -e "SHOW DATABASES;"
sudo mysql -e "CREATE DATABASE appdb CHARACTER SET utf8mb4;"
gunzip -c ~/backup/appdb-$(date +%F).sql.gz | sudo mysql appdb
sudo mysql appdb -e "SELECT COUNT(*) AS jumlah FROM pegawai;"
```

Alternatif cepat (tanpa membuat DB): `mysql < dump.sql` bila dump memuat
`CREATE DATABASE`.

### LAB-1.5e — Uji koneksi dari PHP (jembatan ke Topik 6)

```bash
sudo apt install -y php php-mysql libapache2-mod-php

sudo tee /var/www/lab.local/public_html/db.php >/dev/null <<'PHP'
<?php
$dsn = 'mysql:host=127.0.0.1;dbname=appdb;charset=utf8mb4';
try {
    $pdo = new PDO($dsn, 'appuser', 'App#2026baru', [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    ]);
    echo "<h1>Koneksi MySQL OK</h1><ul>";
    foreach ($pdo->query('SELECT nama, gaji FROM pegawai') as $row) {
        printf('<li>%s — Rp %s</li>',
            htmlspecialchars($row['nama']),
            number_format((float)$row['gaji'], 0, ',', '.'));
    }
    echo "</ul>";
} catch (PDOException $e) {
    http_response_code(500);
    echo 'Gagal: ' . htmlspecialchars($e->getMessage());
}
PHP

sudo chown www-data:www-data /var/www/lab.local/public_html/db.php
curl -s http://www.lab.local/db.php
```

> Jika muncul `could not find driver`, pasang `php8.5-mysql` lalu
> `sudo systemctl restart apache2`.

## 5.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `SELECT COUNT(*) FROM pegawai` | 3 |
| 2 | `EXPLAIN ... LIKE 'Budi%'` | `key = idx_nama` |
| 3 | `SHOW GRANTS FOR 'appuser'@'192.168.10.%'` | tanpa `DELETE` |
| 4 | Dump & restore | jumlah baris sama |
| 5 | `curl http://www.lab.local/db.php` | koneksi OK + daftar pegawai |

## 5.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `ERROR 1064` | sintaks SQL | cek tanda kutip/backtick, `;` |
| `ERROR 1452` foreign key | `departemen_id` tidak ada | insert departemen dulu |
| `ERROR 1142 DELETE command denied` | grant terbatas (memang diinginkan) | gunakan user lain |
| `mysqldump: Got error: 1045` | password salah / user host | uji `mysql -u ... -p` dulu |
| Dump kosong | `--databases` tidak dipakai + salah DB | cek `head` berkas, sertakan nama DB |
| PHP `could not find driver` | ekstensi hilang | `apt install php8.5-mysql`, restart Apache |
| `caching_sha2_password` error di app lama | plugin tak didukung | upgrade driver, atau (sementara) `ALTER USER ... IDENTIFIED WITH mysql_native_password` (deprecated) |

---

# TOPIK 6 — PHP MYADMIN

> **Tujuan:** memasang phpMyAdmin, mengamankannya (HTTPS + batas IP +
> blowfish), dan memakainya untuk administrasi harian.
> **Estimasi:** 30 menit · **Lab:** LAB-1.6

## 6.1 Konsep

phpMyAdmin adalah aplikasi PHP untuk mengelola MySQL/MariaDB lewat browser.
Karena itu ia **harus** diperlakukan sebagai panel sensitif:

- selalu di balik HTTPS;
- dibatasi per IP/VPN, tidak terbuka ke internet;
- autentikasi `cookie` (login per user MySQL), bukan `config` (password di file);
- `blowfish_secret` unik 32+ karakter;
- `AllowNoPassword` mati;
- update rutin (aplikasi ini sering jadi target).

## 6.2 Langkah Praktik

### LAB-1.6a — Instalasi

```bash
sudo apt update
sudo apt install -y phpmyadmin php-mbstring php-zip php-gd php-curl php-json
```

Saat muncul dialog:
1. **Web server to reconfigure**: pilih `apache2` (spasi untuk memilih, Enter).
2. **Configure database for phpmyadmin with dbconfig-common**: pilih `Yes`.
3. **MySQL application password for phpmyadmin**: kosongkan (acak otomatis).

```bash
apache2ctl -M | grep php
ls /etc/apache2/conf-enabled/ | grep phpmyadmin
sudo systemctl reload apache2
```

Uji: `https://192.168.10.10/phpmyadmin/` (atau `http://` untuk sementara).

### LAB-1.6b — Amankan konfigurasi

Cek `blowfish_secret`:

```bash
sudo grep -R "blowfish_secret" /etc/phpmyadmin/ 2>/dev/null
```

Bila kosong, buat berkas tambahan:

```bash
SECRET=$(php -r 'echo bin2hex(random_bytes(16));')
sudo tee /etc/phpmyadmin/conf.d/99-lab.php >/dev/null <<PHP
<?php
\$cfg['blowfish_secret'] = '$SECRET';
\$cfg['ForceSSL']          = true;
\$cfg['AllowNoPassword']  = false;
\$cfg['Servers'][\$i]['auth_type'] = 'cookie';
\$cfg['Servers'][\$i]['host']      = '127.0.0.1';
\$cfg['Servers'][\$i]['compress']  = false;
\$cfg['ShowPhpInfo']      = false;
\$cfg['Export']['method'] = 'quick';
PHP

sudo chmod 640 /etc/phpmyadmin/conf.d/99-lab.php
sudo chown root:www-data /etc/phpmyadmin/conf.d/99-lab.php
sudo systemctl reload apache2
```

### LAB-1.6c — Batasi akses & paksa HTTPS

Tambahkan ke `lab.local-ssl.conf` (atau buat vhost khusus `pma.lab.local`):

```apache
    # batasi panel admin hanya untuk jaringan lab
    <Directory /usr/share/phpmyadmin>
        Require ip 192.168.10.0/24
        Options -Indexes
    </Directory>

    Alias /phpmyadmin /usr/share/phpmyadmin
```

Vhost khusus (lebih rapi) — `/etc/apache2/sites-available/pma.lab.local.conf`:

```apache
<VirtualHost *:443>
    ServerName  pma.lab.local
    DocumentRoot /usr/share/phpmyadmin

    SSLEngine on
    SSLCertificateFile    /etc/ssl/certs/lab.local.crt
    SSLCertificateKeyFile /etc/ssl/private/lab.local.key

    Header always set X-Frame-Options "DENY"
    Header always set X-Content-Type-Options "nosniff"

    <Directory /usr/share/phpmyadmin>
        Require ip 192.168.10.0/24
        AllowOverride None
        Options -Indexes +FollowSymLinks
    </Directory>
</VirtualHost>
```

```bash
sudo a2ensite pma.lab.local.conf
sudo apache2ctl configtest && sudo systemctl reload apache2
curl -kI https://pma.lab.local/         # 200 (dari labnet)
```

### LAB-1.6d — Penggunaan

1. Buka `https://pma.lab.local` (atau `https://192.168.10.10/phpmyadmin/`).
2. Login: **appuser / App#2026baru** (database `appdb`).
3. Jelajahi tabel `pegawai` → tab **Browse**, **Structure**, **SQL**.
4. Jalankan query: `SELECT nama, gaji FROM pegawai ORDER BY gaji DESC;`
5. **Export**: pilih database `appdb` → Export → Quick → SQL → Go.
6. **Import**: buat database `appdb_test`, lalu Import hasil export tadi.
7. **Users**: login sebagai `root`? — di lab root memakai auth_socket, jadi
   tidak bisa dari web. Buat user admin web bila perlu:

```bash
sudo mysql <<'SQL'
CREATE USER 'dba_web'@'localhost' IDENTIFIED BY 'Dba#2026';
GRANT ALL PRIVILEGES ON *.* TO 'dba_web'@'localhost' WITH GRANT OPTION;
SQL
```

> ⚠️ Jangan memberi `ALL PRIVILEGES` ke user web di produksi. Untuk lab,
> batasi ke `appdb.*` saja.

### LAB-1.6e — Verifikasi keamanan

```bash
# 1. HTTPS wajib
curl -kI http://pma.lab.local/    # 301/302 ke https (karena ForceSSL)

# 2. Pembatasan IP: uji dari srv-app dengan Host header berbeda
curl -k -o /dev/null -w '%{http_code}\n' https://pma.lab.local/ \
  --resolve pma.lab.local:443:192.168.10.10

# 3. Tidak ada phpinfo
curl -ks https://pma.lab.local/phpinfo.php | head -3   # 404

# 4. Header keamanan
curl -kI https://pma.lab.local/ | grep -Ei 'x-frame|x-content'
```

## 6.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `apache2ctl -M \| grep php` | `php_module` aktif |
| 2 | `https://pma.lab.local` | halaman login phpMyAdmin |
| 3 | Login `appuser` | melihat database `appdb` |
| 4 | Export/import | berkas SQL terbentuk & impor sukses |
| 5 | `ForceSSL` | akses HTTP dialihkan ke HTTPS |
| 6 | `Require ip` | dari IP luar lab → 403 |

## 6.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Halaman putih / error 500 | ekstensi PHP kurang | `apt install php-mbstring php-zip php-gd`, cek `error.log` |
| `The mysqli extension is missing` | `php8.5-mysql` belum ada | instal, restart Apache |
| Login ditolak padahal user ada | host user tidak cocok | phpMyAdmin konek via `127.0.0.1` → user `@localhost` harus ada |
| `blowfish_secret` error | secret < 32 karakter | set 32+ karakter acak |
| Redirect loop HTTPS | `ForceSSL` + proxy di depan | pastikan Apache melihat `X-Forwarded-Proto` atau akses langsung |
| 403 dari browser | `Require ip` membatasi | pastikan klien di `192.168.10.0/24` |

---

# LAB HARIAN & PENILAIAN HARI 1

## Daftar Lab

| Kode | Judul | Bukti yang dikumpulkan |
|---|---|---|
| LAB-1.1 | Virtual host `www.lab.local` | `curl -I` 200, `apache2ctl -S` |
| LAB-1.2 | Kontrol akses, basic auth, `.htaccess`, alias, redirect, status | skrip uji status code (bagian 2.3) |
| LAB-1.3 | HTTPS, redirect, HSTS, hardening | output `openssl s_client` + `curl -kI` |
| LAB-1.4 | Instalasi & konfigurasi MySQL | `SELECT VERSION()`, `SHOW VARIABLES` |
| LAB-1.5 | SQL, grant, dump/restore, PHP | isi `appdb`, berkas dump, output `db.php` |
| LAB-1.6 | phpMyAdmin aman | screenshot login + hasil export |

**Format pengumpulan:** satu berkas `hari1-<nama>.md` berisi perintah,
output (potongan), dan kesimpulan tiap lab. Simpan juga snapshot `H1-end`.

## Kuis Hari 1 (5 soal)

1. Apa perbedaan `a2ensite` dan `a2enmod`? Kapan perlu `restart` bukan `reload`?
2. Mengapa `Require ip` lebih aman daripada mengandalkan `.htaccess` saja?
3. Sebutkan tiga direktif yang wajib ada di vhost HTTPS dan jelaskan fungsinya.
4. Mengapa user `root` MySQL tidak bisa login lewat phpMyAdmin di lab ini?
5. Apa risiko memakai `bind-address = 0.0.0.0` pada server basis data?

<details>
<summary>Kunci jawaban (untuk instruktur)</summary>

1. `a2ensite` mengaktifkan virtual host (symlink `sites-enabled`), `a2enmod`
   mengaktifkan modul Apache (symlink `mods-enabled`). `restart` diperlukan
   saat modul/`ports.conf` berubah; `reload` cukup untuk vhost/konten.
2. `.htaccess` bergantung pada `AllowOverride` dan diletakkan di DocumentRoot
   (bisa tertimpa/cacat); konfigurasi di `<Directory>` berlaku di level server,
   tidak dapat diubah dari sisi aplikasi, dan konsisten untuk semua vhost.
3. `SSLEngine on` (mengaktifkan TLS), `SSLCertificateFile` (sertifikat publik),
   `SSLCertificateKeyFile` (private key). Tambahan: `SSLProtocol` membatasi
   versi TLS.
4. Root memakai plugin `auth_socket` (hanya via socket Unix dengan user OS
   yang cocok), sedangkan phpMyAdmin terhubung lewat TCP dan tidak punya
   kredensial password root.
5. Seluruh antarmuka jaringan dapat menjangkau port 3306; tanpa firewall,
   penyerang dapat mencoba brute force/kebocoran data. Batasi `bind-address`
   dan pakai firewall + grant per host.

</details>

## Checklist Kompetensi Hari 1

- [ ] Dapat membuat vhost baru dari nol tanpa melihat modul.
- [ ] Dapat menjelaskan alur request: DNS → TCP 80/443 → vhost → DocumentRoot.
- [ ] Dapat mengunci direktori dengan `Require ip` dan Basic Auth.
- [ ] Dapat membuat sertifikat dengan SAN dan memasangnya di Apache.
- [ ] Dapat membuat database + user dengan hak minimum.
- [ ] Dapat melakukan dump dan restore tanpa kehilangan data.
- [ ] Dapat mengamankan phpMyAdmin (HTTPS, IP, blowfish, cookie auth).

## Ringkasan Perintah Hari 1

```bash
# Apache
sudo apt install -y apache2 apache2-utils
sudo a2ensite lab.local.conf && sudo a2enmod ssl headers rewrite
sudo apache2ctl configtest && sudo systemctl reload apache2
sudo apache2ctl -S
sudo htpasswd -c /etc/apache2/.htpasswd budi

# TLS
sudo openssl req -x509 -nodes -newkey rsa:3072 -days 825 \
  -keyout /etc/ssl/private/lab.local.key -out /etc/ssl/certs/lab.local.crt \
  -subj "/CN=www.lab.local" -addext "subjectAltName=DNS:www.lab.local,DNS:pma.lab.local"
openssl s_client -connect 192.168.10.10:443 -servername www.lab.local </dev/null

# MySQL
sudo apt install -y mysql-server
sudo mysql_secure_installation
sudo mysql -e "SELECT VERSION();"
mysqldump --single-transaction --routines --triggers appdb > appdb.sql
mysql appdb < appdb.sql

# phpMyAdmin
sudo apt install -y phpmyadmin php-mbstring php-zip php-gd
sudo grep -R blowfish_secret /etc/phpmyadmin/
curl -kI https://pma.lab.local/
```

---

**Selanjutnya:** `hari-2-squid-samba.md` — proxy server, kontrol akses, NGINX
reverse proxy, dan file sharing Samba.
