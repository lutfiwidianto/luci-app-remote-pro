# Remote Access untuk OpenWrt (`aarch64_generic`)

Paket LuCI untuk mengelola **Tailscale VPN** dan **Remote Public (`*.wush.my.id`)** (akses LuCI & Terminal Web via HTTPS tanpa port forwarding / aman di balik CGNAT).

## Cara Install Langsung dari Terminal OpenWrt (1 Baris)

```sh
wget -qO /tmp/remote-pro.ipk "https://github.com/lutfiwidianto/luci-app-remote-pro/raw/main/luci-app-remote-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/remote-pro.ipk && rm -f /tmp/remote-pro.ipk
```

Setelah terpasang, buka menu **Services → Remote Access** di LuCI.
