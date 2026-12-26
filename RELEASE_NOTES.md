# Handess Wallet 0.3.12 — History Search and Auction Refund Accuracy

Self-custody Handshake wallet, domain CRM, peer-to-peer marketplace, and HNS ↔ DGB atomic swaps. This release adds a search field to Transaction History, fixes false "Pending Redeems" for registered winning bids, and makes auction history amounts reflect the actual Vickrey refunds.

Source code: <https://github.com/8t9-dev/handess-wallet> (tag `v0.3.12`).

## Download

### Windows x64

- **Installer:** `Handess-Wallet-0.3.12.msi` (97.8 MB)
- **MSI SHA-256:** `903060592FBAC83F76A75E51C0300938CAFDBBCEDF43BFAA470719B1547C62C3`
- **Optional HSD runtime:** `Handess-HSD-Runtime-8.0.0-win-x64.zip` (79.5 MB, Node.js 24.15.0 + hsd 8.0.0)
- **Runtime SHA-256:** `332930EC7D336DD98F82408413FA539ED240D4B7976BE0D05B008C5C2BDBB8DA`

### Linux x64

- **Portable AppImage:** `Handess-Wallet-0.3.12-x86_64.AppImage` (122.3 MB)
- **AppImage SHA-256:** `D60AFBC52C40ABAEF48F615843528A1EB90EA7081E7285701770F533BDB13907`
- **Ubuntu/Debian:** `Handess-Wallet-0.3.12-amd64.deb` (82.6 MB)
- **Deb SHA-256:** `0BA24A9AF5C343D36FDAF46B834D110D4016B048ABFE2097EFD1157200BE6AA9`
- **Fedora/RHEL:** `Handess-Wallet-0.3.12-x86_64.rpm` (81.0 MB)
- **RPM SHA-256:** `137AD27315C2BE23922B886A5C4B94DFEF2FCEA6A5F583FA5464A94126B5A8DB`
- **Optional HSD runtime:** `Handess-HSD-Runtime-8.0.0-linux-x64.zip` (53.3 MB, Node.js 24.15.0 + hsd 8.0.0)
- **Linux runtime SHA-256:** `45BBB5B5BB8B1A9DC7AB9F5F1DBDAE9DB2F301EEE684D4EAC38A6BB1FD15DADE`

The app packages contain the wallet only. The optional runtime is downloaded separately by the setup wizard for **New to Handshake** users, or can be selected as a local zip. Existing Node.js or HSD installations are detected and can be reused.

## Linux install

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

### AppImage

```bash
chmod +x Handess-Wallet-0.3.12-x86_64.AppImage
./Handess-Wallet-0.3.12-x86_64.AppImage
```

If FUSE is unavailable:

```bash
./Handess-Wallet-0.3.12-x86_64.AppImage --appimage-extract-and-run
```

Ubuntu 24.04 may need `libfuse2t64` for the AppImage. The `.deb` is recommended on Ubuntu/Debian.

Linux packages are built on Ubuntu 22.04. Intended baseline: Ubuntu 22.04+, Debian 12+, and recent Fedora/RHEL releases. The RPM has not been installed on every distribution release; use the AppImage as a fallback.

## What changed

### Transaction History search

The History page now has a search field under the header:

- Filters the loaded transaction history as you type, with a live "X of Y transactions" count.
- Matches names (ASCII and Unicode), event text, TX type, transaction hash (partial hashes work), block height or unconfirmed status, amounts and fees, and dates (localized or ISO).
- Multiple words are combined with AND: `update jacob` finds the update for `jacob`, while `redeem 361759` finds nothing.
- Pagination resets to the first page while filtering; **Export CSV** exports the filtered rows; **Clear search** (or Esc) restores the full list.

### Pending Redeems and winning-bid accuracy fixed

hsd wallet bid records do not store `revealed` or `redeemed` flags. The app previously cross-referenced reveals by name, marked every own bid on a revealed name as revealed, and never marked any bid as redeemed. As a result, every closed auction with a revealed bid — including bids the user won and registered — appeared as "Pending Redeems".

0.3.12 tracks state per bid instead:

- Each own bid is linked to its own REVEAL by exact prevout (`bid.prevout == reveal.bidPrevout`); the reveal value is the true bid amount.
- A bid is settled once its reveal output has been spent. The REGISTER transaction spends the winning bid's reveal output; REDEEM spends a losing bid's reveal output.
- Notifications, the Dashboard, Auctions tabs, and Name Detail now use per-bid state. Registered winners are settled and disappear from "Pending Redeems". Genuine unspent losing bids remain redeemable — including on names where another own bid won (for example a 0.1 HNS losing bid alongside a registered 22 HNS winning bid). Won-but-unregistered names appear under "Wins to Claim".
- The Auctions Won tab shows the second-highest bid as the amount paid. At registration the winner pays the second-highest bid to the name output and the excess above it is returned automatically as wallet change (minus the register transaction fee); no manual claim is needed for the excess.
- Name Detail's wallet bid and reveal section now loads through hsd's `/wallet/:id/auction/:name` endpoint (the previous call used a method missing from `hs-client`) and labels each bid as Registered, Won — Unregistered, Redeemed, Lost — Redeemable, or Revealed.
- Stale local action markers (`justRevealed`, `justRedeemed`, `justRegistered`) are pruned once the wallet reports authoritative per-bid state, so they cannot mask real pending actions.

### Auction history amounts fixed

- BID rows show the locked amount (`-lockup`).
- REVEAL rows show the refund of the blind excess (`bid input − reveal output`).
- REGISTER rows show the excess-bid refund (`reveal input − register output`).
- REDEEM rows show the refunded losing bid.
- Fees are reported once in the Fee column instead of being folded into the amount.

### Bulk tags accept URLs and punctuation

- Tag validation now accepts free-form labels and URLs such as `https://8t9.dev`.
- Empty values, whitespace, `<`/`>`, control characters, and tags over 250 UTF-8 bytes (hsd's TXT string limit) are still rejected. The offline HNS index builder applies the same rules.

### Retained from 0.3.11

- Marketplace transfer detection: `transfer > 0` is treated as an active transfer, the `TRANSFER` covenant is decoded to verify the buyer, and matching is scoped by name hash.
- Finalization is detected through hsd's `coin/:hash/:index` endpoint.
- Purchases are polled from the chain, and **Pay seller** is enabled as soon as the on-chain transfer is verified.

### Retained from 0.3.10 and earlier

- DGB Electrum connections negotiate `server.version` before any other request.
- GPL-3.0-or-later license, **8t9.dev** copyright, and published source.
- No EULA or first-run acceptance gate.
- Swap progress, opt-in auto-complete, per-swap opt-in, locked-wallet pause/resume, and the DGB reconnect button.
- HNS claim, refund, escrow, and DGB HTLC signing fixes.
- Linux AppImage, `.deb`, and `.rpm` packages plus the Linux private HSD runtime.

## Upgrading from 0.3.11

There is **no auto-updater**. Download and install 0.3.12. Wallet data, swap history, and HSD data live outside the install directory and are preserved. Back up your seed phrase first.

After upgrading, open **History** to use the new search field and check corrected auction amounts. Open **Auctions** to see the corrected Won/Lost state: registered winning bids appear as settled, while genuinely unredeemed losing bids remain available to redeem.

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

`SHA256SUMS.txt` is attached to the release and stored in the repository.

## Before installing

1. Windows 10/11 x64 or Linux x64.
2. Back up your seed phrase.
3. Close Bob Wallet or any other wallet using ports `12037`/`12039`.
4. Review the GPL license in **Settings → About & Legal**.

New users can use the setup wizard to install the optional private Node.js + HSD runtime, or reuse an existing Node.js/HSD installation. A fresh HSD mainnet data folder can take hours or days to sync and a significant amount of disk space.

The Windows installer is **unsigned**. If SmartScreen appears, choose **More info → Run anyway**. Linux packages are not GPG-signed; verify the SHA-256 hashes.

## Beta caveats

- Unsigned and not independently audited.
- Windows x64 and Linux x64 only in this release. macOS is not published yet.
- Linux RPM testing is limited; the AppImage is the portable fallback.
- Ubuntu 24.04 AppImage may need `libfuse2t64`.
- No auto-updater; install new versions manually.
- The app package does not bundle Node.js or hsd; the optional runtime is downloaded separately or selected as a local zip.
- A funded HNS ↔ DGB swap has completed end-to-end, but payout delivery can still require the 0.3.7 recovery workflow. Use small amounts where possible. Escrow has not completed a funded end-to-end trade on both chains yet.
- Auto-complete is opt-in and local. Both PCs need 0.3.12 and the toggle enabled for a hands-off swap. Refunds remain manual, and offers are not auto-accepted.
- On the DGB side, HNS is claimed to the currently selected HNS wallet. Select the intended wallet before enabling auto-complete.
- Escrow arbiter trust is real; lost keys can deadlock funds. The arbiter does not receive automatic notifications; dispute PSBT delivery is manual.
- Marketplace and swaps depend on Nostr relays, but purchase payment uses the Handshake chain as the source of truth for transfer state.
- DGB support is for swaps only.
- Electron 28 is end-of-life; a dependency refresh is in progress.
- No hardware-wallet support.

## License

This build is distributed under the **GNU General Public License, version 3 or (at your option) any later version** (`GPL-3.0-or-later`).

Copyright (C) 2026 **8t9.dev**.

You may use, modify, and redistribute the software under the GPL. The corresponding source code is published at <https://github.com/8t9-dev/handess-wallet>. The license text is included in the app package as `LICENSE` and can be reviewed in **Settings → About & Legal**. Third-party notices are included as `THIRD_PARTY_NOTICES.md`. The optional runtimes contain Node.js and hsd under their own licenses; their license files are included in the runtime zips.

The **Handess** name and logo are branding of 8t9.dev and are not licensed under the GPL. Modified versions should use different branding.

## Feedback

Open an issue: <https://github.com/8t9-dev/handess-wallet/issues>

**Never share seed phrases, private keys, WIFs, passphrases, API keys, or sensitive signed PSBTs.**
