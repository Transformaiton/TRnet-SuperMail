<!--
Written by Transformaiton.com (2026) for customers of this public copy.
The program is MailCraft, copyright (c) 2026 Zinadin Zidan and the MailCraft
contributors, under the MIT License or the Apache License, Version 2.0.
See ../NOTICE, ../LICENSE-MIT and ../LICENSE-APACHE.
Transformaiton.com is not affiliated with or endorsed by the original authors.
-->

# Install MailCraft

This page is the step-by-step install for [MailCraft by Transformaiton.com](../README.md). The program is the original MailCraft. These steps were written by Transformaiton.com.

You can install a build published by the original project, or compile this repository. Either way the program is free of a license fee. You need an email account you already have. You do not need an API key for password sign-in.

## Before you start

- A computer running Windows, macOS, Linux or FreeBSD, with a graphical desktop for the window.
- Disk space for the program and for a local copy of the mail you want offline.
- Your email address and password, or an app password when the host requires one (Gmail does).
- An internet connection for the first sync, and for downloading a compiler if you build from source.

The version of the source in this repository is 0.44.0 (`Cargo.toml`).

## Way A. Install a published build

The original MailCraft project publishes installers. Transformaiton.com does not build or host those files. They are on the original project's releases page:

[https://github.com/ZIDAN44/mailcraft/releases](https://github.com/ZIDAN44/mailcraft/releases)

1. Open that page and choose the latest release.
2. Download the file that matches your system. The names look like this:
   - **Windows:** an `.msi` installer, or a portable `.zip`.
   - **macOS:** a `.dmg`.
   - **Linux:** an AppImage, a `.deb`, an `.rpm`, a Flatpak, or a `.tar.gz`. The architecture is in the file name (`x86_64`, `aarch64`).
   - **FreeBSD:** a tarball.
3. Install it:
   - **Windows `.msi`:** double-click the file and follow the installer. MailCraft appears in the Start menu.
   - **Windows portable zip:** unzip it to a folder you can write to. Run `mailcraft.exe` inside it. To keep data beside the program, the zip already includes the portable marker described under [A portable copy](#a-portable-copy).
   - **macOS:** open the `.dmg` and drag MailCraft to Applications. macOS may ask you to confirm an app that came from the internet before it opens.
   - **Linux AppImage:** in a terminal, in the folder that contains the file:

     ```bash
     chmod +x mailcraft-*-linux-*.AppImage
     ./mailcraft-*-linux-*.AppImage
     ```

   - **Linux `.deb`:** `sudo apt-get install ./mailcraft-*linux-*.deb` (or open the file in your software installer).
   - **Linux `.rpm`:** install it with `dnf`, `zypper` or `rpm`, the same way you install other local packages.
   - **Linux Flatpak file:** install that file with `flatpak install` on the path you downloaded. This is the Flatpak attached to the release, not a separate store listing.
   - **Linux `.tar.gz`:** unpack it and run the `mailcraft` program from its `bin` directory.
   - **FreeBSD:** unpack the tarball and run the program. The runtime libraries are listed under [Linux and FreeBSD libraries](#linux-and-freebsd-libraries).
4. Start MailCraft. Continue with [Everyday use](USAGE.md).

### Linux and FreeBSD libraries

The program loads its windowing and graphics libraries when it starts. On Debian and Ubuntu the package depends on `libc6`, `libgcc-s1`, `libxkbcommon0`, and either `libvulkan1` or `libegl1`. It also recommends:

- `libwayland-client0`
- `libx11-6`, `libx11-xcb1`, `libxcursor1`, `libxi6`, `libxrandr2`
- `libxkbcommon-x11-0` (required in practice on X11 and XWayland; without it the window often never opens)
- `mesa-vulkan-drivers`
- `xdg-desktop-portal`, `xdg-utils`
- A Secret Service provider for saved passwords: GNOME Keyring, KWallet, or KeePassXC

On FreeBSD the matching runtime packages are `libxkbcommon`, `libX11`, `mesa-libs` and `vulkan-loader`.

If the window still does not appear, install `libxkbcommon-x11` and a Vulkan or EGL driver, then start MailCraft again from a terminal so you can read any line it prints. Add `--log` to also write the log to the terminal:

```bash
mailcraft --log
```

## Way B. Build this copy from source

Build this when you want the sources in this repository, or when you want to set a Microsoft or Google client id yourself ([docs/oauth.md](oauth.md)).

### 1. Install Rust

Install Rust 1.98 or newer with [rustup](https://rustup.rs/). Check it:

```bash
rustc --version
```

The version must be 1.98 or higher. This tree sets `rust-version = "1.98"` and uses Rust edition 2024.

### 2. Install a C toolchain and, on Linux, the developer libraries

The project's own CI installs these Linux packages before it builds:

```bash
sudo apt-get update
sudo apt-get install -y build-essential pkg-config cmake \
  libxkbcommon-dev libwayland-dev libx11-dev libxrandr-dev libxi-dev libgl1-mesa-dev
```

Also install `libxcursor-dev` and `libxkbcommon-x11-0` so the window can open on X11 after the build.

- **macOS:** install the Xcode command line tools (`xcode-select --install`), then rustup.
- **Windows:** install rustup. The `windows` crate in this program links with Microsoft's C++ build tools. When the Rust installer offers the Visual Studio C++ workload, accept it.
- **FreeBSD:** a C compiler, `pkgconf`, `cmake`, and the runtime libraries named above, as development packages where the ports system splits them.

### 3. Get this repository

```bash
git clone https://github.com/Transformaiton/mailcraft.git
cd mailcraft
```

The build downloads libraries from crates.io and from the git revisions pinned in `Cargo.toml`. Those addresses are part of the build. Leave them as they are:

- `https://github.com/storytold/craft-libs` (shared Craft libraries, one pinned revision)
- `https://github.com/storytold/egui.git` (the interface toolkit pin)
- `https://github.com/storytold/winit.git` (the windowing pin)

A full compile needs a few gigabytes of disk for the downloaded sources and the `target` directory, and it takes a while the first time.

### 4. Build and start the sample mailbox

```bash
cargo run --release -p mailcraft -- --sample
```

`--sample` creates a local mailbox of fictional mail (addresses on `example` domains) in its own data folder. It does not ask for a password and it does not contact a mail server.

The release build is the one to keep. A debug build (`cargo build -p mailcraft`, then `./target/debug/mailcraft --sample`) starts faster to compile and is enough to check that the window opens.

The command-line client:

```bash
cargo run --release -p mailcraft-cli -- --help
```

After `cargo build --release -p mailcraft -p mailcraft-cli`, the programs are `target/release/mailcraft` and `target/release/mailcraft-cli`. Copy them somewhere on your `PATH` if you want to start them by name.

### 5. Optional: fuller English spelling

English spell-check can use the SCOWL word lists from [storytold/craft-i18n](https://github.com/storytold/craft-i18n). That checkout is optional. The commit to use is the one named in `craft-i18n.rev` in this repository.

```bash
git clone https://github.com/storytold/craft-i18n ../craft-i18n
git -C ../craft-i18n checkout "$(cat craft-i18n.rev)"
CRAFT_I18N_DIR="$PWD/../craft-i18n" cargo run --release -p mailcraft -- --sample
```

`CRAFT_I18N_DIR` must be an absolute path. Without it, MailCraft still builds, and English uses a smaller word list that ships inside the spell-check library. Only English is embedded (`CRAFT_PROOF_EMBED=en`). This project does not download extra language packs.

### 6. Optional: Microsoft or Google browser sign-in

Set the client ids in the environment before you build or before you start the program. The names and the registration steps are in [oauth.md](oauth.md). With none of them set, password and app-password sign-in still work.

### 7. Optional: the browser build

The web build is a static site and speaks **JMAP accounts only**. Building it needs the `wasm32-unknown-unknown` target and `trunk`:

```bash
rustup target add wasm32-unknown-unknown
cargo install trunk --locked
cd apps/mailcraft-web
trunk serve
```

Open the local page it prints, and add `?sample` to see the sample mailbox. Putting the built files on your own site is described in [hosting the web build](../packaging/web/README.md).

## A portable copy

Put an empty file named `portable.txt` (or `MailCraft.portable`) in the same folder as the program. On macOS, put it beside the `.app` bundle, not inside it.

MailCraft then keeps its data in a `MailCraftData` folder next to the program, which suits a USB stick. Passwords are not written into that folder. Each start asks for them again, unless **Remember on this computer** was ticked, which stores that password in the system keychain of that computer. Another computer asks again.

## Where the installed program keeps data

| | Folder |
|---|---|
| Windows settings | `%APPDATA%\MailCraft` |
| macOS settings | `~/Library/Application Support/MailCraft` |
| Linux settings | `~/.local/share/mailcraft`, or `$XDG_DATA_HOME/mailcraft` |
| Mail, contacts, calendars | `MailCraft Files` in Documents, one `.mailcraft` file per account |
| A folder you choose | `--data DIR`, or the environment variable `MAILCRAFT_DATA` |
| Portable | `MailCraftData` beside the program |

**File › Options › Data files** shows the two folders and can open each one.

## If the build fails

- **`rustc` is older than 1.98.** Install a newer toolchain with rustup (`rustup update stable`) and run `cargo +stable`, or set that toolchain as the default.
- **A missing `X11` or `xkbcommon` package on Linux.** Install the packages in step 2, then run the build again. Cargo continues from what it already compiled.
- **A git dependency did not download.** The build needs access to GitHub for the three `storytold` repositories named above, and to crates.io. Retry when the network is available. Do not delete those URLs from `Cargo.toml`.
- **The program compiled and the window never opened.** Install the runtime libraries under [Linux and FreeBSD libraries](#linux-and-freebsd-libraries), including `libxkbcommon-x11`. Start with `mailcraft --log`.
- **Out of memory while compiling.** Run `cargo build -p mailcraft -j 2` so the compiler uses fewer parallel jobs. The first build is the heavy one.
- **You are behind a company proxy.** Configure `git` and Cargo to use that proxy the same way your other tools do, then retry. MailCraft itself has no separate key to enter.

When the window is up, go to [Everyday use](USAGE.md). Questions about this copy: [info@transformaiton.com](mailto:info@transformaiton.com).
