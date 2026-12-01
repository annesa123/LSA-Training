# HARI 3 — DNS, BACKUP & RECOVERY, AUTOMATION
### Topik 18–34 | 08.00–16.30 | Host: `srv-app` (192.168.10.10), `gw-lab`, `client-win`

> **Prasyarat:** snapshot `H2-end`; `srv-app` punya `bind9`, `dnsutils`,
> `rsync`, `dump` terpasang; ruang disk ≥ 10 GB untuk latihan backup.

**Hasil akhir hari 3**

| Komponen | Nilai |
|---|---|
| Zona forward | `lab.local` (authoritative di `srv-app`) |
| Zona reverse | `10.168.192.in-addr.arpa` |
| Secondary (opsional) | `srv-dns2` 192.168.10.11 |
| Klien | semua VM & Windows memakai `192.168.10.10` sebagai DNS |
| Backup | `/backup/{daily,weekly,monthly}`, retensi 7/4/12 |
| Otomasi | cron job backup + systemd timer + `at` sekali jalan |

---

# BAGIAN A — DOMAIN NAME SYSTEM (TOPIK 18–25)

# TOPIK 18 — CARA KERJA DNS

> **Tujuan:** menjelaskan resolusi nama dari klien sampai authoritative server.
> **Estimasi:** 20 menit

## 18.1 Konsep

DNS menerjemahkan nama → alamat (dan sebaliknya). Prosesnya berlapis:

```
Klien ──► Resolver (stub) ──► Recursive resolver ──► Root ──► TLD ──► Authoritative
         (systemd-resolved)   (ISP/BIND lokal)       (.)     (.local? tidak ada)
```

### Resolusi rekursif vs iteratif

| Model | Penjelasan | Contoh |
|---|---|---|
| **Rekursif** | klien minta "jawaban final" ke resolver; resolver yang bekerja keras | klien → BIND lokal |
| **Iteratif** | resolver menanyakan satu per satu ke server otoritatif | BIND → root → TLD → NS domain |

### Cache & TTL

- Setiap record punya **TTL** (detik). Resolver menyimpan jawaban selama TTL.
- Cache mempercepat & mengurangi trafik, tetapi perubahan DNS butuh waktu
  propagasi (sampai TTL habis).
- Negative cache memakai TTL dari field terakhir SOA (`minimum`).

### Langkah resolusi (contoh `www.lab.local`)

1. Aplikasi memanggil `getaddrinfo()`.
2. `/etc/nsswitch.conf`: `hosts: files dns` → cek `/etc/hosts` dulu.
3. Bila tidak ada, kirim query ke resolver di `/etc/resolv.conf`
   (`nameserver 192.168.10.10`).
4. BIND mencari di zona `lab.local` (authoritative) → mengembalikan `A`.
5. Jawaban di-cache sesuai TTL.

### Port & protokol

| Port | Fungsi |
|---|---|
| 53/udp | query biasa (cepat, tanpa handshake) |
| 53/tcp | zone transfer (AXFR/IXFR), respons > 512 byte, DNSSEC |
| 853/tcp | DNS over TLS (tidak dipakai di lab) |

## 18.2 Demonstrasi

```bash
# lihat jalur resolusi
getent hosts www.lab.local
resolvectl query www.lab.local 2>/dev/null || cat /etc/resolv.conf

# tanpa cache, tanyakan langsung ke server tertentu
dig @192.168.10.10 www.lab.local +norecurse
dig @1.1.1.1 example.com +trace | head -20
```

---

# TOPIK 19 — TIPE DNS SERVER

> **Tujuan:** membedakan peran server DNS dan memilih peran yang tepat.
> **Estimasi:** 15 menit

## 19.1 Konsep

| Tipe | Fungsi | Contoh di lab |
|---|---|---|
| **Caching-only** | hanya menyimpan cache, tidak punya zona | resolver di `gw-lab` (opsional) |
| **Recursive resolver** | melayani klien dengan rekursi | BIND dengan `recursion yes` |
| **Authoritative primary (master)** | pemilik data zona, sumber perubahan | `srv-app` untuk `lab.local` |
| **Authoritative secondary (slave)** | salinan zona, mengambil via AXFR/IXFR | `srv-dns2` (opsional) |
| **Forwarder** | meneruskan query ke resolver lain | `named.conf.options` `forwarders` |
| **Stub** | hanya tahu NS zona tertentu | kasus khusus |
| **Split-horizon** | jawaban berbeda untuk internal/eksternal | konsep (view) |

## 19.2 Aturan penting

- **Jangan** menjalankan resolver terbuka (`allow-recursion` ke `any`) —
  bisa dipakai DNS amplification attack.
- Primary dan secondary **tidak** boleh berada di host yang sama (tidak ada
  redundansi).
- Di lab, `srv-app` melakukan dua peran: authoritative `lab.local` **dan**
  resolver untuk klien lab. Ini praktis, tetapi di produksi sebaiknya dipisah.

```bash
# cek peran server saat ini (setelah Topik 21)
sudo rndc status
dig @192.168.10.10 lab.local SOA +short
```

---

# TOPIK 20 — DOMAIN NAME SPACE

> **Tujuan:** memahami hierarki nama, FQDN, zona, delegasi, dan reverse zone.
> **Estimasi:** 20 menit

## 20.1 Konsep

```
. (root)
├── com
│   └── example
│       └── www
├── id
│   └── ac
│       └── kampus
└── local            ← TLD internal (dipakai lab, tidak ada di internet)
    └── lab
        ├── www
        ├── mail
        └── srv-app
```

| Istilah | Arti |
|---|---|
| Label | satu bagian nama (`www`, `lab`) |
| FQDN | nama lengkap berakhir titik: `www.lab.local.` |
| Zona | bagian ruang nama yang dikelola satu server |
| Delegasi | penyerahan subzona ke NS lain (`sub.lab.local NS ns1.sub...`) |
| Reverse zone | `10.168.192.in-addr.arpa` untuk `192.168.10.0/24` |
| Root hints | daftar server root (`.`) |
| Glue record | A/AAAA untuk NS yang berada di dalam zona yang didelegasikan |

### Batasan teknis

| Item | Batas |
|---|---|
| Panjang label | 63 karakter |
| Panjang FQDN | 255 karakter |
| Total label | 127 |
| Karakter | huruf, angka, tanda hubung (`-`), tidak boleh di awal/akhir label |
| Case | tidak peka huruf besar/kecil |

### Reverse zone: mengapa `10.168.192`?

IP `192.168.10.10` → oktet dibalik → `10.10.168.192` → zona
`10.168.192.in-addr.arpa`. Karena lab memakai /24, zona yang dibuat adalah
`10.168.192.in-addr.arpa` dan record PTR-nya hanya oktet terakhir
(`10 IN PTR srv-app.lab.local.`).

## 20.2 Latihan konsep (tanpa server)

```bash
# dari mesin dengan internet
dig +short ns ubuntu.com
dig +short mx gmail.com
dig -x 8.8.8.8 +short
```

---

# TOPIK 21 — INSTALASI DAN KONFIGURASI DNS SERVER

> **Tujuan:** memasang BIND9, mengatur listener/recursion/forwarder, dan
> menyelesaikan konflik dengan `systemd-resolved`.
> **Estimasi:** 60 menit · **Lab:** LAB-3.1

## 21.1 Konsep

| Path | Isi |
|---|---|
| `/etc/bind/named.conf` | pintu masuk (include berkas lain) |
| `/etc/bind/named.conf.options` | opsi global (listen, recursion, forwarder) |
| `/etc/bind/named.conf.local` | deklarasi zona lokal |
| `/etc/bind/named.conf.default-zones` | zona bawaan (localhost, 127.in-addr.arpa) |
| `/var/cache/bind/` | working directory, zona secondary, journal |
| `/var/lib/bind/` | zona dinamis (bila `ddns`) |
| `/etc/bind/db.*` | berkas zona (konvensi) |
| `/etc/bind/rndc.key` | kunci kontrol `rndc` |
| `/var/log/syslog` | log named (default) |

Service: `named` (alias `bind9`). Perintah:

```bash
sudo named-checkconf
sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo rndc status
sudo rndc reload
sudo systemctl restart named
sudo journalctl -u named -n 50 --no-pager
```

## 21.2 Langkah Praktik

### LAB-3.1a — Instalasi

```bash
sudo apt update
sudo apt install -y bind9 bind9utils bind9-doc dnsutils
named -v
sudo systemctl status named --no-pager
sudo ss -lunp | grep :53
```

### LAB-3.1b — Selesaikan konflik port 53

`systemd-resolved` memakai `127.0.0.53:53`. BIND butuh 53 di `127.0.0.1` dan
`192.168.10.10`. Pilih salah satu:

**Opsi A (disarankan, tetap memakai resolved untuk hal lain):**

```bash
sudo sed -i 's/^#\?DNSStubListener=.*/DNSStubListener=no/' /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
sudo ss -lunp | grep :53          # 127.0.0.53 hilang
```

Lalu arahkan `resolv.conf` ke BIND:

```bash
sudo rm -f /etc/resolv.conf
echo 'nameserver 127.0.0.1' | sudo tee /etc/resolv.conf
sudo chattr +i /etc/resolv.conf 2>/dev/null || true   # cegah ditimpa (lab)
```

**Opsi B (paling sederhana untuk lab):**

```bash
sudo systemctl disable --now systemd-resolved
sudo rm -f /etc/resolv.conf
printf 'nameserver 127.0.0.1\nnameserver 192.168.10.1\n' | sudo tee /etc/resolv.conf
```

> ⚠️ Setelah `resolv.conf` menunjuk `127.0.0.1`, **jangan** restart BIND tanpa
> zona yang valid — semua resolusi di server itu akan gagal. Siapkan rollback
> (snapshot) sebelum mulai.

### LAB-3.1c — `named.conf.options`

`/etc/bind/named.conf.options`:

```bind
options {
    directory "/var/cache/bind";

    // dengarkan di loopback & IP lab saja
    listen-on port 53 { 127.0.0.1; 192.168.10.10; };
    listen-on-v6 { none; };

    // siapa yang boleh bertanya & memakai rekursi
    allow-query     { localhost; 192.168.10.0/24; };
    allow-recursion { localhost; 192.168.10.0/24; };
    allow-transfer  { none; };

    // resolver untuk domain di luar zona lokal
    forwarders { 10.0.2.3; 1.1.1.1; };
    forward first;

    recursion yes;
    notify yes;
    dnssec-validation auto;
    auth-nxdomain no;

    // kurangi informasi yang bocor
    version "not disclosed";
    minimal-responses yes;
    max-cache-ttl 3600;
    max-ncache-ttl 900;
};
```

> `10.0.2.3` adalah DNS NAT VirtualBox; `1.1.1.1` untuk cadangan. Di jaringan
> nyata, gunakan resolver internal/ISP yang sah.

### LAB-3.1d — Deklarasi zona

`/etc/bind/named.conf.local`:

```bind
// Zona forward
zone "lab.local" {
    type primary;
    file "/etc/bind/db.lab.local";
    allow-transfer { 192.168.10.11; };
    also-notify { 192.168.10.11; };
};

// Zona reverse 192.168.10.0/24
zone "10.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/db.192.168.10";
    allow-transfer { 192.168.10.11; };
};

// Zona lokal standar (sudah ada di default-zones)
// zone "localhost" { ... };
```

> BIND 9.20 menerima sintaks baru `type primary;` / `primaries { ... }`.
> Sintaks lama `type master;` / `masters { ... }` masih berfungsi tetapi
> menghasilkan peringatan deprecation.

### LAB-3.1e — Berkas zona forward

`/etc/bind/db.lab.local`:

```bind
$TTL 604800
$ORIGIN lab.local.
@   IN  SOA srv-app.lab.local. admin.lab.local. (
        2026120101  ; Serial  (YYYYMMDDnn)
        3600        ; Refresh
        900         ; Retry
        1209600     ; Expire
        300 )       ; Negative caching TTL

; Name servers
@           IN  NS      srv-app.lab.local.
@           IN  NS      dns2.lab.local.

; A / AAAA
@           IN  A       192.168.10.10
srv-app     IN  A       192.168.10.10
gw          IN  A       192.168.10.1
dns2        IN  A       192.168.10.11
mail        IN  A       192.168.10.20
client-win  IN  A       192.168.10.101
client-linux IN A       192.168.10.102

; Alias
www         IN  CNAME   srv-app
intranet    IN  CNAME   srv-app
ftp         IN  CNAME   srv-app
proxy       IN  CNAME   gw
pma         IN  CNAME   srv-app
app         IN  A       192.168.10.1

; Mail
@           IN  MX  10  mail.lab.local.
mail        IN  A       192.168.10.20

; Layanan
_imap._tcp      IN SRV 0 5 143 mail.lab.local.
_imaps._tcp     IN SRV 0 5 993 mail.lab.local.
_smtp._tcp      IN SRV 0 5  25 mail.lab.local.
_http._tcp      IN SRV 0 5  80 srv-app.lab.local.

; Teks (SPF/DMARC untuk latihan Zimbra)
@           IN  TXT     "v=spf1 mx a -all"
_dmarc      IN  TXT     "v=DMARC1; p=none; rua=mailto:admin@lab.local"

; Wildcard (hati-hati)
*.dev       IN  A       192.168.10.10
```

### LAB-3.1f — Berkas zona reverse

`/etc/bind/db.192.168.10`:

```bind
$TTL 604800
$ORIGIN 10.168.192.in-addr.arpa.
@   IN  SOA srv-app.lab.local. admin.lab.local. (
        2026120101
        3600
        900
        1209600
        300 )

@       IN  NS  srv-app.lab.local.
@       IN  NS  dns2.lab.local.

1       IN  PTR gw.lab.local.
10      IN  PTR srv-app.lab.local.
11      IN  PTR dns2.lab.local.
20      IN  PTR mail.lab.local.
101     IN  PTR client-win.lab.local.
102     IN  PTR client-linux.lab.local.
```

### LAB-3.1g — Uji & jalankan

```bash
sudo named-checkconf
sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/db.192.168.10
sudo systemctl restart named
sudo systemctl status named --no-pager
sudo ss -lunp | grep :53
sudo rndc status
```

Bila AppArmor memblokir (zona di luar `/etc/bind`):

```bash
sudo dmesg | grep -i apparmor | tail
sudo aa-status | grep named
# izinkan path tambahan di /etc/apparmor.d/local/usr.sbin.named, lalu:
sudo systemctl reload apparmor
```

## 21.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `named-checkconf` | tanpa output (OK) |
| 2 | `named-checkzone` | `loaded serial ...` |
| 3 | `systemctl is-active named` | `active` |
| 4 | `ss -lunp \| grep :53` | `127.0.0.1:53` dan `192.168.10.10:53` |
| 5 | `dig @127.0.0.1 www.lab.local` | `NOERROR` + A record |
| 6 | `rndc status` | versi, jumlah zona |
| 7 | `journalctl -u named -n 20` | tidak ada `zone ... not loaded` |

## 21.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `address already in use` | `systemd-resolved` di 53 | `DNSStubListener=no` atau matikan resolved |
| `zone lab.local/IN: loading from master file ... failed` | sintaks zona | `named-checkzone`, cek titik akhir nama |
| `SERVFAIL` untuk semua | forwarder tak terjangkau / DNSSEC | uji `dig @1.1.1.1`, coba `dnssec-validation no` (diagnosa) |
| `REFUSED` dari klien | `allow-query` | tambahkan subnet klien |
| `rndc: connect failed` | `rndc.key`/service mati | `systemctl restart named` |
| Perubahan tidak terlihat | serial tidak naik / cache klien | naikkan serial, `rndc reload`, flush cache klien |
| AppArmor denial | path zona tidak diizinkan | tambahkan ke profil lokal |

---

# TOPIK 22 — KONFIGURASI `named.conf` DAN DATABASES

> **Tujuan:** menguasai deklarasi zona, opsi keamanan, transfer zona, dan
> pengelolaan serial.
> **Estimasi:** 45 menit · **Lab:** LAB-3.2

## 22.1 Konsep

Struktur `named.conf`:

```bind
// global
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
```

Opsi keamanan penting:

| Opsi | Fungsi | Nilai lab |
|---|---|---|
| `listen-on` | interface yang didengarkan | loopback + 192.168.10.10 |
| `allow-query` | siapa boleh query | localhost + labnet |
| `allow-recursion` | siapa boleh rekursi | localhost + labnet |
| `allow-transfer` | siapa boleh AXFR | hanya `192.168.10.11` |
| `allow-update` | dynamic update | `none` (kecuali DDNS) |
| `notify` | kirim NOTIFY ke secondary | `yes` |
| `also-notify` | daftar secondary | `192.168.10.11` |
| `dnssec-validation` | validasi DNSSEC | `auto` |
| `version` | string versi | disembunyikan |
| `rate-limit` | batasi query per klien | opsional |

## 22.2 Langkah Praktik

### LAB-3.2a — Secondary zone (opsional, butuh `srv-dns2`)

Di `srv-dns2` (192.168.10.11):

```bash
sudo apt install -y bind9 bind9utils dnsutils
```

`/etc/bind/named.conf.local`:

```bind
zone "lab.local" {
    type secondary;
    primaries { 192.168.10.10; };
    file "/var/cache/bind/db.lab.local";
};

zone "10.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.10.10; };
    file "/var/cache/bind/db.192.168.10";
};
```

`/etc/bind/named.conf.options` di secondary: `allow-query { 192.168.10.0/24; };`,
`recursion no;` (khusus authoritative), `allow-transfer { none; };`.

```bash
sudo named-checkconf
sudo systemctl restart named
sudo tail -f /var/log/syslog | grep -i transfer
dig @192.168.10.11 www.lab.local
```

### LAB-3.2b — Uji transfer zona

```bash
# dari srv-dns2 (diizinkan)
dig @192.168.10.10 lab.local AXFR

# dari client-linux (harus ditolak)
dig @192.168.10.10 lab.local AXFR
# → Transfer failed / REFUSED
```

### LAB-3.2c — Perubahan zona & serial

Ubah `db.lab.local`: tambahkan host baru.

```bash
sudo cp /etc/bind/db.lab.local /etc/bind/db.lab.local.bak
sudo sed -i 's/^       2026120101/        2026120102/' /etc/bind/db.lab.local
# tambahkan record
echo 'helpdesk    IN  A       192.168.10.10' | sudo tee -a /etc/bind/db.lab.local
sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo rndc reload lab.local
dig @192.168.10.10 helpdesk.lab.local +short
```

> **Serial wajib naik** setiap perubahan. Konvensi `YYYYMMDDnn` memudahkan
> audit. Secondary hanya mengambil ulang bila serial primary lebih besar.

### LAB-3.2d — View / split-horizon (konsep + contoh)

```bind
view "internal" {
    match-clients { 192.168.10.0/24; };
    recursion yes;
    zone "lab.local" { type primary; file "/etc/bind/db.lab.local"; };
};

view "external" {
    match-clients { any; };
    recursion no;
    zone "lab.local" { type primary; file "/etc/bind/db.lab.local.ext"; };
};
```

> Di lab cukup dipahami; menerapkan view menuntut pemindahan **semua** zona
> ke dalam view (termasuk `localhost`), jika tidak `named-checkconf` gagal.

## 22.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `named-checkconf` | OK |
| 2 | `dig AXFR` dari secondary | daftar record lengkap |
| 3 | `dig AXFR` dari klien biasa | `Transfer failed` |
| 4 | record baru | muncul setelah `rndc reload` |
| 5 | serial | bertambah |
| 6 | `rndc status` | zona terdaftar |

## 22.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Secondary tidak mengambil zona | `allow-transfer` salah / port 53 TCP tertutup | cek `allow-transfer`, `nc -vz 192.168.10.10 53` |
| `zone ... expired` | primary tak terjangkau > `expire` | perbaiki konektivitas, restart secondary |
| `notify` tidak terkirim | `also-notify` salah | cek `syslog` untuk `sending notifies` |
| Serial tidak berubah | lupa edit | naikkan serial |
| `dns_rdata_fromtext: ... bad name` | titik akhir hilang | FQDN harus diakhiri titik di zona |

---

# TOPIK 23 — DNS RESOURCE RECORD FORMATS

> **Tujuan:** menulis dan membaca semua record yang dipakai sehari-hari.
> **Estimasi:** 60 menit · **Lab:** LAB-3.2

## 23.1 Format Umum

```
<name>  [<TTL>]  [<class>]  <type>  <data>
```

- `<name>`: nama relatif terhadap `$ORIGIN`, `@` = zona itu sendiri.
- `<TTL>`: opsional bila `$TTL` sudah ditetapkan.
- `<class>`: hampir selalu `IN` (Internet).
- Baris diawali spasi = melanjutkan record sebelumnya.

## 23.2 Tabel Record

| Tipe | Fungsi | Contoh | Catatan |
|---|---|---|---|
| `SOA` | otoritas zona | `@ IN SOA ns1 admin (serial refresh retry expire minimum)` | satu per zona |
| `NS` | server nama zona | `@ IN NS srv-app.lab.local.` | minimal 2 untuk produksi |
| `A` | nama → IPv4 | `www IN A 192.168.10.10` | — |
| `AAAA` | nama → IPv6 | `www IN AAAA 2001:db8::10` | — |
| `CNAME` | alias nama | `www IN CNAME srv-app` | tidak boleh untuk `@`, tidak boleh punya record lain |
| `PTR` | IP → nama (reverse) | `10 IN PTR srv-app.lab.local.` | di zona `in-addr.arpa` |
| `MX` | mail exchanger | `@ IN MX 10 mail.lab.local.` | angka = prioritas (kecil = utama) |
| `TXT` | teks bebas | `@ IN TXT "v=spf1 mx -all"` | SPF, verifikasi domain, DMARC |
| `SRV` | lokasi layanan | `_imaps._tcp IN SRV 0 5 993 mail...` | format `prioritas bobot port target` |
| `CAA` | otorisasi CA | `@ IN CAA 0 issue "letsencrypt.org"` | keamanan sertifikat |
| `NAPTR` | transformasi nama | (jarang) | teleponi/SIP |
| `DS`/`DNSKEY`/`RRSIG` | DNSSEC | otomatis oleh `dnssec-signzone` | jangan diedit manual |
| `TLSA` | sertifikat DANE | `_443._tcp IN TLSA 3 1 1 ...` | opsional |
| `HINFO` | info host | `@ IN HINFO "x86" "Linux"` | jarang, bocorkan info |

### Penjelasan SOA

```bind
@ IN SOA srv-app.lab.local. admin.lab.local. (
    2026120101 ; SERIAL  — naik setiap perubahan
    3600       ; REFRESH — secondary cek tiap 1 jam
    900        ; RETRY   — ulangi tiap 15 menit bila gagal
    1209600    ; EXPIRE  — buang zona setelah 14 hari gagal
    300 )      ; MINIMUM — TTL negative cache
```

## 23.3 Langkah Praktik

### LAB-3.2e — Tambah record lengkap

Tambahkan ke `db.lab.local` (setelah menaikkan serial):

```bind
; server aplikasi tambahan
erp         IN  A       192.168.10.10
erp.dev     IN  A       192.168.10.10

; alias bertingkat (boleh CNAME ke CNAME? hindari)
www.erp     IN  CNAME   erp

; mail
@           IN  MX  20  backup-mail.lab.local.
backup-mail IN  A       192.168.10.21

; verifikasi & kebijakan
default._domainkey IN TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkq...contoh"
@           IN  CAA 0 issue "letsencrypt.org"

; SRV untuk autodiscover (contoh)
_autodiscover._tcp IN SRV 0 0 443 mail.lab.local.
```

```bash
sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo rndc reload lab.local
for r in erp erp.dev www.erp backup-mail; do dig @192.168.10.10 "$r.lab.local" +short; done
dig @192.168.10.10 lab.local MX +short
dig @192.168.10.10 lab.local CAA +short
dig @192.168.10.10 _autodiscover._tcp.lab.local SRV +short
```

### LAB-3.2f — Validasi kesalahan umum

| Kesalahan | Gejala | Perbaikan |
|---|---|---|
| Lupa titik akhir | `www.lab.local.lab.local` | akhiri FQDN dengan `.` |
| CNAME untuk `@` | `named-checkzone` error | gunakan `A`/`ALIAS` (BIND tidak punya ALIAS) |
| CNAME + A pada nama sama | error | pilih salah satu |
| Dua MX prioritas sama | perilaku tak tentu | bedakan angka |
| PTR tidak cocok A | `dig -x` aneh | samakan nama |
| Serial tidak naik | secondary basi | naikkan |

## 23.4 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `named-checkzone` | OK |
| 2 | `dig erp.lab.local` | A record |
| 3 | `dig www.erp.lab.local` | CNAME → erp → A |
| 4 | `dig lab.local MX` | dua MX dengan prioritas berbeda |
| 5 | `dig lab.local TXT` | SPF & DKIM |
| 6 | `dig -x 192.168.10.10` | `srv-app.lab.local.` |

## 23.5 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `CNAME and other data` | CNAME + A/MX | hapus salah satu |
| `NS has no address` | glue hilang | tambahkan A untuk NS |
| `MX record ... is a CNAME` | target MX berupa CNAME | arahkan ke nama ber-A |
| TXT terpotong | >255 karakter per string | pecah jadi beberapa string `"..." "..."` |
| Record tidak muncul | serial/lupa reload | `rndc reload`, cek serial |

---

# TOPIK 24 — PENGUJIAN DNS SERVER

> **Tujuan:** menguji DNS secara sistematis: query, rekursi, transfer,
> negatif, dan interpretasi status.
> **Estimasi:** 45 menit · **Lab:** LAB-3.3

## 24.1 Alat & Opsi

| Alat | Kegunaan |
|---|---|
| `dig` | alat utama, output terstruktur |
| `host` | ringkas |
| `nslookup` | kompatibilitas (interaktif) |
| `resolvectl query` | uji resolver sistem |
| `rndc` | kontrol & status server |
| `dnstap`/`query log` | audit query |

Opsi `dig` penting:

| Opsi | Arti |
|---|---|
| `@server` | tanyakan ke server tertentu |
| `+short` | jawaban ringkas |
| `+norecurse` | non-rekursif (uji authoritative) |
| `+recurse` | minta rekursi |
| `+trace` | ikuti delegasi dari root |
| `+dnssec` | minta record DNSSEC |
| `-x` | reverse lookup |
| `AXFR` | transfer zona |
| `+tcp` | paksa TCP |
| `+time=2 +tries=1` | timeout cepat |

Status respons:

| Status | Arti |
|---|---|
| `NOERROR` | berhasil (bisa kosong = NODATA) |
| `NXDOMAIN` | nama tidak ada |
| `SERVFAIL` | server gagal memproses (sering DNSSEC/forwarder) |
| `REFUSED` | ditolak ACL |
| `FORMERR` | query salah format |
| `NOTIMP` | tipe query tak didukung |

## 24.2 Langkah Praktik

### LAB-3.3a — Rangkaian uji wajib

```bash
# 1. authoritative forward
dig @192.168.10.10 www.lab.local
dig @192.168.10.10 www.lab.local +short

# 2. non-rekursif (membuktikan authoritative)
dig @192.168.10.10 www.lab.local +norecurse

# 3. reverse
dig @192.168.10.10 -x 192.168.10.10 +short

# 4. MX, TXT, SRV
dig @192.168.10.10 lab.local MX +short
dig @192.168.10.10 lab.local TXT +short
dig @192.168.10.10 _imaps._tcp.lab.local SRV +short

# 5. negatif
dig @192.168.10.10 tidakada.lab.local
# → status: NXDOMAIN, AUTHORITY: SOA

# 6. rekursi ke luar
dig @192.168.10.10 example.com +short

# 7. transfer (dari secondary)
dig @192.168.10.10 lab.local AXFR | head -20

# 8. DNSSEC (opsional)
dig @192.168.10.10 lab.local +dnssec | grep -E 'RRSIG|flags'
```

### LAB-3.3b — Uji dari klien & Windows

```bash
# client-linux
cat /etc/resolv.conf
dig www.lab.local +short
getent hosts www.lab.local

# client-win (CMD)
nslookup www.lab.local 192.168.10.10
nslookup -type=MX lab.local 192.168.10.10
ipconfig /all | findstr /i "DNS Servers"
ipconfig /flushdns
```

### LAB-3.3c — Query logging (audit)

Tambahkan sementara di `named.conf.options`:

```bind
    querylog yes;
```
atau:

```bash
sudo rndc querylog
sudo tail -f /var/log/syslog | grep -i 'query:'
# lakukan beberapa dig dari klien
sudo rndc querylog        # matikan lagi
```

### LAB-3.3d — Uji ketahanan konfigurasi

```bash
# apakah server menjadi open resolver?
dig @192.168.10.10 example.com +short          # dari srv-app → boleh
# dari IP di luar labnet (mis. host via NAT) → harus REFUSED/timeout
dig @<IP-publik-lab> example.com +short

# pastikan versi tidak bocor
dig @192.168.10.10 version.bind CH TXT

# cek port TCP
nc -vz 192.168.10.10 53
```

## 24.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `dig www.lab.local` | NOERROR + A |
| 2 | `+norecurse` | tetap NOERROR (authoritative) |
| 3 | `dig -x` | PTR benar |
| 4 | NXDOMAIN | status NXDOMAIN + SOA |
| 5 | rekursi | jawaban untuk `example.com` |
| 6 | AXFR dari klien | ditolak |
| 7 | `version.bind` | `not disclosed` |
| 8 | Windows `nslookup` | jawaban sama |

## 24.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `connection timed out` | firewall/`listen-on` | `ss -lunp`, `ufw allow 53` |
| `SERVFAIL` semua domain luar | forwarder/DNSSEC | uji `dig @1.1.1.1`, coba `dnssec-validation no` |
| `REFUSED` | `allow-query` | tambah subnet klien |
| Jawaban berbeda antar server | cache/TTL | `rndc flush`, bandingkan serial |
| `dig -x` NXDOMAIN | reverse zone/PTR salah | cek `$ORIGIN`, nama PTR |
| AXFR gagal dari secondary | `allow-transfer` | izinkan IP secondary |

---

# TOPIK 25 — SETTING DNS CLIENT

> **Tujuan:** mengonfigurasi klien Linux & Windows agar memakai DNS lab.
> **Estimasi:** 30 menit · **Lab:** LAB-3.3

## 25.1 Konsep

| Berkas/alat | Fungsi |
|---|---|
| `/etc/resolv.conf` | daftar nameserver & search domain |
| `systemd-resolved` | resolver modern (`resolvectl`) |
| Netplan | sumber konfigurasi jaringan di Ubuntu Server |
| `/etc/hosts` | override lokal, prioritas tertinggi |
| `/etc/nsswitch.conf` | urutan sumber (`files dns`) |
| `resolvectl` | status/uji resolved |

## 25.2 Langkah Praktik

### LAB-3.3e — Klien Ubuntu (Netplan)

`/etc/netplan/50-lab.yaml` pada `client-linux`:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.10.102/24]
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses: [192.168.10.10]
        search: [lab.local]
```

```bash
sudo netplan apply
resolvectl status | head -20
resolvectl query www.lab.local
getent hosts www.lab.local
cat /etc/resolv.conf          # biasanya symlink ke stub-resolv.conf
```

> Bila `systemd-resolved` dimatikan (Opsi B Topik 21), Netplan menulis
> `/etc/resolv.conf` langsung.

### LAB-3.3f — Windows

GUI: **Settings → Network → Ethernet → DNS server assignment → Edit →
Manual → IPv4 on → Preferred DNS `192.168.10.10`**.

CLI (PowerShell as Admin):

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 192.168.10.10
Clear-DnsClientCache
Resolve-DnsName www.lab.local
nslookup www.lab.local
ipconfig /flushdns
```

Tambahkan suffix DNS (agar `ping mail` bekerja): **Adapter → IPv4 → Advanced →
DNS → Append these DNS suffixes → `lab.local`**.

### LAB-3.3g — Urutan resolusi & hosts

```bash
grep '^hosts' /etc/nsswitch.conf
# hosts: files mdns4_minimal [NOTFOUND=return] dns

# uji override hosts
echo '192.168.10.10  uji.lab.local' | sudo tee -a /etc/hosts
getent hosts uji.lab.local
dig uji.lab.local +short        # DNS tidak tahu (NXDOMAIN) — hosts menang
```

## 25.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `resolvectl status` | `DNS Servers: 192.168.10.10` |
| 2 | `resolvectl query www.lab.local` | alamat 192.168.10.10 |
| 3 | Windows `Resolve-DnsName` | A record |
| 4 | `ping www.lab.local` | resolve + reply |
| 5 | suffix `lab.local` | `ping mail` berhasil |
| 6 | `/etc/hosts` | override bekerja |

## 25.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `resolvectl` masih 127.0.0.53 | resolved menang | set `DNSStubListener=no`, atur nameserver |
| `resolv.conf` kembali setelah reboot | ditimpa Netplan/resolved | atur di Netplan, jangan edit manual |
| Windows tidak resolve | DNS belum diset/`flushdns` | `Set-DnsClientServerAddress`, `ipconfig /flushdns` |
| Nama pendek gagal | tidak ada search domain | tambahkan `search`/DNS suffix |
| Hasil berbeda dari `dig` | cache/NSS | `resolvectl flush-caches` |

---

# BAGIAN B — BACKUP DAN RECOVERY (TOPIK 26–30)

# TOPIK 26 — FILE SYSTEM BACKUP

> **Tujuan:** memilih metode backup sesuai jenis data dan waktu yang tersedia.
> **Estimasi:** 45 menit · **Lab:** LAB-3.4

## 26.1 Konsep

| Metode | Menyalin | Kelebihan | Kekurangan |
|---|---|---|---|
| **Full** | semua data | restore paling mudah | lambat, besar |
| **Incremental** | perubahan sejak backup terakhir (jenis apa pun) | cepat, kecil | restore berantai |
| **Differential** | perubahan sejak full terakhir | restore 2 langkah | makin besar tiap hari |
| **Snapshot (LVM/ZFS/VM)** | keadaan volume | cepat, konsisten | bukan backup (hilang bila storage rusak) |
| **Image (dd)** | seluruh blok | restore utuh | besar, tidak fleksibel |
| **Mirror (rsync)** | salinan sinkron | mudah dibaca | kesalahan ikut tersalin |

Aturan emas **3-2-1**: 3 salinan, 2 media berbeda, 1 di luar lokasi.

> ⚠️ **Ubuntu 26.04:** `/tmp` adalah **tmpfs** (hilang saat reboot). Jangan
> menaruh backup di `/tmp`. Gunakan `/backup` (partisi terpisah) atau
> `/var/backups`.

## 26.2 Langkah Praktik

### LAB-3.4a — Siapkan area backup

```bash
sudo mkdir -p /backup/{daily,weekly,monthly,db,etc}
sudo chmod 700 /backup
df -h /backup
lsblk -f
```

Bila perlu partisi khusus:

```bash
sudo lvcreate -L 8G -n backup /dev/ubuntu-vg/ubuntu-lv   # sesuaikan nama VG
sudo mkfs.ext4 /dev/ubuntu-vg/backup
echo 'UUID=<uuid> /backup ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a
```

### LAB-3.4b — Backup dengan `tar`

```bash
sudo tar -czf /backup/etc/etc-$(date +%F).tar.gz \
  --exclude=/etc/ssl/private --exclude='*.sock' /etc

ls -lh /backup/etc/
tar -tzf /backup/etc/etc-$(date +%F).tar.gz | head
tar -tzf /backup/etc/etc-$(date +%F).tar.gz | wc -l
```

### LAB-3.4c — Backup dengan `rsync`

```bash
sudo rsync -aHAX --numeric-ids --delete \
  --exclude='/proc' --exclude='/sys' --exclude='/dev' --exclude='/run' \
  /srv/samba/public/ /backup/daily/public/

sudo rsync -aHAX --numeric-ids --delete /etc/ /backup/etc/rsync-etc/
diff -r /etc/ssh /backup/etc/rsync-etc/ssh | head
```

| Opsi | Arti |
|---|---|
| `-a` | arsip (recursive, permission, waktu, symlink) |
| `-H` | hard link |
| `-A`/`-X` | ACL/xattr |
| `--numeric-ids` | jangan map uid/gid |
| `--delete` | hapus di tujuan yang sudah tidak ada di sumber |
| `-n` | dry-run |
| `-c` | checksum (lebih lambat) |
| `--link-dest` | hardlink ke snapshot sebelumnya (hemat ruang) |

### LAB-3.4d — Image & snapshot LVM

```bash
# image partisi (hati-hati ukuran)
sudo dd if=/dev/sdb1 of=/backup/sdb1.img bs=4M status=progress
gzip -1 /backup/sdb1.img

# snapshot LVM
sudo vgs; sudo lvs
sudo lvcreate -L 2G -s -n rootsnap /dev/ubuntu-vg/ubuntu-lv
sudo mkdir -p /mnt/snap && sudo mount -o ro /dev/ubuntu-vg/rootsnap /mnt/snap
sudo tar -czf /backup/root-$(date +%F).tar.gz -C /mnt/snap .
sudo umount /mnt/snap && sudo lvremove -y /dev/ubuntu-vg/rootsnap
```

### LAB-3.4e — Verifikasi backup

```bash
# daftar isi
tar -tzf /backup/etc/etc-*.tar.gz | wc -l
# checksum
sha256sum /backup/etc/etc-*.tar.gz | tee /backup/etc/SHA256SUMS
# uji restore ke direktori sementara
sudo mkdir -p /restore-test
sudo tar -xzf /backup/etc/etc-$(date +%F).tar.gz -C /restore-test
diff -r --brief /etc/ssh /restore-test/etc/ssh
sudo rm -rf /restore-test
```

> Backup yang tidak pernah diuji restore = **belum backup**.

## 26.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `df -h /backup` | ada ruang |
| 2 | `tar -tzf` | daftar file |
| 3 | `diff -r` hasil restore | tidak ada beda (untuk file statis) |
| 4 | `sha256sum -c` | `OK` |
| 5 | `lvs` | snapshot dibuat & dihapus bersih |

## 26.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `tar: file changed as we read it` | file berubah saat backup | backup dari snapshot, abaikan untuk `/var/log` |
| `rsync: permission denied` | bukan root / ACL | jalankan `sudo`, `-A -X` |
| Snapshot penuh | perubahan > ukuran snapshot | perbesar `-L`, hapus segera |
| Disk penuh | retensi tidak jalan | cek `du -sh /backup/*`, atur rotasi |
| Restore permission rusak | tidak pakai `-p`/`--numeric-ids` | gunakan `tar -xp`, `rsync -a` |

---

# TOPIK 27 — FILE BACKUPS

> **Tujuan:** membuat backup inkremental berbasis file dan snapshot hardlink.
> **Estimasi:** 45 menit · **Lab:** LAB-3.5

## 27.1 Konsep

`rsync --link-dest` membuat direktori snapshot baru yang berisi file identik
sebagai **hardlink** ke snapshot lama. Hasilnya: setiap snapshot tampak penuh,
tetapi hanya menyimpan perubahan — hemat ruang dan mudah di-restore.

```
/backup/daily/2026-12-01/  ← snapshot penuh (hardlink ke 2026-11-30)
/backup/daily/latest -> 2026-12-01
```

`tar --listed-incremental` memakai berkas `snapshot` untuk mencatat status.
Keduanya bisa digabung dengan jadwal cron (Topik 31–34).

## 27.2 Langkah Praktik

### LAB-3.5a — Snapshot rsync harian

```bash
sudo mkdir -p /usr/local/bin

sudo tee /usr/local/bin/backup-files.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
# Backup snapshot hardlink: data /srv/samba/public
set -euo pipefail

SRC="/srv/samba/public"
DEST="/backup/daily"
STAMP="$(date +%F)"
LOG="/var/log/backup-files.log"

mkdir -p "$DEST/$STAMP"
exec >>"$LOG" 2>&1
echo "=== $(date -Is) mulai backup $SRC -> $DEST/$STAMP"

LINK_OPT=""
if [ -d "$DEST/latest" ]; then
    LINK_OPT="--link-dest=$DEST/latest"
fi

rsync -aHAX --numeric-ids --delete $LINK_OPT "$SRC/" "$DEST/$STAMP/"

rm -f "$DEST/latest"
ln -s "$STAMP" "$DEST/latest"

# retensi 7 hari
find "$DEST" -maxdepth 1 -type d -name '20*' -mtime +7 -exec rm -rf {} +
echo "=== $(date -Is) selesai"
EOF

sudo chmod 750 /usr/local/bin/backup-files.sh
sudo mkdir -p /var/log
sudo /usr/local/bin/backup-files.sh
sudo cat /var/log/backup-files.log
ls -l /backup/daily/
du -sh /backup/daily/*
```

Uji hemat ruang:

```bash
echo "file baru $(date)" | sudo tee /srv/samba/public/baru.txt
sudo /usr/local/bin/backup-files.sh
du -sh /backup/daily/*
stat -c '%h %n' /backup/daily/$(date +%F)/README.txt
```

### LAB-3.5b — Inkremental `tar`

```bash
sudo mkdir -p /var/lib/backup
sudo tar -czf /backup/weekly/etc-full-$(date +%F).tar.gz \
  --listed-incremental=/var/lib/backup/etc.snar /etc
sudo tar -tzf /backup/weekly/etc-full-$(date +%F).tar.gz | head -5

# setelah ada perubahan
sudo touch /etc/lab-perubahan
sudo tar -czf /backup/weekly/etc-inc-$(date +%F).tar.gz \
  --listed-incremental=/var/lib/backup/etc.snar /etc
sudo tar -tzf /backup/weekly/etc-inc-$(date +%F).tar.gz | wc -l
```

Restore berantai (level 0 lalu inkremental):

```bash
sudo mkdir -p /restore-tar
sudo tar -xzf /backup/weekly/etc-full-*.tar.gz -C /restore-tar --listed-incremental=/dev/null
sudo tar -xzf /backup/weekly/etc-inc-*.tar.gz  -C /restore-tar --listed-incremental=/dev/null
ls /restore-tar/etc/lab-perubahan
sudo rm -rf /restore-tar
```

> ⚠️ Urutan restore **wajib**: full dulu, lalu setiap inkremental sesuai
> urutan waktu.

### LAB-3.5c — Backup database (logis)

```bash
sudo tee /usr/local/bin/backup-mysql.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
DEST="/backup/db"
STAMP="$(date +%F_%H%M)"
mkdir -p "$DEST"
exec >>/var/log/backup-mysql.log 2>&1
echo "=== $(date -Is) dump database"

mysqldump --single-transaction --routines --triggers --events \
  --defaults-extra-file=/etc/mysql/backup.cnf \
  --databases appdb mysql \
  | gzip -9 > "$DEST/all-$STAMP.sql.gz"

gzip -t "$DEST/all-$STAMP.sql.gz"
find "$DEST" -name 'all-*.sql.gz' -mtime +14 -delete
echo "=== selesai: $(du -h "$DEST/all-$STAMP.sql.gz" | cut -f1)"
EOF
sudo chmod 750 /usr/local/bin/backup-mysql.sh
```

`/etc/mysql/backup.cnf` (kredensial, hanya root):

```ini
[client]
user=backup
password=Backup#2026
host=127.0.0.1
```

```bash
sudo mysql <<'SQL'
CREATE USER 'backup'@'localhost' IDENTIFIED BY 'Backup#2026';
GRANT SELECT, LOCK TABLES, SHOW VIEW, EVENT, TRIGGER,
      RELOAD, PROCESS, REPLICATION CLIENT ON *.* TO 'backup'@'localhost';
SQL

sudo chmod 600 /etc/mysql/backup.cnf
sudo chown root:root /etc/mysql/backup.cnf
sudo /usr/local/bin/backup-mysql.sh
sudo tail -5 /var/log/backup-mysql.log
```

## 27.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | skrip file | snapshot `YYYY-MM-DD` dibuat, `latest` menunjuk hari ini |
| 2 | `stat -c %h` | hardlink > 1 untuk file lama |
| 3 | `tar --listed-incremental` | inkremental kecil |
| 4 | restore tar berantai | file baru kembali |
| 5 | `gzip -t` dump | valid |
| 6 | `mysql < dump` (uji DB lain) | data lengkap |

## 27.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `--link-dest` tidak menghemat | path relatif/trailing slash salah | gunakan path absolut, akhiri `/` pada sumber |
| Restore inkremental kosong | urutan salah | full → inc1 → inc2 |
| `mysqldump: unknown option --defaults-extra-file` | posisi argumen salah | letakkan sebelum opsi lain |
| `Access denied` user backup | grant kurang | tambahkan `LOCK TABLES`, `PROCESS` |
| Log tidak terbentuk | `exec >>` gagal (permission) | buat `/var/log/...` dengan `touch` + `chown` |

---

# TOPIK 28 — TIPE DUMP LEVELS

> **Tujuan:** memahami level 0–9 pada `dump`/`restore` dan `xfsdump`,
> serta kapan memakainya.
> **Estimasi:** 30 menit · **Lab:** LAB-3.5

## 28.1 Konsep

| Level | Arti |
|---|---|
| 0 | **full backup** (semua file) |
| 1 | semua perubahan sejak level 0 terakhir |
| 2 | perubahan sejak level 1 terakhir |
| … | … |
| 9 | perubahan sejak level 8 terakhir |

- `dump` menyimpan daftar di `/etc/dumpdates`.
- Restore berantai: level 0, lalu level terendah berikutnya, dst.
- Skema umum: **0 (mingguan) + 1..6 (harian)** atau **0 + 9** (level 9 setiap
  hari merujuk ke level 0).

`dump` hanya untuk ext2/3/4. Untuk XFS gunakan `xfsdump` (level 0–9 juga),
untuk Btrfs gunakan snapshot.

## 28.2 Langkah Praktik

### LAB-3.5d — `dump` & `restore`

```bash
sudo apt install -y dump
df -T /            # pastikan ext4 (bukan xfs/btrfs)

sudo mkdir -p /backup/dump
sudo dump -0uaf /backup/dump/root-0.dump /
sudo cat /etc/dumpdates

# buat perubahan
sudo touch /root/uji-dump.txt

sudo dump -1uaf /backup/dump/root-1.dump /
sudo cat /etc/dumpdates

ls -lh /backup/dump/
```

Melihat isi & restore:

```bash
sudo restore -tf /backup/dump/root-0.dump | head -20
sudo restore -tf /backup/dump/root-1.dump | head -20

# restore interaktif
sudo mkdir -p /restore-dump
cd /restore-dump
sudo restore -if /backup/dump/root-0.dump
# di prompt restore>:
#   ls
#   add root/uji-dump.txt
#   extract
#   quit
```

Restore non-interaktif ke direktori lain:

```bash
sudo restore -rf /backup/dump/root-0.dump
sudo restore -rf /backup/dump/root-1.dump
```

### LAB-3.5e — Kebijakan level (contoh)

| Hari | Level | Perintah | Ukuran relatif |
|---|---|---|---|
| Minggu | 0 | `dump -0uaf ...` | 100% |
| Senin | 1 | `dump -1uaf ...` | 5–10% |
| Selasa | 2 | `dump -2uaf ...` | kecil |
| Rabu | 3 | `dump -3uaf ...` | kecil |
| Kamis | 4 | … | kecil |
| Jumat | 5 | … | kecil |
| Sabtu | 6 | … | kecil |

Restore: 0 → 1 → 2 → … → 6 (berurutan).

> Alternatif lebih sederhana: **0 (mingguan) + 9 (harian)**; restore hanya dua
> langkah.

### LAB-3.5f — `xfsdump` (bila memakai XFS)

```bash
sudo apt install -y xfsdump
sudo xfsdump -l 0 -L "root-full" -M "sdb1" -f /backup/xfs/root-0.xfsdump /mnt/data
sudo xfsdump -l 1 -L "root-inc"  -M "sdb1" -f /backup/xfs/root-1.xfsdump /mnt/data
sudo xfsrestore -I                     # daftar sesi
sudo xfsrestore -f /backup/xfs/root-0.xfsdump /restore-xfs
```

## 28.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `cat /etc/dumpdates` | entri level 0 dan 1 |
| 2 | `restore -tf` | daftar file |
| 3 | file baru ada di level 1 | ya |
| 4 | restore berantai | file kembali |
| 5 | ukuran level 1 < level 0 | ya |

## 28.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `dump: Cannot open ...` | bukan ext4 / bukan root | cek `df -T`, jalankan `sudo` |
| `DUMP: No space left` | media penuh | bersihkan retensi |
| `restore: cannot read` | media/dump rusak | uji `restore -t` lebih dulu |
| `xfsdump: ... multiple devices` | opsi `-M` | isi label sesuai |
| Tidak bisa restore ke `/` | keamanan | restore ke direktori lain, lalu sinkronkan |

---

# TOPIK 29 — BACKUP HARIAN, MINGGUAN, BULANAN

> **Tujuan:** menerapkan skema rotasi GFS (grandfather-father-son) beserta
> retensi dan verifikasi.
> **Estimasi:** 60 menit · **Lab:** LAB-3.5

## 29.1 Konsep

| Lapisan | Frekuensi | Retensi | Media |
|---|---|---|---|
| **Son** (harian) | setiap hari | 7–14 hari | disk lokal |
| **Father** (mingguan) | tiap Minggu | 4–8 minggu | disk/NAS |
| **Grandfather** (bulanan) | tanggal 1 | 12 bulan | offsite/tape |

Perhitungan kebutuhan (contoh data 10 GB, kompresi 2:1):

```
Harian  : 7 × 3 GB  = 21 GB
Mingguan: 4 × 10 GB = 40 GB
Bulanan : 12 × 10 GB = 120 GB
Total ± 181 GB (belum termasuk hardlink snapshot yang lebih hemat)
```

## 29.2 Langkah Praktik

### LAB-3.5g — Skrip terpadu GFS

```bash
sudo tee /usr/local/bin/backup-gfs.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
# GFS: harian (rsync link-dest), mingguan (tar), bulanan (tar + sha256)
set -euo pipefail

SRC="/srv/samba/public"
BASE="/backup"
STAMP="$(date +%F)"
LOG="/var/log/backup-gfs.log"
mkdir -p "$BASE"/{daily,weekly,monthly}
exec >>"$LOG" 2>&1
echo "=== $(date -Is) GFS mulai"

# ---- harian ----
D="$BASE/daily/$STAMP"; mkdir -p "$D"
LINK=""; [ -d "$BASE/daily/latest" ] && LINK="--link-dest=$BASE/daily/latest"
rsync -aHAX --numeric-ids --delete $LINK "$SRC/" "$D/"
ln -sfn "$STAMP" "$BASE/daily/latest"
find "$BASE/daily" -maxdepth 1 -type d -name '20*' -mtime +7 -exec rm -rf {} +

# ---- mingguan (hari Minggu) ----
if [ "$(date +%u)" -eq 7 ]; then
  tar -czf "$BASE/weekly/public-$STAMP.tar.gz" -C "$SRC" .
  find "$BASE/weekly" -name 'public-*.tar.gz' -mtime +28 -delete
fi

# ---- bulanan (tanggal 1) ----
if [ "$(date +%d)" -eq 01 ]; then
  tar -czf "$BASE/monthly/public-$STAMP.tar.gz" -C "$SRC" .
  sha256sum "$BASE/monthly/public-$STAMP.tar.gz" > "$BASE/monthly/$STAMP.sha256"
  find "$BASE/monthly" -name 'public-*.tar.gz' -mtime +365 -delete
fi

echo "=== $(date -Is) GFS selesai"
EOF
sudo chmod 750 /usr/local/bin/backup-gfs.sh
sudo /usr/local/bin/backup-gfs.sh
sudo tail -20 /var/log/backup-gfs.log
du -sh /backup/*
```

### LAB-3.5h — Simulasi skenario tanggal (uji logika)

```bash
# uji tanpa mengubah jam sistem: panggil fungsi dengan tanggal palsu
faketime '2026-12-06' sudo /usr/local/bin/backup-gfs.sh   # Minggu
faketime '2027-01-01' sudo /usr/local/bin/backup-gfs.sh   # tgl 1
```

Bila `faketime` tidak tersedia, ubah sementara variabel di salinan skrip dan
uji di direktori `/backup/uji`.

### LAB-3.5i — Verifikasi & retensi

```bash
ls -1 /backup/daily | head
ls -1 /backup/weekly
ls -1 /backup/monthly
sudo sha256sum -c /backup/monthly/*.sha256
# uji isi salah satu arsip
tar -tzf /backup/monthly/public-*.tar.gz | head
```

### LAB-3.5j — Salinan offsite (simulasi)

```bash
# rsync ke host lain (client-linux sebagai "offsite")
sudo rsync -aHAX --delete /backup/weekly/ student@192.168.10.102:/home/student/offsite/
# atau ke media USB
sudo rsync -a --delete /backup/ /mnt/usb/backup/
```

Enkripsi arsip bulanan sebelum dikirim keluar:

```bash
gpg --symmetric --cipher-algo AES256 -o /backup/monthly/public-$(date +%F).tar.gz.gpg \
    /backup/monthly/public-$(date +%F).tar.gz
# dekripsi
gpg -o /tmp/restore.tar.gz -d /backup/monthly/public-$(date +%F).tar.gz.gpg
```

## 29.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | harian | 7 direktori terakhir ada |
| 2 | mingguan | 1 arsip/minggu |
| 3 | bulanan | 1 arsip/bulan + `.sha256` valid |
| 4 | retensi | file lama terhapus |
| 5 | offsite | salinan di host/USB |
| 6 | log | mencatat mulai/selesai tanpa error |

## 29.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Skrip berhenti di tengah | `set -e` + error kecil | baca log, tangani exit code |
| Hardlink gagal | filesystem tujuan tidak mendukung | gunakan ext4/xfs (bukan FAT/exFAT) |
| Bulanan tidak jalan | `date +%d` menghasilkan `1` bukan `01` | pakai `-eq 1` atau format `%d` dengan `10#` |
| Arsip ganda | cron dobel | satu jadwal saja |
| `sha256sum -c` gagal | arsip berubah | jangan modifikasi arsip, buat ulang |

---

# TOPIK 30 — STRATEGI BACKUP

> **Tujuan:** merancang kebijakan backup berbasis RPO/RTO dan menguji
> pemulihan.
> **Estimasi:** 45 menit · **Lab:** LAB-3.5

## 30.1 Konsep

| Istilah | Arti | Contoh |
|---|---|---|
| **RPO** (Recovery Point Objective) | berapa banyak data boleh hilang | 24 jam → backup harian cukup |
| **RTO** (Recovery Time Objective) | berapa lama boleh down | 2 jam → butuh restore cepat |
| **Retensi** | berapa lama backup disimpan | 7 harian, 4 mingguan, 12 bulanan |
| **Restore drill** | uji pemulihan berkala | tiap kuartal |
| **Immutability** | backup tidak bisa diubah | object lock/WORM |

### Matriks data → metode

| Data | Metode | Frekuensi | Catatan |
|---|---|---|---|
| Konfigurasi `/etc` | tar | harian/mingguan | kecil, cepat |
| Web content `/var/www` | rsync | harian | — |
| Database | `mysqldump` | harian + sebelum upgrade | konsisten transaksional |
| Share Samba | rsync snapshot | harian | — |
| Mail Zimbra | `zmbackup`/snapshot VM | harian | lihat Hari 4 |
| Log | tar | mingguan | retensi sesuai kebijakan |
| VM | snapshot hypervisor | sebelum perubahan | bukan pengganti backup |

### Skenario lab

| Skenario | RPO | RTO | Strategi |
|---|---|---|---|
| Hapus file tak sengaja di share | 24 jam | 30 menit | restore dari snapshot harian |
| Database korup | 24 jam | 1 jam | dump harian + binlog (opsional) |
| Disk server rusak | 24 jam | 4 jam | backup offsite + rebuild |
| Ransomware mengenkripsi share | 24 jam | 8 jam | backup offline/immutable |

## 30.2 Langkah Praktik

### LAB-3.5k — Dokumentasi strategi

Buat `/backup/STRATEGI.md`:

```markdown
# Strategi Backup Lab (srv-app)

| Komponen | Sumber | Tujuan | Metode | Jadwal | Retensi |
|---|---|---|---|---|---|
| Konfigurasi | /etc | /backup/weekly | tar | Minggu 02:00 | 4 minggu |
| Web | /var/www | /backup/daily | rsync link-dest | Harian 01:30 | 7 hari |
| Share | /srv/samba | /backup/daily | rsync link-dest | Harian 01:30 | 7 hari |
| Database | MySQL | /backup/db | mysqldump | Harian 01:00 | 14 hari |
| Bulanan | semua | /backup/monthly | tar + gpg | Tgl 1 03:00 | 12 bulan |
| Offsite | /backup/weekly | client-linux | rsync | Minggu 04:00 | 4 minggu |
```

### LAB-3.5l — Restore drill terukur

```bash
# catat waktu
START=$(date +%s)
sudo rm -rf /restore-drill && sudo mkdir -p /restore-drill
sudo tar -xzf /backup/daily/$(ls /backup/daily | grep '^20' | tail -1).tar.gz \
     -C /restore-drill 2>/dev/null || \
  sudo rsync -a /backup/daily/latest/ /restore-drill/
END=$(date +%s)
echo "Durasi restore: $((END-START)) detik"
sudo find /restore-drill -type f | wc -l
du -sh /restore-drill
```

Bandingkan dengan RTO yang ditetapkan. Catat hasil di `STRATEGI.md`.

### LAB-3.5m — Cek integritas berkala

```bash
# verifikasi checksum semua arsip bulanan
cd /backup/monthly && sudo sha256sum -c *.sha256
# verifikasi isi dump DB
for f in /backup/db/*.sql.gz; do gzip -t "$f" && echo "OK $f"; done
```

## 30.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | dokumen strategi | memuat RPO/RTO & retensi |
| 2 | restore drill | selesai < RTO |
| 3 | checksum | semua `OK` |
| 4 | uji restore ke VM bersih | layanan hidup kembali |
| 5 | catatan hasil | terdokumentasi |

## 30.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Restore lebih lama dari RTO | arsip besar, disk lambat | snapshot/rsync, disk lebih cepat |
| Backup "sukses" tapi restore gagal | tidak pernah diuji | jadwalkan drill |
| Data hilang dari backup | `--delete` + sumber salah | hati-hati arah `rsync`, gunakan `-n` |
| Backup ikut terenkripsi ransomware | backup online & writable | simpan offline/immutable, pisahkan akun |
| Retensi menghapus data penting | `find -mtime` salah | uji di `/backup/uji` |

---

# BAGIAN C — AUTOMATION (TOPIK 31–34)

# TOPIK 31 — CRON DAN ANACRON

> **Tujuan:** menjadwalkan pekerjaan berulang dengan cron dan memastikan
> pekerjaan yang terlewat tetap berjalan dengan anacron.
> **Estimasi:** 40 menit · **Lab:** LAB-3.6

## 31.1 Konsep

### Format crontab

```
* * * * *  perintah
│ │ │ │ │
│ │ │ │ └── hari (0–7, 0/7 = Minggu)
│ │ │ └──── bulan (1–12)
│ │ └────── tanggal (1–31)
│ └──────── jam (0–23)
└────────── menit (0–59)
```

| Simbol | Arti |
|---|---|
| `*` | setiap nilai |
| `5` | tepat 5 |
| `1-5` | rentang |
| `*/10` | setiap 10 |
| `1,15` | daftar |
| `@reboot`, `@daily`, `@weekly`, `@monthly`, `@yearly`, `@hourly` | shorthand |

### Lokasi jadwal

| Lokasi | Format | Catatan |
|---|---|---|
| `crontab -e` | tanpa kolom user | per user |
| `/etc/crontab` | **dengan** kolom user | sistem |
| `/etc/cron.d/*` | **dengan** kolom user | disarankan untuk paket/aplikasi |
| `/etc/cron.{hourly,daily,weekly,monthly}/` | skrip | dijalankan `run-parts` |
| `/etc/cron.allow` / `cron.deny` | daftar user | kontrol akses |

### Anacron

Cron tidak menjalankan job yang terlewat saat mesin mati. Anacron
menjalankannya setelah boot, dengan granularitas **hari**:

```
periode  delay  identifier  perintah
1        5      cron.daily  run-parts --report /etc/cron.daily
7        10     cron.weekly run-parts --report /etc/cron.weekly
@monthly 15     cron.monthly run-parts --report /etc/cron.monthly
```

Di Ubuntu, `anacron` dipicu oleh `anacron.timer` (systemd) dan `cron` tetap
menjalankan jadwal per menit.

## 31.2 Langkah Praktik

### LAB-3.6a — Crontab user

```bash
crontab -e
```

Isi:

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""

# uji tiap menit
* * * * * date >> /tmp/cron-uji.log

# backup DB tiap hari 01.00
0 1 * * * /usr/local/bin/backup-mysql.sh >> /var/log/backup-mysql.log 2>&1

# backup file tiap hari 01.30 dan tiap 6 jam
30 1 * * * /usr/local/bin/backup-files.sh
0 */6 * * * /usr/local/bin/backup-files.sh

# mingguan Minggu 02.00
0 2 * * 0 /usr/local/bin/backup-gfs.sh
```

```bash
crontab -l
sleep 65; cat /tmp/cron-uji.log
```

### LAB-3.6b — `/etc/cron.d`

`/etc/cron.d/lab-backup` (perhatikan kolom **user**):

```cron
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root

# m h dom mon dow user  command
0  1  *   *   *   root  /usr/local/bin/backup-mysql.sh
30 1  *   *   *   root  /usr/local/bin/backup-files.sh
0  3  *   *   0   root  /usr/local/bin/backup-gfs.sh
```

```bash
sudo chmod 644 /etc/cron.d/lab-backup
sudo chown root:root /etc/cron.d/lab-backup
sudo systemctl restart cron
sudo systemctl status cron --no-pager
```

### LAB-3.6c — `/etc/cron.daily` + run-parts

```bash
sudo tee /etc/cron.daily/lab-cekdisk >/dev/null <<'EOF'
#!/bin/bash
df -h / | tail -1 >> /var/log/cekdisk.log
EOF
sudo chmod 755 /etc/cron.daily/lab-cekdisk

# uji manual
sudo run-parts --test /etc/cron.daily
sudo run-parts /etc/cron.daily
tail /var/log/cekdisk.log
```

> `run-parts` melewati berkas yang namanya mengandung titik (mis.
> `lab-cekdisk.sh` **tidak** dijalankan). Gunakan nama tanpa ekstensi.

### LAB-3.6d — Anacron

```bash
cat /etc/anacrontab
sudo anacron -T          # uji sintaks
sudo anacron -d -n       # tampilkan apa yang akan dijalankan
systemctl list-timers | grep -i anacron
```

Ubah delay agar ramah server:

```bash
sudo cp /etc/anacrontab /etc/anacrontab.bak
sudo sed -i 's/^1\t5\t/1\t15\t/' /etc/anacrontab
sudo anacron -T
```

## 31.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `crontab -l` | entri tersimpan |
| 2 | `/tmp/cron-uji.log` | bertambah tiap menit |
| 3 | `journalctl -u cron -n 20` | job dijalankan |
| 4 | `/etc/cron.d/lab-backup` | tereksekusi pada menit yang tepat |
| 5 | `run-parts --test` | skrip terdaftar |
| 6 | `anacron -T` | tanpa error |

## 31.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Job tidak jalan | PATH minim / skrip tak executable | set `PATH`, `chmod +x`, path absolut |
| `%` bikin error | `%` dianggap newline | escape `\%` |
| Output hilang | cron mengirim ke mail lokal | redirect `>> log 2>&1`, set `MAILTO=""` |
| Jalan manual, gagal di cron | environment beda | definisikan `SHELL`, `PATH`, variabel di crontab |
| Cron mati | service disabled | `systemctl enable --now cron` |
| Job dobel | user + `/etc/cron.d` | pilih satu lokasi |

---

# TOPIK 32 — AT DAN BATCH

> **Tujuan:** menjadwalkan pekerjaan sekali jalan dan pekerjaan yang menunggu
> beban rendah.
> **Estimasi:** 25 menit · **Lab:** LAB-3.6

## 32.1 Konsep

| Alat | Fungsi |
|---|---|
| `at` | jalankan sekali pada waktu tertentu |
| `atq` | daftar antrean |
| `atrm` | hapus job |
| `batch` | jalankan saat load rata-rata < 1.5 |
| `atd` | daemon |

`at` cocok untuk: maintenance sekali jalan, restart layanan malam hari,
menjalankan backup sebelum upgrade, mengirim email pengingat.

## 32.2 Langkah Praktik

### LAB-3.6e — Instalasi & job sekali jalan

```bash
sudo apt install -y at
sudo systemctl enable --now atd
systemctl is-active atd

echo 'date >> /tmp/at-uji.log; echo "selesai at" >> /tmp/at-uji.log' | at now + 2 minutes
atq
at -c 1 | tail -20          # lihat isi job nomor 1
sleep 130; cat /tmp/at-uji.log
```

### LAB-3.6f — Berbagai format waktu

```bash
echo 'touch /tmp/at-1' | at 23:00 today
echo 'touch /tmp/at-2' | at 06:00 tomorrow
echo 'touch /tmp/at-3' | at now + 1 hour
echo 'touch /tmp/at-4' | at 10:00 2027-01-01
echo 'touch /tmp/at-5' | at teatime        # 16:00
atq
atrm 2
atq
```

### LAB-3.6g — Skrip & batch

```bash
sudo tee /usr/local/bin/maintenance.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
{
  echo "== maintenance $(date -Is)"
  apt-get -y update
  apt-get -y --with-new-pkgs upgrade
  apt-get -y autoremove
  echo "== selesai"
} >> /var/log/maintenance.log 2>&1
EOF
sudo chmod 750 /usr/local/bin/maintenance.sh

sudo at -f /usr/local/bin/maintenance.sh 02:30 tomorrow
atq

# batch: jalankan saat beban rendah
echo '/usr/local/bin/backup-gfs.sh' | batch
atq
```

### LAB-3.6h — Kontrol akses & output

```bash
ls /etc/at.allow /etc/at.deny 2>/dev/null
# hanya user terdaftar yang boleh:
echo student | sudo tee /etc/at.allow
# output job dikirim lewat mail; untuk menonaktifkan:
echo 'date' | at -m now + 1 minute     # kirim mail
echo 'date' | at now + 1 minute        # tanpa mail
```

## 32.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `atq` | job terdaftar |
| 2 | job dieksekusi | file/log terbentuk |
| 3 | `atrm` | job hilang |
| 4 | `batch` | job masuk antrean |
| 5 | `atd` aktif | `active` |

## 32.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| `at: command not found` | paket belum ada | `apt install at` |
| `Can't open /var/run/atd.pid` | `atd` mati | `systemctl start atd` |
| Job tidak jalan | waktu lewat/zona waktu | `timedatectl`, cek `atq` |
| `You do not have permission` | `at.deny`/`at.allow` | tambahkan user |
| Output tak terlihat | dikirim via mail | gunakan redirect di skrip |

---

# TOPIK 33 — INSTALASI DAN KONFIGURASI AUTOMATION

> **Tujuan:** menyiapkan paket, layanan, dan kebijakan automasi di Ubuntu 26.04.
> **Estimasi:** 20 menit · **Lab:** LAB-3.6

## 33.1 Konsep

| Paket | Layanan | Berkas konfigurasi |
|---|---|---|
| `cron` | `cron.service` | `/etc/crontab`, `/etc/cron.d`, spool user |
| `anacron` | `anacron.timer` (systemd) | `/etc/anacrontab` |
| `at` | `atd.service` | `/etc/at.allow`, `/etc/at.deny` |
| `systemd` | `*.timer` | `/etc/systemd/system/*.{service,timer}` |
| `logrotate` | `logrotate.timer` | `/etc/logrotate.d/` |

## 33.2 Langkah Praktik

### LAB-3.6i — Instalasi & status

```bash
sudo apt install -y cron anacron at logrotate
systemctl status cron --no-pager
systemctl status atd --no-pager
systemctl list-timers --all | grep -Ei 'anacron|logrotate|cron'
timedatectl
```

### LAB-3.6j — Zona waktu & sinkronisasi waktu

```bash
sudo timedatectl set-timezone Asia/Jakarta
timedatectl
chronyc tracking
chronyc sources -v
```

> Jadwal cron mengikuti zona waktu server. Pastikan semua server memakai
> `Asia/Jakarta` agar backup tidak berjalan di jam sibuk.

### LAB-3.6k — Kebijakan akses

```bash
# hanya user tertentu yang boleh memakai cron
echo 'student' | sudo tee /etc/cron.allow
sudo chmod 600 /etc/cron.allow

# at
echo 'student' | sudo tee /etc/at.allow
sudo chmod 600 /etc/at.allow
sudo systemctl restart cron atd
```

### LAB-3.6l — Log & audit

```bash
journalctl -u cron --since today | tail -30
journalctl -u atd --since today | tail -10
ls -l /var/log/cron.log 2>/dev/null || true
grep CRON /var/log/syslog | tail -10
```

## 33.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | `systemctl is-active cron atd` | aktif |
| 2 | `timedatectl` | `Asia/Jakarta` |
| 3 | `cron.allow` | hanya `student` |
| 4 | log | job tercatat |
| 5 | `chronyc tracking` | sinkron |

## 33.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Jam server salah | timezone/chrony | `timedatectl set-timezone`, `chronyc makestep` |
| `cron.allow` mengunci root | root tidak terdaftar | root selalu diizinkan, tetapi daftarkan admin |
| Job jalan 7 jam lebih awal | timezone UTC | set zona waktu |
| Timer tidak aktif | unit tidak di-enable | `systemctl enable --now <timer>` |

---

# TOPIK 34 — KONFIGURASI JOBS

> **Tujuan:** menulis job produksi yang aman: logging, locking, exit code,
> dan alternatif systemd timer.
> **Estimasi:** 50 menit · **Lab:** LAB-3.7

## 34.1 Konsep

Job yang baik memiliki:

1. **Idempoten** — aman dijalankan berulang.
2. **Terlock** — tidak tumpang tindih (`flock`).
3. **Terlog** — stdout/stderr ke berkas dengan timestamp.
4. **Exit code jelas** — 0 sukses, non-0 gagal (agar monitoring bisa membaca).
5. **Retensi** — membersihkan artefak lama.
6. **Notifikasi** — email/webhook saat gagal (opsional).

## 34.2 Langkah Praktik

### LAB-3.7a — Job dengan lock & log

```bash
sudo tee /usr/local/bin/job-backup-produksi.sh >/dev/null <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

LOCK="/var/lock/backup-produksi.lock"
LOG="/var/log/backup/backup-produksi.log"
mkdir -p "$(dirname "$LOG")"

exec 9>"$LOCK"
if ! flock -n 9; then
    echo "$(date -Is) SKIP: job sebelumnya masih berjalan" >>"$LOG"
    exit 0
fi

log() { echo "$(date -Is) $*" >>"$LOG"; }

trap 'log "GAGAL pada baris $LINENO"; exit 1' ERR
log "START"

/usr/local/bin/backup-mysql.sh
/usr/local/bin/backup-files.sh
/usr/local/bin/backup-gfs.sh

log "SELESAI"
EOF
sudo chmod 750 /usr/local/bin/job-backup-produksi.sh
sudo mkdir -p /var/log/backup /var/lock
sudo /usr/local/bin/job-backup-produksi.sh
sudo cat /var/log/backup/backup-produksi.log
```

### LAB-3.7b — Daftarkan ke cron

```bash
sudo tee /etc/cron.d/lab-job-produksi >/dev/null <<'EOF'
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=root

# job terpadu: harian 01.00
0 1 * * * root /usr/local/bin/job-backup-produksi.sh
EOF
sudo chmod 644 /etc/cron.d/lab-job-produksi
sudo systemctl restart cron
```

### LAB-3.7c — Alternatif: systemd timer

`/etc/systemd/system/backup-lab.service`:

```ini
[Unit]
Description=Backup Lab (MySQL + files + GFS)
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/job-backup-produksi.sh
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
```

`/etc/systemd/system/backup-lab.timer`:

```ini
[Unit]
Description=Jadwal backup harian 01.00

[Timer]
OnCalendar=*-*-* 01:00:00
Persistent=true
RandomizedDelaySec=5m
Unit=backup-lab.service

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup-lab.timer
systemctl list-timers backup-lab.timer
sudo systemctl start backup-lab.service      # uji manual
journalctl -u backup-lab.service -n 30 --no-pager
systemctl status backup-lab.service --no-pager
```

### LAB-3.7d — Rotasi log job

`/etc/logrotate.d/backup-lab`:

```
/var/log/backup/*.log /var/log/backup-files.log /var/log/backup-mysql.log {
    weekly
    rotate 8
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```

```bash
sudo logrotate -d /etc/logrotate.d/backup-lab
sudo logrotate -f /etc/logrotate.d/backup-lab
ls -l /var/log/backup/
```

### LAB-3.7e — Notifikasi kegagalan (opsional)

```bash
# sederhana: tandai file status
sudo tee -a /usr/local/bin/job-backup-produksi.sh >/dev/null <<'EOF'
# (tambahkan di akhir skrip)
echo "$(date -Is) OK" > /var/lib/backup-status
EOF

# cek status dari monitoring/cron lain
cat /var/lib/backup-status
```

Alternatif: kirim email lewat `mail`/`msmtp`, atau webhook `curl`.

## 34.3 Verifikasi

| No | Uji | Harapan |
|---|---|---|
| 1 | job manual | log START/SELESAI |
| 2 | jalankan dua kali bersamaan | yang kedua `SKIP` (lock) |
| 3 | `cron.d` | job terdaftar |
| 4 | `systemctl list-timers` | timer aktif, next run terlihat |
| 5 | logrotate | arsip `.gz` terbentuk |
| 6 | simulasi error (`chmod 000` skrip) | exit non-0, log GAGAL |

## 34.4 Troubleshooting

| Gejala | Penyebab | Solusi |
|---|---|---|
| Lock tidak bekerja | path lock di tmpfs/hilang | gunakan `/var/lock` |
| Job manual OK, cron gagal | environment/PATH | definisikan di unit/crontab |
| Timer tidak jalan | `Persistent` + waktu lewat | `systemctl list-timers --all`, `daemon-reload` |
| Log membengkak | logrotate tidak jalan | cek `logrotate.timer`, konfigurasi |
| Exit 0 padahal gagal | `set -e` tidak ada / pipe | pakai `set -euo pipefail` |
| Job tumpang tindih | tanpa `flock` | tambahkan lock |

---

# LAB HARIAN & PENILAIAN HARI 3

## Daftar Lab

| Kode | Judul | Bukti |
|---|---|---|
| LAB-3.1 | BIND9: instalasi, zona forward/reverse | `named-checkconf`, `dig`, `rndc status` |
| LAB-3.2 | Record, secondary, transfer zona | output `AXFR`, record baru |
| LAB-3.3 | Pengujian DNS + klien Linux/Windows | `dig` berbagai mode, `resolvectl`, `nslookup` |
| LAB-3.4 | Backup: tar, rsync, dd, snapshot LVM | arsip + hasil restore |
| LAB-3.5 | GFS harian/mingguan/bulanan, dump level | struktur `/backup`, `dumpdates`, checksum |
| LAB-3.6 | Cron, anacron, at, batch, akses | `crontab -l`, `atq`, log |
| LAB-3.7 | Job produksi + systemd timer + logrotate | log, `list-timers`, arsip log |

## Kuis Hari 3 (5 soal)

1. Mengapa `allow-recursion` tidak boleh `any`?
2. Apa fungsi serial pada SOA dan apa akibatnya bila tidak dinaikkan?
3. Jelaskan perbedaan backup incremental dan differential saat restore.
4. Mengapa `/tmp` tidak boleh dipakai untuk menyimpan backup di Ubuntu 26.04?
5. Apa keunggulan systemd timer dibanding cron untuk job produksi?

<details>
<summary>Kunci jawaban (untuk instruktur)</summary>

1. Resolver terbuka dapat disalahgunakan untuk DNS amplification/DDoS dan
   memungkinkan pihak luar memakai sumber daya server; batasi ke jaringan
   internal.
2. Serial menandai versi zona; secondary membandingkan serial untuk memutuskan
   mengambil ulang. Bila tidak dinaikkan, secondary tidak memperbarui data
   sehingga terjadi perbedaan jawaban.
3. Incremental menyimpan perubahan sejak backup **terakhir** (jenis apa pun) →
   restore butuh full + semua incremental berurutan. Differential menyimpan
   perubahan sejak **full terakhir** → restore cukup full + differential
   terbaru, tetapi ukurannya bertambah setiap hari.
4. `/tmp` di Ubuntu 26.04 adalah `tmpfs` (RAM, hilang saat reboot); backup bisa
   hilang dan memakan RAM.
5. systemd timer punya `Persistent=true` (mengejar jadwal terlewat), logging
   terintegrasi `journalctl`, dependency/urutan layanan, resource control
   (Nice/IOScheduling), dan status yang bisa dipantau (`list-timers`).

</details>

## Checklist Kompetensi Hari 3

- [ ] Dapat membangun zona forward + reverse dari nol.
- [ ] Dapat menjelaskan resolusi rekursif vs iteratif.
- [ ] Dapat menguji DNS dan membaca status `NOERROR`/`NXDOMAIN`/`SERVFAIL`.
- [ ] Dapat mengonfigurasi DNS di Linux (Netplan) dan Windows.
- [ ] Dapat membuat backup full, inkremental, dan snapshot hardlink.
- [ ] Dapat merancang retensi GFS dan membuktikan restore.
- [ ] Dapat menulis cron job yang aman (lock, log, exit code).
- [ ] Dapat memilih antara cron, anacron, at, dan systemd timer.

## Ringkasan Perintah Hari 3

```bash
# DNS
sudo apt install -y bind9 bind9utils dnsutils
sudo named-checkconf && sudo named-checkzone lab.local /etc/bind/db.lab.local
sudo systemctl restart named && sudo rndc status
dig @192.168.10.10 www.lab.local +short
dig @192.168.10.10 -x 192.168.10.10 +short

# Backup
sudo tar -czf /backup/etc-$(date +%F).tar.gz /etc
sudo rsync -aHAX --delete --link-dest=/backup/daily/latest /srv/data/ /backup/daily/$(date +%F)/
sudo dump -0uaf /backup/root-0.dump / && sudo restore -tf /backup/root-0.dump | head
mysqldump --single-transaction --routines --triggers appdb | gzip > /backup/db/appdb.sql.gz

# Automation
crontab -e
sudo anacron -T
echo 'date' | at now + 5 minutes && atq
sudo systemctl enable --now backup-lab.timer && systemctl list-timers
```

---

**Selanjutnya:** `hari-4-ftp-nat-zimbra.md` — FTP aman, iptables/NAT, dan
Zimbra Collaboration.
