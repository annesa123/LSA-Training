# SKEMA LABORATORIUM
## Pelatihan Administrasi Server Linux — Ubuntu 26.04 LTS

Dokumen ini adalah **acuan tunggal** untuk seluruh praktik. Semua IP,
hostname, dan nama layanan di berkas Hari 1–4 mengacu ke dokumen ini.
Bangun lab ini **sebelum** Hari 1 dan snapshot di akhir setiap hari.

---

## 1. Prinsip Desain Lab

1. **Tertutup**: tidak butuh domain publik, IP publik, atau lisensi.
2. **Dua zona**: `WAN` (emulasi internet lewat NAT hypervisor) dan
   `LAN/labnet` (jaringan internal tempat semua layanan diuji).
3. **Satu gateway** (`gw-lab`) yang berperan sebagai router, NAT, proxy Squid,
   dan reverse proxy NGINX — persis seperti topologi kantor kecil.
4. **Satu server aplikasi** (`srv-app`) yang menampung banyak layanan
   (Apache, MySQL, phpMyAdmin, Samba, FTP, DNS) agar hemat RAM.
5. **Zimbra dipisah** di VM sendiri karena butuh RAM besar dan OS berbeda.

## 2. Topologi

```
                        ┌──────────────────────────┐
                        │   Hypervisor (host)      │
                        │   VirtualBox / VMware    │
                        └────────────┬─────────────┘
                                     │ NAT 10.0.2.0/24 (internet emulasi)
                        ┌────────────▼─────────────┐
                        │  gw-lab                  │
                        │  eth0 10.0.2.15 (DHCP)   │
                        │  eth1 192.168.10.1/24    │
                        │  • Router + NAT          │
                        │  • Squid 3128            │
                        │  • NGINX 80/443          │
                        │  • iptables/nftables     │
                        └────────────┬─────────────┘
                                     │ Internal Network "labnet"
        ┌───────────────┬────────────┼──────────────┬─────────────────┐
        │               │            │              │                 │
┌───────▼──────┐ ┌──────▼───────┐ ┌──▼──────────┐ ┌─▼────────────┐ ┌──▼─────────────┐
│ srv-app      │ │ srv-dns2     │ │ mail        │ │ client-win   │ │ client-linux   │
│ 192.168.10.10│ │ 192.168.10.11│ │ 192.168.10.20│ │ 192.168.10.101│ │ 192.168.10.102 │
│ Apache 80/443│ │ BIND9 slave  │ │ Zimbra 10.1 │ │ Windows 10/11│ │ Ubuntu Desktop │
│ Apache 8080  │ │ (opsional)   │ │ (Ubuntu      │ │ SMB client   │ │ 26.04 (ops.)   │
│ MySQL 3306   │ │              │ │  24.04 LTS)  │ │ browser      │ │                │
│ phpMyAdmin   │ │              │ │              │ │ proxy client │ │                │
│ Samba 445    │ │              │ │              │ │              │ │                │
│ vsftpd 21    │ │              │ │              │ │              │ │                │
│ BIND9 53     │ │              │ │              │ │              │ │                │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘ └────────────────┘
```

### Diagram Mermaid (untuk dokumentasi digital)

```mermaid
graph TB
  subgraph WAN["Zona WAN — NAT hypervisor 10.0.2.0/24"]
    I((Internet emulasi))
  end
  subgraph LAN["Zona LAN — Internal Network labnet 192.168.10.0/24"]
    GW["gw-lab 192.168.10.1<br/>router + NAT + Squid + NGINX"]
    APP["srv-app 192.168.10.10<br/>Apache / MySQL / phpMyAdmin<br/>Samba / vsftpd / BIND9"]
    DNS2["srv-dns2 192.168.10.11<br/>BIND9 secondary (opsional)"]
    MAIL["mail 192.168.10.20<br/>Zimbra 10.1 (Ubuntu 24.04)"]
    WC["client-win 192.168.10.101"]
    LC["client-linux 192.168.10.102"]
  end
  I --- GW
  GW --- APP
  GW --- MAIL
  GW --- WC
  GW --- LC
  APP --- DNS2
```

### Alur trafik yang harus dipahami peserta

| Sumber | Tujuan | Layanan | Melewati |
|---|---|---|---|
| client-win | `www.lab.local` | HTTP 80 | gw (routing) → srv-app |
| client-win | `https://www.lab.local` | HTTPS 443 | gw → srv-app (TLS berakhir di Apache) |
| client-win | `app.lab.local` | HTTP 80 | gw (NGINX reverse proxy) → srv-app:8080 |
| client-win | internet | HTTP/HTTPS | gw (Squid 3128) → NAT → WAN |
| client-win | `\\srv-app\public` | SMB 445 | gw → srv-app |
| client-linux | `ftp://srv-app` | FTP 21 + pasif 40000–40100 | gw → srv-app |
| srv-app | `mail.lab.local` | SMTP 25 / IMAP 143 / HTTPS 443 | gw → mail |
| semua | `1.1.1.1` (contoh) | DNS forward | gw NAT (DNS di srv-app meneruskan) |

## 3. Rencana Pengalamatan (IP Plan)

| Host | NIC | IP | Gateway | DNS | Keterangan |
|---|---|---|---|---|---|
| `gw-lab` | eth0 (NAT) | DHCP → biasanya 10.0.2.15 | 10.0.2.2 | 10.0.2.3 | uplink internet emulasi |
| `gw-lab` | eth1 (labnet) | 192.168.10.1/24 | — | — | gateway LAN |
| `srv-app` | eth0 (labnet) | 192.168.10.10/24 | 192.168.10.1 | 127.0.0.1 | server utama |
| `srv-dns2` | eth0 | 192.168.10.11/24 | 192.168.10.1 | 192.168.10.10 | opsional, DNS sekunder |
| `mail` | eth0 | 192.168.10.20/24 | 192.168.10.1 | 192.168.10.10 | Zimbra |
| `client-win` | eth0 | 192.168.10.101/24 | 192.168.10.1 | 192.168.10.10 | klien Windows |
| `client-linux` | eth0 | 192.168.10.102/24 | 192.168.10.1 | 192.168.10.10 | klien Linux |
| host (opsional) | vboxnet0 | 192.168.56.1/24 | — | — | akses host ke lab |

**Jaringan internal hypervisor:** nama `labnet`, CIDR `192.168.10.0/24`,
**tanpa DHCP** (semua statis). Jangan memakai `vboxnet0` 192.168.10.1 karena
akan bentrok dengan `gw-lab`.

### Konvensi penamaan

| Elemen | Aturan | Contoh |
|---|---|---|
| Domain latihan | `lab.local` (zona internal, bukan domain publik) | `lab.local` |
| Reverse zone | `10.168.192.in-addr.arpa` | — |
| Hostname pendek | peran layanan | `srv-app`, `gw-lab`, `mail` |
| FQDN | `<host>.lab.local` | `srv-app.lab.local` |
| Alias DNS | peran | `www`, `intranet`, `proxy`, `ftp`, `app` |
| Email administrator | `admin@lab.local` | `admin.lab.local.` di SOA |

## 4. Spesifikasi VM

### Profil A — Minimum (host 16 GB RAM, dipakai saat pelatihan)

Hanya 3 VM; Zimbra dijalankan bergantian (matikan `srv-app` atau pakai VM
instruktur) pada Hari 4.

| VM | OS | vCPU | RAM | Disk | NIC |
|---|---|---|---|---|---|
| `gw-lab` | Ubuntu Server 26.04 | 2 | 2 GB | 20 GB | 2 (NAT + labnet) |
| `srv-app` | Ubuntu Server 26.04 | 2 | 4 GB | 40 GB | 1 (labnet) |
| `client-win` | Windows 10/11 | 2 | 4 GB | 40 GB | 1 (labnet) |
| **Total** | | **6** | **10 GB** | | |

### Profil B — Ideal (host ≥ 32 GB RAM)

| VM | OS | vCPU | RAM | Disk | NIC | Peran |
|---|---|---|---|---|---|---|
| `gw-lab` | Ubuntu Server 26.04 | 2 | 2 GB | 20 GB | 2 | router/NAT/proxy |
| `srv-app` | Ubuntu Server 26.04 | 2 | 4 GB | 40 GB | 1 | app server |
| `srv-dns2` | Ubuntu Server 26.04 | 1 | 1 GB | 15 GB | 1 | DNS sekunder |
| `mail` | **Ubuntu Server 24.04 LTS** | 4 | 8 GB | 60 GB | 1 | Zimbra |
| `client-win` | Windows 10/11 | 2 | 4 GB | 40 GB | 1 | klien |
| `client-linux` | Ubuntu Desktop 26.04 | 2 | 4 GB | 25 GB | 1 | klien |
| **Total** | | **13** | **23 GB** | | | |

> ⚠️ Zimbra 10.1 minimum 8 GB RAM (16 GB direkomendasikan), 4 vCPU, ≥ 30 GB
> disk kosong untuk `/opt/zimbra`. Gunakan **Ubuntu 24.04 LTS**, bukan 26.04.

### Urutan pembuatan VM (VirtualBox)

1. **Template dasar**: buat `tpl-ubuntu-2604` (2 vCPU, 2 GB, 20 GB, Ubuntu
   Server 26.04, OpenSSH server aktif, user `student`).
   Setelah instalasi: `sudo apt update && sudo apt upgrade -y`,
   `sudo apt install -y vim curl wget net-tools dnsutils lsof tree unzip`.
   Matikan VM, ambil snapshot `BASE`, lalu **clone** untuk tiap VM.
2. Clone `tpl-ubuntu-2604` → `gw-lab`, `srv-app`, (`srv-dns2`, `client-linux`).
3. Buat `mail` dari ISO **Ubuntu Server 24.04 LTS** (jangan dari template 26.04).
4. Buat `client-win` dari ISO Windows.
5. Atur jaringan sesuai tabel di bawah.

### Pengaturan adapter jaringan

| VM | Adapter 1 | Adapter 2 |
|---|---|---|
| `gw-lab` | **NAT** | **Internal Network** `labnet` |
| `srv-app` | Internal Network `labnet` | — |
| `srv-dns2` | Internal Network `labnet` | — |
| `mail` | Internal Network `labnet` | — |
| `client-win` | Internal Network `labnet` | — |
| `client-linux` | Internal Network `labnet` | — |

VMware Workstation: gunakan **VMnet2 (host-only)** untuk `labnet` dan
**VMnet8 (NAT)** untuk `gw-lab`, atau dua "LAN Segment" + NAT.

> 💡 Agar host bisa membuka webmail/admin console dari browser host:
> tambahkan adapter ketiga **Host-only `vboxnet0` (192.168.56.1/24)** pada
> `gw-lab` dengan IP `192.168.56.10`, lalu di host (Windows, PowerShell admin)
> jalankan:
> ```
> route add 192.168.10.0 mask 255.255.255.0 192.168.56.10
> ```
> Alternatif lebih aman: SSH tunnel
> `ssh -L 7071:192.168.10.20:7071 student@192.168.10.1`.

## 5. Konfigurasi Dasar Tiap VM

### 5.1 `gw-lab` — Netplan dua NIC

`/etc/netplan/50-lab.yaml`:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:              # NIC 1: NAT (nama bisa berbeda, cek `ip -br a`)
      dhcp4: true
    enp0s8:              # NIC 2: labnet
      dhcp4: false
      addresses: [192.168.10.1/24]
      optional: true
```

```bash
sudo chmod 600 /etc/netplan/50-lab.yaml
sudo netplan apply
ip -br a
ip route
ping -c2 10.0.2.2          # gateway NAT
```

Aktifkan routing + NAT sementara (permanen dibahas di Hari 4):

```bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-router.conf
sudo sysctl --system
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
```

### 5.2 `srv-app` — Netplan satu NIC

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: false
      addresses: [192.168.10.10/24]
      routes:
        - to: default
          via: 192.168.10.1
      nameservers:
        addresses: [127.0.0.1, 192.168.10.10]
        search: [lab.local]
```

```bash
sudo netplan apply
sudo hostnamectl set-hostname srv-app
```

`/etc/hosts` (WAJIB konsisten di semua VM):

```
127.0.0.1       localhost
127.0.1.1       srv-app.lab.local srv-app
192.168.10.1    gw.lab.local gw proxy
192.168.10.10   srv-app.lab.local srv-app www.lab.local intranet.lab.local ftp.lab.local
192.168.10.11   dns2.lab.local dns2
192.168.10.20   mail.lab.local mail
192.168.10.101  client-win.lab.local client-win
192.168.10.102  client-linux.lab.local client-linux
```

> Sebelum BIND terpasang, `/etc/resolv.conf` diarahkan ke DNS sementara
> (mis. `10.0.2.3` lewat gateway). Setelah DNS internal hidup (Hari 3),
> arahkan ke `192.168.10.10`. Modul Hari 1–2 memakai `/etc/hosts` dan
> entri `hosts:` di Windows agar tidak bergantung DNS.

### 5.3 `client-win`

- IP statis `192.168.10.101/24`, gateway `192.168.10.1`, DNS `192.168.10.10`.
- Tambahkan entri `C:\Windows\System32\drivers\etc\hosts` (Notepad as Admin)
  untuk Hari 1–2:
  ```
  192.168.10.10  www.lab.local lab.local intranet.lab.local ftp.lab.local srv-app
  192.168.10.1   app.lab.local proxy gw
  192.168.10.20  mail.lab.local
  ```
- Pastikan firewall Windows mengizinkan SMB keluar (default: ya).

### 5.4 Sinkronisasi waktu

Ubuntu 26.04 memakai **chrony**:

```bash
sudo apt install -y chrony
timedatectl set-timezone Asia/Jakarta
chronyc tracking
```

Semua VM harus dalam zona waktu yang sama (`Asia/Jakarta`) agar jadwal cron
dan log konsisten. Untuk lab tanpa internet, sinkronkan ke `gw-lab`
(`allow 192.168.10.0/24` di `/etc/chrony/chrony.conf`).

## 6. Akun & Kredensial Lab

> ⚠️ Semua password di bawah **hanya untuk lab**. Ganti di lingkungan nyata.

| Lingkungan | User | Password | Hak |
|---|---|---|---|
| OS Ubuntu | `student` | `Training#2026` | sudo (grup `sudo`) |
| MySQL root | `root` | auth_socket (`sudo mysql`) | DBA |
| MySQL aplikasi | `appuser` | `App#2026` | `appdb.*` |
| phpMyAdmin | (login sebagai MySQL user) | — | — |
| Samba | `budi`, `siti`, `dewi` | `Smb#2026` | grup `smbusers` |
| FTP lokal | `budi` | `Ftp#2026` | chroot `/srv/ftp/budi` |
| FTP virtual | `vuser1` | `Vftp#2026` | `/srv/ftp/virtual/vuser1` |
| Zimbra admin | `admin@lab.local` | `Zimbra#2026` | Global Admin |
| Zimbra user | `budi@lab.local`, `siti@lab.local` | `Mail#2026` | mailbox |
| Squid | `proxyuser` | `Proxy#2026` | autentikasi basic |

## 7. Matriks Port Layanan

| Layanan | Port/Protokol | Host | Akses dari |
|---|---|---|---|
| SSH | 22/tcp | semua | labnet |
| DNS | 53/udp+tcp | srv-app | labnet |
| HTTP (vhost) | 80/tcp | srv-app | labnet |
| Apache backend | 8080/tcp | srv-app | hanya gw-lab (localhost rack) |
| HTTPS | 443/tcp | srv-app | labnet |
| MySQL | 3306/tcp | srv-app | 192.168.10.0/24 (setelah dibuka) |
| phpMyAdmin | 443 (vhost `pma.lab.local`) | srv-app | 192.168.10.0/24 |
| Squid | 3128/tcp | gw-lab | labnet (dengan auth) |
| NGINX | 80, 443/tcp | gw-lab | labnet |
| Samba | 445/tcp | srv-app | labnet |
| FTP | 21/tcp + 40000–40100/tcp | srv-app | labnet |
| Zimbra SMTP | 25, 587, 465 | mail | labnet |
| Zimbra IMAP/POP3 | 143, 993, 110, 995 | mail | labnet |
| Zimbra web | 80, 443 | mail | labnet |
| Zimbra admin | 7071/tcp | mail | labnet |
| Zimbra mailboxd | 8080/tcp | mail | internal |
| Zimbra LMTP | 7025/tcp | mail | internal |

> Catatan Hari 4: saat menguji Zimbra, `mail` tidak boleh memakai 80/443
> bersamaan dengan Apache di `srv-app` — berbeda host, jadi tidak konflik.

## 8. Daftar Layanan per Host (peta cepat)

| Host | Hari 1 | Hari 2 | Hari 3 | Hari 4 |
|---|---|---|---|---|
| `gw-lab` | NAT dasar | Squid + NGINX | forwarder DNS | iptables/NAT |
| `srv-app` | Apache, MySQL, phpMyAdmin | Samba, FTP (opsional) | BIND9, backup, cron | vsftpd final |
| `mail` | — | — | — | Zimbra |
| `client-win` | browser HTTP/HTTPS | browser proxy, SMB | DNS client | FTP client |
| `client-linux` | curl/wget | mount cifs | dig, backup target | lftp |

## 9. Kebijakan Snapshot

| Nama snapshot | Kapan | Isi |
|---|---|---|
| `BASE` | setelah instalasi OS + update + tool dasar | semua VM |
| `H1-start` | awal Hari 1 | kondisi bersih |
| `H1-end` | akhir Hari 1 | Apache + MySQL + phpMyAdmin jalan |
| `H2-end` | akhir Hari 2 | Squid + NGINX + Samba jalan |
| `H3-end` | akhir Hari 3 | DNS + backup + cron jalan |
| `H4-end` | akhir Hari 4 | FTP + firewall + Zimbra |

Aturan: **snapshot sebelum eksperimen berisiko** (iptables, BIND, Zimbra).
Snapshot bukan backup: jangan simpan hanya di snapshot (lihat Hari 3).

## 10. Checklist Pra-Pelatihan (untuk instruktur)

- [ ] Virtualisasi aktif di host (VT-x/AMD-V), RAM host ≥ 16 GB.
- [ ] ISO Ubuntu Server 26.04 LTS + Ubuntu Server 24.04 LTS + Windows tersedia.
- [ ] Template `tpl-ubuntu-2604` sudah di-`apt upgrade` dan di-snapshot.
- [ ] Semua VM bisa saling `ping` dalam `192.168.10.0/24`.
- [ ] `gw-lab` bisa `ping 1.1.1.1` dan `curl https://ubuntu.com`.
- [ ] `srv-app` bisa `apt update` lewat NAT `gw-lab`.
- [ ] Waktu & zona waktu semua VM sama (`Asia/Jakarta`).
- [ ] `/etc/hosts` di semua VM sesuai bagian 5.2.
- [ ] User `student` ada di grup `sudo` dan bisa `sudo -v`.
- [ ] Snapshot `BASE` tersedia untuk rollback cepat.
- [ ] (Opsional) Mirror APT lokal di `gw-lab` (`apt-cacher-ng`) bila internet
      terbatas.
- [ ] Kredensial lab dicetak/dibagikan ke peserta.

## 11. Troubleshooting Lab (masalah umum)

| Gejala | Penyebab umum | Solusi |
|---|---|---|
| VM tidak dapat IP/`ping` gagal | nama Internal Network beda huruf besar/kecil | samakan nama `labnet` di semua adapter |
| `srv-app` tidak bisa internet | `ip_forward` mati / MASQUERADE belum ada | cek `sysctl net.ipv4.ip_forward`, `iptables -t nat -L` |
| `ping 192.168.10.1` OK, internet gagal | DNS belum diarahkan | `cat /etc/resolv.conf`, uji `ping 1.1.1.1` |
| Host tidak bisa buka webmail | tidak ada rute ke `192.168.10.0/24` | tambah host-only + `route add`, atau SSH tunnel |
| Nama `www.lab.local` tidak resolve | entri `hosts` salah / DNS belum ada | cek `/etc/hosts` dan `getent hosts www.lab.local` |
| Dua VM punya IP sama | clone tanpa regenerasi machine-id/IP | set IP statis ulang, `sudo machine-id` reset bila perlu |
| Jam VM mundur | timesync host sleep | `sudo chronyc makestep`, restart VM |
| `apt` lambat/gagal | proxy NAT hypervisor | uji `curl -I https://archive.ubuntu.com` |

---

**Langkah berikutnya:** lanjut ke `hari-1-apache-database.md` setelah checklist
bagian 10 terpenuhi.
