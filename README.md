# My Linux Setup

> **Scope:** These instructions apply only to **GNOME-based Linux desktop environments**. They do not apply to KDE Plasma: Plasma provides the desktop features and customization options this setup needs internally, without adding extensions or other extras.

This repository is a personal, repeatable blueprint for setting up my Linux desktop. Fill in the placeholders as decisions are made, then follow the completed steps when installing Linux on a new machine.

## Desktop reference

The screenshot below shows the desktop this setup is based on. Update it when the desired desktop changes.

![GNOME desktop setup reference](media/Screenshot%20From%202026-11-29%2020-58-33.png)

## 1. Installation details

- **Distribution and edition:** Prefer an Ubuntu LTS release for its wide software availability and `.deb` package support. Fedora Workstation is an alternative. Record the chosen distribution and release here.
- **Installation image/source:**
- **Installer choices:** <!-- disk layout, encryption, user account, and other choices -->
- **Hardware notes:** <!-- graphics, Wi-Fi, printer, or other device requirements -->

## 2. First boot

1. Connect to the network and complete any initial setup prompts.
2. Install available system updates:
   ```sh
   # Add the update command for this distribution
   ```
3. Install required firmware, graphics drivers, or device support:
   ```sh
   # Add commands and note any reboot requirements
   ```

## 3. Enable Flatpak and Flathub

For Ubuntu and related distributions, set up Flatpak and Flathub by following the [official setup guide](https://flathub.org/en/setup).

## 4. Essential applications

During Linux installation, choose the full or additional-software option when offered, including office software and third-party drivers. This should install LibreOffice and the bundled utilities up front.

### Applications

Install entries marked **Flatpak** through the software center using Flathub.

- [Android Studio (Flatpak)](https://flathub.org/en/apps/com.google.AndroidStudio)
- [Brave Browser](https://brave.com/download/)
- [ChatGPT / Codex](https://learn.chatgpt.com/docs/linux/linux-app)
- [Chromium (Flatpak)](https://flathub.org/en/apps/org.chromium.Chromium)
- [DBeaver Community Edition (Flatpak)](https://flathub.org/en/apps/io.dbeaver.DBeaverCommunity)
- [Docker Desktop](https://docs.docker.com/desktop/setup/install/linux/)
- [GNOME Extensions (Flatpak)](https://flathub.org/en/apps/org.gnome.Extensions)
- [GNOME Tweaks](https://gitlab.gnome.org/GNOME/gnome-tweaks)
- [Insomnia (Flatpak)](https://flathub.org/en/apps/rest.insomnia.Insomnia)
- [LocalSend](https://localsend.org/download)
- [MongoDB Compass](https://www.mongodb.com/try/download/compass)
- [OBS Studio (Flatpak)](https://flathub.org/en/apps/com.obsproject.Studio)
- [Obsidian (Flatpak)](https://flathub.org/en/apps/md.obsidian.Obsidian)
- [Planify (Flatpak)](https://flathub.org/en/apps/io.github.alainm23.planify)
- [Super Productivity (Flatpak)](https://flathub.org/en/apps/com.super_productivity.SuperProductivity)
- [Termius (Flatpak)](https://flathub.org/en/apps/com.termius.Termius)
- [Thunderbird](https://www.thunderbird.net/en-US/download/) (if no email client is included)
- [Visual Studio Code](https://code.visualstudio.com/download)
- [Zed](https://zed.dev/download)

### Visual Studio Code configuration

The current user settings, keyboard shortcuts, and extension IDs are saved in [`config/vscode/`](config/vscode/). From the repository root, restore them after installing VS Code:

```sh
mkdir -p ~/.config/Code/User
cp config/vscode/settings.json ~/.config/Code/User/settings.json
cp config/vscode/keybindings.json ~/.config/Code/User/keybindings.json
xargs -r -n 1 code --install-extension < config/vscode/extensions.txt
```

GNOME Tweaks is not available on Flathub; install it from the distribution's software center or package repository.

### Chrome extensions

Reinstall these from the [Chrome Web Store](https://chromewebstore.google.com/). Versions are recorded from the current browser inventory.

| Extension | Version | Chrome Web Store ID |
| --- | --- | --- |
| [AdBlock — block ads across the web](https://chromewebstore.google.com/detail/gighmmpiobklfepjocnamgkkbiglidom) | 6.55.0 | `gighmmpiobklfepjocnamgkkbiglidom` |
| [AdGuard AdBlocker](https://chromewebstore.google.com/detail/bgnkhhnnamicmpeenaelnjfhikgbkllg) | 5.5.4.83 | `bgnkhhnnamicmpeenaelnjfhikgbkllg` |
| [Awesome Screen Recorder & Screenshot](https://chromewebstore.google.com/detail/nlipoenfbbikpbjkfpfillcgkoblgpmj) | 4.4.45 | `nlipoenfbbikpbjkfpfillcgkoblgpmj` |
| [Clear Cache](https://chromewebstore.google.com/detail/cppjkneekbjaeellbfkmgnhonkkjfpdn) | 2.5.2-build.6 | `cppjkneekbjaeellbfkmgnhonkkjfpdn` |
| [daily.dev](https://chromewebstore.google.com/detail/jlmpjdjjbgclbocgajdjefcidcncaied) | 3.47.27 | `jlmpjdjjbgclbocgajdjefcidcncaied` |
| [Fake Filler](https://chromewebstore.google.com/detail/bnjjngeaknajbdcgpfkgnonkmififhfo) | 4.1.0 | `bnjjngeaknajbdcgpfkgnonkmififhfo` |
| [GNOME Shell integration](https://chromewebstore.google.com/detail/gphhapmejobijbbhgpjhcjognlahblep) | 12.1 | `gphhapmejobijbbhgpjhcjognlahblep` |
| [JSON Formatter](https://chromewebstore.google.com/detail/bcjindcccaagfpapjjmafapmmgkkhgoa) | 0.10.2 | `bcjindcccaagfpapjjmafapmmgkkhgoa` |
| [Plasma Integration](https://chromewebstore.google.com/detail/cimiefiiaegbelhefglklhhakcgmhkai) | 2.2.1 | `cimiefiiaegbelhefglklhhakcgmhkai` |
| [React Developer Tools](https://chromewebstore.google.com/detail/fmkadmapgofadopljbjfkapdkoienihi) | 8.0.0 | `fmkadmapgofadopljbjfkapdkoienihi` |
| [Session Buddy — Tab & Bookmark Manager](https://chromewebstore.google.com/detail/edacconmaakjimmfgnblocblbcdcpbko) | 4.1.2 | `edacconmaakjimmfgnblocblbcdcpbko` |
| [Wappalyzer — Technology profiler](https://chromewebstore.google.com/detail/gppongmhjkpfnbhagpmjfkannfbllamg) | 6.12.9 | `gppongmhjkpfnbhagpmjfkannfbllamg` |
| [Web Developer, Visual CSS Editor, Utility Tools, Responsive Viewer](https://chromewebstore.google.com/detail/pgnebnklebakipgkbckfbennpcjepdkh) | 0.0.5.17 | `pgnebnklebakipgkbckfbennpcjepdkh` |

Plasma Integration is included in the inventory but applies only to KDE Plasma.

### Development tools

- [OpenCode CLI](https://opencode.ai/terminal)
- [OpenCode Desktop](https://opencode.ai/download)
- [Warp Terminal](https://www.warp.dev/download)

### Node.js

Install [Node.js](https://nodejs.org/en/download/) using NVM so multiple Node.js versions can be managed.

### Python

- [Python 3](https://www.python.org/downloads/)

On Debian-based distributions, install Python 3 and make `python` run Python 3 with:

```sh
sudo apt install python3 python-is-python3
```

### uv

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) to manage Python versions and project environments:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install <version>
```

## 5. Git and GitHub setup

Install [Git](https://git-scm.com/downloads/) and [GitHub CLI (`gh`)](https://cli.github.com/) from the distribution's software center or package manager.

Set your Git commit name and email. Replace the example values with your own:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Generate a GitHub SSH key using your GitHub email. Accept the default key-file path when prompted, and set a passphrase if desired:

If `~/.ssh/id_ed25519` already exists, do not overwrite it; reuse that key or choose a different filename.

```sh
ssh-keygen -t ed25519 -C "you@example.com"
```

Display the public key, then copy its output:

```sh
cat ~/.ssh/id_ed25519.pub
```

Add the copied key in [GitHub Settings → SSH and GPG keys](https://github.com/settings/keys).

Authenticate GitHub CLI and select SSH as the preferred Git protocol when prompted:

```sh
gh auth login
```

## 6. GNOME desktop configuration

Document the desktop settings to restore after installation.

- **Appearance and theme:**
- **Wallpaper:** [macOS stock wallpapers](https://4kwallpapers.com/macos-stock-wallpapers/)
- **Dock / panel:**
- **Display and scaling:**
- **Keyboard and shortcuts:**
- **Touchpad, mouse, and input:**
- **Other preferences:**

### GNOME extensions

Install the extensions below from their official GNOME Extensions pages. Check the page for GNOME Shell version compatibility, then turn on the install switch and confirm. Use the GNOME Extensions app to manage them afterward if needed.

1. [**Blur my Shell**](https://extensions.gnome.org/extension/3193/blur-my-shell/) — adds blur and glass-like effects to GNOME Shell surfaces, including the panel, dash, and overview. Use its preferences to tune the blur style and intensity.
2. [**Caffeine**](https://extensions.gnome.org/extension/517/caffeine/) — provides a toggle to prevent the screen from blanking and the system from automatically suspending while you need it to stay awake.
3. [**Clipboard Indicator**](https://extensions.gnome.org/extension/779/clipboard-indicator/) — keeps a clipboard history for text and copied images. Open its preferences to adjust history behavior.
4. [**Dhruva**](https://extensions.gnome.org/extension/9495/dhruva/) — provides a customizable dock with presets such as macOS Dock and Windows 11 Taskbar. After installing and enabling it, open Dhruva’s preferences, choose **Import** / **Import Profile**, and select [`config/dhruva_config.json`](config/dhruva_config.json) to apply this repository’s styling and settings.
5. [**GSConnect**](https://extensions.gnome.org/extension/1319/gsconnect/) — connects GNOME with a mobile phone through KDE Connect, enabling phone and desktop integration such as notifications and file sharing. Install KDE Connect on the phone, then pair it with GSConnect.

**Skip Dash to Panel.** It is disabled in the reference setup and is not part of this configuration.

## 7. Accounts, files, and backups

- **Accounts to sign in to:**
- **Files or settings to restore:**
- **Backup location and restore steps:**
- **Secrets or credentials:** <!-- Never store passwords, private keys, or tokens in this repository. -->

## 8. Optional tools and adjustments

<!-- Add optional utilities, shell configuration, development tools, or other machine-specific steps. -->

## 9. Final checks

- [ ] System updates are installed.
- [ ] Required hardware works (network, graphics, audio, and peripherals).
- [ ] Essential applications are installed.
- [ ] GNOME settings and extensions are configured.
- [ ] Accounts, files, and backups are restored.
- [ ] Reboot once and confirm the setup is ready to use.
