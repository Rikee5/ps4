# RIKÉ // PS4 HOSTS

<p align="center">
  <strong>Offline-first PS4 host hub with firmware-specific exploit flows and GoldHEN integration.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-PlayStation%204-151515?style=for-the-badge&logo=playstation&logoColor=0070d1" alt="Platform: PlayStation 4">
  <img src="https://img.shields.io/badge/firmware-5.05--14.04-151515?style=for-the-badge&color=0070d1" alt="Firmware range: 5.05 to 14.04">
  <img src="https://img.shields.io/badge/mode-offline--first-151515?style=for-the-badge&color=242424" alt="Offline-first">
  <img src="https://img.shields.io/badge/UI-clean%20cards-151515?style=for-the-badge&color=0070d1" alt="Clean card interface">
</p>


```text
RIKÉ // PS4 HOSTS

9 host routes detected
GoldHEN v2.4b19.2 (Latest) / v2.4b18.12 (Stable) staged
Offline cache ready
```

RIKÉ PS4 Hosts is a self-contained collection of static PS4 host pages. One entry point, one firmware choice, then the matching exploit and GoldHEN flow — designed for local hosting, offline caching, and the PS4 browser.

> [!NOTE]
> This project is intended for educational, preservation, and research purposes. Use it at your own risk. It is not affiliated with or endorsed by Sony Interactive Entertainment.

<details>
<summary><b>Contents</b></summary>

- [What this project provides](#what-this-project-provides)
- [Supported firmware flows](#supported-firmware-flows)
- [How the host works](#how-the-host-works)
- [GoldHEN versions](#goldhen-versions)
- [Payload tools](#payload-tools)
- [Offline caching](#offline-caching)
- [Using the host](#using-the-host)
- [Design system](#design-system)
- [Technical design](#technical-design)
- [Troubleshooting](#troubleshooting)
- [Safety and limitations](#safety-and-limitations)
- [Credits and attribution](#credits-and-attribution)

</details>

## What this project provides

- A clean card-style firmware selector at [`index.html`](./index.html), covering firmware 5.05 to 14.04 in 9 routes.
- A 5.05 WebKit host flow with a payload menu.
- A 6.72 WebKit host flow with a payload menu.
- A PSFree/Lapse host flow for firmware 7.00–8.52.
- A PSFree/Lapse host flow for firmware 9.00–9.60.
- A CSSFontFace UAF host flow for firmware 9.00–11.02.
- SlopKit WebKit host flows for firmware 11.00–13.00, 13.02–13.52 and 14.00–14.02.
- Firmware 14.04 page for SaudiDos 1404hen (PC-server flow, beta, once per boot). GoldHEN v2.4b19.2 supports 14.04 as a payload; 14.05 has no public exploit — do not update to 14.05.
- Repository-bundled GoldHEN v2.4b19.2 (Latest) and v2.4b18.12 (Stable) where the host offers both builds.
- AppCache-based offline operation with firmware-specific cache and manifest files.
- Firmware-specific payload utilities on the host branches that provide them.
- A clean dark design with a PlayStation blue accent on the firmware selector; the host pages keep their own compact layouts.
- Themes (11 + Default) and a language switcher (Arabic / English / Français, Arabic by default) on the selector and entry pages.

## Supported firmware flows

| # | Firmware | Entry point | Exploit flow | GoldHEN | Utility payloads |
|---|---|---|---|---|---|
| 01 | **5.05** | `505/index.html` | WebKit Exploit | Latest `v2.4b19.2` / Stable `v2.4b18.12` | Included |
| 02 | **6.72** | `672/index.html` | WebKit Exploit | `v2.4b19.2` | Included |
| 03 | **7.00–8.52** | `700/index.html` | PSFree + Lapse | `v2.4b19.2` | Upstream payload only |
| 04 | **9.00–9.60** | `900/version-selector.html` | PSFree + Lapse | Version selector | Included |
| 05 | **9.00–11.02** | `css/version-selector.html` | CSSFontFace UAF + Lapse/NetCtrl | `stable` or `latest` | No separate menu |
| 06 | **11.00–13.00** | `1300/index.html` | SlopKit WebKit (Lapse / Poops) | Latest `v2.4b19.2` / Stable `v2.4b18.12` | Upstream payload only |
| 07 | **13.02–13.52** | `1352/index.html` | SlopKit WebKit (GoldHEN) | Latest `v2.4b19.2` / Stable `v2.4b18.12` | Upstream payload only |
| 08 | **14.00–14.02** | `1402/index.html` | SlopKit WebKit (GoldHEN) | Latest `v2.4b19.2` / Stable `v2.4b18.12` | Upstream payload only |
| 09 | **14.04** | `1404/index.html` | SaudiDos 1404hen (PC server, beta) | HEN 2.2.0 via 1404hen; GoldHEN `v2.4b19.2` payload included | PC required |

The root selector stores the selected firmware locally and routes to the correct branch. Always use the host intended for the exact firmware installed on the console.

Already-loaded guards: the 1300 chains check `getuid`/`setuid(0)` after the userland pivot and exit early with `ALREADY JAILBROKEN` instead of re-running the kernel exploit on an active jailbreak; the 900 PSFree branch polls the GoldHEN status endpoint (`http://127.0.0.1:9090/status`) for 1.5 s and skip the exploit entirely when GoldHEN answers. Re-opening a host after success is therefore safe by design.

## How the host works

```text
index.html ──► firmware selector (9 routes, 5.05 – 14.04)
                     │
      ┌────────┬──────┼───────┬────────┐
      ▼        ▼      ▼       ▼        ▼
   FW 5.05  FW 6.72 FW 7.00 FW 9.00  FW 9.00
            -8.52   -9.60   -11.02
      │        │      │       │        │
      ▼        ▼      ▼       ▼        ▼
   FW 11.00 FW 13.02 FW 14.00
   -13.00   -13.52   -14.02
      │        │       │
      └────────┴───────┴────────┘
                        ▼
                 exploit chain ──► HEN / GoldHEN + tools
```

The project is intentionally static. HTML pages provide the interface, JavaScript modules run the firmware-specific exploit chain, binary files provide GoldHEN/kernel-patch/payload assets, and AppCache files keep the selected flow available after the initial cache installation.

## GoldHEN versions

The repository contains two GoldHEN builds where the host offers a choice:

- **GoldHEN v2.4b19.2** — Latest, the primary/default build.
- **GoldHEN v2.4b18.12** — Stable, the previous build.

Where a host offers both, the choice is Latest (v2.4b19.2) or Stable (v2.4b18.12):

- The 5.05 branch offers both as payload buttons on its menu.
- The 9.00–9.60 branch selects a build through its version selector and cache page.
- The CSSFontFace branch uses [`css/version-selector.html`](./css/version-selector.html), which routes to:
  - [`css/latest/index.html`](./css/latest/index.html) for v2.4b19.2;
  - [`css/stable/index.html`](./css/stable/index.html) for v2.4b18.12.
- The 11.00–13.00, 13.02–13.52 and 14.00–14.02 branches offer both on their entry page picker.

The 6.72 and 7.00–8.52 branches load a single GoldHEN build: v2.4b19.2.

## Payload tools

Payload availability is firmware-specific.

### Hosts with utility payloads

Depending on the selected branch, the host pages provide tools such as:

- FTP Server;
- PS4Debug;
- App2USB;
- Backup and Restore;
- Enable Updates and Disable Updates;
- AppCache Install;
- History Blocker;
- PUP Decrypt;
- RIF Renamer;
- PSFree Fix on the PSFree branches;
- WebRTE on the branches that include it;
- Kernel Clock on the firmware host that provides it.

The exact list differs per branch; the 9.00–9.60 branch provides the utility set. Payload buttons load the selected binary through the host's existing payload loader and may require a compatible payload receiver on the same network.

### CSSFontFace host scope

The CSSFontFace branch deliberately excludes the standalone utility-payload menu used by the other host branches. The CSSFontFace exploit flow is memory-intensive by nature, so removing additional payload tools helps preserve the memory headroom needed for a more stable exploit and GoldHEN launch. Its interface is focused on:

- exploit output with color-coded log lines (info / error / debug);
- Lapse or NetCtrl chain selection;
- Auto Jailbreak countdown, manual `Jailbreak`, and a `Reload` button for recovery after a failed attempt;
- automatic loading of the selected GoldHEN build.

The CSSFontFace implementation still contains the internal binary stage required to complete its selected exploit/GoldHEN flow. That internal stage is not a user-selectable utility payload and is not equivalent to the optional utility-payload set excluded from this host.

## Offline caching

All host branches use relative assets and browser application caching. Cache files must be served from the paths expected by their entry pages; do not rename or flatten the firmware directories after deployment.

| Branch | Cache flow |
|---|---|
| **5.05** | Open `505/index.html`; the page installs its own `cache.manifest` automatically (via `cache.html`). |
| **6.72** | Open `672/index.html`; the page uses its own `cache.manifest` directly. |
| **7.00–8.52** | Open `700/index.html`; the page installs its own `cache.manifest` automatically (via `cache.html`). |
| **9.00–9.60** | Select a build in `900/version-selector.html`, then use `cache.html` or `cache5.html` to install `PSPulse.manifest` or `PSPulse5.manifest`. |
| **CSSFontFace** | Select a build in `css/version-selector.html`; the chosen `stable` or `latest` page uses its own `cache.manifest` with per-file SHA-256 hashes. |
| **1300** | Open `1300/index.html`; the current build is stored directly in `1300/` and installs its own `cache.manifest` automatically. |
| **1352** | Open `1352/index.html` (GoldHEN `v2.4b19.2` Latest / `v2.4b18.12` Stable for 13.02–13.52); the page installs its own `cache.manifest` automatically, cache updates require a tap to reload. |
| **1402** | Open `1402/index.html` (GoldHEN `v2.4b19.2` Latest / `v2.4b18.12` Stable for 14.00–14.02); the page installs its own `cache.manifest` automatically. |

After the first successful cache installation, close and reopen the PS4 browser when the page instructs you to do so. If a page still serves an older layout or script, clear the host's browser data and repeat the cache installation.

The repository also includes small generator scripts for rebuilding cache files after asset changes. Whenever a cached file changes, regenerate the corresponding manifest/cache and verify that every referenced relative path is available from the deployed host.

## Using the host

1. Serve the repository root through an HTTP or HTTPS static server. The PS4 browser should not be expected to run the complete flow from an unsupported `file://` URL.
2. Open the root [`index.html`](./index.html) in the PS4 browser.
3. Select the exact firmware range matching the console.
4. If the selected branch has a GoldHEN version selector, choose **Latest** or **Stable** and wait for the cache page to finish.
5. On the host page, wait for the ready/status message before starting the exploit.
6. After GoldHEN has loaded, use only the tools shown by that host branch.

For the CSSFontFace host, **Auto Jailbreak** is enabled by default. After the page loads it starts a five-second countdown and then runs the chain automatically, or press `Jailbreak` manually at any time. During the countdown you can still select `Lapse`/`NetCtrl` or switch Auto Jailbreak off (the choice persists in `localStorage`). On the very first visit the countdown waits until the AppCache install settles — the heavy exploit chain never runs on top of an unfinished cache download. A newly installed cache reloads the page once, then the countdown restarts; an update discovered in the background is applied on the next launch. When the browser is offline, a failed manifest refresh is treated as non-fatal as long as the installed cache is still valid, so the cached host still auto-starts.

The CSSFontFace page stores the selected chain in `localStorage` under `exploitChain` and the Auto Jailbreak preference under `autoJb`. The root selector and GoldHEN selectors also keep their selected values locally so the browser can preserve the last choice between page loads.

## Design system

The firmware selector is a clean card layout built for a TV viewed from a couch and an old WebKit engine. The host pages keep their own compact layouts:

- **Palette** — near-black background `#0b0e14`, cards `#141a26`, PlayStation blue accent `#0070d1`, error `#ff9b9b`, warning `#e1bd72`.
- **Readable at distance** — large route titles (19–24 px), oversized page headings, nothing below 12 px.
- **Controller-first** — every interactive element is a real focusable element with a double focus ring (`2px bg + 4px accent`); arrow-key navigation with legacy `keyCode` fallbacks for older PS4 WebKit builds.
- **Zero overhead** — no frameworks, no external fonts or images, no transitions, no keyframes, no `backdrop-filter`; only static HTML, inline CSS, and small ES5 scripts.
- **Log legibility** — color-coded exploit output on the CSSFontFace host: info in accent, errors in red, debug dimmed.

## Technical design

### Root selector

The root page is a simple card-based firmware selector. Each card is a plain link to the matching host branch — no JavaScript, no stored state, so it cannot break on the PS4 browser.

### AppCache maintenance

AppCache is legacy browser technology, but it is part of the host's offline delivery model. Treat cache files as generated artifacts: after changing an HTML, JavaScript, binary, or patch asset, update the matching cache list/hash and test the first-load and cached-load paths separately.

## Troubleshooting

### The wrong page or an old version is loading

Clear the PS4 browser's site data for the host, close and reopen the browser, then start from the root selector. Confirm that the selected branch's cache file contains the current relative asset paths.

### The cache never finishes

Make sure the repository is served over HTTP/HTTPS, the manifest has the correct MIME/configuration on the server, and every listed file is reachable at the exact relative path. A stale AppCache can survive normal refreshes; clear site data before retrying.

### The exploit does not complete

Verify the console firmware and selected branch, close unrelated browser tabs, and retry from a clean browser state. On the CSSFontFace page the auto-start runs by itself after the cache settles; after any failure fully close and reopen the browser (and reboot the console if it repeats) instead of re-running the chain over a dirty state. Exploit reliability can vary with browser memory, cached state, and console conditions.

### Out of memory during the exploit ("not enough RAM")

The CSSFontFace chain only wins when its heap spray lands well — this is a heap lottery, not a UI bug, and several failed attempts in a row are normal variance. To maximize the success rate:

1. Install the cache first, then **fully close the PS4 browser** (do not just navigate away).
2. Reopen the browser, open **only** the host page, and touch nothing while it runs.
3. Let the auto-start countdown run by itself; do not move the cursor during execution.
4. After any failure fully close and reopen the browser — a page reload alone does not clear a dirty kernel state.
5. If one chain keeps failing with out-of-memory on your firmware, try the other chain (`Lapse` vs `NetCtrl`) — their allocation patterns differ.

Raising timeouts does not help: out-of-memory happens *during* the spray itself, and the page is only ~10 KB against tens of megabytes of exploit allocations. Do not modify spray sizes or attempt counts — they are researcher-tuned upstream constants.

### The PS4 browser freezes

JavaScript cannot reliably recover a browser process that has stopped responding. Close and reopen the PS4 browser, then load the matching host again. Avoid adding repeated retry or reload loops; they can increase instability.

### A utility payload does not respond

Wait until the host reports that the exploit/GoldHEN flow is ready. Confirm that the selected host actually provides the requested utility, that the PS4 and payload receiver are on the expected network, and that the receiver is listening on the required port. The CSSFontFace branch does not provide standalone utility-payload buttons.

## Safety and limitations

- Use only the host intended for the console's exact firmware.
- Do not interrupt the console while an exploit, GoldHEN load, payload, or system operation is running.
- Keep a safe recovery path and current backups before using backup, restore, or system-related utilities.
- Do not use exploit pages for PSN access or other online services.
- Do not assume that a payload is harmless simply because it is bundled locally; review what each utility does before loading it.
- The CSSFontFace flow is especially sensitive to available browser memory; excluding optional utility payloads is an intentional stability trade-off.
- The 11.00–12.02 / 12.50–13.00 branch is a research route with no guarantee of stability; 12.03–12.49 have no working bug upstream.
- No host can guarantee identical results on every console, browser build, cache state, or network configuration.

## Credits and attribution

**Author:** Riké<br>
**Telegram:** [@Rsalamouu](https://t.me/rsalamouu)

---

RIKÉ // PS4 HOSTS

## GoldHEN payload naming

| Path | GoldHEN build |
| --- | --- |
| `505/goldhen_2.4b19.2.bin` | v2.4b19.2 (Latest) |
| `505/goldhen_2.4b18.12.bin` | v2.4b18.12 (Stable) |
| `672/goldhen_2.4b19.2.bin` | v2.4b19.2 |
| `700/goldhen_2.4b19.2.bin` | v2.4b19.2 |
| `900/goldhen.bin` | v2.4b19.2 (Latest) |
| `900/goldhen10.bin` | v2.4b18.12 (Stable) |
| `css/latest/src/payload.bin` | v2.4b19.2 (Latest) |
| `css/stable/src/payload.bin` | v2.4b18.12 (Stable) |
| `1300/payload.bin` | v2.4b19.2 (Latest) |
| `1300/payload12.bin` | v2.4b18.12 (Stable) |
| `1352/goldhen.bin` | v2.4b19.2 (Latest) |
| `1352/goldhen12.bin` | v2.4b18.12 (Stable) |
| `1402/goldhen_2.4b19.2.bin` | v2.4b19.2 (Latest) |
| `1402/goldhen_2.4b18.12.bin` | v2.4b18.12 (Stable) |

The suffix `5` in historical filenames (`cache5.html`, `index5.html`, `loader5.js`, `PSPulse5.*`) identifies the previous-build route; it is not a version label. The 9.00–9.60 selector maps Latest to `cache.html` / `index.html` and Stable to `cache5.html` / `index5.html`. Device compatibility still requires hardware testing. No binaries were modified beyond the GoldHEN version swap described above.
