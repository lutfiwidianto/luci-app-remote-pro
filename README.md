# Remote Access Pro `v1.0.6` for OpenWrt (All-in-One Multi-Architecture)

> **Access your OpenWrt / Mini PC / Orange Pi / STB router from anywhere — even behind CGNAT / Orbit / 4G / Starlink with no Public IP!**
> - 🛡️ **Tailscale VPN — 100% FREE Forever:** Encrypted private remote access to LuCI, SSH, LAN devices & Exit Node.
> - 🌐 **Remote Public HTTPS & SSH — 2-Day FREE Trial:** Open LuCI, OpenClash, YACD, MetaCubeXD, or Terminal (`https://yourname.wush.my.id`) **from any browser without installing any VPN app**.
> - 📦 **All-in-One Native `.ipk` (Zero Extra Tunnel Setup):** Built-in obfuscated `remote-public` engine included inside every `.ipk`, with automatic **Passwall / Passwall2 / OpenClash / Nikki / Phantom** smart failover!
> - 🧩 **Firmware Support:** **OpenWrt `21.02` · `22.03` · `23.05` · `24.10`**, **ImmortalWrt**, **Reyre-WRT**, **NC Premium**, and custom `opkg` builds (auto `iptables` & `nftables/fw4`). *(OpenWrt `25.12+` uses `apk`.)*

🌐 **Select Language:**
[English](#english) · [Bahasa Indonesia](#bahasa-indonesia) · [中文](#%E4%B8%AD%E6%96%87) · [Deutsch](#deutsch) · [Français](#fran%C3%A7ais) · [Español](#espa%C3%B1ol) · [Italiano](#italiano) · [Português](#portugu%C3%AAs) · [Nederlands](#nederlands)

👀 **Live Demo (Read-Only on Real Router):** `https://open.wrtku.my.id/cgi-bin/luci/` · User: `guest` · Pass: `viewer`  
☕ **[Support [Donate] (Ko-fi)](https://ko-fi.com/lutfiwidianto)** · 💬 **[Telegram Admin (@widianto_lutfi)](https://t.me/widianto_lutfi)** · 📢 **[Community (@openwrt_apps)](https://t.me/openwrt_apps)**

---

## English

**Remote Access Pro `v1.0.6`** solves the #1 problem for OpenWrt users behind CGNAT: **how to remotely manage your router from outside your home network** — with **two flexible modes** in one clean LuCI screen:

| Mode | Cost | How It Works | Best For |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **FREE Forever** | Private encrypted mesh VPN (install Tailscale app on phone/PC). Full access to LuCI, LAN subnets, & Exit Node. | Personal / daily free remote access with zero subscription |
| 🌐 **Remote Public HTTPS & SSH** | **2-Day FREE Trial** *(optional paid plans inside app)* | All-in-one built-in relay with instant HTTPS URL (`.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`, `.owrt.web.id`) — **no VPN app needed**. | Opening LuCI / OpenClash / YACD / `ttyd` / SSH from anywhere |

### Key Features
- **All OpenWrt Devices & Firmware (`21.02`–`24.10`):** All-in-one `.ipk` packages (both `remote-access-core` & built-in `/usr/bin/remote-public` included!) for **`x86_64` Mini PC**, **Orange Pi Zero (`arm_cortex-a7_neon-vfpv4`, `aarch64_cortex-a53`)**, **STB / ARM64 (`aarch64_generic`, `aarch64_cortex-a72`)**, **ARMv7 routers**, **MIPS (`mipsel_24kc`, `mips_24kc`)**, **`i386_pentium4`**, and **`riscv64_riscv64`**.
- **Passwall / OpenClash / Nikki / Phantom Proof:** Isolated Direct WAN health probing + automatic fallback via UCI proxy ports or TProxy/TUN (`--protocol http2`), so your remote access keeps working even when your router internet runs entirely through Passwall!
- **Reboot-Persistent Service State:** Remembers your exact last **Start** or **Stop** state across power loss or router reboots.
- **Tailscale Management:** Start/Stop/Restart/Logout/Update, view Tailscale IP & latest version check, UDP port, firewall mode (`nftables` / `iptables`), Anti-Proxy Smart Network mode, hostname, Exit Node, Expose LAN Subnets, Accept Routes/DNS, Headscale/Auth Key, and clearable live logs.
- **Remote Public & Remote SSH (`ssh-<domain>`):** Instant **2-Day Free Trial** (1x per device), Extend/Multi-Domain/Change Domain in LuCI, built-in `ssh-guard` with key-only Dropbear isolation (0 relay server quota), and lightweight `remote-public` PC/Mac/Linux SSH helper.
- **Telegram Bot Assistant & Auto Error Diagnostics:** 3-step self-service BotFather wizard plus optional error-only diagnostics sent cleanly to admin Telegram when a device encounters persistent tunnel issues.
- **9-Language UI + 1-Click Updater:** Full UI, modals, and logs in **EN, ID, 中文, DE, FR, ES, IT, PT, NL**.

### Guide: Which File & Firmware Should I Pick? (Quick Check)
> **Beginners:** You **do NOT need to pick manually** — just copy-paste the **One-Line Auto-Detect Install** below! It checks free space, detects your exact OpenWrt architecture, and installs the all-in-one `v1.0.6` `.ipk` automatically!
>
> - **Supported Firmware (`opkg` `.ipk`):** OpenWrt **`21.02`**, **`22.03`**, **`23.05`**, **`24.10`** (`24.10.x`), **ImmortalWrt**, **Reyre-WRT**, **NC Premium**, **Pulpstone**, **RTA-WRT**.
> - **Storage Needed (`/overlay`):** At least **`~25–30 MB` free space** (already includes the built-in Remote Public engine — no external `opkg` tunnel install needed).
> - **OpenWrt `25.12+`:** Switched to `apk` (`.apk`), not `.ipk`.
> - **x86 vs ARM Quick Check:**
>   - Modern Mini PC / N100 / J4125 / Proxmox VM (`64-bit`) → **`x86_64`**
>   - Legacy 32-bit x86 PC / Thin Client → **`i386_pentium4`** *(NOT for N100, STB, or Orange Pi)*
>   - Orange Pi Zero (`OPiZ` H2+/H3) / RPi 2 (ARM 32-bit) → **`arm_cortex-a7_neon-vfpv4`**
>   - Orange Pi Zero 2/2W/3 / STB `HG680P` / `B860H` (ARM 64-bit) → **`aarch64_cortex-a53`** or **`aarch64_generic`**

### One-Line Auto-Detect Install (OpenWrt Terminal — All Devices)
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```
*(Automatically checks `/overlay` space, detects your exact OpenWrt architecture, installs `tailscale` + `ttyd` if missing, and installs the All-in-One `v1.0.6` package.)*  
Open **Services → Remote Access** in LuCI after installation.

---

## Bahasa Indonesia

**Remote Access Pro `v1.0.6`** mengatasi masalah utama pengguna OpenWrt di balik CGNAT (Orbit, 4G/5G, Starlink, IndiHome/Biznet tanpa IP Public): **mengakses router dari luar rumah sama persis seperti akses dari WiFi lokal** lewat **2 pilihan mode** dalam satu layar LuCI:

| Mode | Biaya | Cara Kerja | Cocok Untuk |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **GRATIS Selamanya** | Jaringan VPN pribadi terenkripsi (install aplikasi Tailscale di HP/PC). Bisa akses LuCI, perangkat LAN, & Exit Node. | Remote pribadi harian **gratis tanpa biaya sewa** |
| 🌐 **Remote Public HTTPS & SSH** | **Trial 2 Hari GRATIS** *(paket sewa opsional di aplikasi)* | Paket **all-in-one** dengan link HTTPS khusus (`.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`, `.owrt.web.id`) — **bisa dibuka di browser tanpa aplikasi VPN**. | Akses cepat LuCI / OpenClash / YACD / `ttyd` / SSH dari mana saja |

### Keunggulan & Pembaruan Terbaru (`v1.0.6` All-in-One)
- **Sudah All-in-One (Tidak Perlu Setup Manual):** Engine `/usr/bin/remote-public` sudah tertanam langsung di dalam semua 11 paket `.ipk` — client tinggal pasang `.ipk` lalu klaim Trial / Start tanpa harus mencari paket tambahan!
- **Pintar Menembus Passwall / Passwall2 / OpenClash / Nikki / Phantom:** Otomatis menguji jalur Direct WAN secara terisolasi, membaca port proxy dari UCI atau fallback ke TProxy/TUN + `--protocol http2` bila internet router hanya berjalan via inject/tunnel lokal.
- **Ingat Kondisi Terakhir (`Start` vs `Stop`) Setelah Mati Lampu / Reboot:** Jika terakhir Anda klik **Start**, otomatis menyala lagi setelah router hidup; jika terakhir **Stop**, tetap berhenti dan tidak dipaksa nyala oleh Watchdog.
- **Laporan Error & Diagnosa Otomatis ke Bot Admin:** Jika terjadi gangguan persisten, ringkasan diagnosa + log error tersanitasi (bebas token/kredensial) otomatis dikirim ke Admin untuk analisa cepat.

### Multi-Architecture Release & Kompatibilitas Versi Firmware

> **Syarat Firmware & Storage:**
> - **Versi Firmware Didukung (`opkg` `.ipk`):** **OpenWrt `21.02` · `22.03` · `23.05` · `24.10`** (`24.10.x`), serta custom firmware seperti **ImmortalWrt**, **Reyre-WRT**, **NC Premium**, **Pulpstone**, **RTA-WRT**, dan **Bpi-WRT** *(otomatis mendukung `iptables` maupun `nftables`/`fw4`)*.
> - **OpenWrt `25.12+`:** Sudah beralih ke package manager **`apk`**, sehingga belum memakai file `.ipk`.
> - **Ruang Kosong Minimal (`/overlay`):** **`~25–30 MB`** *(karena sudah all-in-one termasuk engine Remote Public & panel inti)*.

| Tipe Device / Router | Arsitektur (`opkg`) | Versi Firmware OpenWrt | Perintah Install Manual |
|---|---|---|---|
| **Mini PC Modern 64-bit (N100 / J4125 / J1900 / VM)** | `x86_64` | OpenWrt `21.02–24.10` / ImmortalWrt / Custom (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/x86_64" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Orange Pi Zero Lama (OPiZ H2+/H3) / RPi 2 (ARM 32-bit)** | `arm_cortex-a7_neon-vfpv4` | OpenWrt `21.02–24.10` / ImmortalWrt (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/arm_cortex-a7_neon-vfpv4" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Orange Pi Zero 2 / 2W / 3 / RPi 3 (ARM 64-bit)** | `aarch64_cortex-a53` | OpenWrt `21.02–24.10` / ImmortalWrt (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/aarch64_cortex-a53" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **STB ARM64 (`HG680P`, `B860H`, `AX810`) / Reyre-WRT / NC Premium / NanoPi** | `aarch64_generic` | OpenWrt `21.02–24.10` / ImmortalWrt / Custom (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/aarch64_generic" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Raspberry Pi 4 / 5 / NanoPi R4S / OPi 5** | `aarch64_cortex-a72` | OpenWrt `21.02–24.10` / ImmortalWrt (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/aarch64_cortex-a72" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router ARMv7 (Linksys WRT / Armada)** | `arm_cortex-a9_neon` | OpenWrt `21.02–24.10` (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/arm_cortex-a9_neon" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router IPQ806x (Netgear R7800 / EA8500)** | `arm_cortex-a15_neon-vfpv4` | OpenWrt `21.02–24.10` (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/arm_cortex-a15_neon-vfpv4" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router MT7621 (Xiaomi / Newifi D2)** | `mipsel_24kc` | OpenWrt `21.02–24.10` *(butuh `/overlay` ≥25 MB)* | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/mipsel_24kc" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router ath79 / TP-Link Archer C7** | `mips_24kc` | OpenWrt `21.02–24.10` *(butuh `/overlay` ≥25 MB)* | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/mips_24kc" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **PC / Thin Client Jadul (`x86` 32-bit)** | `i386_pentium4` | OpenWrt `21.02–24.10` (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/i386_pentium4" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Board RISC-V 64-bit** | `riscv64_riscv64` | OpenWrt `23.05–24.10` (`opkg`) | `wget -O /tmp/remote-pro.ipk "https://setup.wrtku.my.id/pkg/riscv64_riscv64" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |

### Cara Install 1 Baris (Otomatis Cek Storage, Komponen, & Tipe Perangkat)
Cukup tempel **1 perintah pendek** ini di terminal/SSH router OpenWrt Anda (`21.02`–`24.10`):
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

> **Catatan:** Perintah di atas otomatis mendeteksi arsitektur perangkat, mengecek ruang `/overlay`, memasang komponen pendukung (`tailscale` & `ttyd`) jika firmware masih polos, membersihkan sisa versi lama secara aman (lisensi & domain tetap utuh), lalu memasang **Remote Access Pro All-in-One**. Setelah selesai, buka **Services → Remote Access** di LuCI.

---

## 中文
在 **OpenWrt (`21.02–24.10` / ImmortalWrt) 全架构 (`x86_64`、Orange Pi Zero、ARM64、ARMv7、MIPS、RISC-V)** 一体化集成 **Tailscale VPN（永久免费）**、**Remote Public HTTPS / SSH（2 天免费试用）**、**Passwall/OpenClash 智能穿透** 与 **自动看门狗**：
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Deutsch
Verwalten Sie **Tailscale VPN (dauerhaft kostenlos)**, **Remote Public HTTPS & SSH (2 Tage gratis testen)** & **Telegram-Bot** All-in-One auf **OpenWrt (`21.02–24.10`, `x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Français
Gérez **Tailscale VPN (gratuit à vie)**, **Remote Public HTTPS & SSH (essai gratuit 2 jours)** et **Bot Telegram** tout-en-un sur **OpenWrt (`21.02–24.10`, `x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)** :
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Español
Administra **Tailscale VPN (gratis para siempre)**, **Remote Public HTTPS y SSH (prueba gratis de 2 días)** y **Bot de Telegram** todo-en-uno en **OpenWrt (`21.02–24.10`, `x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Italiano
Gestisci **Tailscale VPN (gratis per sempre)**, **Remote Public HTTPS & SSH (prova gratuita 2 giorni)** e **Bot Telegram** all-in-one su **OpenWrt (`21.02–24.10`, `x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Português
Gerencie **Tailscale VPN (grátis para sempre)**, **Remote Public HTTPS & SSH (teste grátis de 2 dias)** e **Bot do Telegram** tudo-em-um no **OpenWrt (`21.02–24.10`, `x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

## Nederlands
Beheer **Tailscale VPN (altijd gratis)**, **Remote Public HTTPS & SSH (2 dagen gratis proberen)** en **Telegram Bot** all-in-one op **OpenWrt (`21.02–24.10`, `x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
wget -O /tmp/.rp https://setup.wrtku.my.id && sh /tmp/.rp; rm -f /tmp/.rp
```

---

## Changelog

### `v1.0.6` (All-in-One Update)
- **All-in-One Fat `.ipk` (`11` Targets):** Every `.ipk` now embeds its own standalone obfuscated `/usr/bin/remote-public` engine alongside `remote-access-core` (`Depends: libc, luci-base`), with `/overlay` free-space pre-checks and full **OpenWrt `21.02–24.10` / ImmortalWrt / Custom WRT (`opkg`)** support.
- **Passwall / OpenClash / Nikki / Phantom Smart Failover:** Isolated UID `65534` WAN probing, automatic UCI proxy port detection, TProxy/TUN bypass release, automatic `--protocol http2` fallback, and quick Path/Protocol controls directly inside the **Remote Public** tab.
- **Reboot-Persistent Start/Stop Memory:** Services remember the user's exact last Start/Stop choice after router power loss or reboot.
- **Auto Error-Only Diagnostics to Admin Bot:** Sanitizes error logs (redacting all tokens/keys) and sends root-cause diagnostics to the Admin Telegram Bot on persistent tunnel failures or via 1-click button.
- **Clean PC SSH Helper (`remote-public access ssh`):** Lightweight cross-platform SSH proxy helpers (Windows, Linux, macOS, Termux) plus key-only Dropbear `ssh-guard` (`127.0.0.1:2223`).
- **Telegram Bot Assistant & Multi-Domain:** 3-step self-service BotFather wizard, 4 public domain choices (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`, `*.owrt.web.id`), 9-language UI/modals, and hardened `ttyd-guard` + read-only demo protection.

### `v1.0.5`
- **Unified Auto-Watchdog:** Single card monitoring both **Tailscale** & **Remote Public**, customizable **1–60 minute** cron interval modal, and automatic UCI `enabled` sync on manual Stop.
- **9-Language UI + Log Translator:** Full multi-language support (**ID, EN, 中文, DE, FR, ES, IT, PT, NL**) across all tabs, modals, placeholders, and common daemon log/date phrases.
- **In-App Billing, Extend & Multi-Domain:** Added **Extend / Upgrade Plan**, **Add Extra Domain (Multi-Domain)**, and **Change Domain** cards directly inside LuCI.
- **Crisp SVG Flags & Mobile Responsive Polish:** Inline SVG flags across all pickers, cards, and **Support [Donate]** modal; fixed mobile header shortcut bar wrapping.

### OpenWrt 25.12.6+ (`.apk`)
```sh
wget -O /tmp/luci-app-remote-pro.apk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_aarch64_generic.apk" && \
apk add --allow-untrusted /tmp/luci-app-remote-pro.apk && \
rm -f /tmp/luci-app-remote-pro.apk
```
