<div align="center">

<h1>🚀 Proxmox-Tools</h1>

<p>
  <b>A growing hub of useful shell scripts for Proxmox VE.</b><br>
  Fast to run. Easy to reuse. Built for real-world homelab and admin workflows.
</p>

<p>
  <a href="https://victor-root.github.io/Proxmox-Tools/"><img src="https://img.shields.io/badge/Browse%20the%20scripts-victor--root.github.io-E57000?style=for-the-badge&logo=github&logoColor=white" alt="Browse the scripts on the website"></a>
</p>

<p>
  <a href="https://victor-root.github.io/Proxmox-Tools/"><img src="https://img.shields.io/badge/Proxmox%20VE-8.x%20%7C%209.x-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox VE 8.x and 9.x"></a>
  <a href="https://victor-root.github.io/Proxmox-Tools/"><img src="https://img.shields.io/badge/Debian-12%20%7C%2013-A81D33?style=for-the-badge&logo=debian&logoColor=white" alt="Debian 12 and 13"></a>
  <a href="https://github.com/Victor-root/Proxmox-Tools/tree/main/scripts"><img src="https://img.shields.io/badge/Bash-no%20dependency-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Plain Bash, no dependency to install"></a>
</p>

<p>
  <a href="https://github.com/Victor-root/Proxmox-Tools/tree/main/scripts"><img src="https://img.shields.io/github/directory-file-count/Victor-root/Proxmox-Tools/scripts?style=for-the-badge&logo=gnometerminal&logoColor=white&label=scripts&color=555555" alt="Number of scripts"></a>
  <a href="https://github.com/Victor-root/Proxmox-Tools/commits/main"><img src="https://img.shields.io/github/last-commit/Victor-root/Proxmox-Tools/main?style=for-the-badge&logo=git&logoColor=white&label=last%20update&color=555555" alt="Last update"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL%20v3-555555?style=for-the-badge&logo=gnu&logoColor=white" alt="GNU AGPL v3 license"></a>
</p>

<a href="https://victor-root.github.io/Proxmox-Tools/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/website-dark.png">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/website-light.png">
    <img src=".github/assets/website-dark.png" alt="The Proxmox-Tools website: every script with its command and a preview of its menu" width="820">
  </picture>
</a>

<p>
  <b><a href="https://victor-root.github.io/Proxmox-Tools/">victor-root.github.io/Proxmox-Tools</a></b><br>
  Every script with what it does, what it writes on your machine, the line to run it
  and a preview of its menu.<br>
  In English and French, light and dark. Same files as this repository, nothing else.
</p>

</div>

---

## ✨ What is this repository?

**Proxmox-Tools** is a central place for small, practical, focused scripts made to improve day-to-day life on **Proxmox VE**.

The goal is simple:

* 🧰 keep each tool **independent**
* ⚡ make scripts runnable in **one command**
* 🔎 keep behavior **clear and predictable**
* 💾 always prefer **safe changes with backup/restore when possible**
* 📦 build a reusable **toolbox / hub** instead of one giant script
* 🌍 every script speaks **English or French**: it follows the server, and an entry of its menu switches the language for all the scripts

This repository is meant to grow over time with more Proxmox-oriented utilities.

---

## 🛠️ Available scripts

Click a script to unfold what it does, what it supports and the line to run it.

> 💡 To run them all from **one menu**, or set everything up in one go, use the **dashboard** at the end of the list.

<details>
<summary><b>🖱️ Open Proxmox consoles in new tabs</b></summary>

**Script:** `pve-console-newtab.sh`

Adds a more convenient browser workflow for the Proxmox VE web interface:

* 🖱️ **Middle click** on the main **Console** button opens the default web console in a **new tab**
* 🖱️ **Middle click** on **noVNC** opens it in a **new tab**
* 🖱️ **Middle click** on **xterm.js** opens it in a **new tab**
* 🖱️ **Middle click** on **SPICE** behaves like a normal click, without opening a useless browser tab
* 🌳 separate option: **middle click** on a **node, VM or container of the left tree** opens its console in a **new tab**, where that click did nothing before
* 🔄 optional **automatic re-apply** after a `pve-manager` or `proxmox-widget-toolkit` update, through an APT hook: it puts back only the patches in place
* 💾 automatic **backup** before patching
* ♻️ built-in **restore** options
* 📋 interactive menu

#### Version compatibility

Checked against the official Proxmox VE sources:

| Proxmox VE | Status |
| --- | --- |
| **9.x** (`pve-manager` 9.0.0 to 9.2.11) | ✅ supported |
| **8.4.2 and newer** (with `proxmox-widget-toolkit` 4.3.12+) | ✅ supported |
| **8.4.1 and older** (8.0, 8.1, 8.2, 8.3) | ❌ not supported |

Proxmox re-formatted its JavaScript sources in June 2025, so the code blocks this patch targets only match releases published after that change.

On an unsupported release the script stops with a clear message, creates no backup and leaves both files untouched, so nothing can break.

Each of the two patched files is also checked and patched on its own: a Proxmox update that refreshes only one of the two packages can simply be re-patched.

The automatic re-apply does exactly that after every package update: it puts back the main patch, and the tree one if it was in place, restarts nothing since `pveproxy` reads both files on every request, and leaves an unexpected file untouched.

#### About the resource tree

Option 6 is a second, separate patch. On a guest of the left tree, it reuses the console Proxmox VE already opens on a double click. On a node, it opens the same shell as the **Shell** button. The viewer choice stays the same, and the console comes in a new tab instead of a window. The middle click has no function there in stock Proxmox VE, and the current selection is left untouched, so nothing that worked before changes.

It needs the main patch first, since that is what teaches the console how to open in a tab, and the script says so instead of touching a file for nothing. Templates and storages stay without effect, and so does a node for an account without the `Sys.Console` right, the one the **Shell** button asks for. A double click on a node still does nothing. If you applied this option before it covered the nodes, run it again to add them. The two code blocks it needs are identical in Proxmox VE 8 and 9.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-console-newtab.sh)
```

</details>

<details>
<summary><b>🔕 Remove the subscription notice</b></summary>

**Script:** `pve-remove-subscription-notice.sh`

Removes the **"No valid subscription"** popup from the Proxmox VE web interface:

* 🔕 no more popup at every login
* 🧩 the buttons that depend on that check keep working (package versions, system report, APT refresh, add repository)
* 📱 separate option for the **mobile interface** of **Proxmox VE 9**, which is another application entirely and needs its own patch
* 🔁 optional **automatic re-apply** after a package update, through an APT hook
* 💾 automatic **backup** before patching
* ♻️ built-in **restore** options
* 📋 interactive menu

> ℹ️ Proxmox VE stays free software either way, but a subscription funds its development and gives access to the enterprise repository.

> ⏳ The final `pveproxy` restart can take up to a minute, and the web interface stays unreachable meanwhile. See [About the pveproxy restart](#-about-the-pveproxy-restart).

#### Version compatibility

Checked against the official Proxmox VE sources: the patch applies from **proxmox-widget-toolkit 4.0.9 to 5.2.8**, which covers Proxmox VE **8.0 through 9.2**.

The widely shared one-liner for this comments out the popup itself, which also silently kills every button that waits for it. This script instead lets the requested action run straight away, so nothing else changes. On an unsupported release it stops with a clear message, creates no backup and leaves the file untouched.

#### About the mobile interface

**Proxmox VE 9 only.** The mobile interface of Proxmox VE 9 is a separate application compiled to WebAssembly, so the JavaScript patch above never reaches it and its popup keeps showing on a phone. Proxmox VE 8 ships a different, older mobile interface that this patch does not touch, so on 8 the script refuses the option instead of changing a file for nothing. It nags when the node list comes back without a support level, and that level is filled by one line of Perl in `PVE/API2Tools.pm`, which is what option 8 patches, with its own backup and its own way back.

That patch is offered separately because it is not the same kind of change: it modifies what the API answers about the support level of the nodes, so a monitoring tool reading that list will see `community`. The per node subscription endpoint is left alone, the Subscription panel keeps reporting that there is no subscription, and nothing is unlocked: the enterprise repository still needs a real key. The script spells all of this out and asks for confirmation before touching anything.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-remove-subscription-notice.sh)
```

</details>

<details>
<summary><b>🌍 Proxmox VE default language manager</b></summary>

**Script:** `pve-default-language-i18n`

Changes the default **Proxmox VE language** for both the shell and the web interface:

* 🌍 set the default **system locale**
* 🖥️ set the default **Proxmox VE web UI language**
* 📱 optional, **Proxmox VE 9 only**: apply that same default to its **mobile interface**, which otherwise always starts in English, with an optional **automatic re-apply** after an update of that interface
* 🧠 auto-detect the server language for the script interface
* 🇬🇧 fallback to **English** if the detected language is unsupported
* 🕒 optionally configure timezone and NTP
* 💾 automatic **backup** before changes
* ♻️ built-in **restore** options
* 📋 interactive menu

> ⚠️ Keep an active **root SSH session** open while running this script, in case the Proxmox VE web interface does not restart correctly.

#### Version compatibility

Checked against the official Proxmox VE sources: the system locale mechanism and the `language` key of `/etc/pve/datacenter.cfg` are identical from **8.x to 9.2**, so this script behaves the same on both.

Proxmox VE only accepts a fixed list of languages for its web interface. For a language it does not offer (Galician, Hungarian), the system locale is still applied and `datacenter.cfg` is left untouched, with a clear warning, instead of writing a value Proxmox would silently drop.

#### About the mobile interface

**Proxmox VE 9 only.** The mobile interface of Proxmox VE 9 is a separate application, and it does not read the language of `datacenter.cfg`. Proxmox VE 8 ships a different, older mobile interface, so on 8 the option reports that this interface is not installed and changes nothing. It keeps its own language in the browser storage, so it starts in English on every new device and in every private window, until someone picks a language in its settings.

Option 7 adds a few lines to its page so a browser that never chose a language starts with the one from `datacenter.cfg`. A choice made in the mobile settings still wins, and option 8 removes those lines. The page belongs to Proxmox VE, so an update of the mobile interface package drops them: run option 7 again, or enable the automatic re-apply with option 9 (option 10 stops it). It puts the lines back after each package update, only while the mobile setting is in place, restarts nothing since `pveproxy` reads that page on every request, and leaves a page that no longer looks as expected untouched. The rest of what the script changes is configuration that package updates leave alone.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-default-language-i18n)
```

</details>

<details>
<summary><b>🔐 WireGuard VPN server installer & client manager (LXC)</b></summary>

**Script:** `lxc-wireguard-server-install.sh`

Installs and manages a native **WireGuard VPN server** inside a Debian/Ubuntu **LXC** on Proxmox (no Docker), through an interactive menu:

* 🧭 guided install with **3 clear network modes**: private network, LAN access, full Internet tunnel
* 👤 full client lifecycle: **add**, **list** (with live connection state), **show / re-scan** (config + QR code), **revoke**
* 🩺 **diagnostic** that checks the service, UDP port, IPv4 routing, firewall rules and connected clients, in plain language
* 🌐 endpoint by **public IP or domain**, with a **CGNAT** warning and a check that the domain points to the server
* 🧱 automatic **nftables** rules and IPv4 forwarding for LAN / full-tunnel modes
* 🔧 per-client tunables: AllowedIPs, DNS, PersistentKeepalive, **MTU** (default 1420)
* 🔗 **client mode**: on another LXC, paste the config of one of its clients and that machine joins the server, as `wg-client`, with a check that the server answers
* 🧠 remembers your settings (endpoint, port, network) after the first run
* 🌍 interface in **English or French**, following the system locale, English by default
* 💾 built-in **backup / restore** of the whole configuration
* 🧹 clean **uninstall**
* 📋 interactive menu

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/lxc-wireguard-server-install.sh)
```

> ⚠️ Run it as **root inside the target LXC** (not on the Proxmox host). On an **unprivileged** container, WireGuard needs `/dev/net/tun` passed through: the script detects this and shows the exact `pct set` commands to run on the host if needed.

> ℹ️ **Client mode** on a machine behind the same box as the server: the domain of the server leads back to your own public address, which many boxes cannot loop back. The script detects it and offers to use the local address of the server instead. DNS servers set in the pasted config are left out unless you keep them (openresolv is then installed).

</details>

<details>
<summary><b>🖥️ Fastfetch summary on every root shell</b></summary>

**Script:** `pve-fastfetch-motd.sh`

Installs **Fastfetch** and turns it into a clean Proxmox summary displayed every time a root shell opens:

* 📦 installs the **latest stable Fastfetch release** from GitHub, with automatic **architecture detection** (amd64, arm64, armhf, ppc64el, riscv64, s390x)
* 🎨 writes a ready-to-use Proxmox themed configuration, split in three blocks: hypervisor info, physical resources, network and access
* 📊 live values: PVE version, CPU temperature and usage, RAM, swap, storage, ZFS pool health, bridge state, local and public IP, DNS, Fail2ban jails
* 🔐 optional **HTTPS certificate check** on a FQDN you provide, which reads only the public certificate presented by your reverse proxy, never a private key
* ✍️ or **paste your own** `config.jsonc` straight into the menu: Fastfetch checks it, and it replaces the generated one only if it is valid
* 🐚 displayed only in **interactive root shells**, never during scripts, file transfers or automation
* 🧹 disables the old Debian MOTD, with the original state saved for a later restore
* ♻️ two removal levels: stop the display at every shell session and keep Fastfetch, or remove everything and uninstall the package
* 💾 automatic **backup** of an existing Fastfetch configuration before writing
* 🌍 interface and generated labels in English or French, following the server locale
* 📋 interactive menu

#### Version compatibility

The script only relies on `pveversion`, `apt` and the official Fastfetch packages, so it behaves the same on Proxmox VE **8.x and 9.x**.

It stops with a clear message when it is not run as root on a Proxmox VE host, and running it again is safe: an up-to-date Fastfetch is not downloaded twice, and the login hook and MOTD changes are simply re-applied.

The bridge shown in the network block is detected from the default route, with `vmbr0` as fallback, and no domain, IP or hostname is ever hard coded in the script.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-fastfetch-motd.sh)
```

> ℹ️ Open a new root shell after the installation to see the result.

</details>

<details>
<summary><b>🌳 Default panel layout (tree and Logs panel)</b></summary>

**Script:** `pve-expand-node-tree.sh`

Fixes two Proxmox VE panels that always start in the wrong state and need a manual click on their chevron after every login:

* 🌳 each **PVE node** in the left resource tree **opens automatically** on the default Server View, exactly like clicking its chevron by hand
* 🎯 targeted: **pools, storages, VMs and containers stay as they are**, only the node groups themselves are affected
* 📉 separate option: the bottom **Logs panel** (Tasks tab and cluster log) **collapses by default** instead of covering part of the screen at every login
* 🔎 each change is a whole block matched exactly: on an unexpected file the script refuses and touches nothing
* 🔄 optional **automatic re-apply** after a `pve-manager` update, through an APT hook: it puts back only the patches in place
* 💾 automatic **backup** before patching
* ♻️ built-in **restore** options, plus a direct on/off toggle for the Logs panel
* 📋 interactive menu

#### Version compatibility

Checked against the official Proxmox VE sources: both patched lines are identical in Proxmox VE 8 and 9, so this script behaves the same on both.

On an unsupported release it stops with a clear message, creates no backup and leaves the file untouched.

#### Good to know

* Updates of the `pve-manager` package overwrite the file: run the script again afterwards, or enable the automatic re-apply from the menu. It puts back the patches in place when it was enabled (or when one was added or taken out since), restarts nothing since `pveproxy` reads the file on every request, and does nothing on a file that no longer looks as expected.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-expand-node-tree.sh)
```

</details>

<details>
<summary><b>🖥️ Console scrollback (xterm.js history)</b></summary>

**Script:** `pve-xtermjs-scrollback.sh`

Raises the history of the Proxmox VE web consoles from the default **1000 lines** to the size you choose:

* 🔢 pick one of **five ready-made sizes** (10000 to 250000 lines, 100000 recommended) or type **your own number** (1000 to 1000000), and change it again later from the same menu entry
* 🖥️ applies to every **xterm.js** console: the host shell, containers and the serial console of VMs
* 🌐 set **once on the server**, so there is nothing to redo in each browser on each computer
* 🎯 changes **a single line** of `/usr/share/pve-xtermjs/util.js`: the default options handed to every console
* 🔎 the expected code is matched exactly before any change: if the file looks different the script says so and touches nothing
* 🔁 safe to run twice: an already patched file is detected and left alone
* 🔄 optional **automatic re-apply** after a `pve-xtermjs` update, with the number of lines you chose, through an APT hook
* 💾 automatic **backup** before patching
* ♻️ built-in **restore** options
* 🧪 a test option prints 500 more numbered lines than the limit you chose, so you can scroll up and check it right away
* 📋 interactive menu

#### Good to know

* **Memory:** the history is stored by the browser. A full console takes about 1 MB per 1000 lines at 80 columns and 2.5 MB at 200 columns, per open tab: 100000 lines is about 100 MB and 240 MB. The script shows the figure for your choice before asking to confirm. Lines are only stored as text is displayed, an empty console stays light.
* **A value saved in a browser wins.** Recent versions of `pve-xtermjs` read a `pve-xterm-scrollback` key from the browser storage, there is no field for it in the Proxmox settings yet, and it takes priority over the default set by this script.
* **No restart needed**: `pveproxy` reads the file on every request. Open a new console.
* **The browser cache can hide the change.** Proxmox sends no expiry for this file, so a browser may keep the old copy for days, and a plain or even hard refresh is not always enough. Check in a private window, then clear the site data in each browser you use.
* Updates of the `pve-xtermjs` package overwrite the file: run the script again afterwards, or enable the automatic re-apply from the menu. It puts the patch back after each update with the number of lines in place when it was enabled (or last changed), and does nothing on a file that no longer looks as expected.

#### Version compatibility

Checked against the official Proxmox sources: the patched block is identical in every published version of `util.js`, from Proxmox VE 8 (`pve-xtermjs` 5.x) to 9.2 (`6.0.0-2`), so this script behaves the same on both.

On an unexpected file it stops with a clear message, creates no backup and leaves the file untouched.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-xtermjs-scrollback.sh)
```

</details>

<details>
<summary><b>🖥️ Console tab title (VM or container name)</b></summary>

**Script:** `pve-xterm-tab-title.sh`

Makes the browser tab of an **xterm.js** console show which guest it belongs to, instead of only the node name:

* 🏷️ the tab reads **`ID (Name) · Node · PVE`**, for example `101 (web01) · pve02 · PVE`
* 🖥️ applies to containers and VMs opened in xterm.js, and to the node shell, whose tab reads `Node · PVE`
* 🎯 adds **two lines** (a comment and the title) to `/usr/share/pve-xtermjs/main.js`, right after the code that reads the console parameters, matched exactly
* 🔎 refuses to touch a file that does not look exactly as expected
* 🔁 safe to run twice: an already patched file is detected and left alone
* 🔄 optional **automatic re-apply** after a `pve-xtermjs` update, through an APT hook
* 💾 automatic **backup** before patching
* ♻️ built-in **restore** options
* 📋 interactive menu

#### Good to know

* **Only xterm.js consoles.** The noVNC and SPICE consoles are not changed by the script.
* **Open a new console tab** after patching. A tab opened before keeps its title, and a guest renamed while its tab is open keeps the old name there.
* **No restart needed**: `pveproxy` reads the file on every request.
* **The browser cache can hide the change.** Proxmox sends no expiry for this file, so a browser may keep the old copy for days, and a plain or even hard refresh is not always enough. Check in a private window, then clear the site data in each browser you use.
* Updates of the `pve-xtermjs` package overwrite the file: run the script again afterwards, or enable the automatic re-apply from the menu. It puts the patch back after each update, and does nothing on a file that no longer looks as expected.

#### Version compatibility

Checked against the official Proxmox sources, on every published form of `main.js`:

* **up to `6.0.0-2`** (Proxmox VE 8 with `5.5.0-2`, and Proxmox VE 9 until October 2026): the line the patch matches has not changed since 2020, and the patch is the same as in the first version of this script.
* **from `6.0.0-3`**: Proxmox now reads and validates the console parameters in a block that stops the page on an invalid one, and decodes the guest name itself. The script recognises this form, puts the title after that block, and takes the name as it is, since decoding it a second time would break a name holding a `%`.

Each form was checked by running the patch, the syntax of the result, and a restore that gives back the original byte for byte. The title was read in headless Chromium on the real console files of `5.5.0-3` and `6.0.0-3`, served locally, with names holding spaces, accents and `%`.

If automatic re-apply was enabled with an earlier version of this script, run option 1 once after updating the script: it also refreshes the copy of the patch the APT hook uses, so that it knows the newer form.

Not yet tested on a real Proxmox host.

On an unexpected file it stops with a clear message, creates no backup and leaves the file untouched.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-xterm-tab-title.sh)
```

</details>

<details>
<summary><b>🎨 Modern theme for the web interface</b></summary>

**Script:** `pve-modern-theme.sh`

Adds modern themes to the Proxmox VE web interface, picked from the stock **Color Theme** menu:

* 🎨 **6 accent colors** (orange, blue, violet, green, pink, red), each in **Auto**, **Light** and **Dark**: Auto follows the light or dark setting of the computer
* ✨ rounded cards and windows, tinted title bars, pill shaped tabs, toggles and tags, colored checkboxes, accent hover and selection everywhere
* 🖼️ about 75 icons redrawn with **Phosphor** icons (MIT license), and status dots (running, paused, error) instead of the small glyphs over the tree icons
* 📈 chart curves in the accent color
* 📋 a **copy button** on the code blocks of the notes: it takes the accent color when the block is hovered, and turns into a check mark once copied
* 🏷️ tags edited in **one rounded bar**: the pills keep their color with a small cross to remove them, round add, cancel and save buttons, and a clean list of suggestions
* ⬇️ a collapse button at the top right of the bottom **Logs** panel, instead of the small arrow on its splitter
* 📐 the status panel of a VM or container grows with its content, so the IP list and its **More** button are never cut, with the same space under the last row as above the first one; long **notes** wrap to the width of their panel and scroll instead of stretching the row
* ↔️ that status panel **folds to the left** with its own arrow, like the notes fold to the right, so either one can take the whole width; folding one opens the other
* ⛶ an **enlarge button** on the notes of a VM or container: they grow smoothly over the whole summary page, and go back with the same button or **Esc**
* 🖥️ a **default theme for the whole server**, chosen from the menu: every browser that has not picked a theme gets it, the **login page** included
* 🧩 optional, from its own menu entry: the **Status** block of a storage counts sizes by 1024 like the rest of the interface and Windows (a formatted 4 TB disk shows 3.58 TiB, not 3.94 TB)
* ▶️ optional, from its own menu entry: brings back the **Start Now** button of the console of a stopped container or VM, hidden behind the terminal since Proxmox VE 9
* 🌐 optional, from its own menu entry: puts the **IPv4 addresses first** in the status panel of a VM or container and in its **More** window, where the guest often lists its IPv6 ones first
* 🔎 every change to the Proxmox code is a whole block matched exactly: on an unexpected file the script refuses and touches nothing
* 🤝 uninstalling takes out only its own changes, so the changes of other scripts in the same files (for example the subscription notice remover) stay in place
* 🔁 optional **APT hook** that re-applies the changes in place after a package update
* 💾 automatic **backup** before every change
* ♻️ built-in **restore** options and a full **uninstall**
* 📋 interactive menu

#### Good to know

* **Choosing a theme:** click your user name at the top right of the web interface, then **Color Theme**. The choice is stored per browser, like the stock dark theme. The default theme of the server applies to the browsers that made no choice, and to those that pick **Default** in that menu.
* **What is changed:** 18 theme files are added to `/usr/share/javascript/proxmox-widget-toolkit/themes/`, `proxmoxlib.js` gets the theme entries of the menu, the chart colors and the copy button of the notes, and `pvemanagerlib.js` gets the Logs panel button, the status panel fix and its arrow, the enlarge button of the notes (and the storage sizes and IPv4 first options when enabled). The console option changes one block of `/usr/share/pve-xtermjs/style.css`.
* **No restart needed** for the themes: `pveproxy` reads these files on every request. Changing the **default theme of the server** edits one line of `/usr/share/perl5/PVE/Service/pveproxy.pm`, which is only read at startup: the script restarts `pveproxy` then, and the web interface is unreachable for a few seconds.
* **The browser cache can hide the change.** Proxmox sends no expiry for these files, so a browser may keep the old copy of the menu. Check in a private window, then clear the site data in each browser you use.
* **Package updates** of `proxmox-widget-toolkit` and `pve-manager` put their files back: the themes stay installed but leave the menu until the script runs again, unless the APT hook is enabled. The same goes for the console option and the `pve-xtermjs` package.
* **After uninstalling**, a browser that used a Modern theme shows the stock light interface until another theme is picked in **Color Theme**.
* Theme names in the menu are in English, like the stock **Light theme** and **Proxmox Dark** entries, which Proxmox does not translate either.
* The themes are built from the official Proxmox dark theme. Their sources and the build tool are in [`sources/pve-modern-theme`](sources/pve-modern-theme).

#### Version compatibility

Checked against the official Proxmox packages: the blocks the script changes are identical in every version tested across Proxmox VE 9.0, 9.1 and 9.2 (`pve-manager` 9.0.3, 9.0.18, 9.1.1, 9.1.19, 9.2.2, 9.2.12 and 9.2.24, `proxmox-widget-toolkit` 5.0.2, 5.0.6, 5.1.0, 5.1.10, 5.2.1, 5.2.5 and 5.2.10). The block of the console option has not changed in `pve-xtermjs` since 2022, and the fix was checked in headless Chromium with the real console files of `pve-xtermjs` 5.5 and 6.0. On each of them, every change applies once, gives valid JavaScript, and is taken back to a file identical byte for byte. Proxmox VE 9.3 (`pve-manager` 9.3.1, `proxmox-widget-toolkit` 5.2.24) sizes the status panel to its content itself: the script sees it, shows that part as built in and leaves the code of Proxmox alone, when uninstalling too. The whole script was run against copies of the 9.2.24 files, and the result was checked in headless Chromium on the real web interface files with a mock API, for every accent in light, dark and auto. Proxmox VE 8 is not supported.

Not yet tested on a real Proxmox host.

On an unexpected file it stops with a clear message, creates no backup and leaves the files untouched.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-modern-theme.sh)
```

</details>

<details>
<summary><b>🔀 Nginx reverse proxy (LXC)</b></summary>

**Script:** `lxc-nginx-reverse-proxy.sh`

Installs **Nginx** inside a Debian/Ubuntu **LXC** and publishes your services in **HTTPS**, through an interactive menu:

* 📦 installs Nginx if it is missing, and prepares the files every site shares
* 🧩 takes over an **existing setup**: a file already there is never replaced
* 🧙 **wizard** for a new site, with its redirect from HTTP and a preview before anything is written
* 🔒 three certificate choices: **Let's Encrypt** for that name, **your own** certificate, or **one already set up** (a wildcard for example)
* 🔁 change the address or the port of a backend, test it, enable, disable or archive a site
* 🛑 unknown names are refused instead of landing on your first site
* 📊 dashboard with the service, the configuration and the next certificate to expire
* 🔎 every change goes through `nginx -t` and is **taken back** if it fails
* 💾 full **backup / restore** of `/etc/nginx`, and a clean **uninstall**
* 🌍 interface in **English or French**, following the system locale, English by default
* 📋 interactive menu

#### Good to know

* **Let's Encrypt** needs the DNS of the name to point to the container and port 80 to reach it from the Internet. Wildcard certificates are not requested by the script: set yours up once with **your own certificate**, the next sites offer it.
* **Backend certificates** are only checked if you say so, and then they have to come from an authority known to the system and match the address. Answer no for a self-signed one.
* **Backups** hold `/etc/nginx` only. The certificates of Let's Encrypt stay in `/etc/letsencrypt`.

#### Version compatibility

The install and the wizard were run with real traffic in clean systems on Debian 11 (Nginx 1.18), Debian 12 (Nginx 1.22) Debian 13 (Nginx 1.26), Ubuntu 22.04 (Nginx 1.18) and Ubuntu 24.04 (Nginx 1.24). The Let's Encrypt steps were run against a stand-in for certbot, not against the real service. On Nginx older than 1.19.4, unknown names are only refused on port 80. The script stops on a system without apt and systemd.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/lxc-nginx-reverse-proxy.sh)
```

> ⚠️ Run it as **root inside the target LXC** (not on the Proxmox host).

</details>

<details>
<summary><b>🧭 Dashboard: every script in one menu</b></summary>

**Script:** `pve-tools-dashboard.sh`

One menu for all the Proxmox VE host scripts of this repository, instead of running them one by one:

* 📊 shows each script with its **state** at a glance: in place or not, and whether it is **re-applied after updates**
* 🚀 **Recommended by Victor-root**: sets everything up in one go, then shows a summary of what worked
  * 🌍 default language (you choose the language, the locale and the time zone), mobile interface included
  * 🔕 subscription notice removed on desktop and on mobile
  * 🖱️ consoles in a new tab, with the middle click in the resource tree
  * 🌳 nodes opened in the resource tree, and the Logs panel collapsed
  * 🖥️ console scrollback of 100000 lines and console tab titles
  * 🎨 modern themes with the TiB sizes, Start button and IPv4 first options, then you choose the default theme
* 🔄 asks once whether all of it is **re-applied automatically after every update**
* 🔁 two entries turn the automatic re-apply **on for everything in place**, or **off everywhere**
* 📋 every script stays one entry away: it opens its usual menu, with its restore options
* ⏱️ the services that need it are restarted **once** at the end, not by every script

#### Good to know

* **Nothing is patched by the dashboard itself.** It downloads the scripts of this repository from `main` at every start, so it always runs their latest version, and lets each of them do its own work: its own checks, its own **backup** before every change, its own restore options.
* **Confirmations are asked once.** The recommended set shows what it will do and asks you to type `yes`, then the scripts run without asking again. The choices only you can make are still asked: the language, the locale, the time zone and the default theme.
* **A step that fails does not stop the others.** The summary marks it, and the messages of the script above it say why. Run that script from the dashboard menu to sort it out.
* **No reboot is done.** The language script offers one when it runs on its own; here it only reminds you to open a new session.
* The LXC scripts (WireGuard, Nginx) are not in the dashboard: they run inside a container, not on the host. Fastfetch is in the menu but not in the recommended set.
* To try a branch before it is merged, set `PVE_TOOLS_REF` to its name: the dashboard then downloads the scripts from that branch.

#### Version compatibility

Each script keeps its own compatibility and its own checks. The ones that do not support Proxmox VE 8 (the modern theme, the two mobile steps) refuse there as they do on their own, and the summary marks them as failed; this was not run against Proxmox VE 8 files. The whole recommended set, the automatic re-apply entries and the script menus were run against copies of the files of Proxmox VE 9.2 (`pve-manager` 9.2.24, `proxmox-widget-toolkit` 5.2.10, `pve-xtermjs` 6.0.0-3, `pve-yew-mobile-gui` 0.8.0), in English and French, run twice in a row, with every backup checked against the stock files.

Not yet tested on a real Proxmox host.

#### Run it directly

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/Victor-root/Proxmox-Tools/main/scripts/pve-tools-dashboard.sh)
```

</details>

---

## 📂 Repository philosophy

Each script lives as its **own file** inside the `scripts/` directory.

That means:

* you can call **one specific script** directly
* you do **not** need a global installer for everything
* each tool can evolve independently
* sharing a tool is easy with a targeted raw GitHub URL

Example layout:

```text
scripts/
├── pve-console-newtab.sh
├── pve-default-language-i18n
├── future-tool-1.sh
├── future-tool-2.sh
└── ...
```

---

## 🔒 Safety notes

Some tools in this repository may modify Proxmox files or behavior.

Before using any script:

* read what it does
* keep an active **root SSH session** open
* make sure you understand the rollback path
* prefer testing on a non-critical node first

When relevant, scripts in this repository should:

* create backups before changes
* fail safely if expected patterns are not found
* avoid destructive behavior by default

### ⏳ About the pveproxy restart

Most scripts that change the web interface restart `pveproxy` at the end, and a script that does not need it says so. That restart can take up to a minute: on start Proxmox refreshes the cluster certificates (`pvecm updatecerts`), and on a first run it may also refresh the appliance template list.

The web interface stays unreachable during that time, and the script looks frozen while it waits. This is expected. Let it finish rather than interrupting it, and reload the page with **Ctrl+Shift+R** once it is done. If the old behaviour is still there, check in a private window: a browser can keep an old copy of a file for days.

---

## 🎯 Project goals

This repo is intended to become a practical **Proxmox utility hub**, for example:

* UI enhancements
* backup helpers
* audit / health-check scripts
* storage / ZFS helpers
* cluster helpers
* networking helpers
* quick-fix admin tools

The main idea is not to build a huge framework.

The idea is to keep things:

* simple
* useful
* modular
* easy to launch

---

## 🤝 Contributing

Ideas, fixes, and improvements are welcome.

Good contributions are usually:

* focused on one real problem
* easy to understand
* safe to test
* easy to remove or rollback

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request: what a good one looks like, and what is expected when AI is involved (welcome, as long as it is not one prompt and one pull request).

Working with an AI assistant? Ask it to read [AGENTS.md](AGENTS.md) first: it describes the whole method and quality bar for adding a script, on the script side and on the website side.

---

## 📄 License

This repository is published under the **GNU Affero General Public License v3.0**.
The full text is in [LICENSE](LICENSE).

You can use, study, change and share these scripts, as long as what you share
stays under the same license and keeps the credit.

---

## 📜 Disclaimer

These scripts are provided as-is.

Use them carefully, review them before running them, and test them in your own environment.

---

## ⭐ Why this repo exists

Because Proxmox is great, but there are always a few small things that can be made faster, cleaner, or less annoying with the right script.

This repository exists to collect those improvements in one place.
