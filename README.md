# Mihomo (formerly Clash.Meta)

Mihomo is an open-source, high-performance, rule-based network proxy engine and core written in Go. Maintained by the **MetaCubeX** organization, it serves as the direct successor and rebranded continuation of **Clash.Meta** following the discontinuation of the upstream Clash project.

---

## 📌 Overview

Mihomo operates as an underlying routing and proxy daemon rather than a standalone GUI application. It processes network traffic, applies intelligent split-tunneling policies, and forwards packets over an extensive range of encrypted protocols.

---

## 🚀 Key Features

### 1. Intelligent Rule-Based Routing
* Fine-grained routing decisions based on:
  * Domain keywords, suffixes, and full domain matches.
  * IP-CIDR rules and GeoIP / GeoSite rule sets.
  * Process name and process path detection.
  * Source/destination port matching.
* Custom proxy groups (Fallback, Load-Balance, URL-Test, and Selector).

### 2. Comprehensive Protocol Support
Mihomo supports modern, high-performance, and anti-censorship protocols:
* **VLESS** (with XTLS and REALITY support)
* **Hysteria & Hysteria 2**
* **TUIC**
* **WireGuard** / AmneziaWG
* **Trojan**
* **Shadowsocks & Shadowsocks 2022**
* **VMess**
* **SOCKS5 & HTTP(S)**

### 3. Built-In DNS Engine
* Built-in mitigation against DNS poisoning, tampering, and leaks.
* Supported encrypted upstream DNS:
  * **DoH** (DNS-over-HTTPS)
  * **DoT** (DNS-over-TLS)
  * **DoQ** (DNS-over-QUIC)
* Built-in **Fake-IP** mapping and DNS mapping caches.

### 4. TUN Mode & Transparent Proxying
* Virtual network interface (**TUN mode**) to capture system-wide traffic transparently without per-application configuration.
* Netfilter redirect and TPROXY support on Linux/routers.

### 5. Management & Web Dashboard
* Exposes standard Clash-compatible REST APIs.
* Compatible with web dashboards such as:
  * **MetaCubeXD**
  * **Yacd-meta**
  * **Razord**
* Enables real-time connection inspection, proxy switching, and speed/latency tests.

---

## 🖥️ Ecosystem & Supported Front-End Clients

Because Mihomo is a core engine, end-users typically pair it with user-friendly graphical clients:

* **Desktop (Windows / macOS / Linux):**
  * [Mihomo Party](https://github.com/mihomo-party-org/mihomo-party)
  * [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)
  * [FlClash](https://github.com/chen08209/FlClash)
  * [Clash Nyanpasu](https://github.com/keiko233/clash-nyanpasu)
* **Android:**
  * FlClash
  * Clash Meta for Android (CMFA)
* **Routers / Embedded:**
  * OpenWrt (via OpenClash or Mihomo packages)

---

## Install (Linux)

Here is a step-by-step guide to installing mihomo (Clash Meta) on Linux and running it as a system service (recommended because TUN mode requires network administrative privileges).

- Step 1: Download and Install the Binary

First, download the latest Linux release from the official GitHub repository (assuming a standard 64-bit AMD/Intel processor)

```bash
# Download the binary (check GitHub releases for the latest version number)
cd /tmp
wget https://github.com/MetaCubeX/mihomo/releases/download/v1.19.2/mihomo-linux-amd64-v1.19.2.gz

# Extract the archive
gunzip mihomo-linux-amd64-v1.19.2.gz

# Move it to a system-wide binary directory and rename it to 'mihomo'
sudo mv mihomo-linux-amd64-* /usr/local/bin/mihomo

# Make it executable
sudo chmod +x /usr/local/bin/mihomo
```

- Step 2: Create the Configuration Directory

Mihomo looks for its configuration file (config.yaml) and geolocation databases (Country.mmdb, etc.) in a working directory. Create a dedicated folder for it

```bash
sudo mkdir -p /etc/mihomo
```

Place your **config.yaml** file inside this directory (*/etc/mihomo/config.yaml*).

- Step 3: Create a Systemd Service

Because TUN mode requires root or network administrative capabilities, setting it up as a Systemd service is the cleanest way to run it in the background and on system startup.
Create the service file:

```bash
sudo nano /etc/systemd/system/mihomo.service
```

Paste the following configuration into the file:

```ini
[Unit]
Description=Mihomo Daemon, Another Clash Kernel.
After=network.target

[Service]
Type=simple
User=root
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_BIND_SERVICE
ExecStart=/usr/local/bin/mihomo -d /etc/mihomo
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

(Save and exit: press `Ctrl+O`, then Enter, then `Ctrl+X`)

- Step 4: Enable and Start the Service

Reload Systemd to recognize the new service, enable it to start on boot, and run it right now:

```bash
# Reload systemd manager configuration
sudo systemctl daemon-reload

# Enable mihomo to start automatically at boot
sudo systemctl enable mihomo

# Start mihomo right now
sudo systemctl start mihomo

# Check its running status
sudo systemctl status mihomo
```

If everything is configured correctly, mihomo will start up using your config.yaml, create the TUN interface, and route traffic according to your rules.

---

## 📄 License & Attribution

Mihomo is licensed under open-source terms. For upstream source code and release builds, visit the official repository:
👉 [MetaCubeX/mihomo on GitHub](https://github.com/metacubex/mihomo)
