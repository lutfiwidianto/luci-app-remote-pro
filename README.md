# Remote Access Pro `v2.0.0` for OpenWrt (Multi-Architecture `.ipk` & `.apk`)

> **Access your OpenWrt / Mini PC / Orange Pi / STB router from anywhere — even behind CGNAT / Orbit / 4G / Starlink with no Public IP!**
> - 🛡️ **Tailscale VPN — 100% FREE Forever:** Encrypted private remote access to LuCI, SSH, LAN devices & Exit Node.
> - 🌐 **Remote Public HTTPS & SSH — 2-Day FREE Trial:** Open LuCI, OpenClash, YACD, MetaCubeXD, Web Terminal, SSH, or LAN Devices (`https://yourname.wush.my.id`) **from any browser without installing any VPN app**.
> - ⚡ **Smart Connection & Anti-Proxy-Dead Failover (`v2.0.0`):** Standard HTTPS port `443` transport with automatic Passwall / OpenClash / Nikki / Phantom bypass, 4-layer DNS/DoH fallback, and ~25s automatic dead-proxy failover.
> - 🧩 **Firmware Support:** **OpenWrt `21.02` · `22.03` · `23.05` · `24.10`** (`opkg` `.ipk`), **OpenWrt `25.12+`** (`apk` `.apk`), **ImmortalWrt**, **Reyre-WRT**, **NC Premium**, **Pulpstone**, **RTA-WRT**, and **Bpi-WRT**.

🌐 **Select Language:**
[English](#english) · [Bahasa Indonesia](#bahasa-indonesia) · [中文](#%E4%B8%AD%E6%96%87) · [Deutsch](#deutsch) · [Français](#fran%C3%A7ais) · [Español](#espa%C3%B1ol) · [Italiano](#italiano) · [Português](#portugu%C3%AAs) · [Nederlands](#nederlands)

👀 **Live Demo (Read-Only on Real Router):** `https://open.wrtku.my.id/cgi-bin/luci/` · User: `guest` · Pass: `viewer`  
☕ **[Support [Donate] (Ko-fi)](https://ko-fi.com/lutfiwidianto)** · 💬 **[Telegram (@widianto_lutfi)](https://t.me/widianto_lutfi)** · 📢 **[Community (@openwrt_apps)](https://t.me/openwrt_apps)**

---

## English

**Remote Access Pro `v2.0.0`** solves the #1 problem for OpenWrt users behind CGNAT: **how to remotely manage your router and LAN devices from outside your home network** — with **two flexible modes** in one clean LuCI screen:

| Mode | Cost | How It Works | Best For |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **FREE Forever** | Private encrypted mesh VPN (install Tailscale app on phone/PC). Full access to LuCI, LAN subnets, & Exit Node. | Personal / daily free remote access with zero subscription |
| 🌐 **Remote Public HTTPS & SSH** | **2-Day FREE Trial** *(optional paid plans inside app)* | Built-in single binary engine with instant HTTPS URL (`.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`, `.owrt.web.id`) — **no VPN app needed**. | Opening LuCI / OpenClash / YACD / `ttyd` / SSH / Modem from anywhere |

### Key Features (`v2.0.0`)
- **Single-Binary Architecture (`11` Targets `.ipk` & `.apk`):** Works across **OpenWrt `21.02–25.12+` (`opkg` & `apk`)**, **ImmortalWrt**, **Reyre-WRT**, **NC Premium**, for **`x86_64` Mini PC**, **Orange Pi Zero**, **ARM64 STB**, **ARMv7**, **MIPS**, **`i386_pentium4`**, and **`riscv64`**.
- **Smart Auto-Detect & Dead-Proxy Failover:** Uses standard port `443` HTTPS transport with automatic Direct WAN isolation (`UID 65534`), automatic local proxy port scanning, DNS/DoH fallback, and ~25s live recovery if your proxy stops or drops.
- **LAN Device Forwarder + PIN Gate:** Access ISP modems (e.g. E5577 `192.168.8.1`), secondary routers, or local web UIs via `<alias>-<sub >.<domain>` with optional PIN protection.
- **Reboot-Persistent Service State:** Remembers your exact last **Start** or **Stop** state across power loss or router reboots.
- **9-Language UI + Full Multi-Language Logs:** Complete UI, beginner help modals, and Remote Public / Tailscale log translations in **EN, ID, 中文, DE, FR, ES, IT, PT, NL**.
- **Update, Repair & Uninstall UI Center:** Auto-detects your hardware/firmware, notifies when a new version is available, supports **Silent Background Install**, 1-click **Repair / Reinstall** (preserving your device identity & approved license), and safe **Uninstall** directly from LuCI.
- **Telegram Bot Assistant & Built-in Speedtest:** 3-step self-service BotFather wizard plus zero-dependency speedtest, client management, and WOL.

### Guide: Which File & Firmware Should I Pick?
> **Beginners:** You **do NOT need to pick manually** — just run the **One-Line Auto-Detect Install** below! It checks free space, detects `opkg` vs `apk` and your exact OpenWrt architecture, installs missing dependencies (`tailscale`, `ttyd`), and installs `v2.0.0` cleanly.
>
> - **Supported Firmware:** OpenWrt **`21.02`**, **`22.03`**, **`23.05`**, **`24.10`** (`opkg` `.ipk`), OpenWrt **`25.12+`** (`apk` `.apk`), **ImmortalWrt**, **Reyre-WRT**, **NC Premium**, **Pulpstone**, **RTA-WRT**.
> - **x86 vs ARM Quick Check:**
>   - Modern Mini PC / N100 / J4125 / Proxmox VM (`64-bit`) → **`x86_64`**
>   - Legacy 32-bit x86 PC / Thin Client → **`i386_pentium4`**
>   - Orange Pi Zero (`OPiZ` H2+/H3) / RPi 2 (ARM 32-bit) → **`arm_cortex-a7_neon-vfpv4`**
>   - Orange Pi Zero 2/2W/3 / STB `HG680P` / `B860H` (ARM 64-bit) → **`aarch64_cortex-a53`** or **`aarch64_generic`**

### One-Line Auto-Detect Install (OpenWrt Terminal — All Devices)
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```
Open **Services → Remote Access** in LuCI after installation.

---

## Bahasa Indonesia

**Remote Access Pro `v2.0.0`** mengatasi masalah utama pengguna OpenWrt di balik CGNAT (Orbit, 4G/5G, Starlink, IndiHome/Biznet tanpa IP Public): **mengakses router dan perangkat LAN dari luar rumah sama persis seperti WiFi lokal** lewat **2 pilihan mode** dalam satu layar LuCI:

| Mode | Biaya | Cara Kerja | Cocok Untuk |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **GRATIS Selamanya** | Jaringan VPN pribadi terenkripsi (install aplikasi Tailscale di HP/PC). Bisa akses LuCI, perangkat LAN, & Exit Node. | Remote pribadi harian **gratis tanpa biaya sewa** |
| 🌐 **Remote Public HTTPS & SSH** | **Trial 2 Hari GRATIS** *(paket sewa opsional di aplikasi)* | Koneksi publik terintegrasi dengan link HTTPS khusus (`.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`, `.owrt.web.id`) — **langsung buka di browser tanpa aplikasi VPN**. | Akses cepat LuCI / OpenClash / YACD / `ttyd` / SSH / Modem E5577 |

### Keunggulan & Pembaruan Terbaru (`v2.0.0`)
- **Jalur Koneksi Pintar Anti-Blokir & Auto-Failover:** Memakai port `443` standar HTTPS agar tidak di-reset operator, terisolasi aman dari Passwall / OpenClash / Nikki / Phantom, fallback DNS/DoH 4 lapis, dan otomatis beralih dalam ~25 detik bila proxy lokal tiba-tiba mati.
- **Akses Perangkat LAN + PIN Gate:** Buka modem E5577 (`192.168.8.1`), router ke-2, atau perangkat LAN lain dari jarak jauh lewat domain aman `<alias>-<sub >.<domain>` lengkap dengan pengaman PIN.
- **Mendukung `opkg` (`.ipk`) & OpenWrt `25.12+` (`apk` `.apk`):** Satu installer otomatis mendeteksi tipe router, versi firmware (`21.02–25.12+`), ruang storage, dan arsitektur yang sesuai.
- **Pusat Update, Repair, & Uninstall Langsung di UI:** Popup otomatis saat rilis baru tersedia di GitHub, mendukung **Install Senyap di Latar Belakang**, **Repair / Reinstall** (memperbaiki aplikasi/koneksi **tanpa menghapus Device ID, nama perangkat, & status approve Admin**), serta **Uninstall** aman langsung dari UI.
- **UI & Log 9 Bahasa + Panduan Awam (`ℹ️ Penjelasan`):** Seluruh tampilan, modal panduan pemula, notifikasi, hingga terjemahan log Tailscale & Remote Public mendukung penuh 9 bahasa.

### Multi-Architecture Release & Kompatibilitas Versi Firmware

| Tipe Device / Router | Arsitektur | Versi Firmware OpenWrt | Perintah Install Manual (`.ipk`) |
|---|---|---|---|
| **Mini PC Modern 64-bit (N100 / J4125 / J1900 / VM)** | `x86_64` | OpenWrt `21.02–24.10` / `25.12+ (.apk)` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/x86_64" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Orange Pi Zero Lama (OPiZ H2+/H3) / RPi 2 (ARM 32-bit)** | `arm_cortex-a7_neon-vfpv4` | OpenWrt `21.02–24.10` / `25.12+ (.apk)` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/arm_cortex-a7_neon-vfpv4" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Orange Pi Zero 2 / 2W / 3 / RPi 3 (ARM 64-bit)** | `aarch64_cortex-a53` | OpenWrt `21.02–24.10` / `25.12+ (.apk)` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/aarch64_cortex-a53" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **STB ARM64 (`HG680P`, `B860H`, `AX810`) / Reyre-WRT / NC Premium** | `aarch64_generic` | OpenWrt `21.02–24.10` / `25.12+ (.apk)` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/aarch64_generic" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Raspberry Pi 4 / 5 / NanoPi R4S / OPi 5** | `aarch64_cortex-a72` | OpenWrt `21.02–24.10` / `25.12+ (.apk)` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/aarch64_cortex-a72" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router ARMv7 (Linksys WRT / Armada)** | `arm_cortex-a9_neon` | OpenWrt `21.02–25.12+` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/arm_cortex-a9_neon" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router IPQ806x (Netgear R7800 / EA8500)** | `arm_cortex-a15_neon-vfpv4` | OpenWrt `21.02–25.12+` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/arm_cortex-a15_neon-vfpv4" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router MT7621 (Xiaomi / Newifi D2)** | `mipsel_24kc` | OpenWrt `21.02–25.12+` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/mipsel_24kc" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router ath79 / TP-Link Archer C7** | `mips_24kc` | OpenWrt `21.02–25.12+` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/mips_24kc" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **PC / Thin Client Jadul (`x86` 32-bit)** | `i386_pentium4` | OpenWrt `21.02–25.12+` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/i386_pentium4" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Board RISC-V 64-bit** | `riscv64_riscv64` | OpenWrt `23.05–25.12+` | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/riscv64_riscv64" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |

### Cara Install 1 Baris (Otomatis Cek Storage, Komponen, & Tipe Perangkat)
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```
*(Bila upgrade dari `v1.0.6`, cukup klik **🔄 Cek Update → ⬆️ Update Sekarang** di LuCI atau jalankan perintah 1 baris di atas — identitas perangkat, nama perangkat, & lisensi tetap utuh otomatis.)*

---

## 中文
在 **OpenWrt (`21.02–25.12+` / ImmortalWrt) 全架构 (`x86_64`、Orange Pi Zero、ARM64、ARMv7、MIPS、RISC-V)** 一体化集成 **Tailscale VPN（永久免费）**、**Remote Public HTTPS / SSH（2 天免费试用）**、**局域网设备转发与 PIN 防护**、**断流 25 秒自动切换线路** 与 **后台静默更新/修复中心**：
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Deutsch
Verwalten Sie **Tailscale VPN (dauerhaft kostenlos)**, **Remote Public HTTPS & SSH (2 Tage gratis testen)**, **LAN-Weiterleitung mit PIN-Schutz** & **Telegram-Bot** All-in-One auf **OpenWrt (`21.02–25.12+`, `.ipk` & `.apk`)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Français
Gérez **Tailscale VPN (gratuit à vie)**, **Remote Public HTTPS & SSH (essai gratuit 2 jours)**, **Accès LAN avec code PIN** et **Bot Telegram** tout-en-un sur **OpenWrt (`21.02–25.12+`, `.ipk` & `.apk`)** :
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Español
Administra **Tailscale VPN (gratis para siempre)**, **Remote Public HTTPS y SSH (prueba gratis de 2 días)**, **Acceso LAN con PIN** y **Bot de Telegram** todo-en-uno en **OpenWrt (`21.02–25.12+`, `.ipk` & `.apk`)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Italiano
Gestisci **Tailscale VPN (gratis per sempre)**, **Remote Public HTTPS e SSH (prova gratuita 2 giorni)**, **Accesso LAN con PIN** e **Bot Telegram** all-in-one su **OpenWrt (`21.02–25.12+`, `.ipk` & `.apk`)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Português
Gerencie **Tailscale VPN (grátis para sempre)**, **Remote Public HTTPS & SSH (teste grátis de 2 dias)**, **Acesso LAN com PIN** e **Bot do Telegram** tudo-em-um no **OpenWrt (`21.02–25.12+`, `.ipk` & `.apk`)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Nederlands
Beheer **Tailscale VPN (altijd gratis)**, **Remote Public HTTPS & SSH (2 dagen gratis proberen)**, **LAN-toegang met PIN** en **Telegram Bot** all-in-one op **OpenWrt (`21.02–25.12+`, `.ipk` & `.apk`)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

---

## Changelog

### `v2.0.0` (Smart Failover, LAN PIN Gate, & UI Maintenance Center)
- **Standard Port `443` Transport + Multi-Layer Failover:** Eliminates ISP port resets, bypasses broken local proxies/Fake-IP caches via 4-layer DNS/DoH fallback, and auto-recovers in ~25 seconds when a proxy goes offline.
- **Full `.ipk` & `.apk` Multi-Arch Release (`11` Targets):** Native support for OpenWrt `21.02–24.10` (`opkg`) and `25.12+` (`apk`).
- **LAN Device Forwarder + PIN Gate:** Securely access modems (`192.168.8.1`), secondary routers, or local web panels remotely via `<alias>-<sub >.<domain>`.
- **Popup Update, Silent Background Install, Repair, & Uninstall Center:** Auto-detects hardware/firmware/arch, offers 1-click **Repair / Reinstall** without erasing device identity or license approval, **Silent Background Auto-Update**, and safe **Uninstall**.
- **9-Language Logs & Help Modals:** Full multi-language coverage across Remote Public logs, Tailscale logs, tooltips, and update popups.

### `v1.0.6`
- Multi-Architecture `.ipk` packages (`11` targets), Passwall/OpenClash Smart Failover, Reboot Start/Stop persistence, PC SSH helpers, Telegram Bot wizard, 4 public domains, and 9-language Support/FAQ modals.
