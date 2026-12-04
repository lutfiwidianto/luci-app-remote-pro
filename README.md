# Remote Access Pro `v1.0.5` for OpenWrt (`aarch64_generic`)

🌐 **Select Language:**
[English](#english) · [Bahasa Indonesia](#bahasa-indonesia) · [中文](#%E4%B8%AD%E6%96%87) · [Deutsch](#deutsch) · [Français](#fran%C3%A7ais) · [Español](#espa%C3%B1ol) · [Italiano](#italiano) · [Português](#portugu%C3%AAs) · [Nederlands](#nederlands)

☕ **[Support / Donate (Ko-fi)](https://ko-fi.com/lutfiwidianto)** · 💬 **[Telegram Admin (@widianto_lutfi)](https://t.me/widianto_lutfi)** · 📢 **[Community (@openwrt_apps)](https://t.me/openwrt_apps)**

---

## English

**Remote Access Pro** is a LuCI WebUI package for **OpenWrt (`aarch64_generic` / ARM64)** to manage **Tailscale VPN** and **Remote Public HTTPS** from one clean screen — designed for routers behind CGNAT or without a public IP.

### Key Features
- **Tailscale Management:** Start/Stop/Restart/Logout/Update, view Tailscale IP & latest version check, configure UDP port, firewall mode (`nftables` / `iptables`), custom hostname, Exit Node, Expose LAN Subnets, Accept Routes/DNS, Headscale/Auth Key, and live logs.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`):** Access LuCI & Web Terminal (`ttyd`) over HTTPS from any network without port forwarding.
  - **2-Day Free Trial** (1x per hardware device, instant auto-approval).
  - **Extend / Upgrade Plan** & **Add Extra Domain (Multi-Domain)** directly from the dashboard.
  - **Change Domain Request** with instant availability check and 1-click Telegram admin routing.
- **Unified Auto-Watchdog:** Single smart card monitoring both **Tailscale** and **Remote Public** via cron (configurable **1–60 minutes**), respects manual Stop, and displays **Last Check & Last Action**.
- **9-Language UI + Log Translator:** Full UI, modals, placeholders, and common daemon log phrases translated into **English, Bahasa Indonesia, 中文, Deutsch, Français, Español, Italiano, Português, and Nederlands**.
- **1-Click GitHub Updater:** Check and install updates straight from the WebUI.

### One-Line Terminal Install (OpenWrt)
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```
Open **Services → Remote Access** in LuCI after installation.

### Global Pricing & Fee Transparency
| Service | Global Price | Payment Methods |
|---|---|---|
| **1 Month Rental** | `$3 USD` | PayPal (`lutfiwidianto@gmail.com`) · Binance Pay (`UID: 443571638`, **0% fee**) |
| **3 Months Rental** | `$8 USD` | Ko-fi (`min $5`, Visa/MC/Apple Pay) · PayPal · Binance Pay · USD/EUR Bank |
| **1 Year Rental** | `$25 USD` | Ko-fi · PayPal · Binance Pay · USD/EUR Bank |
| **Change Domain** | `$2 USD` | PayPal · Binance Pay (**0% fee**) |
| **Extra Domain (Multi-Domain)** | `$3 USD` | PayPal · Binance Pay (**0% fee**) |

> *Why is Global pricing higher than Indonesia QRIS? International transactions incur cross-border gateway fees (PayPal/Ko-fi ~5% + $0.30, Bank ACH/SEPA min $2) and currency conversion spreads. Use **Binance Pay** for 0% gateway fees.*

---

## Bahasa Indonesia

**Remote Access Pro** adalah paket LuCI untuk **OpenWrt (`aarch64_generic` / ARM64)** guna mengelola **Tailscale VPN** dan **Remote Public HTTPS** dalam satu halaman — cocok untuk router/STB di balik CGNAT atau tanpa IP Public.

### Fitur Utama
- **Manajemen Tailscale Lengkap:** Start/Stop/Restart/Logout/Update, cek IP & versi terbaru, atur Port UDP, Firewall (`nftables` / `iptables`), Hostname, Exit Node, Expose Subnet LAN, Accept Routes/DNS, Headscale/Auth Key, dan log live.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`):** Akses LuCI & Terminal (`ttyd`) lewat HTTPS dari HP/jaringan luar tanpa port forwarding.
  - **Trial 2 Hari Gratis** (1x per perangkat, langsung aktif otomatis).
  - **Perpanjang / Upgrade Paket** & **Tambah Extra Domain (Multi-Domain)** langsung dari dashboard.
  - **Request Ganti Domain** (`Rp 3.000`) dengan cek ketersediaan & link langsung ke bot Admin.
- **Auto-Watchdog Terpadu:** 1 card khusus memantau **Tailscale** & **Remote Public** via cron (**1–60 menit**), menghormati perintah Stop manual, lengkap dengan **Cek Terakhir & Aksi Terakhir**.
- **9 Bahasa + Penerjemah Log:** Mendukung **ID, EN, 中文, DE, FR, ES, IT, PT, NL** termasuk terjemahan tanggal & frasa log umum.

### Cara Install 1 Baris di Terminal OpenWrt
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```
Buka **Services → Remote Access** di LuCI setelah instalasi.

### Tarif Lokal Indonesia (QRIS / Mandiri / SeaBank)
- **Sewa Remote Public:** `Rp 5.000` (1 Bulan) · `Rp 9.000` (2 Bulan) · `Rp 12.000` (3 Bulan)
- **Ganti Domain:** `Rp 3.000` · **Tambah Extra Domain:** `Rp 5.000`

---

## 中文
在 **OpenWrt (`aarch64_generic`)** 的单个页面中管理 **Tailscale VPN** 与 **Remote Public HTTPS**（支持 **2 天免费试用**、1–60 分钟自动看门狗、续费/更换域名/多域名、以及完整中文界面与日志翻译）。
- **一键安装:**
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```
- **国际套餐:** 1 个月 `$3` · 3 个月 `$8` · 1 年 `$25` · 更换域名 `$2` · 额外域名 `$3`（支持 PayPal、Binance Pay `UID: 443571638` **0% 手续费**、Ko-fi 最低 `$5`）。

---

## Deutsch
Verwalten Sie **Tailscale VPN** & **Remote Public HTTPS** auf **OpenWrt (`aarch64_generic`)** (inkl. 2 Tage Gratis-Test, Auto-Watchdog 1–60 Min, Verlängerung/Domain-Änderung/Multi-Domain & kompletter deutscher UI).
- **Installation:** `wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk`
- **Globale Preise:** 1 Monat `$3` · 3 Monate `$8` · 1 Jahr `$25` · Domain ändern `$2` · Extra-Domain `$3` (PayPal, Binance Pay `UID: 443571638` **0% Gebühr**, Ko-fi ab `$5`).

---

## Français
Gérez **Tailscale VPN** et **Remote Public HTTPS** sur **OpenWrt (`aarch64_generic`)** (essai gratuit 2 jours, Auto-Watchdog 1–60 min, renouvellement/changement de domaine/multi-domaine et interface complète en français).
- **Installation :** `wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk`
- **Tarifs globaux :** 1 mois `$3` · 3 mois `$8` · 1 an `$25` · Changer de domaine `$2` · Domaine extra `$3` (PayPal, Binance Pay `UID: 443571638` **0 % frais**, Ko-fi min. `$5`).

---

## Español
Administra **Tailscale VPN** y **Remote Public HTTPS** en **OpenWrt (`aarch64_generic`)** (prueba gratis de 2 días, Auto-Watchdog 1–60 min, renovación/cambio de dominio/multi-dominio e interfaz completa en español).
- **Instalación:** `wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk`
- **Tarifas globales:** 1 mes `$3` · 3 meses `$8` · 1 año `$25` · Cambio de dominio `$2` · Dominio extra `$3` (PayPal, Binance Pay `UID: 443571638` **0% comisión**, Ko-fi mín. `$5`).

---

## Italiano
Gestisci **Tailscale VPN** e **Remote Public HTTPS** su **OpenWrt (`aarch64_generic`)** (prova gratuita 2 giorni, Auto-Watchdog 1–60 min, rinnovo/cambio dominio/multi-dominio e interfaccia completa in italiano).
- **Installazione:** `wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk`
- **Prezzi globali:** 1 mese `$3` · 3 mesi `$8` · 1 anno `$25` · Cambio dominio `$2` · Dominio extra `$3` (PayPal, Binance Pay `UID: 443571638` **0% commissioni**, Ko-fi min. `$5`).

---

## Português
Gerencie **Tailscale VPN** e **Remote Public HTTPS** no **OpenWrt (`aarch64_generic`)** (teste grátis de 2 dias, Auto-Watchdog 1–60 min, renovação/troca de domínio/multi-domínio e interface completa em português).
- **Instalação:** `wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk`
- **Preços globais:** 1 mês `$3` · 3 meses `$8` · 1 ano `$25` · Troca de domínio `$2` · Domínio extra `$3` (PayPal, Binance Pay `UID: 443571638` **0% taxa**, Ko-fi mín. `$5`).

---

## Nederlands
Beheer **Tailscale VPN** en **Remote Public HTTPS** op **OpenWrt (`aarch64_generic`)** (2 dagen gratis proberen, Auto-Watchdog 1–60 min, verlengen/domein wijzigen/multi-domein en volledige Nederlandse interface).
- **Installatie:** `wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk`
- **Globale tarieven:** 1 maand `$3` · 3 maanden `$8` · 1 jaar `$25` · Domein wijzigen `$2` · Extra domein `$3` (PayPal, Binance Pay `UID: 443571638` **0% kosten**, Ko-fi min. `$5`).

---

## Changelog

### `v1.0.5`
- **Unified Auto-Watchdog:** Single card monitoring both **Tailscale** & **Remote Public** (`Tailscale & Remote Public` / `Tailscale` / `Remote Public` / `Standby`), customizable **1–60 minute** cron interval modal, and automatic UCI `enabled` sync on manual Stop.
- **9-Language UI + Log Translator:** Full multi-language support (**ID, EN, 中文, DE, FR, ES, IT, PT, NL**) across all tabs, modals, placeholders, and common daemon log/date phrases.
- **Global Rental & Multi-Domain Management:** Added **Extend / Upgrade Plan**, **Add Extra Domain (Multi-Domain)**, and **Change Domain** cards with interactive global payment methods (**PayPal, Binance Pay 0% fee, Ko-fi min $5, USD ACH, EUR SEPA**), plus transparent fee explanation.
- **Crisp SVG Flags & Mobile Responsive Polish:** Replaced country emojis with inline SVG flags across all pickers, cards, and **Support [Donate]** modal; fixed mobile header shortcut bar wrapping.
- **Performance & Offline License Grace:** Added 12h/7d local ECDSA license caching, 3s auth timeout, and resilient fetch error recovery.

