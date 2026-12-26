# Handess Wallet - Public Beta

**Handess Wallet** is a self-custody desktop wallet for **Handshake (HNS)** with a domain CRM, a peer-to-peer name marketplace, optional 2-of-3 escrow, and atomic swaps between **HNS and DigiByte (DGB)**.

> **Beta software. Unsigned build. Use small amounts.**
>
> These packages are not code-signed and have not been independently audited. Windows SmartScreen will warn you. Linux packages are not GPG-signed. Do not use them with funds you cannot afford to lose.

This repository contains release downloads and metadata. The GPLv3 source code is published at <https://github.com/8t9-dev/handess-wallet>.

---

## Download

| Version | Platform | File | SHA-256 |
| --- | --- | --- | --- |
| **0.3.12 beta** | Windows 10/11 x64 | **[Handess-Wallet-0.3.12.msi](https://github.com/8t9-dev/handess-wallet-releases/releases/download/v0.3.12/Handess-Wallet-0.3.12.msi)** (97.8 MB) | `903060592FBAC83F76A75E51C0300938CAFDBBCEDF43BFAA470719B1547C62C3` |
| **0.3.12 beta** | Linux x64 (portable) | **[Handess-Wallet-0.3.12-x86_64.AppImage](https://github.com/8t9-dev/handess-wallet-releases/releases/download/v0.3.12/Handess-Wallet-0.3.12-x86_64.AppImage)** (122.3 MB) | `D60AFBC52C40ABAEF48F615843528A1EB90EA7081E7285701770F533BDB13907` |
| **0.3.12 beta** | Ubuntu / Debian x64 | **[Handess-Wallet-0.3.12-amd64.deb](https://github.com/8t9-dev/handess-wallet-releases/releases/download/v0.3.12/Handess-Wallet-0.3.12-amd64.deb)** (82.6 MB) | `0BA24A9AF5C343D36FDAF46B834D110D4016B048ABFE2097EFD1157200BE6AA9` |
| **0.3.12 beta** | Fedora / RHEL x64 | **[Handess-Wallet-0.3.12-x86_64.rpm](https://github.com/8t9-dev/handess-wallet-releases/releases/download/v0.3.12/Handess-Wallet-0.3.12-x86_64.rpm)** (81.0 MB) | `137AD27315C2BE23922B886A5C4B94DFEF2FCEA6A5F583FA5464A94126B5A8DB` |
| **Optional runtime** | Windows x64 | **[Handess-HSD-Runtime-8.0.0-win-x64.zip](https://github.com/8t9-dev/handess-wallet-releases/releases/download/v0.3.12/Handess-HSD-Runtime-8.0.0-win-x64.zip)** (79.5 MB) | `332930EC7D336DD98F82408413FA539ED240D4B7976BE0D05B008C5C2BDBB8DA` |
| **Optional runtime** | Linux x64 | **[Handess-HSD-Runtime-8.0.0-linux-x64.zip](https://github.com/8t9-dev/handess-wallet-releases/releases/download/v0.3.12/Handess-HSD-Runtime-8.0.0-linux-x64.zip)** (53.3 MB) | `45BBB5B5BB8B1A9DC7AB9F5F1DBDAE9DB2F301EEE684D4EAC38A6BB1FD15DADE` |

The app packages contain the wallet only. The optional runtime contains Node.js 24.15.0 and hsd 8.0.0 and is used by the setup wizard for **New to Handshake** users. Existing Node.js or HSD installations are detected and can be reused.

All files are also on the [Releases](https://github.com/8t9-dev/handess-wallet-releases/releases) page.

> **0.3.11 and earlier are superseded.** 0.3.12 adds a search field to Transaction History, fixes false "Pending Redeems" for registered winning bids with per-bid auction state, corrects auction history amounts and Vickrey excess-bid refunds, and accepts URL/punctuation tags in bulk tagging. 0.3.11 fixed marketplace purchases that could not be paid while a name transfer was in progress. 0.3.10 fixed DGB Electrum connections that failed with `use server.version to identify client` on ElectrumX 2.0 servers. 0.3.9 relicensed Handess Wallet under **GPLv3** and published the source code; the proprietary EULA acceptance gate is removed, and the license is available in **Settings → About & Legal**. 0.3.8 fixed the swap progress display, added opt-in auto-complete for accepted swaps, and added a DGB reconnect button. 0.3.7 added HNS claim diagnostics and recovery, including the HNS transaction format fix that made claims valid.

---

## Before you install

1. **Windows 10/11 x64, or Linux x64.**
2. **Back up your seed phrase.** Handess never sends it anywhere and cannot recover it for you.
3. **Close Bob Wallet or any other wallet** using ports `12037`/`12039` before starting Handess's node.
4. **Review the license.** Handess Wallet is free/open-source beta software distributed under the GNU GPL v3 (or later). The license text is available in the app under **Settings → About & Legal**.

New users can use the setup wizard to install a private Node.js + HSD runtime. Existing Handshake users can point the wizard at their existing HSD data directory and avoid a new chain sync.

### Linux requirements

- x64 only.
- Built on Ubuntu 22.04; intended baseline is Ubuntu 22.04+, Debian 12+, and recent Fedora/RHEL releases.
- Ubuntu 24.04 AppImage users may need `libfuse2t64`. The `.deb` is recommended on Ubuntu/Debian.
- The `.rpm` is built for Fedora/RHEL-family systems but has not been installed on every distribution release. Use the AppImage as a fallback.

---

## Install

### Windows

1. Download the MSI and verify its SHA-256 (below).
2. Run it. If Windows shows **"Windows protected your PC"**:
   - Click **More info**.
   - Click **Run anyway**.
3. Launch **Handess Wallet**.
4. On first launch, choose a setup path:
   - **New to Handshake** — download the private Node.js + HSD runtime and choose a new HSD data folder.
   - **I already have Node.js** — use your Node.js with a private HSD runtime.
   - **I already have HSD** — use your existing HSD data folder (recommended for existing Handshake users).
5. Create a wallet or import an existing HNS seed phrase, set a passphrase, and log in.
6. Wait for the node to finish syncing before sending funds.

### Ubuntu / Debian

```bash
sudo apt install ./Handess-Wallet-0.3.12-amd64.deb
handess-wallet
```

### Fedora / RHEL

```bash
sudo dnf install ./Handess-Wallet-0.3.12-x86_64.rpm
handess-wallet
```

openSUSE may require allowing the unsigned package:

```bash
sudo zypper install --allow-unsigned-rpm ./Handess-Wallet-0.3.12-x86_64.rpm
```

### AppImage (portable)

```bash
chmod +x Handess-Wallet-0.3.12-x86_64.AppImage
./Handess-Wallet-0.3.12-x86_64.AppImage
```

If FUSE is unavailable, run:

```bash
./Handess-Wallet-0.3.12-x86_64.AppImage --appimage-extract-and-run
```

The setup wizard can be re-run later from **Settings → Node & HSD setup**.

### Upgrading from 0.3.11

There is **no auto-updater**. Download and install 0.3.12. Wallet data, swap history, and HSD data live outside the install directory and are preserved. Back up your seed phrase first.

After upgrading, open **History** to use the search field and check corrected auction amounts. Open **Auctions** to see the corrected Won/Lost state: registered winning bids appear as settled, while genuinely unredeemed losing bids remain available to redeem.

The marketplace transfer detection fix from 0.3.11, the DGB Electrum handshake fix from 0.3.10, the GPLv3 license and public source from 0.3.9, and the auto-complete toggle, per-swap opt-in, locked-wallet pause/resume, and DGB reconnect button from 0.3.8 are retained.

---

## Verify the downloads

### Windows (PowerShell)

```powershell
Get-FileHash .\Handess-Wallet-0.3.12.msi -Algorithm SHA256
Get-FileHash .\Handess-HSD-Runtime-8.0.0-win-x64.zip -Algorithm SHA256
```

### Linux

```bash
sha256sum -c SHA256SUMS.txt
```

The same checksums are attached to the release as `SHA256SUMS.txt`.

---

## What is in 0.3.12

- **Transaction History search** — the History page has a search field that filters the loaded history as you type. It matches names (ASCII and Unicode), event text, TX type, transaction hashes, block height or unconfirmed status, amounts and fees, and dates; multiple words are combined with AND. The header shows "X of Y transactions", **Export CSV** exports the filtered rows, and **Clear search** (or Esc) restores the full list.
- **Pending Redeems fixed** — auction state is tracked per bid. Each own bid is linked to its own REVEAL by exact prevout, and a bid is settled once its reveal output has been spent (REGISTER spends the winner's reveal output; REDEEM spends a losing bid's reveal output). Registered winning bids are no longer reported as "Pending Redeems"; genuinely unspent losing bids remain redeemable, including on names with more than one own bid. Won-but-unregistered names appear as wins to claim.
- **Vickrey refunds reflected** — at registration the winner pays the second-highest bid and the excess above it is returned automatically as wallet change (minus the register transaction fee). The Won tab shows the second-highest price paid, and history amounts show the blind refund on REVEAL and the excess-bid refund on REGISTER, with fees listed once in the Fee column.
- **Name Detail wallet bids fixed** — the wallet bid and reveal section loads through hsd's `/wallet/:id/auction/:name` endpoint and labels each bid as Registered, Won — Unregistered, Redeemed, Lost — Redeemable, or Revealed.
- **Bulk tags accept URLs and punctuation** — tags such as `https://8t9.dev` are accepted; empty values, whitespace, `<`/`>`, control characters, and values over 250 UTF-8 bytes are still rejected.
- **Everything from 0.3.11**, including marketplace transfer detection, on-chain `Pay seller`, finalization detection, and purchase polling.
- **Everything from 0.3.10**, including the DGB Electrum `server.version` handshake fix for ElectrumX 2.0.
- **Everything from 0.3.9**, including the GPLv3 license, removal of the proprietary EULA gate, the published source code, and updated legal notices.
- **Everything from 0.3.8**, including the completed-progress fix, opt-in auto-complete swaps, per-swap auto opt-in, locked-wallet pause/resume, and the DGB reconnect button.
- **Everything from 0.3.7**, including the HNS transaction format fix, claim diagnostics, on-chain verification, and rebroadcast recovery.
- **Everything from 0.3.6**, including the DGB signing fix that signs the raw sighash instead of a double hash.
- **Everything from 0.3.5**, including the shared-offer-ID swap event fix that lets the DGB side apply terms and HNS funding.
- **Everything from 0.3.4**, including the pure-JS SHA3 fix for HNS HTLC/escrow address derivation.
- **Everything from 0.3.3 and earlier**, including the DGB Electrum notification crash fix, Linux packages, the DGB WIF QR, Finalize All, per-name transaction-history rows, received-name fee handling, and copyable transaction hashes.

> **Before rebroadcasting:** select the HNS wallet that should receive the swap first. If no earlier claim address was saved, the rebroadcast pays the currently selected wallet.

---

## Beta limitations

- **Unsigned and unaudited.** Windows SmartScreen will warn you. Linux packages are not GPG-signed.
- **Windows x64 and Linux x64 only** in this release. macOS is not published yet.
- **Linux RPM testing is limited.** The `.rpm` is built but has not been installed on every Fedora/RHEL/openSUSE release; the AppImage is the portable fallback.
- **Ubuntu 24.04 AppImage** may need `libfuse2t64`; use the `.deb` if FUSE is unavailable.
- **No bundled Node.js or hsd in the app package.** The setup wizard can download an optional private runtime; existing Node.js/HSD installations can be reused.
- **No auto-updater.** Check the Releases page for new versions and install them manually.
- **A fresh HSD chain is large and slow to sync.** Reuse existing HSD data where possible.
- **Swaps are beta.** A funded HNS ↔ DGB swap has completed end-to-end, but payout delivery can still require the recovery workflow from the 0.3.7 release notes. Use small amounts where possible. Escrow has not completed a funded end-to-end trade on both chains yet.
- **Auto-complete is opt-in and local.** Both PCs must run 0.3.12 and enable the toggle for a hands-off swap. HNS funding pauses if the wallet is locked; the passphrase must be entered once. Refunds remain manual, and offers are never auto-accepted.
- **DGB-side payouts use the selected HNS wallet.** Auto-complete claims HNS to the currently selected HNS wallet. Select the intended wallet before enabling it.
- **Escrow is non-custodial but not risk-free.** The arbiter can collude with either party, lost keys can deadlock funds, and there is no automatic arbiter notification.
- **Marketplace and swaps depend on Nostr relays.** Purchase payment uses the Handshake chain as the source of truth for transfer state.
- **DGB support is for swaps only.** There is no general DGB send screen.
- **Electron 28 is end-of-life.** A dependency refresh is in progress.
- **No hardware-wallet support.**

---

## Reporting bugs

Open an issue: <https://github.com/8t9-dev/handess-wallet/issues>

Please include the app version, operating system and version, and the exact error text.

**Never post seed phrases, private keys, WIFs, passphrases, API keys, or signed PSBTs.** Redact addresses and transaction IDs if needed.

---

## License and source

Handess Wallet is **free/open-source software** distributed under the **GNU General Public License, version 3 or (at your option) any later version** (`GPL-3.0-or-later`).

Copyright (C) 2026 **8t9.dev**.

You may use, modify, and redistribute the software under the GPL. The corresponding source code is published at <https://github.com/8t9-dev/handess-wallet>. The license text is available in this repository as [LICENSE](LICENSE), is included in the app package as `LICENSE`, and can be reviewed in the app under **Settings → About & Legal**.

Third-party components remain under their own licenses; their notices are included in this repository and the app package as [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The optional runtimes include Node.js and hsd license files.

The **Handess** name and logo are branding of 8t9.dev and are not licensed under the GPL. Modified versions should use different branding.
