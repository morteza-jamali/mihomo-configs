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

## 📄 License & Attribution

Mihomo is licensed under open-source terms. For upstream source code and release builds, visit the official repository:
👉 [MetaCubeX/mihomo on GitHub](https://github.com/metacubex/mihomo)
