# Remote Access Pro `v1.0.6` for OpenWrt (Multi-Architecture)

> **Access your OpenWrt / Mini PC / Orange Pi / STB router from anywhere — even behind CGNAT / Orbit / 4G / Starlink with no Public IP!**
> - 🛡️ **Tailscale VPN — 100% FREE Forever:** Encrypted private remote access to LuCI, SSH, LAN devices & Exit Node.
> - 🌐 **Remote Public HTTPS & SSH — 2-Day FREE Trial:** Open LuCI, OpenClash, YACD, MetaCubeXD, or Terminal (`https://yourname.wush.my.id`) **from any browser without installing any VPN app**.
> - 📦 **Multi-Architecture Native `.ipk`:** Supports **`x86_64` Mini PC**, **Orange Pi Zero (`OPiZ` H2+/H3 & Zero 2/2W/3)**, **ARM64 STB (`HG680P`/`B860H`)**, **Raspberry Pi**, **NanoPi**, **ARMv7**, **MIPS (`MT7621`/`ath79`)**, and **RISC-V**.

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
| 🌐 **Remote Public HTTPS & SSH** | **2-Day FREE Trial** *(optional paid plans inside app)* | Instant custom HTTPS URL (`.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`, `.owrt.web.id`) — **no VPN app needed**. | Opening LuCI / OpenClash / YACD / `ttyd` / SSH from anywhere |

### Key Features
- **All OpenWrt Devices & Mini PCs:** Native static Go binaries for **`x86_64` Mini PC**, **Orange Pi Zero (`arm_cortex-a7_neon-vfpv4`, `aarch64_cortex-a53`)**, **STB / ARM64 (`aarch64_generic`, `aarch64_cortex-a72`)**, **ARMv7 routers**, **MIPS (`mipsel_24kc`, `mips_24kc`)**, **`i386_pentium4`**, and **`riscv64_riscv64`**.
- **Tailscale Management:** Start/Stop/Restart/Logout/Update, view Tailscale IP & latest version check, configure UDP port, firewall mode (`nftables` / `iptables`), Anti-Proxy Smart Network mode, hostname, Exit Node, Expose LAN Subnets, Accept Routes/DNS, Headscale/Auth Key, and per-service clearable live logs.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`, `*.owrt.web.id`):** Instant **2-Day Free Trial** (1x per device), plus **Extend / Upgrade Plan**, **Add Extra Domain (Multi-Domain)**, and **Change Domain** straight from LuCI.
- **Remote SSH Tunnel (`ssh-<domain>`):** Built-in `ssh-guard` with key-only Dropbear isolation (0 Cloudflare Worker quota, admin approval via Telegram).
- **Telegram Bot Assistant (3-Step Wizard):** Built-in Go Telegram daemon with `@BotFather` token checker, 1-click Chat ID auto-detect, outage alerts, STB/modem status, vnStat quota, speedtest, proxy controls, and optional remote shell.
- **Unified Auto-Watchdog:** Single smart card monitoring both **Tailscale** and **Remote Public** via cron (**1–60 minutes**), respects manual Stop, and shows **Last Check & Last Action**.
- **9-Language UI + Log Translator:** Full UI, Support/FAQ modals, placeholders, and log phrases translated into **English, Bahasa Indonesia, 中文, Deutsch, Français, Español, Italiano, Português, and Nederlands**.
- **1-Click Per-Arch Updater:** Checks `version.json` and installs the exact `v1.0.6+` `.ipk` matching your router's architecture.

### Guide: Which File Should I Pick? (Quick Check)
> **Beginners:** You **do NOT need to pick manually** — just copy-paste the **One-Line Auto-Detect Install** below and the router selects the exact file automatically!
>
> Common confusion explained simply:
> - **Modern Mini PC / N100 / J4125 / Proxmox VM (`x86_64` — 64-bit):** Pick **`x86_64`**. *(Almost all modern x86 OpenWrt PCs use 64-bit `x86_64`!)*
> - **Very Old 32-bit PC / Thin Client (`x86` 32-bit):** Pick **`i386_pentium4`**. *(Only for legacy 32-bit Intel/AMD PCs, NOT for N100/STB/Orange Pi.)*
> - **Orange Pi Zero H2+/H3 / RPi 2 (ARM 32-bit):** Pick **`arm_cortex-a7_neon-vfpv4`** *(ARM 32-bit, NOT x86)*.
> - **Orange Pi Zero 2 / 2W / 3 / STB HG680P / B860H (ARM 64-bit):** Pick **`aarch64_cortex-a53`** or **`aarch64_generic`**.
> - To double check manually on your router terminal, run: `opkg print-architecture` (and note: `.ipk` is for OpenWrt 21.02–24.10 using `opkg`; OpenWrt 25.12+ switched to `apk`).

### One-Line Auto-Detect Install (OpenWrt Terminal — All Devices)
Run this single command on **any** OpenWrt device (`x86_64` Mini PC, Orange Pi Zero, STB ARM64, Raspberry Pi, MIPS, etc.) — it automatically detects `opkg` architecture and installs the matching `v1.0.6` package:
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - .ipk requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```
*(Optional prerequisites if not pre-installed on your firmware: `opkg update && opkg install tailscale cloudflared ttyd`)*  
Open **Services → Remote Access** in LuCI after installation.

---

## Bahasa Indonesia

**Remote Access Pro `v1.0.6`** mengatasi masalah utama pengguna OpenWrt di balik CGNAT (Orbit, 4G/5G, Starlink, IndiHome/Biznet tanpa IP Public): **mengakses router dari luar rumah sama persis seperti akses dari WiFi lokal** lewat **2 pilihan mode** dalam satu layar LuCI:

| Mode | Biaya | Cara Kerja | Cocok Untuk |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **GRATIS Selamanya** | Jaringan VPN pribadi terenkripsi (install aplikasi Tailscale di HP/PC). Bisa akses LuCI, perangkat LAN, & Exit Node. | Remote pribadi harian **gratis tanpa biaya sewa** |
| 🌐 **Remote Public HTTPS & SSH** | **Trial 2 Hari GRATIS** *(paket sewa opsional di aplikasi)* | Link HTTPS khusus (`.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`, `.owrt.web.id`) — **bisa dibuka di browser tanpa aplikasi VPN**. | Akses cepat LuCI / OpenClash / YACD / `ttyd` / SSH dari mana saja |

### Perangkat yang Didukung (Multi-Arsitektur)
Kini tersedia build khusus untuk **semua tipe perangkat OpenWrt**:
- **x86_64 Mini PC / N100 / J4125 / VM** (`x86_64`) & Mini PC 32-bit (`i386_pentium4`)
- **Orange Pi Zero (`OPiZ` H2+/H3)**, OPi One/Lite/PC, NanoPi NEO (`arm_cortex-a7_neon-vfpv4`)
- **Orange Pi Zero 2 / Zero 2W / Zero 3**, RPi 3 (`aarch64_cortex-a53`)
- **STB ARM64 (`HG680P`, `B860H`, `AX810`), NanoPi R2S/R5S, MediaTek Filogic** (`aarch64_generic`)
- **Raspberry Pi 4/5, NanoPi R4S, Orange Pi 5** (`aarch64_cortex-a72`)
- **Router ARMv7** (`arm_cortex-a9_neon`, `arm_cortex-a15_neon-vfpv4`)
- **Router MIPS MT7621 / Xiaomi / Newifi** (`mipsel_24kc`) & **ath79 / TP-Link** (`mips_24kc`)
- **RISC-V 64-bit** (`riscv64_riscv64`)

### Panduan Pilih Tipe Device (Penting untuk Pemula!)
> **Kalau bingung, cukup pakai "Cara Install 1 Baris (Otomatis)" di bawah!** Script akan mendeteksi sendiri tipe router Anda — **tidak perlu menebak atau pilih file manual**.
>
> Biar tidak tertukar antara **x86, 32-bit, dan ARM**:
> - **Mini PC / Laptop / VM Modern (N100, J4125, J1900, Core i3/i5, Proxmox):** Ini pakai **64-bit (`x86_64`)** — **hampir semua Mini PC OpenWrt sekarang pakai `x86_64`**.
> - **PC / Thin Client Jadul (`x86` 32-bit):** Pilih **`i386_pentium4`** *(khusus prosesor PC Intel/AMD 32-bit lawas, BUKAN untuk N100, STB, atau Orange Pi)*.
> - **Orange Pi Zero Lama (OPiZ H2+/H3) / OPi One / RPi 2:** Ini pakai **ARM 32-bit (`arm_cortex-a7_neon-vfpv4`)**, **bukan** x86!
> - **Orange Pi Zero 2 / 2W / 3:** Pakai **ARM 64-bit (`aarch64_cortex-a53`)**.
> - **STB ARM64 (`HG680P`, `B860H`, `AX810`) / NanoPi R2S/R5S:** Pakai **ARM 64-bit (`aarch64_generic`)**.
> - **Cara cek pasti lewat terminal router:** ketik `opkg print-architecture` (nama arsitektur akan muncul di baris paling bawah).  
> - *Info versi OpenWrt:* File `.ipk` ini untuk OpenWrt **21.02 – 24.10 (`opkg`)**. OpenWrt **25.12+** sudah beralih ke package manager `apk` (`.apk`).

### Cara Install 1 Baris (Otomatis Deteksi Perangkat)
Cukup tempel 1 perintah ini di terminal/SSH router OpenWrt Anda (otomatis mendeteksi apakah router Anda `x86_64`, `OPiZ`, `ARM64`, `MIPS`, dll.):
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) terdeteksi - file .ipk khusus OpenWrt <= 24.10 (opkg)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Arsitektur belum didukung: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

### Tabel Download Manual per Tipe Device (`v1.0.6`)

| Tipe Device / Router | Arsitektur (`opkg`) | Perintah Install Manual |
|---|---|---|
| **Mini PC Modern 64-bit (N100 / J4125 / J1900 / VM)** | `x86_64` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_x86_64.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Orange Pi Zero Lama (OPiZ H2+/H3) / RPi 2 (ARM 32-bit)** | `arm_cortex-a7_neon-vfpv4` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Orange Pi Zero 2 / 2W / 3 / RPi 3 (ARM 64-bit)** | `aarch64_cortex-a53` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_aarch64_cortex-a53.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **STB ARM64 (HG680P, B860H, AX810) / NanoPi** | `aarch64_generic` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Raspberry Pi 4 / 5 / NanoPi R4S / OPi 5** | `aarch64_cortex-a72` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_aarch64_cortex-a72.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router ARMv7 (Linksys WRT / Armada)** | `arm_cortex-a9_neon` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_arm_cortex-a9_neon.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router IPQ806x (Netgear R7800 / EA8500)** | `arm_cortex-a15_neon-vfpv4` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_arm_cortex-a15_neon-vfpv4.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router MT7621 (Xiaomi / Newifi D2)** | `mipsel_24kc` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_mipsel_24kc.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Router ath79 / TP-Link Archer C7** | `mips_24kc` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_mips_24kc.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **PC / Thin Client Jadul (x86 32-bit)** | `i386_pentium4` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_i386_pentium4.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |
| **Board RISC-V 64-bit** | `riscv64_riscv64` | `wget -O /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6/luci-app-remote-pro_1.0.6_riscv64_riscv64.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk` |

> **Catatan:** Jika firmware OpenWrt Anda masih polos, pastikan paket pendukung sudah terpasang: `opkg update && opkg install tailscale cloudflared ttyd`. Setelah selesai, buka menu **Services → Remote Access** di LuCI.

---

## 中文
在 **OpenWrt 全架构 (`x86_64` Mini PC、Orange Pi Zero、ARM64、ARMv7、MIPS、RISC-V)** 中使用 **Tailscale VPN（永久免费）**、**Remote Public HTTPS / SSH（2 天免费试用）**、**Telegram 机器人助手** 与 **自动看门狗 (1–60 分钟)**：
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

## Deutsch
Verwalten Sie **Tailscale VPN (dauerhaft kostenlos)**, **Remote Public HTTPS & SSH (2 Tage gratis testen)** & **Telegram-Bot** auf **OpenWrt (`x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

## Français
Gérez **Tailscale VPN (gratuit à vie)**, **Remote Public HTTPS & SSH (essai gratuit 2 jours)** et **Bot Telegram** sur **OpenWrt (`x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)** :
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

## Español
Administra **Tailscale VPN (gratis para siempre)**, **Remote Public HTTPS y SSH (prueba gratis de 2 días)** y **Bot de Telegram** en **OpenWrt (`x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

## Italiano
Gestisci **Tailscale VPN (gratis per sempre)**, **Remote Public HTTPS & SSH (prova gratuita 2 giorni)** e **Bot Telegram** su **OpenWrt (`x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

## Português
Gerencie **Tailscale VPN (grátis para sempre)**, **Remote Public HTTPS & SSH (teste grátis de 2 dias)** e **Bot do Telegram** no **OpenWrt (`x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

## Nederlands
Beheer **Tailscale VPN (altijd gratis)**, **Remote Public HTTPS & SSH (2 dagen gratis proberen)** en **Telegram Bot** op **OpenWrt (`x86_64`, Orange Pi Zero, ARM64, ARMv7, MIPS, RISC-V)**:
```sh
(command -v opkg >/dev/null || { echo "OpenWrt 25+ (apk) detected - requires opkg (OpenWrt <= 24.10)"; false; }) && { ARCH=$(opkg print-architecture | awk '/^arch /{if($2!="all" && $2!="noarch") print $3, $2}' | sort -n | tail -n1 | awk '{print $2}'); BASE="https://github.com/lutfiwidianto/luci-app-remote-pro/releases/download/v1.0.6"; PKG=""; EXTRA=""; case "$ARCH" in aarch64_generic|aarch64_cortex-a53|aarch64_cortex-a72|x86_64|i386_pentium4|arm_cortex-a7_neon-vfpv4|arm_cortex-a9_neon|arm_cortex-a15_neon-vfpv4|mipsel_24kc|mips_24kc|riscv64_riscv64) PKG="luci-app-remote-pro_1.0.6_${ARCH}.ipk" ;; aarch64_*) PKG="luci-app-remote-pro_1.0.6_aarch64_generic.ipk"; EXTRA="--force-architecture" ;; arm_*) PKG="luci-app-remote-pro_1.0.6_arm_cortex-a7_neon-vfpv4.ipk"; EXTRA="--force-architecture" ;; mipsel_*) PKG="luci-app-remote-pro_1.0.6_mipsel_24kc.ipk"; EXTRA="--force-architecture" ;; mips_*) PKG="luci-app-remote-pro_1.0.6_mips_24kc.ipk"; EXTRA="--force-architecture" ;; *) echo "Unsupported arch: $ARCH" ;; esac; [ -n "$PKG" ] && (wget -O /tmp/remote-pro.ipk "$BASE/$PKG" || curl -fL -o /tmp/remote-pro.ipk "$BASE/$PKG") && opkg install --force-reinstall --force-overwrite $EXTRA /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk; }
```

---

## Changelog

### `v1.0.6`
- **Multi-Architecture Support (`11` Targets):** Added native builds & hardware ID detection (including DMI UUID / physical MAC fallback) for **`x86_64` Mini PC**, **Orange Pi Zero (`arm_cortex-a7_neon-vfpv4`, `aarch64_cortex-a53`)**, **ARM64 STB/RPi/NanoPi (`aarch64_generic`, `aarch64_cortex-a72`)**, **ARMv7 (`arm_cortex-a9_neon`, `arm_cortex-a15_neon-vfpv4`)**, **MIPS (`mipsel_24kc`, `mips_24kc`)**, **`i386_pentium4`**, and **`riscv64_riscv64`**, plus per-architecture `version.json` auto-update routing.
- **Telegram Bot Assistant (Embedded Go Engine):** 3-step self-service BotFather setup wizard, 1-click Chat ID auto-detection, internet drop/recovery alerts, STB/modem/vnStat/speedtest/proxy controls, and remote shell (`cmd`) toggle.
- **Remote SSH Tunnel & `ssh-guard`:** Admin-approved SSH tunneling (`ssh-<domain>`) with zero Cloudflare Worker quota, rate-limiting (`127.0.0.1:2222`), and isolated key-only Dropbear (`127.0.0.1:2223`).
- **4 Public Domain Options:** Added `*.owrt.web.id` alongside `*.wush.my.id`, `*.owrtku.my.id`, and `*.wrtku.my.id`.
- **Per-Service Clear Logs & Anti-Proxy SmartNet:** Added real ring-buffer cutoff markers for clearing **Tailscale** and **Remote Public** logs cleanly, plus Smart Auto / Force Direct WAN / Local Proxy selector.
- **Hardened Auth, Read-Only Demo, & 9-Language Modals:** Added `ttyd-guard` (`ra_ttyd_sid` `SameSite=Strict`, CSWSH `403`), `/etc/config/rpcd` `Write='*'` admin detection, `15s` retryable license checks, `Cache-Control: no-store`, and full 9-language Support/FAQ modals.

### `v1.0.5`
- **Unified Auto-Watchdog:** Single card monitoring both **Tailscale** & **Remote Public** (`Tailscale & Remote Public` / `Tailscale` / `Remote Public` / `Standby`), customizable **1–60 minute** cron interval modal, and automatic UCI `enabled` sync on manual Stop.
- **9-Language UI + Log Translator:** Full multi-language support (**ID, EN, 中文, DE, FR, ES, IT, PT, NL**) across all tabs, modals, placeholders, and common daemon log/date phrases.
- **In-App Billing, Extend & Multi-Domain:** Added **Extend / Upgrade Plan**, **Add Extra Domain (Multi-Domain)**, and **Change Domain** cards directly inside LuCI.
- **Crisp SVG Flags & Mobile Responsive Polish:** Inline SVG flags across all pickers, cards, and **Support [Donate]** modal; fixed mobile header shortcut bar wrapping.
- **Performance & Offline License Grace:** Added 12h/7d local ECDSA license caching, 3s auth timeout, and resilient fetch error recovery.
