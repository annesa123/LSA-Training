# HARI 2 — SQUID PROXY, NGINX REVERSE PROXY & SAMBA
### Topik 7–17 | 08.00–16.30 | Host: `gw-lab` (192.168.10.1) dan `srv-app` (192.168.10.10)

> **Prasyarat:** snapshot `H1-end`; `gw-lab` punya 2 NIC (NAT + labnet) dan bisa
> `curl https://ubuntu.com`; `srv-app` sudah `apt update`.

**Hasil akhir hari 2**

| Layanan | Alamat | Keterangan |
|---|---|---|
| Squid (proxy) | `192.168.10.1:3128` | autentikasi + blokir domain + cache |
| NGINX (reverse proxy) | `http://app.lab.local` | meneruskan ke Apache `srv-app:8080` |
| Samba share | `\\192.168.10.10\public` | user `budi`, `siti`, `dewi` |
| CIFS mount | `/mnt/win` di `client-linux` | share Windows/Linux |
| smbstatus | — | monitor sesi & file lock |

---

# TOPIK 7 — PROXY SERVER

> **Tujuan:** memahami peran forward proxy, posisinya di topologi, dan
> membedakannya dari reverse proxy.
> **Estimasi:** 50 menit

## 7.1 Konsep

**Forward proxy** berdiri di antara klien dan internet: klien meminta ke proxy,
proxy yang menghubungi server tujuan.

```
Klien ──► Proxy ──► Internet
        (Squid)
```

**Reverse proxy** berdiri di depan server: klien merasa berbicara dengan server
aplikasi, padahal yang menjawab adalah proxy.

```
Internet ──► Reverse Proxy ──► Server aplikasi (Apache/Node/PHP)
             (NGINX)
```

| Aspek | Forward proxy (Squid) | Reverse proxy (NGINX) |
|---|---|---|
| Siapa yang dikonfigurasi | klien (browser/OS) | tidak ada (transparan bagi klien) |
| Menyembunyikan | identitas klien | identitas/topologi server |
| Kegunaan utama | cache, filter, kontrol akses, audit | TLS termination, load balancing, caching statis |
| Port umum | 3128, 8080 | 80, 443 |
| Arah inisiasi koneksi | dari klien | dari klien luar ke server |

Manfaat proxy di kantor: menghemat bandwidth (cache), mencatat akses,
memblokir situs, memaksa autentikasi, dan menyembunyikan IP internal.

Istilah penting:

| Istilah | Arti |
|---|---|
| Cache HIT/MISS | objek ditemukan/tidak ditemukan di cache |
| ACL | aturan izin/tolak berbasis kriteria |
| Transparent proxy | klien tidak dikonfigurasi; trafik dibelokkan (NAT REDIRECT) |
| Intercept | Squid menerima koneksi yang dialihkan (bukan proxy eksplisit) |
| SSL bump | Squid membuka TLS untuk memeriksa konten (perlu CA internal; sensitif) |
| CONNECT | metode HTTP untuk membuat tunnel TLS |

## 7.2 Perencanaan Lab

| Parameter | Nilai |
|---|---|
| Host proxy | `gw-lab` (192.168.10.1) |
| Port | `3128` |
| Klien berhak | `192.168.10.0/24` |
| Autentikasi | basic (NCSA) — user `proxyuser` |
| Cache | 4 GB di `/var/spool/squid` |
| Blokir | `.facebook.com`, `.youtube.com` (contoh) |
| Log | `/var/log/squid/access.log`, `cache.log` |

## 7.3 Verifikasi Konsep (tanpa instalasi)

```bash
# dari client-linux: tanpa proxy → gagal bila tidak ada rute langsung (lab tertutup)
curl -s -m 5 -o /dev/null -w '%{http_code}\n' http://example.com
# setelah proxy aktif (topik 8):
curl -s -x http://192.168.10.1:3128 -o /dev/null -w '%{http_code}\n' http://example.com
```

---

# TOPIK 8 — INSTALASI DAN KONFIGURASI `squid.conf`

> **Tujuan:** memasang Squid 7 di Ubuntu 26.04, menulis konfigurasi bersih,
> mengaktifkan cache, dan membaca log.
> **Estimasi:** 65 menit · **Lab:** LAB-2.1

## 8.1 Konsep

| Path | Isi |
|---|---|
| `/etc/squid/squid.conf` | konfigurasi utama |
| `/etc/squid/conf.d/` | potongan konfigurasi (di-`include`) |
| `/var/spool/squid/` | direktori cache |
| `/var/log/squid/access.log` | log akses (format `squid`) |
| `/var/log/squid/cache.log` | log mesin cache/error |
| `/usr/sbin/squid` | binary |
| `/usr/lib/squid/` | helper (auth, redirect, dll.) |

Perintah operasional:

```bash
sudo squid -k parse        # uji sintaks konfigurasi
sudo squid -k reconfigure  # muat ulang konfigurasi
sudo squid -k rotate       # rotasi log
sudo squid -z              # inisialisasi direktori cache (bila perlu)
sudo systemctl restart squid
sudo systemctl status squid --no-pager
```

> ⚠️ **Khusus Ubuntu 26.04 (Squid 7.2):**
> - `squidclient` **dihapus**. Cache manager diakses via HTTP biasa:
>   `curl http://127.0.0.1:3128/squid-internal-mgr/info`.
> - Skema `cache_object://` dihapus → jangan memakai
>   `acl manager proto cache_object`.
> - ACL `ident`/`ident_regex` dihapus.
> - `squid-openssl` bukan lagi paket pengganti, melainkan **addon** untuk
>   `ssl_bump`.

## 8.2 Langkah Praktik

### LAB-2.1a — Instalasi

```bash
sudo apt update
sudo apt install -y squid squid-common
squid -v | head -5
sudo systemctl status squid --no-pager
sudo ss -tlnp | grep 3128
```

Berkas bawaan Ubuntu sangat panjang (penuh komentar). Simpan sebagai referensi
lalu tulis konfigurasi lab yang bersih:

```bash
sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.dist
sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.bak
```

### LAB-2.1b — Konfigurasi dasar

`/etc/squid/squid.conf` (ganti seluruh isi):

```squid
# ============================================================
# Squid 7 — Lab Ubuntu 26.04
# ============================================================
visible_hostname proxy.lab.local
http_port 3128

# --- ACL dasar ---
acl localnet    src 192.168.10.0/24
acl localhost   src 127.0.0.1/32 ::1
acl SSL_ports   port 443
acl Safe_ports  port 80 443 21 22 25 587 993 995 8080 8443
acl Safe_ports  port 1025-65535
acl CONNECT     method CONNECT

# --- Urutan akses (PENTING: yang pertama cocok menang) ---
# 'manager' adalah ACL bawaan Squid 6/7 (skema cache_object sudah dihapus)
http_access allow localhost manager
http_access deny manager
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access allow localnet
http_access deny all

# --- Cache ---
cache_mem 256 MB
maximum_object_size_in_memory 1 MB
maximum_object_size 64 MB
cache_dir ufs /var/spool/squid 4096 16 256
coredump_dir /var/spool/squid

refresh_pattern ^ftp:           1440  20%  10080
refresh_pattern -i (/cgi-bin/|\?) 0   0%   0
refresh_pattern .                  0  20%   4320

# --- Log ---
access_log /var/log/squid/access.log squid
cache_log  /var/log/squid/cache.log

# --- Identitas ---
via off
forwarded_for delete
httpd_suppress_version_string on
```

> Catatan: pada Squid 6/7, `manager` sudah menjadi ACL bawaan sehingga baris
> `acl manager proto cache_object` (warisan Squid 3/4) **tidak boleh** dipakai —
> Squid akan menolak `cache_object` sebagai tipe ACL.

```bash
sudo squid -k parse                 # harus tanpa error
sudo systemctl restart squid
sudo systemctl status squid --no-pager
sudo ss -tlnp | grep 3128
```

Bila service gagal dengan pesan cache dir belum siap:

```bash
sudo squid -z            # legacy: inisialisasi cache_dir (no-op di Squid 7)
sudo mkdir -p /var/spool/squid
sudo chown -R proxy:proxy /var/spool/squid
sudo systemctl restart squid
sudo tail -n 30 /var/log/squid/cache.log
```

### LAB-2.1c — Uji dari klien

```bash
# dari srv-app / client-linux
curl -x http://192.168.10.1:3128 -sI http://example.com | head -5
curl -x http://192.168.10.1:3128 -s -o /dev/null -w 'HTTP %{http_code} via %{remote_ip}\n' http://example.com

# HTTPS lewat CONNECT
curl -x http://192.168.10.1:3128 -sI https://www.google.com | head -3
```

### LAB-2.1d — Cache & log

```bash
# panggil dua kali, perhatikan header X-Cache
for i in 1 2; do
  curl -x http://192.168.10.1:3128 -sI http://example.com | grep -i '^x-cache'
done

# di gw-lab
sudo tail -n 5 /var/log/squid/access.log
```

Format log `squid` (default):

```
1754020200.123  245 192.168.10.10 TCP_MISS/200 1256 GET http://example.com/ - HIER_DIRECT/93.184.216.34 text/html
```

| Kolom | Arti |
|---|---|
| 1 | timestamp epoch |
| 2 | durasi (ms) |
| 3 | IP klien |
| 4 | `TCP_HIT` / `TCP_MISS` / `TCP_DENIED` |
| 5 | status/Ukuran |
| 6 | metode |
| 7 | URL |
| 8 | user (bila auth) |
| 9 | hierarki/peer |

Cache manager (Squid 7, tanpa `squidclient`):

```bash
curl -s http://127.0.0.1:3128/squid-internal-mgr/info | head -25
curl -s http://127.0.0.1:3128/squid-internal-mgr/counters | head -20
```

### LAB-2.1e — Log rotation

```bash
cat /etc/logrotate.d/squid
sudo logrotate -d /etc/logrotate.d/squid     # dry-run
sudo squid -k rotate
```

## 8.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `squid -k parse` | tanpa `FATAL`/`ERROR` |
| 2 | `systemctl is-active squid` | `active` |
| 3 | `ss -tlnp \| grep 3128` | listening |
| 4 | `curl -x ... http://example.com` | HTTP 200 |
| 5 | request kedua | `X-Cache: HIT` (untuk objek cacheable) |
| 6 | `access.log` | bertambah, ada `TCP_MISS`/`TCP_HIT` |
| 7 | cache manager | mengembalikan teks statistik |

## 8.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `FATAL: Squid is already running` | proses lama | `systemctl stop squid`, cek `ss -tlnp` |
| `FATAL: Cannot open '/var/spool/squid': Permission denied` | permission/AppArmor | `chown -R proxy:proxy /var/spool/squid`, cek `dmesg` |
| `WARNING: No visible_hostname` | tidak diset | tambahkan `visible_hostname` |
| `curl: (7) Failed to connect` | Squid mati / firewall | `systemctl status`, `ss -tlnp`, cek iptables |
| `403 Forbidden` dari Squid | `http_access deny` | baca `access.log` (`TCP_DENIED`), urutkan ACL |
| `X-Cache` selalu MISS | `refresh_pattern`/header `no-cache` | normal untuk konten dinamis/HTTPS |
| Config error `cache_object` | direktif dihapus di Squid 7 | hapus ACL tersebut |

---

# TOPIK 9 — KONFIGURASI BROWSER KLIEN

> **Tujuan:** mengarahkan browser/OS/aplikasi klien ke proxy, memakai PAC,
> dan memahami transparent proxy.
> **Estimasi:** 60 menit · **Lab:** LAB-2.2

## 9.1 Konsep

| Metode | Kelebihan | Kekurangan |
|---|---|---|
| Manual per aplikasi | sederhana, fleksibel | harus diulang per aplikasi |
| Proxy sistem (OS) | otomatis untuk browser & app yang patuh | tidak semua app patuh |
| PAC (Proxy Auto-Config) | aturan per-domain/host, mudah diubah terpusat | butuh server file |
| WPAD | otomatis tanpa konfigurasi | kompleks, rawan spoofing |
| Transparent (NAT REDIRECT) | klien tanpa konfigurasi | hanya HTTP, sulit diaudit/autentikasi |

## 9.2 Langkah Praktik

### LAB-2.2a — Windows 10/11

**Metode 1 — Proxy sistem:**

1. **Settings → Network & Internet → Proxy → Manual proxy setup → Edit**.
2. `Use a proxy server = On`.
3. Address `192.168.10.1`, Port `3128`.
4. Centang *"Don't use the proxy server for local (intranet) addresses"*.
5. **Save** → buka `http://example.com`.

**Metode 2 — Verifikasi via PowerShell:**

```powershell
netsh winhttp show proxy
$env:HTTP_PROXY="http://192.168.10.1:3128"
curl.exe -I http://example.com
```

**Metode 3 — Cek log di server:**

```bash
sudo tail -f /var/log/squid/access.log | grep 192.168.10.101
```

### LAB-2.2b — Firefox (proxy terpisah)

Settings → Network Settings → **Manual proxy configuration**:
HTTP Proxy `192.168.10.1` port `3128`, centang *Also use this proxy for HTTPS*,
No Proxy for: `localhost, 127.0.0.1, .lab.local`.

### LAB-2.2c — PAC file

Buat di `srv-app`: `/var/www/lab.local/public_html/proxy.pac`

```javascript
function FindProxyForURL(url, host) {
    // akses internal langsung
    if (isPlainHostName(host) ||
        dnsDomainIs(host, ".lab.local") ||
        shExpMatch(host, "192.168.10.*") ||
        shExpMatch(host, "127.0.0.1")) {
        return "DIRECT";
    }
    // domain yang diblokir -> proxy (proxy yang menolak)
    if (dnsDomainIs(host, ".facebook.com") ||
        dnsDomainIs(host, ".youtube.com")) {
        return "PROXY 192.168.10.1:3128";
    }
    // default
    return "PROXY 192.168.10.1:3128; DIRECT";
}
```

Pastikan MIME type benar:

```bash
echo 'AddType application/x-ns-proxy-autoconfig .pac' | \
  sudo tee /etc/apache2/conf-available/pac.conf
sudo a2enconf pac && sudo apache2ctl configtest && sudo systemctl reload apache2
curl -I http://www.lab.local/proxy.pac
```

Windows: **Proxy → Use setup script → `http://www.lab.local/proxy.pac`**.
Verifikasi di browser: buka `http://www.lab.local` (harus DIRECT) dan
`http://example.com` (lewat proxy — cek log).

### LAB-2.2d — Klien Linux & aplikasi CLI

```bash
# sementara di shell
export http_proxy=http://192.168.10.1:3128
export https_proxy=http://192.168.10.1:3128
export no_proxy=localhost,127.0.0.1,.lab.local
curl -I http://example.com
wget -qO- http://example.com | head -3
```

APT lewat proxy:

```bash
echo 'Acquire::http::Proxy "http://192.168.10.1:3128";
Acquire::https::Proxy "http://192.168.10.1:3128";' | \
  sudo tee /etc/apt/apt.conf.d/95proxy
sudo apt update
```

Aplikasi yang tidak membaca variabel lingkungan (mis. Snap) perlu konfigurasi
sendiri — catat sebagai keterbatasan.

### LAB-2.2e — Transparent proxy (opsional, di `gw-lab`)

1. Ubah `http_port 3128` menjadi:

```
http_port 3128
http_port 3129 intercept
```

2. Belokkan trafik HTTP dari LAN (sementara, aturan permanen dibahas Hari 4):

```bash
sudo iptables -t nat -A PREROUTING -i enp0s8 -p tcp --dport 80 \
     -j REDIRECT --to-port 3129
```

3. Dari klien **tanpa** konfigurasi proxy:

```bash
unset http_proxy https_proxy
curl -sI http://example.com | head -3
```

4. Hapus aturan setelah uji:

```bash
sudo iptables -t nat -D PREROUTING -i enp0s8 -p tcp --dport 80 \
     -j REDIRECT --to-port 3129
```

> ⚠️ Transparent proxy hanya untuk HTTP. HTTPS tetap butuh CONNECT eksplisit;
> memaksa HTTPS transparan memerlukan SSL bump (tidak dibahas sebagai praktik,
> hanya konsep, karena menyangkut privasi dan CA internal).

## 9.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | Browser Windows buka `http://example.com` | halaman tampil |
| 2 | `access.log` | baris dari `192.168.10.101` |
| 3 | PAC diakses | `Content-Type: application/x-ns-proxy-autoconfig` |
| 4 | `curl -x` dari Linux | 200 |
| 5 | APT lewat proxy | `apt update` sukses, log mencatat `archive.ubuntu.com` |
| 6 | Transparent (opsional) | 200 tanpa konfigurasi klien |

## 9.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Browser tetap langsung | proxy sistem tidak berlaku untuk app | konfigurasi manual di aplikasi, cek `netsh winhttp show proxy` |
| `ERR_PROXY_CONNECTION_FAILED` | port/IP salah | uji `curl -x`, cek `ss -tlnp` |
| Halaman internal ikut lewat proxy | PAC salah | tambahkan `DIRECT` untuk `.lab.local` |
| `apt update` 407 | proxy butuh autentikasi | tambahkan user:pass di URL proxy (Topik 10) |
| Transparent 403 | ACL `localnet` tidak mencakup | cek `acl localnet src` dan IP asli (`X-Forwarded-For` mati) |
| HTTPS gagal lewat proxy | CONNECT diblokir | cek `http_access deny CONNECT !SSL_ports` dan port tujuan |

---

# TOPIK 10 — SQUID SECURITY

> **Tujuan:** memaksa autentikasi, memblokir domain, mencegah open proxy,
> dan mengurangi informasi yang bocor.
> **Estimasi:** 60 menit · **Lab:** LAB-2.3

## 10.1 Konsep

Squid yang salah konfigurasi bisa menjadi **open proxy**: siapa pun di internet
memakainya untuk menyembunyikan jejak. Tiga lapis pertahanan:

1. **Batasi sumber** (`acl localnet src`) dan tolak sisanya (`http_access deny all`).
2. **Wajibkan autentikasi** (`proxy_auth`) untuk keluar.
3. **Batasi tujuan** (`Safe_ports`, `SSL_ports`, blokir domain, larang proxy ke
   jaringan internal).

ACL yang sering dipakai:

| ACL | Contoh | Fungsi |
|---|---|---|
| `src` | `acl lab src 192.168.10.0/24` | IP klien |
| `dst`/`dstdomain` | `acl blok dstdomain .facebook.com` | domain tujuan |
| `url_regex` | `acl kata url_regex -i judi` | pola URL |
| `port` | `acl SSL_ports port 443` | port tujuan |
| `method` | `acl CONNECT method CONNECT` | metode HTTP |
| `time` | `acl jam time MTWHF 08:00-17:00` | hari/jam |
| `maxconn` | `acl batas maxconn 20` | batas koneksi per klien |
| `proxy_auth` | `acl auth proxy_auth REQUIRED` | user terautentikasi |
| `browser` | `acl ua browser MSIE` | user agent (mudah dipalsukan) |

## 10.2 Langkah Praktik

### LAB-2.3a — Autentikasi basic (NCSA)

```bash
sudo apt install -y apache2-utils
sudo htpasswd -c /etc/squid/passwd proxyuser     # password: Proxy#2026
sudo chown proxy:proxy /etc/squid/passwd
sudo chmod 640 /etc/squid/passwd
```

Tambahkan ke `squid.conf` **sebelum** baris `http_access`:

```squid
# --- Autentikasi ---
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm Proxy Lab - Login Diperlukan
auth_param basic credentialsttl 2 hours
auth_param basic casesensitive on

acl terautentikasi proxy_auth REQUIRED
```

Ubah aturan akses:

```squid
http_access allow localhost manager
http_access deny manager
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports

# blokir proxy menuju jaringan internal (anti SSRF/pivot)
acl ke_internal dst 192.168.10.0/24
http_access deny ke_internal

http_access allow localnet terautentikasi
http_access deny all
```

```bash
sudo squid -k parse && sudo systemctl restart squid
```

Uji:

```bash
curl -x http://192.168.10.1:3128 -sI http://example.com          # 407 Proxy Authentication Required
curl -x http://proxyuser:Proxy#2026@192.168.10.1:3128 -sI http://example.com | head -3
```

> ⚠️ Password berisi `#` harus di-URL-encode menjadi `%23` pada URL proxy:
> `http://proxyuser:Proxy%232026@192.168.10.1:3128`.

### LAB-2.3b — Blokir domain & jadwal

`/etc/squid/blokir.txt`:

```
.facebook.com
.youtube.com
.tiktok.com
```

```squid
acl blokir dstdomain "/etc/squid/blokir.txt"
acl jam_kerja time MTWHF 08:00-17:00
acl kata_terlarang url_regex -i (judi|porn|malware)

deny_info ERR_ACCESS_DIBLOKIR blokir
deny_info ERR_KATA_TERLARANG kata_terlarang

http_access deny kata_terlarang
http_access deny blokir jam_kerja
```

```bash
sudo chown proxy:proxy /etc/squid/blokir.txt
sudo squid -k parse && sudo systemctl restart squid
curl -x http://proxyuser:Proxy%232026@192.168.10.1:3128 -sI http://www.facebook.com | head -3
# → HTTP/1.1 403 Forbidden, halaman ERR_ACCESS_DIBLOKIR
```

### LAB-2.3c — Batasi metode & port

```squid
acl metode_aman method GET HEAD POST
http_access deny !metode_aman

acl port_web port 80 443
http_access deny !port_web
```

Uji: `curl -x ... -X PUT http://example.com/` → 403.

### LAB-2.3d — Kurangi informasi bocor

```squid
via off
forwarded_for delete
httpd_suppress_version_string on
visible_hostname proxy.lab.local
shutdown_lifetime 3 seconds
```

Cek dari klien: `curl -x ... -sI http://example.com | grep -Ei 'via|server|x-forwarded'`
— tidak ada header `Via`/`X-Forwarded-For`.

### LAB-2.3e — Rate limit per klien (opsional)

```squid
acl batas maxconn 20
http_access deny batas
delay_pools 1
delay_class 1 1
delay_parameters 1 64000/64000
delay_access 1 allow localnet
```

### LAB-2.3f — Audit & hardening

```bash
# ringkasan aktivitas per klien
sudo awk '{print $3}' /var/log/squid/access.log | sort | uniq -c | sort -rn | head

# permintaan yang ditolak
sudo grep TCP_DENIED /var/log/squid/access.log | tail -20

# autentikasi gagal berulang
sudo grep -i 'auth' /var/log/squid/cache.log | tail -20
```

Checklist keamanan Squid:

- [ ] `http_access deny all` berada di baris terakhir.
- [ ] `localnet` hanya jaringan lab, bukan `0.0.0.0/0`.
- [ ] `CONNECT` hanya ke 443 (dan port TLS lain yang disetujui).
- [ ] Autentikasi wajib untuk akses keluar.
- [ ] Proxy tidak boleh menjangkau `192.168.10.0/24` (cegah pivot).
- [ ] `via off`, `forwarded_for delete`.
- [ ] Log diputar dan disimpan minimal 30 hari.
- [ ] Port 3128 tidak diekspos ke internet (NAT hanya keluar).
- [ ] `ssl_bump` hanya jika ada dasar hukum & CA internal.

## 10.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `curl -x http://192.168.10.1:3128 http://example.com` | `407` |
| 2 | dengan kredensial benar | `200` |
| 3 | domain di `blokir.txt` | `403` + pesan kustom |
| 4 | `PUT` | `403` |
| 5 | proxy ke `http://192.168.10.10` | `403` (acl ke_internal) |
| 6 | header respons | tanpa `Via`/`X-Forwarded-For` |
| 7 | `access.log` | mencatat user terautentikasi di kolom 8 |

## 10.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Selalu 407 walau kredensial benar | `#` di URL tidak di-encode | pakai `%23`, atau ganti password tanpa simbol |
| `basic_ncsa_auth: not found` | path helper beda | `ls /usr/lib/squid/ \| grep ncsa` |
| Semua situs 403 | urutan ACL | `deny` sebelum `allow`; baca `access.log` |
| `acl: 'cache_object'` error | Squid 7 | hapus ACL itu |
| Browser terus minta login | `credentialsttl` pendek | naikkan, atau hapus cache kredensial browser |
| Blokir tidak bekerja | domain tanpa titik awal | gunakan `.facebook.com` (dengan titik) |
| Log penuh | `logfile_rotate`/logrotate | atur rotasi, arsipkan |

---

# TOPIK 11 — NGINX PROXY DAN REVERSE PROXY

> **Tujuan:** memasang NGINX dan memakainya sebagai reverse proxy + TLS
> termination + load balancing untuk aplikasi di `srv-app`.
> **Estimasi:** 60 menit · **Lab:** LAB-2.4

## 11.1 Konsep

| Direktif | Fungsi |
|---|---|
| `proxy_pass` | tujuan backend |
| `proxy_set_header` | meneruskan header (`Host`, `X-Real-IP`, `X-Forwarded-For`) |
| `upstream` | kelompok server backend (load balancing) |
| `least_conn` / `ip_hash` | algoritma pembagian beban |
| `proxy_cache_path` + `proxy_cache` | cache respons |
| `proxy_http_version 1.1` + `Upgrade` | dukungan WebSocket |
| `ssl_certificate` | TLS termination di NGINX |

Keuntungan reverse proxy: TLS terpusat, caching, kompresi, rate limit,
menyembunyikan port backend, mudah menambah backend.

## 11.2 Langkah Praktik

### LAB-2.4a — Siapkan backend Apache di port 8080 (`srv-app`)

```bash
echo 'Listen 8080' | sudo tee -a /etc/apache2/ports.conf
```

`/etc/apache2/sites-available/backend-8080.conf`:

```apache
<VirtualHost *:8080>
    ServerName app.lab.local
    DocumentRoot /var/www/lab.local/public_html

    <Directory /var/www/lab.local/public_html>
        Require all granted
        Options -Indexes
    </Directory>

    # tampilkan header agar terbukti lewat proxy
    Header always set X-Backend "apache-8080"
</VirtualHost>
```

```bash
sudo a2ensite backend-8080.conf
sudo apache2ctl configtest && sudo systemctl reload apache2
curl -sI http://127.0.0.1:8080/ | grep -i x-backend
```

### LAB-2.4b — Instalasi NGINX di `gw-lab`

```bash
sudo apt install -y nginx
nginx -v
sudo systemctl status nginx --no-pager
sudo ss -tlnp | grep -E ':80|:443'
```

> Bila `gw-lab` juga menjalankan Squid di 3128 — tidak konflik. Yang perlu
> dipastikan hanya port 80/443 belum dipakai proses lain.

### LAB-2.4c — Reverse proxy + header

`/etc/nginx/sites-available/app.lab.local.conf`:

```nginx
upstream app_backend {
    least_conn;
    server 192.168.10.10:8080 max_fails=3 fail_timeout=10s;
    keepalive 16;
}

server {
    listen 80;
    server_name app.lab.local;

    access_log /var/log/nginx/app.access.log;
    error_log  /var/log/nginx/app.error.log warn;

    client_max_body_size 20m;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header Connection        "";
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
        proxy_send_timeout    60s;
    }

    location = /healthz {
        access_log off;
        return 200 "ok\n";
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/app.lab.local.conf /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default        # opsional: matikan default
sudo nginx -t
sudo systemctl reload nginx
```

Uji dari `client-win`/`client-linux` (entri hosts `app.lab.local → 192.168.10.1`):

```bash
curl -sI http://app.lab.local/ | grep -Ei 'HTTP/|x-backend'
curl -s  http://app.lab.local/ | grep -i selamat
```

Bukti header diteruskan — di `srv-app`:

```bash
sudo tail -n 3 /var/www/lab.local/logs/access.log
# kolom pertama = 192.168.10.1 (proxy), cek log Apache untuk X-Forwarded-For
```

### LAB-2.4d — TLS termination

```bash
# salin sertifikat lab dari srv-app
sudo scp student@192.168.10.10:/etc/ssl/certs/lab.local.crt /etc/nginx/ssl/lab.local.crt
sudo scp student@192.168.10.10:/etc/ssl/private/lab.local.key /etc/nginx/ssl/lab.local.key
```

Bila `scp` antar-VM merepotkan, buat sertifikat baru di `gw-lab` dengan
perintah `openssl req` yang sama (Topik 3), lalu:

```nginx
server {
    listen 443 ssl;
    http2 on;
    server_name app.lab.local;

    ssl_certificate     /etc/nginx/ssl/lab.local.crt;
    ssl_certificate_key /etc/nginx/ssl/lab.local.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 10m;

    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options nosniff always;

    location / {
        proxy_pass http://app_backend;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

server {
    listen 80;
    server_name app.lab.local;
    return 301 https://$host$request_uri;
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -kI https://app.lab.local/
```

### LAB-2.4e — Cache & load balancing (konfigurasi lanjutan)

`/etc/nginx/conf.d/cache.conf`:

```nginx
proxy_cache_path /var/cache/nginx/app levels=1:2 keys_zone=app_cache:10m
                 max_size=500m inactive=60m use_temp_path=off;
```

Tambahkan di `server`:

```nginx
    location ~* \.(css|js|png|jpg|jpeg|gif|ico|svg|woff2?)$ {
        proxy_cache app_cache;
        proxy_cache_valid 200 302 30m;
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503;
        add_header X-Cache-Status $upstream_cache_status;
        proxy_pass http://app_backend;
    }
```

Load balancing dua backend (bila `srv-dns2` tersedia):

```nginx
upstream app_backend {
    least_conn;
    server 192.168.10.10:8080 weight=3 max_fails=3 fail_timeout=10s;
    server 192.168.10.11:8080 weight=1 backup;
    keepalive 16;
}
```

```bash
sudo mkdir -p /var/cache/nginx/app
sudo chown -R www-data:www-data /var/cache/nginx
sudo nginx -t && sudo systemctl reload nginx
curl -kI https://app.lab.local/index.html | grep -i x-cache-status
```

### LAB-2.4f — WebSocket & pembatasan

```nginx
    # WebSocket
    location /ws/ {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }

    # rate limit
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    location /api/ {
        limit_req zone=api burst=20 nodelay;
        proxy_pass http://app_backend;
    }
```

## 11.3 Perbandingan Squid vs NGINX (untuk diskusi)

| Aspek | Squid | NGINX |
|---|---|---|
| Posisi | forward proxy | reverse proxy / web server |
| Cache | HTTP cache kuat, disk cache besar | cache respons backend |
| Autentikasi klien | NCSA, LDAP, Kerberos, NTLM | basic auth (htpasswd) |
| Filtering konten | ACL kaya | perlu modul/aturan manual |
| TLS | CONNECT tunnel, `ssl_bump` (addon) | terminasi TLS native |
| Load balancing | peer/cache_peer | `upstream` matang |
| Cocok untuk | kontrol & audit akses internet | publikasi aplikasi |

## 11.4 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `nginx -t` | `syntax is ok` |
| 2 | `curl -I http://app.lab.local` | 200/301 + `X-Backend` |
| 3 | `curl -kI https://app.lab.local` | 200 + HSTS |
| 4 | `tail /var/log/nginx/app.access.log` | mencatat request |
| 5 | backend mati (`systemctl stop apache2` di srv-app) | 502/504 sesuai `proxy_next_upstream` |
| 6 | aset statis | `X-Cache-Status: HIT` pada request kedua |
| 7 | `curl http://192.168.10.1/healthz` | `ok` |

## 11.5 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `502 Bad Gateway` | backend mati/port salah | `curl http://192.168.10.10:8080` dari gw |
| `504 Gateway Timeout` | backend lambat | naikkan `proxy_read_timeout`, cek beban |
| Redirect loop | backend juga redirect ke HTTPS | teruskan `X-Forwarded-Proto`, sesuaikan aplikasi |
| Aset 404 | `proxy_pass` dengan/tanpa trailing slash | `proxy_pass http://app_backend/;` memotong path |
| `nginx: [emerg] unknown directive "http2"` | versi lama | gunakan `listen 443 ssl http2;` |
| Konfigurasi tidak aktif | symlink belum ada / `default` menang | `ls -l sites-enabled`, `nginx -T \| grep server_name` |

---

# TOPIK 12 — LINUX–WINDOWS SHARING (SMB/CIFS)

> **Tujuan:** memahami protokol SMB, peran Samba, dan perubahan penting di
> Ubuntu 26.04 (NetBIOS mati).
> **Estimasi:** 30 menit

## 12.1 Konsep

| Istilah | Arti |
|---|---|
| SMB | Server Message Block — protokol berbagi file/printer |
| CIFS | Common Internet File System (nama lama SMB) |
| Samba | implementasi SMB open source untuk Linux/Unix |
| `smbd` | daemon file/print sharing (port 445) |
| `nmbd` | daemon NetBIOS name service (port 137/138) — **tidak dipakai default di 26.04** |
| Workgroup | nama grup kerja Windows (bukan domain) |
| Share | direktori yang dibagikan |
| `smbpasswd`/`tdbsam` | basis data user Samba |

### Perubahan penting di Ubuntu 26.04 (Samba 4.23)

- **NetBIOS dimatikan secara default** pada `smb.conf` baru
  (`disable netbios = yes`). Konsekuensinya:
  - browsing "Network" di Explorer **tidak menemukan** server Linux;
  - akses harus memakai alamat: `\\192.168.10.10\public`;
  - port 137/138/139 tidak diperlukan lagi; cukup **445/tcp**.
- **SMB3 Unix Extensions** aktif secara default (klien Windows tidak
  terpengaruh; klien non-Windows tertentu bisa berperilaku berbeda).
- Protokol minimal SMB2 — SMB1 (Windows XP/7 lama) tidak bisa.

Verifikasi di server:

```bash
testparm -s | grep -i netbios
sudo systemctl status smbd nmbd --no-pager
sudo ss -tlnp | grep -E ':445|:139'
```

> Bila perlu discovery otomatis untuk Windows 10/11 modern, gunakan
> WS-Discovery (`wsdd`) bila tersedia di repo, atau tetap pakai alamat IP/
> DNS — cara paling andal dan aman.

## 12.2 Skenario Lab

| Share | Path | User berhak | Mode |
|---|---|---|---|
| `public` | `/srv/samba/public` | grup `smbusers` | baca-tulis |
| `project` | `/srv/samba/project` | `budi` (rw), `siti` (ro) | read only + write list |
| `homes` | `/home/<user>` | pemilik | privat |
| `windows-share` | `D:\Share` di `client-win` | `budi` | dipasang di Linux |

---

# TOPIK 13 — INSTALASI DAN KONFIGURASI SAMBA

> **Tujuan:** memasang Samba dan menulis `smb.conf` yang benar untuk
> standalone file server.
> **Estimasi:** 30 menit · **Lab:** LAB-2.5

## 13.1 Konsep

Struktur `smb.conf`: bagian `[global]` + satu bagian per share.

| Parameter | Fungsi |
|---|---|
| `workgroup` | nama workgroup |
| `security = user` | autentikasi user lokal Samba |
| `passdb backend = tdbsam` | database user (`/var/lib/samba/private/passdb.tdb`) |
| `map to guest = never` | tolak akses anonim (aman) |
| `interfaces` + `bind interfaces only` | batasi NIC |
| `server min/max protocol` | batasi versi SMB |
| `valid users` | daftar user/grup yang boleh |
| `read only` / `write list` | hak tulis |
| `create mask` / `directory mask` / `force group` | permission file baru |
| `browseable` | tampil di daftar share |
| `guest ok` | izin akses tanpa login (hindari) |

## 13.2 Langkah Praktik

### LAB-2.5a — Instalasi

```bash
sudo apt update
sudo apt install -y samba samba-common-bin smbclient cifs-utils
samba --version
sudo systemctl enable --now smbd
sudo systemctl status smbd --no-pager
```

### LAB-2.5b — Siapkan direktori & grup

```bash
sudo groupadd -f smbusers
sudo mkdir -p /srv/samba/public /srv/samba/project

sudo chgrp smbusers /srv/samba/public /srv/samba/project
sudo chmod 2775 /srv/samba/public
sudo chmod 2770 /srv/samba/project

sudo tee /srv/samba/public/README.txt >/dev/null <<'EOF'
Share publik lab. Hanya untuk pelatihan.
EOF
sudo chown root:smbusers /srv/samba/public/README.txt
ls -ld /srv/samba/public /srv/samba/project
```

### LAB-2.5c — `smb.conf`

Backup lalu tulis konfigurasi:

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.orig
sudo tee /etc/samba/smb.conf >/dev/null <<'EOF'
#======================= Global Settings =======================
[global]
   workgroup = LAB
   server string = Samba Lab %v
   server role = standalone server
   security = user
   passdb backend = tdbsam
   map to guest = never

   # Ubuntu 26.04: NetBIOS off (default), SMB2+ saja
   disable netbios = yes
   server min protocol = SMB2_10
   server max protocol = SMB3

   interfaces = 192.168.10.10/24
   bind interfaces only = yes

   log file = /var/log/samba/log.%m
   max log size = 1000
   logging = file
   panic action = /usr/share/samba/panic-action %d

   unix charset = UTF-8
   obey pam restrictions = yes
   pam password change = yes
   unix password sync = no

   usershare allow guests = no
   load printers = no
   printing = bsd
   printcap name = /dev/null
   disable spoolss = yes

#======================= Share Definitions =====================
[public]
   comment = Berkas Publik Lab
   path = /srv/samba/public
   browseable = yes
   read only = no
   guest ok = no
   valid users = @smbusers
   force group = smbusers
   create mask = 0664
   directory mask = 2775
   veto files = /.DS_Store/Thumbs.db/desktop.ini/
   delete veto files = yes

[project]
   comment = Proyek (budi rw, siti ro)
   path = /srv/samba/project
   browseable = yes
   read only = yes
   write list = budi
   valid users = budi, siti, dewi
   force group = smbusers
   create mask = 0660
   directory mask = 2770

[homes]
   comment = Home %U
   browseable = no
   read only = no
   create mask = 0600
   directory mask = 0700
EOF

sudo testparm -s
sudo systemctl restart smbd
sudo systemctl status smbd --no-pager
```

> `testparm` menampilkan parameter efektif; perhatikan tidak ada `ERROR`.
> Bila ada `WARNING: The "syslog only" option is deprecated`, abaikan.

### LAB-2.5d — Firewall lokal (sementara)

```bash
sudo ufw status
sudo ufw allow from 192.168.10.0/24 to any app Samba   # bila profil tersedia
# atau:
sudo ufw allow from 192.168.10.0/24 to any port 445 proto tcp
```

Firewall terpusat dibahas Hari 4.

## 13.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `testparm -s` | tanpa error |
| 2 | `systemctl is-active smbd` | `active` |
| 3 | `ss -tlnp \| grep :445` | listening |
| 4 | `smbclient -L //127.0.0.1 -N` | daftar share (anonymous diizinkan untuk list) |
| 5 | `smbclient -L //192.168.10.10 -U budi` | share `public`, `project`, `homes` |

## 13.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `testparm` error | typo parameter | baca pesan, perbaiki nama parameter |
| `smbd` gagal start | port 445 dipakai / config salah | `journalctl -u smbd -n 50` |
| Share tidak muncul | `browseable = no` | ubah atau akses langsung `//host/share` |
| `NT_STATUS_BAD_NETWORK_NAME` | nama share salah | `smbclient -L` dulu |
| Windows tidak menemukan server | NetBIOS off (26.04) | akses `\\192.168.10.10\public` |
| `NT_STATUS_ACCESS_DENIED` | permission/`valid users` | cek `ls -ld`, `namei -l`, `testparm -s` |

---

# TOPIK 14 — KONFIGURASI SAMBA USERS

> **Tujuan:** membuat user Samba, mengelola password, dan mengatur hak
> berbasis grup.
> **Estimasi:** 30 menit · **Lab:** LAB-2.6

## 14.1 Konsep

User Samba adalah **pasangan** dari user Linux:

1. User harus ada di `/etc/passwd` (atau backend lain).
2. Password Samba disimpan di `tdbsam` (`smbpasswd -a`).
3. Hak akses ditentukan kombinasi: permission filesystem + parameter share.

| Perintah | Fungsi |
|---|---|
| `smbpasswd -a <user>` | tambah user + set password |
| `smbpasswd -e <user>` | aktifkan akun |
| `smbpasswd -d <user>` | nonaktifkan akun |
| `smbpasswd -x <user>` | hapus user Samba |
| `pdbedit -L` | daftar user Samba |
| `pdbedit -L -v` | detail (SID, flag, waktu) |
| `smbstatus -b` | sesi aktif |

## 14.2 Langkah Praktik

### LAB-2.6a — Buat user Linux + Samba

```bash
# user dengan home (untuk share [homes])
for u in budi siti dewi; do
  sudo useradd -m -s /bin/bash "$u" || echo "$u sudah ada"
  sudo usermod -aG smbusers "$u"
done

# user tanpa login shell (khusus file sharing)
sudo useradd -M -s /usr/sbin/nologin dian || true
sudo usermod -aG smbusers dian

id budi; id siti
```

Set password Samba (interaktif, dua kali):

```bash
for u in budi siti dewi dian; do
  echo "== $u =="
  sudo smbpasswd -a "$u"      # password: Smb#2026
done

sudo pdbedit -L
sudo pdbedit -L -v | head -30
```

### LAB-2.6b — Nonaktifkan / aktifkan akun

```bash
sudo smbpasswd -d dewi          # nonaktif
sudo pdbedit -L -v | grep -A2 dewi
smbclient -L //192.168.10.10 -U dewi    # gagal
sudo smbpasswd -e dewi          # aktifkan lagi
```

### LAB-2.6c — Hak berbasis grup

```bash
sudo groupadd -f finance
sudo usermod -aG finance siti
sudo mkdir -p /srv/samba/finance
sudo chgrp finance /srv/samba/finance
sudo chmod 2770 /srv/samba/finance
```

Tambahkan share:

```ini
[finance]
   path = /srv/samba/finance
   valid users = @finance
   read only = no
   force group = finance
   create mask = 0660
   directory mask = 2770
```

```bash
sudo testparm -s >/dev/null && sudo systemctl reload smbd
smbclient //192.168.10.10/finance -U siti -c 'ls'
smbclient //192.168.10.10/finance -U budi -c 'ls'    # harus gagal
```

### LAB-2.6d — Password & kebijakan

```bash
# ganti password
sudo smbpasswd budi

# cek status akun
sudo pdbedit -L -v | grep -E 'Unix username|Account Flags|Password last set'

# sinkronisasi password Linux ↔ Samba (opsional, hati-hati)
# unix password sync = yes  (butuh passwd program & pam)
```

> 💡 Di produksi, jangan mengelola user Samba satu per satu secara manual —
> gunakan LDAP/AD (`security = ads`, `winbind`/`sssd`). Materi ini fokus
> standalone server.

## 14.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `pdbedit -L` | `budi`, `siti`, `dewi`, `dian` |
| 2 | `smbclient -L //192.168.10.10 -U budi` | daftar share |
| 3 | `dewi` dinonaktifkan | login gagal |
| 4 | `siti` di `finance` | bisa akses `finance` |
| 5 | `budi` bukan `finance` | `NT_STATUS_ACCESS_DENIED` |

## 14.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Failed to add entry for user` | user Linux tidak ada | `useradd` dulu, lalu `smbpasswd -a` |
| `NT_STATUS_LOGON_FAILURE` | password salah / user nonaktif | `smbpasswd -e`, reset password |
| `NT_STATUS_ACCOUNT_DISABLED` | `smbpasswd -d` | aktifkan kembali |
| User bisa login tapi tidak bisa tulis | permission/`read only` | cek `valid users`, `write list`, `ls -ld` |
| Grup tidak berlaku | user belum re-login | `id <user>`, restart `smbd` |

---

# TOPIK 15 — `smbclient` DAN `smbstatus`

> **Tujuan:** menguji dan memantau share dari CLI seperti klien Windows.
> **Estimasi:** 30 menit · **Lab:** LAB-2.6

## 15.1 Konsep

`smbclient` adalah klien FTP-like untuk SMB. Perintah di dalamnya mirip FTP:
`ls`, `cd`, `get`, `put`, `mkdir`, `rm`, `mput`, `mget`, `recurse`, `prompt`.

| Perintah | Fungsi |
|---|---|
| `smbclient -L //host -U user` | daftar share |
| `smbclient //host/share -U user` | masuk ke share (shell interaktif) |
| `smbclient //host/share -U user -c 'ls; put file'` | mode batch |
| `-m SMB3` | paksa protokol |
| `-d 3` | debug level (troubleshooting) |
| `-N` | tanpa password (anonim) |
| `smbstatus` | sesi, share, lock, proses |
| `smbtree -N` | jelajah workgroup (butuh NetBIOS/browsing → sering kosong di 26.04) |

## 15.2 Langkah Praktik

### LAB-2.6e — Daftar & akses share

```bash
smbclient -L //192.168.10.10 -U budi
smbclient //192.168.10.10/public -U budi <<'EOS'
ls
mkdir dari-linux
cd dari-linux
put /etc/hostname hostname.txt
ls
quit
EOS
```

### LAB-2.6f — Download & upload batch

```bash
cd /tmp
echo "berkas uji $(date)" > uji.txt
smbclient //192.168.10.10/public -U budi -c "put uji.txt uji-$(date +%F).txt; ls"
smbclient //192.168.10.10/public -U budi -c "get README.txt /tmp/README-dari-samba.txt"
cat /tmp/README-dari-samba.txt
```

### LAB-2.6g — `smbstatus` (monitor)

Buka satu sesi interaktif di terminal lain:

```bash
smbclient //192.168.10.10/public -U budi
smb: \> ls
```

Di server:

```bash
sudo smbstatus                 # ringkasan sesi + share + lock
sudo smbstatus -b              # brief: PID, user, machine
sudo smbstatus -L              # daftar file yang di-lock
sudo smbstatus -p              # proses smbd
sudo smbstatus --shares        # statistik share
```

Contoh keluaran `smbstatus -b`:

```
Samba version 4.23.x
PID     Username     Group        Machine     Protocol Version  Encryption  Signing
1234    budi         smbusers     192.168.10.101  SMB3_11        -           AES-128-GMAC
```

### LAB-2.6h — Reload konfigurasi tanpa memutus sesi

```bash
sudo smbcontrol smbd reload-config
# atau
sudo systemctl reload smbd
```

## 15.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `smbclient -L` | share terdaftar |
| 2 | `put` berhasil | file tampil di `/srv/samba/public` |
| 3 | `get` berhasil | isi file sama (`diff`) |
| 4 | `smbstatus -b` | sesi user terlihat |
| 5 | `smbstatus -L` | file lock saat file dibuka |
| 6 | `smbclient -m SMB3` | koneksi sukses |

## 15.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `protocol negotiation failed: NT_STATUS_IO_TIMEOUT` | port 445 diblokir / host salah | `nc -vz 192.168.10.10 445` |
| `NT_STATUS_LOGON_FAILURE` | user/password | `pdbedit -L`, reset |
| `NT_STATUS_ACCESS_DENIED` | permission | cek `ls -ld`, `valid users` |
| `smbstatus` kosong | tidak ada sesi aktif | buka sesi `smbclient` dulu |
| `smbtree` kosong | NetBIOS/browsing mati (26.04) | normal; pakai IP/hostname |
| `put` gagal `NT_STATUS_ACCESS_DENIED` | direktori tidak writable | `chmod 2775`, `force group` |

---

# TOPIK 16 — MENGATUR WINDOWS FILESYSTEMS

> **Tujuan:** memasang share Windows/Linux di Linux (CIFS), mengatur opsi
> mount, dan menangani filesystem Windows (NTFS/exFAT) secara aman.
> **Estimasi:** 45 menit · **Lab:** LAB-2.7

## 16.1 Konsep

| Filesystem | Driver Linux | Catatan |
|---|---|---|
| NTFS | `ntfs3` (kernel, default modern) atau `ntfs-3g` (FUSE) | dukung permission via `cifsacl`/`uid/gid` |
| exFAT | `exfat` (kernel) / `exfatprogs` | untuk USB, tanpa permission POSIX |
| FAT32 | `vfat` | batas file 4 GB |
| CIFS/SMB | `cifs` | share jaringan (bukan lokal) |

Opsi mount CIFS penting:

| Opsi | Fungsi |
|---|---|
| `credentials=/path/file` | hindari password di `fstab` |
| `vers=3.0` / `3.1.1` | versi protokol SMB |
| `uid=`, `gid=` | pemilik file hasil mount |
| `file_mode`/`dir_mode` | permission default |
| `iocharset=utf8` | nama file non-ASCII |
| `nofail`, `_netdev` | jangan gagalkan boot bila share tak tersedia |
| `cifsacl` | hormati ACL Windows (butuh `cifs-utils`) |
| `multiuser` | kredensial per user (server dipakai banyak user) |

## 16.2 Langkah Praktik

### LAB-16.1 — Siapkan share di Windows (`client-win`)

1. Buat folder `C:\Share`, klik kanan → **Properties → Sharing → Advanced Sharing**
   → centang *Share this folder* → Permissions → Everyone: *Change* (lab saja).
2. **Security** tab → Edit → tambahkan user `budi` (atau Everyone) → *Modify*.
3. Catat nama share: `Share`.
4. Buka PowerShell: `net share` (verifikasi).

### LAB-16.2 — Pasang share Windows di `client-linux`

```bash
sudo apt update && sudo apt install -y cifs-utils
sudo mkdir -p /mnt/win /etc/samba

sudo tee /etc/samba/creds-budi >/dev/null <<'EOF'
username=budi
password=Smb#2026
domain=LAB
EOF
sudo chmod 600 /etc/samba/creds-budi
sudo chown root:root /etc/samba/creds-budi

# uji manual
sudo mount -t cifs //192.168.10.101/Share /mnt/win \
  -o credentials=/etc/samba/creds-budi,vers=3.0,uid=$(id -u),gid=$(id -g),iocharset=utf8
mount | grep /mnt/win
ls -l /mnt/win
echo "uji dari linux" | sudo tee /mnt/win/dari-linux.txt
```

Bila `mount error(13): Permission denied`, cek user/password & permission share.

### LAB-16.3 — Permanen di `/etc/fstab`

```
//192.168.10.101/Share  /mnt/win  cifs  credentials=/etc/samba/creds-budi,vers=3.0,uid=1000,gid=1000,iocharset=utf8,nofail,_netdev,x-systemd.automount  0 0
```

```bash
sudo mount -a
df -h /mnt/win
findmnt /mnt/win
sudo umount /mnt/win && sudo mount -a
```

> `x-systemd.automount` membuat mount terjadi saat pertama diakses —
> bagus untuk laptop yang tidak selalu terhubung.

### LAB-16.4 — NTFS/exFAT lokal (USB)

```bash
lsblk -f
sudo apt install -y ntfs-3g exfatprogs
sudo mkdir -p /mnt/usb
sudo mount -t ntfs3 /dev/sdb1 /mnt/usb     # kernel driver
# atau: sudo mount -t ntfs-3g /dev/sdb1 /mnt/usb

# permanent by UUID
sudo blkid /dev/sdb1
echo 'UUID=XXXX-XXXX /mnt/usb ntfs3 defaults,uid=1000,gid=1000,umask=022,nofail 0 0' | sudo tee -a /etc/fstab
sudo mount -a
```

Perbaikan filesystem (setara `chkdsk`):

```bash
sudo ntfsfix /dev/sdb1          # perbaikan ringan; chkdsk penuh dari Windows
sudo fsck.exfat /dev/sdb1       # exFAT
```

> ⚠️ Jangan mount NTFS yang sedang dipakai Windows (fast startup/hibernate) —
> bisa korup. Matikan *Fast Startup* di Windows bila perlu.

### LAB-16.5 — ACL Windows di Linux

```bash
# lihat ACL SMB
smbcacls //192.168.10.10/public README.txt -U budi
# set ACL (contoh: beri siti read)
smbcacls //192.168.10.10/public README.txt -U budi \
  -a 'ACL:siti:ALLOWED/0x0/READ'

# ACL POSIX lokal
sudo apt install -y acl
sudo setfacl -m g:smbusers:rwx /srv/samba/public
getfacl /srv/samba/public
```

## 16.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `mount \| grep cifs` | share terpasang |
| 2 | tulis file dari Linux | muncul di Windows |
| 3 | `findmnt /mnt/win` | opsi sesuai (vers=3.0, uid) |
| 4 | reboot klien | mount otomatis (`nofail`) |
| 5 | `smbcacls` | menampilkan ACL |
| 6 | `lsblk -f` | UUID NTFS/exFAT terbaca |

## 16.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `mount error(13)` | kredensial/permission share | uji `smbclient`, cek Security tab |
| `mount error(2)` | nama share/path salah | `smbclient -L //192.168.10.101 -U budi` |
| `mount error(112): Host is down` | SMB1 dimatikan di klien | tambahkan `vers=3.0` |
| File tidak bisa dieksekusi | `noexec`/`umask` | sesuaikan opsi mount |
| Nama file berantakan | charset | `iocharset=utf8` |
| Boot lambat/gagal | share tidak tersedia | `nofail,_netdev,x-systemd.automount` |
| NTFS read-only | hibernasi Windows | matikan fast startup, `ntfsfix` |

---

# TOPIK 17 — MENGAKSES WINDOWS SHARES

> **Tujuan:** mengakses share dari Windows ke Linux dan sebaliknya, plus
> troubleshooting end-to-end.
> **Estimasi:** 30 menit · **Lab:** LAB-2.8

## 17.1 Konsep

| Skenario | Cara |
|---|---|
| Windows → Linux (Samba) | `\\IP\share`, map network drive, `net use` |
| Linux → Windows | `smbclient`, `mount.cifs`, `gio`/Nautilus |
| Linux → Linux | `smbclient`/CIFS juga bisa |
| Aplikasi | UNC path `\\server\share\file` |

## 17.2 Langkah Praktik

### LAB-17.1 — Dari Windows ke Samba (`client-win`)

Explorer → address bar:

```
\\192.168.10.10\public
```

Login: `LAB\budi` / `Smb#2026` (centang *Remember my credentials* untuk lab).

Map drive via CMD:

```cmd
net use Z: \\192.168.10.10\public /user:LAB\budi Smb#2026 /persistent:yes
net use
dir Z:\
echo uji dari windows > Z:\dari-windows.txt
net use Z: /delete
```

Cek dari server:

```bash
sudo smbstatus -b
ls -l /srv/samba/public
```

### LAB-17.2 — Dari Linux ke Windows (`client-linux`)

```bash
smbclient //192.168.10.101/Share -U budi
# atau mount (Topik 16)
sudo mount -t cifs //192.168.10.101/Share /mnt/win -o credentials=/etc/samba/creds-budi,vers=3.0
ls -l /mnt/win
```

Desktop (bila ada): Files → **Other Locations** → `smb://192.168.10.101/Share`.

### LAB-17.3 — Uji hak akses

| Uji | Perintah | Harapan |
|---|---|---|
| `siti` baca `project` | `smbclient //192.168.10.10/project -U siti -c ls` | berhasil |
| `siti` tulis `project` | `... -c 'put /etc/hostname x.txt'` | `NT_STATUS_ACCESS_DENIED` |
| `budi` tulis `project` | sama | berhasil |
| `dewi` akses `finance` | `smbclient //192.168.10.10/finance -U dewi` | gagal |
| tamu | `smbclient //192.168.10.10/public -N` | gagal (`map to guest = never`) |

### LAB-17.4 — Diagnosa end-to-end

```bash
# 1. resolusi nama
getent hosts srv-app.lab.local
# 2. port
nc -vz 192.168.10.10 445
# 3. share list
smbclient -L //192.168.10.10 -U budi -d 1
# 4. log server
sudo tail -n 30 /var/log/samba/log.192.168.10.101
# 5. status sesi
sudo smbstatus -b
```

## 17.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `\\192.168.10.10\public` di Explorer | isi folder tampil |
| 2 | map drive + tulis file | file terlihat di server |
| 3 | `net use` | drive terdaftar |
| 4 | Linux mount Windows share | bisa baca/tulis |
| 5 | matriks hak akses | sesuai tabel |
| 6 | `smbstatus` | sesi tercatat |

## 17.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Windows minta password berulang | kredensial tersimpan salah | `net use * /delete`, Credential Manager → hapus |
| "Windows cannot access \\..." | NetBIOS off / port 445 | pakai IP, cek `nc -vz`, firewall |
| Akses lambat | DNS/reverse lookup | tambahkan entri `hosts`/DNS, `smb ports = 445` |
| Hanya bisa baca | `read only = yes` | `write list`/`read only = no` |
| Linux mount terputus | `_netdev`/timeout | `soft`, `x-systemd.automount` |
| File terkunci | sesi masih terbuka | `smbstatus -L`, tutup sesi, `smbcontrol` |

---

# LAB HARIAN & PENILAIAN HARI 2

## Daftar Lab

| Kode | Judul | Bukti |
|---|---|---|
| LAB-2.1 | Squid: instalasi, cache, log | `squid -k parse`, `X-Cache`, potongan `access.log` |
| LAB-2.2 | Konfigurasi klien: manual, PAC, transparan | screenshot setting proxy + log |
| LAB-2.3 | Squid security: auth, blokir, anti open-proxy | 407/200/403 + `access.log` |
| LAB-2.4 | NGINX reverse proxy, TLS, cache | `nginx -t`, `X-Backend`, `X-Cache-Status` |
| LAB-2.5 | Samba: instalasi + `smb.conf` | `testparm -s`, `smbclient -L` |
| LAB-2.6 | User Samba, `smbclient`, `smbstatus` | `pdbedit -L`, `smbstatus -b`, uji hak |
| LAB-2.7 | Mount CIFS + NTFS | `findmnt`, uji tulis |
| LAB-2.8 | Akses share dua arah | screenshot Explorer + `net use` |

## Kuis Hari 2 (5 soal)

1. Mengapa `http_access allow localnet` harus berada sebelum `http_access deny all`?
2. Apa perbedaan `http_port 3128` dan `http_port 3129 intercept`?
3. Jelaskan dua header yang wajib diteruskan reverse proxy dan alasannya.
4. Mengapa Windows tidak menemukan server Samba Ubuntu 26.04 di "Network"?
5. Apa risiko share dengan `guest ok = yes` dan `map to guest = bad user`?

<details>
<summary>Kunci jawaban (untuk instruktur)</summary>

1. Squid mengevaluasi `http_access` berurutan; aturan pertama yang cocok
   menentukan hasil. `deny all` di akhir menutup semua yang tidak diizinkan
   sebelumnya.
2. `http_port 3128` adalah proxy eksplisit (klien harus dikonfigurasi).
   `intercept` menerima koneksi yang dibelokkan NAT (transparent), tanpa
   konfigurasi klien — hanya untuk HTTP.
3. `Host` (agar aplikasi tahu nama situs yang diminta, penting untuk vhost/
   redirect) dan `X-Forwarded-For`/`X-Real-IP` (agar aplikasi tahu IP klien
   asli untuk log, ACL, rate limit).
4. Samba 4.23 di Ubuntu 26.04 menonaktifkan NetBIOS secara default sehingga
   browsing legacy tidak berfungsi; akses harus lewat `\\IP\share` atau DNS.
5. Siapa pun di jaringan bisa membaca/menulis tanpa kredensial; `bad user`
   memetakan login gagal ke tamu sehingga audit hilang dan data bisa
   dimanipulasi. Gunakan `map to guest = never` dan `guest ok = no`.

</details>

## Checklist Kompetensi Hari 2

- [ ] Dapat menulis `squid.conf` minimal yang aman dari nol.
- [ ] Dapat menjelaskan urutan evaluasi `http_access`.
- [ ] Dapat memaksa autentikasi proxy dan memblokir domain.
- [ ] Dapat memasang reverse proxy NGINX + header + TLS.
- [ ] Dapat membedakan forward vs reverse proxy dengan contoh lab.
- [ ] Dapat membuat share Samba dengan hak berbeda per user/grup.
- [ ] Dapat memantau sesi SMB dengan `smbstatus`.
- [ ] Dapat me-mount share Windows di Linux secara permanen.

## Ringkasan Perintah Hari 2

```bash
# Squid
sudo apt install -y squid
sudo squid -k parse && sudo systemctl restart squid
sudo tail -f /var/log/squid/access.log
curl -x http://proxyuser:Proxy%232026@192.168.10.1:3128 -I http://example.com

# NGINX
sudo apt install -y nginx
sudo nginx -t && sudo systemctl reload nginx
curl -I http://app.lab.local

# Samba
sudo apt install -y samba smbclient cifs-utils
sudo testparm -s && sudo systemctl restart smbd
sudo smbpasswd -a budi
smbclient -L //192.168.10.10 -U budi
sudo smbstatus -b

# CIFS
sudo mount -t cifs //192.168.10.101/Share /mnt/win \
  -o credentials=/etc/samba/creds-budi,vers=3.0,uid=$(id -u),gid=$(id -g)
```

---

**Selanjutnya:** `hari-3-dns-backup-automation.md` — BIND9, backup &
recovery, dan otomasi cron/at.
