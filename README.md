# Remote Access Pro `v1.0.5` for OpenWrt (`aarch64_generic`)

> **Access your OpenWrt / STB router from anywhere — even behind CGNAT / Orbit / 4G / Starlink with no Public IP!**
> - 🛡️ **Tailscale VPN — 100% FREE Forever:** Encrypted private remote access to LuCI, SSH, LAN devices & Exit Node.
> - 🌐 **Remote Public HTTPS — 2-Day FREE Trial:** Open your router from any browser (`https://yourname.wush.my.id`) **without installing any VPN app**.

🌐 **Select Language:**
[English](#english) · [Bahasa Indonesia](#bahasa-indonesia) · [中文](#%E4%B8%AD%E6%96%87) · [Deutsch](#deutsch) · [Français](#fran%C3%A7ais) · [Español](#espa%C3%B1ol) · [Italiano](#italiano) · [Português](#portugu%C3%AAs) · [Nederlands](#nederlands)

☕ **[Support [Donate] (Ko-fi)](https://ko-fi.com/lutfiwidianto)** · 💬 **[Telegram Admin (@widianto_lutfi)](https://t.me/widianto_lutfi)** · 📢 **[Community (@openwrt_apps)](https://t.me/openwrt_apps)**

---

## English

**Remote Access Pro** solves the #1 problem for OpenWrt users behind CGNAT: **how to remotely manage your router from outside your home network** — with **two flexible modes** in one clean LuCI screen:

| Mode | Cost | How It Works | Best For |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **FREE Forever** | Private encrypted mesh VPN (install Tailscale app on phone/PC). Full access to LuCI, LAN subnets, & Exit Node. | Personal / daily free remote access with zero subscription |
| 🌐 **Remote Public HTTPS** | **2-Day FREE Trial** *(optional paid plans inside app)* | Instant custom HTTPS URL (`https://yourname.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`) — **no VPN app needed**. | Opening LuCI / `ttyd` Terminal from any browser anywhere |

### Key Features
- **Tailscale Management:** Start/Stop/Restart/Logout/Update, view Tailscale IP & latest version check, configure UDP port, firewall mode (`nftables` / `iptables`), custom hostname, Exit Node, Expose LAN Subnets, Accept Routes/DNS, Headscale/Auth Key, and live logs.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`):** Instant **2-Day Free Trial** (1x per device), plus **Extend / Upgrade Plan**, **Add Extra Domain (Multi-Domain)**, and **Change Domain** straight from the dashboard.
- **Unified Auto-Watchdog:** Single smart card monitoring both **Tailscale** and **Remote Public** via cron (configurable **1–60 minutes**), respects manual Stop, and displays **Last Check & Last Action**.
- **9-Language UI + Log Translator:** Full UI, modals, placeholders, and common daemon log phrases translated into **English, Bahasa Indonesia, 中文, Deutsch, Français, Español, Italiano, Português, and Nederlands**.
- **1-Click GitHub Updater:** Check and install updates straight from the WebUI.

### One-Line Terminal Install (OpenWrt)
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```
Open **Services → Remote Access** in LuCI after installation.

---

## Bahasa Indonesia

**Remote Access Pro** hadir untuk mengatasi masalah utama pengguna OpenWrt / STB di balik CGNAT (Orbit, 4G/5G, IndiHome/Biznet tanpa IP Public): **mengakses router dari luar rumah dengan mudah** lewat **2 pilihan mode** dalam satu layar LuCI:

| Mode | Biaya | Cara Kerja | Cocok Untuk |
|---|---|---|---|
| 🛡️ **Tailscale VPN** | **GRATIS Selamanya** | Jaringan VPN pribadi terenkripsi (cukup install aplikasi Tailscale di HP/PC). Bisa akses LuCI, perangkat LAN, & Exit Node. | Remote pribadi harian **gratis tanpa biaya sewa** |
| 🌐 **Remote Public HTTPS** | **Trial 2 Hari GRATIS** *(paket sewa tersedia di dalam aplikasi)* | Dapat link HTTPS khusus (`https://namamu.wush.my.id`, `.owrtku.my.id`, `.wrtku.my.id`) — **bisa dibuka di browser tanpa aplikasi VPN**. | Akses cepat dari HP/browser mana pun atau dibagikan ke teknisi/klien |

### Fitur Utama
- **Manajemen Tailscale Lengkap:** Start/Stop/Restart/Logout/Update, cek IP & versi terbaru, atur Port UDP, Firewall (`nftables` / `iptables`), Hostname, Exit Node, Expose Subnet LAN, Accept Routes/DNS, Headscale/Auth Key, dan log live.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`):** Tersedia **Trial 2 Hari Gratis** (1x per perangkat), **Perpanjang / Upgrade Paket**, **Tambah Extra Domain (Multi-Domain)**, dan **Request Ganti Domain** langsung dari dashboard.
- **Auto-Watchdog Terpadu:** 1 card khusus memantau **Tailscale** & **Remote Public** via cron (**1–60 menit**), menghormati perintah Stop manual, lengkap dengan **Cek Terakhir & Aksi Terakhir**.
- **9 Bahasa + Penerjemah Log:** Mendukung **ID, EN, 中文, DE, FR, ES, IT, PT, NL** termasuk terjemahan tanggal & frasa log umum.

### Cara Install 1 Baris di Terminal OpenWrt
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```
Buka **Services → Remote Access** di LuCI setelah instalasi.

---

## 中文
在 **OpenWrt (`aarch64_generic`)** 中免费使用 **Tailscale VPN（永久免费）** 与 **Remote Public HTTPS（提供 2 天免费试用）**，支持 1–60 分钟自动看门狗、续费/更换域名/多域名，以及完整中文界面与日志翻译。
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

## Deutsch
Verwalten Sie **Tailscale VPN (dauerhaft kostenlos)** & **Remote Public HTTPS (2 Tage gratis testen)** auf **OpenWrt (`aarch64_generic`)** — inkl. Auto-Watchdog (1–60 Min) & deutscher Benutzeroberfläche.
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

## Français
Gérez **Tailscale VPN (gratuit à vie)** et **Remote Public HTTPS (essai gratuit 2 jours)** sur **OpenWrt (`aarch64_generic`)** — avec Auto-Watchdog (1–60 min) et interface complète en français.
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

## Español
Administra **Tailscale VPN (gratis para siempre)** y **Remote Public HTTPS (prueba gratis de 2 días)** en **OpenWrt (`aarch64_generic`)** — con Auto-Watchdog (1–60 min) e interfaz en español.
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

## Italiano
Gestisci **Tailscale VPN (gratis per sempre)** e **Remote Public HTTPS (prova gratuita 2 giorni)** su **OpenWrt (`aarch64_generic`)** — con Auto-Watchdog (1–60 min) e interfaccia in italiano.
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

## Português
Gerencie **Tailscale VPN (grátis para sempre)** e **Remote Public HTTPS (teste grátis de 2 dias)** no **OpenWrt (`aarch64_generic`)** — com Auto-Watchdog (1–60 min) e interface em português.
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

## Nederlands
Beheer **Tailscale VPN (altijd gratis)** en **Remote Public HTTPS (2 dagen gratis proberen)** op **OpenWrt (`aarch64_generic`)** — met Auto-Watchdog (1–60 min) en Nederlandse interface.
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

---

## Changelog

### `v1.0.5`
- **Unified Auto-Watchdog:** Single card monitoring both **Tailscale** & **Remote Public** (`Tailscale & Remote Public` / `Tailscale` / `Remote Public` / `Standby`), customizable **1–60 minute** cron interval modal, and automatic UCI `enabled` sync on manual Stop.
- **9-Language UI + Log Translator:** Full multi-language support (**ID, EN, 中文, DE, FR, ES, IT, PT, NL**) across all tabs, modals, placeholders, and common daemon log/date phrases.
- **In-App Billing, Extend & Multi-Domain:** Added **Extend / Upgrade Plan**, **Add Extra Domain (Multi-Domain)**, and **Change Domain** cards directly inside LuCI.
- **Crisp SVG Flags & Mobile Responsive Polish:** Inline SVG flags across all pickers, cards, and **Support [Donate]** modal; fixed mobile header shortcut bar wrapping.
- **Performance & Offline License Grace:** Added 12h/7d local ECDSA license caching, 3s auth timeout, and resilient fetch error recovery.
