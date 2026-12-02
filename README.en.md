<div align="center">

# StellarPick

**Local Simulated Penetration Testing Lab Based on OWASP Juice Shop (No Docker · Loopback `127.0.0.1:8081`)**

[简体中文](./README.md) &nbsp;·&nbsp; **English**

</div>

---

## Highlights

- Built on **OWASP Juice Shop 20.4.0-SNAPSHOT** (Angular 22) while preserving authentic vulnerability mechanics.
- Provides branded **StellarPick** storefront, member center, merchant portal, and platform admin views.
- Ships turnkey **Windows (`*.ps1`)** and **Linux (`*.sh`)** scripts for installation, build, startup, and lab reset.
- Stores products and accounts in **SQLite** (reseeded on startup); persists orders, carts, and support tickets in `lab-runtime.json`.
- Includes **Playwright** E2E verification, accessibility (`a11y`), performance, and mobile layout audit scripts.

## Scope & Simulation Boundaries

The following UI capabilities are frontend-only demonstrations without backend persistence:

- **Coupons**: Discount values are computed client-side and excluded from order settlement.
- **Points & VIP tiers**: Display-only estimates, not persisted in SQLite.
- **Invoices**: Records invoice type/title on the order without generating downloadable files.
- **After-sales & Logistics**: No carrier integration or refund workflow; handled via support tickets and mock tracking.
- **Admin Role / Merchant Audits**: Mutate in-memory demo directories only; reset upon restart.

## Prerequisites

- **Node.js >= 22.22.3** (Node 22–26 supported) and `npm`
- **Windows PowerShell 5.1+** or **Linux bash**
- Native C/C++ build toolchain for compiling `sqlite3`
- **Chrome / Chromium** for Playwright E2E checks (override via `CHROME_PATH`)

## Installation

**Windows:**

```powershell
git clone https://github.com/kerntau/StellarPick.git
cd StellarPick
.\deploy.ps1
```

**Linux (with Node 22, systemd service & nginx):**

```bash
git clone https://github.com/kerntau/StellarPick.git
cd StellarPick
sudo ./deploy.sh --install-node --service --nginx
```

Build only (without system services):

```bash
./deploy.sh
```

## Running & Verification

```powershell
# Windows (rebuilds by default; pass -SkipBuild to skip)
.\start.ps1
```

```bash
# Linux (uses existing build; pass --build to rebuild)
./start.sh
```

Default URL: `http://127.0.0.1:8081` · Health check: `curl http://127.0.0.1:8081/healthz`

```bash
npm run verify   # Run E2E lab verification
npm run audit    # Run accessibility, performance & mobile audits
```

Reset database, runtime state, and uploads (stop service first):

```powershell
.\reset.ps1     # Windows
```

```bash
./reset.sh       # Linux
```

## Configuration

Primary config: `vendor/juice-shop/config/stellarpick.yml` (loaded via `NODE_ENV=stellarpick`).

| Variable | Description | Scripts |
| --- | --- | --- |
| `STELLARPICK_PORT` | Listening port (default `8081`) | `deploy.sh`, `start.sh`, `reset.sh` |
| `STELLARPICK_HOST` | Bind host (default `127.0.0.1`) | `start.sh` |
| `STELLARPICK_BASE_URL` | External base URL (`server.baseUrl`) | `deploy.sh --service`, `start.sh` |
| `STELLARPICK_NODE` | Custom Node.js binary path | `start.sh` |
| `STELLARPICK_USER` | systemd user (default `stellarpick`) | `deploy.sh --service` |

## License

Base OWASP Juice Shop is licensed under the MIT License (`vendor/juice-shop/LICENSE`).
