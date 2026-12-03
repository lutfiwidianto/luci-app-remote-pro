# Remote Access Pro for OpenWrt (`aarch64_generic`)

🌐 **Language / Bahasa:** [English](#english) | [Bahasa Indonesia](#bahasa-indonesia) · ☕ **[Support / Tip on Ko-fi](https://ko-fi.com/lutfiwidianto)**

---

## English

A clean LuCI WebUI package for **OpenWrt (`aarch64_generic` / ARM64)** to manage **Tailscale VPN** and **Remote Public HTTPS access** from a single screen — built for routers behind CGNAT or without a public IP.

### Key Features
- **Tailscale Management:** Start/Stop/Restart/Logout/Update, view Tailscale IP & version (with latest version indicator), configure UDP port, firewall mode (`nftables`), custom hostname, Exit Node, Expose LAN Subnets, Accept Routes/DNS, Headscale/Auth Key, and live logs.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`):** Access LuCI & Web Terminal (`ttyd`) over HTTPS from any browser without port forwarding (2-day free trial included).
- **Multi-Layer Auto-Watchdog:** Monitors both **Tailscale** (`tailscaled` process, `tailscale status --json` state/IP, and `tailscale0` interface) and **Remote Public** every 5 minutes via cron, with a **Last Check & Last Action** status line in the UI.
- **Multi-Language UI (`ID / EN / 中文 / DE / FR / ES`):** Automatically detects browser language with a flag dropdown in the footer.
- **1-Click UI Updater:** Check and install new GitHub releases straight from the UI.

### One-Line Terminal Install (OpenWrt)
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

After installation, open **Services → Remote Access** in LuCI.
- Community & updates: https://t.me/openwrt_apps
- Support / Tip (Card / PayPal): https://ko-fi.com/lutfiwidianto

---

## Bahasa Indonesia

Paket LuCI untuk **OpenWrt (`aarch64_generic` / ARM64)** guna mengelola **Tailscale VPN** dan **Remote Public HTTPS** dalam satu halaman — cocok untuk router di balik CGNAT atau tanpa IP Public.

### Fitur Utama
- **Manajemen Tailscale Lengkap:** Start/Stop/Restart/Logout/Update, lihat IP Tailscale & versi (lengkap dengan info versi terbaru), atur Port UDP, mode firewall (`nftables`), hostname kustom, Exit Node, Expose Subnet LAN, Accept Routes/DNS, Headscale/Auth Key, serta log live.
- **Remote Public (`*.wush.my.id`, `*.owrtku.my.id`, `*.wrtku.my.id`):** Akses LuCI & Terminal Web (`ttyd`) lewat HTTPS dari browser mana saja tanpa port forwarding (tersedia Trial 2 Hari Gratis).
- **Auto-Watchdog Berlapis:** Memantau **Tailscale** (proses `tailscaled`, status/IP `tailscale status --json`, & interface `tailscale0`) dan **Remote Public** setiap 5 menit via cron, lengkap dengan baris status **Cek Terakhir & Aksi Terakhir** di UI.
- **Multi-Bahasa (`ID / EN / 中文 / DE / FR / ES`):** Deteksi bahasa browser otomatis + pilihan bendera di footer.
- **Update 1-Klik dari UI:** Cek dan pasang pembaruan terbaru dari GitHub langsung lewat WebUI.

### Cara Install 1 Baris di Terminal OpenWrt
```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

Setelah terpasang, buka menu **Services → Remote Access** di LuCI.
- Grup komunitas & update: https://t.me/openwrt_apps
- Dukung / Traktir Kopi: https://ko-fi.com/lutfiwidianto
