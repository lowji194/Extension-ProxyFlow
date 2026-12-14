<div align="center">
  <img src="icons/logo.svg" width="84" height="84" alt="ProxyFlow logo">
  <h1>ProxyFlow</h1>
  <p><strong>Fast, privacy-first Chromium proxy switcher with Auto Switch rules, PAC routing, encrypted local vault, and network diagnostics.</strong></p>
  <p>
    Manifest V3 &bull; Browser-Level Routing &bull; Light-Mode UI &bull; AES-256-GCM Local Vault
  </p>
</div>

---

![ProxyFlow Community overview](docs/screenshots/proxyflow-cover-4x3.png)

## Overview

**ProxyFlow** is a Chromium extension (Google Chrome, Microsoft Edge, Brave) designed strictly for browser-level proxy management without interfering with OS/Windows-wide VPN or system proxy settings. Switch effortlessly between **Direct (Off)**, a selected **Proxy Server**, or **Auto Switch** routing rules per website.

## Interface preview

![ProxyFlow popup with demo profiles](docs/screenshots/proxyflow-ui-demo.png)

![ProxyFlow options with sample HTTP, HTTPS, and SOCKS5 profiles](docs/screenshots/proxyflow-proxies.png)

![Auto Switch rules with sample domains and selected proxy profiles](docs/screenshots/proxyflow-rules.png)

The preview is captured from the real extension interface using clearly fictional demo profiles, reserved `.invalid` hostnames and the documentation-only TEST-NET address `203.0.113.42`. It does not expose a working proxy or a real public IP.

## Key Features

- **3-State Visual Toolbar Indicator**:
  - 🔴 **Red ring** — `Direct (Off)`: browser traffic connects directly without a proxy.
  - 🟢 **Green ring** — `Proxy Active`: browser traffic routes through the selected proxy profile.
  - 🟣 **Purple ring** — `Auto Switch`: rule-based routing per site/URL (displays a **green center dot** when the active tab routes through a proxy).
- **Smart Auto Switch & PAC Compiler**:
  - Supports `hostWildcard`, `hostRegex`, `urlWildcard`, `urlRegex`, `cidr`, and `keyword` condition matching.
  - Preconfigured with 6 standard local/LAN bypass rules (`<local>`, `localhost`, `127.0.0.1`, `10.0.0.0/8`, `192.168.0.0/16`, `172.16.0.0/12`).
  - Supports **Temp Rules** per domain directly from the popup, attached AutoProxy / Switchy **Rule Lists**, and custom PAC profiles.
- **Multi-Protocol & Flexible Import**:
  - Supports `HTTP`, `HTTPS`, `SOCKS4`, and `SOCKS5` proxies (authenticated HTTP/HTTPS handled automatically via `webRequestAuthProvider`).
  - Quick add and bulk import parser accepting `ip:port:user:pass`, `user:pass@ip:port`, and URI formats (`http://`, `https://`, `socks4://`, `socks5://`).
- **Standard HTTPS IP & Live Probes**:
  - Verifies active proxy status, public IP, and latency against standard HTTPS trace/IP endpoints: Cloudflare Trace (`cloudflare.com/cdn-cgi/trace`, `1.1.1.1/cdn-cgi/trace`), `icanhazip.com`, and `ipify.org`.
  - Built-in **Network Monitor** (`monitor.html`) captures failed requests and lets you create bypass/proxy rules in one click.
- **Privacy-First Encrypted Storage**:
  - Extension profiles and credentials are encrypted locally inside `chrome.storage.local` (`pmStateVault`) using **AES-256-GCM** (`Web Crypto API`).
  - Export/restore **passphrase-protected backups** encrypted with **PBKDF2-SHA256** (150,000 iterations) + **AES-256-GCM**, or export a standalone `proxyflow.pac` file.
  - Zero telemetry, zero external analytics, and zero third-party CDNs.

## Installation (Developer Mode)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/lowji194/Extension-ProxyFlow.git
   ```
2. Open `chrome://extensions` (or `edge://extensions`) in your Chromium browser.
3. Enable **Developer mode** (top-right toggle).
4. Click **Load unpacked** and select the cloned `Extension-ProxyFlow` folder.

## Choose the appropriate routing mode

| Mode | Intended behavior |
| --- | --- |
| Direct | Normal browser connection without a ProxyFlow-selected proxy |
| Proxy Active | Route browser traffic through the selected profile |
| Auto Switch | Apply the configured routing rules for matching destinations |

Routing is browser-scoped. Other applications and operating-system traffic are outside the extension's scope. The extension's connectivity probes contact the documented external diagnostics endpoints; these requests are not telemetry but do disclose network information to those providers.

## Troubleshooting

- Check that the extension is enabled and that browser policies permit proxy changes.
- Verify the selected profile and test connectivity using the built-in diagnostics.
- If another proxy extension controls the browser, disable the conflict before testing.
- Review routing rules if a site behaves unexpectedly. Use the direct mode to isolate proxy-related errors.
- Never include proxy credentials, private URLs or unredacted network logs in issue reports.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `Alt+Shift+O` | Open the ProxyFlow popup |
| `Alt+Shift+P` | Cycle through Quick Switch profiles |

*(You can customize shortcuts anytime at `chrome://extensions/shortcuts`.)*

## Project Structure

```text
├── manifest.json             # MV3 manifest, permissions, shortcuts, and icon declarations
├── background.js             # Service worker: proxy state controller, PAC applicator, auth & probes
├── popup.html / popup.js     # Compact Light-Mode popup UI (mode switching, IP check, quick add/edit)
├── options.html / options.js # Full Options Console (proxies, Auto Switch studio, backup/export, settings)
├── monitor.html / monitor.js # Live Network Request Monitor for failed domains and quick rules
├── icons/                    # Brand vector SVG and Chrome Web Store PNG icons (16, 32, 48, 128)
├── shared/                   # ES modules: models, AES-256-GCM storage, rule/PAC compiler, IP probes, UI helpers
└── styles/                   # Light-Mode semantic tokens and component stylesheets
```

## Permissions Explained

| Permission | Purpose |
| --- | --- |
| `proxy` | Apply browser proxy configuration (`direct`, `fixed_servers`, or `pac_script`) |
| `storage` / `unlimitedStorage` | Persist encrypted proxy profiles, rules, and settings locally |
| `webRequest` / `webRequestAuthProvider` | Supply HTTP/HTTPS proxy credentials and observe failed network requests for Monitor |
| `tabs` | Match the active tab URL to update toolbar status and trigger optional refresh on switch |
| `alarms` | Run optional periodic batch checks and PAC/rule list refreshes reliably in MV3 |
| `contextMenus` | Provide quick route inspection entries from page/link context menus |
| `<all_urls>` | Required by Chromium proxy auth challenges and active-tab request monitoring |

---

## ☕ Buy me a coffee

If you find this project useful, consider buying me a coffee to support its maintenance and development. Thank you!

<div align="center">
<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/header-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/header-light.svg?lang=en" alt="Support open source" width="100%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=banh-mi"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/banh-mi-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/banh-mi-light.svg?lang=en" alt="Treat a banh mi – 10,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=ca-phe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/ca-phe-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/ca-phe-light.svg?lang=en" alt="Buy a coffee – 25,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=pho"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/pho-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/pho-light.svg?lang=en" alt="Treat a bowl of pho – 50,000 VND" width="48%"></picture></a>
<a href="https://theloi.io.vn/pay/?tier=bua-an"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/bua-an-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/bua-an-light.svg?lang=en" alt="Treat a nice meal – 100,000 VND" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/?tier=tuy-tam"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/tuy-tam-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/tuy-tam-light.svg?lang=en" alt="Custom support" width="48%"></picture></a>

<a href="https://theloi.io.vn/pay/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://theloi.io.vn/pay/embed/footer-dark.svg?lang=en"><img src="https://theloi.io.vn/pay/embed/footer-light.svg?lang=en" alt="VietQR, PayPal and USDT" width="100%"></picture></a>
</div>
