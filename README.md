<!--
Modifications by Transformaiton.com (2026): this README was rewritten as an
English customer guide. Original work copyright (c) 2026 Zinadin Zidan and
the MailCraft contributors, under the MIT License or the Apache License,
Version 2.0 (LICENSE-MIT, LICENSE-APACHE). See NOTICE and Credits.
Transformaiton.com is not affiliated with or endorsed by the original authors.
-->

# MailCraft by Transformaiton.com

**Modifications by Transformaiton.com.** This page was rewritten in 2026 for Transformaiton.com customers. The program is MailCraft, by [Zinadin Zidan and the MailCraft contributors](https://github.com/ZIDAN44/mailcraft). Transformaiton.com is not affiliated with or endorsed by the original authors.

MailCraft is a local-first email program for everyday mail, calendars, contacts and tasks. It talks to the mail servers you already have (IMAP, POP, SMTP, JMAP, and Exchange), keeps a copy of that mail on your computer, and works when the network is down. This repository is Transformaiton.com's public copy of that program, shared with our small-business customers.

The pictures below were taken from this copy, running `mailcraft --sample` on a desktop. Every address in them is fictional and uses an `example` domain. Nothing was sent.

<p align="center">
  <img src="docs/images/sample-inbox.png" alt="MailCraft sample mailbox in the light theme: Inbox open on Zoe Park's storyboard review, with colour-key.png attached" width="100%">
</p>

<table>
<tr>
<td width="50%"><img src="docs/images/sample-search.png" alt="Dark theme: search results for storyboard in the sample mailbox, with Sam Okafor's reply open" width="100%"></td>
<td width="50%"><img src="docs/images/sample-reply.png" alt="A reply to Zoe Park in the sample mailbox, quoting the storyboard review" width="100%"></td>
</tr>
</table>

## What it does

- **Mail in three panes.** Folders on the left, the message list in the middle, the open message on the right, with a ribbon of the usual actions. Drag a message onto a folder.
- **The accounts you already pay for.** IMAP or POP with SMTP, JMAP, and Exchange Online (Microsoft Graph) or an on-premises Exchange server (EWS). Several accounts sit in one window, including an All Inboxes view. Gmail is added with an app password. Microsoft and Google browser sign-in exists only in a build that was given a client id (see [Requirements](#requirements)).
- **A copy on disk.** Folders sync in the background. Mail you have already downloaded opens offline. Changes you make offline go to the server when you connect again.
- **Reading and writing.** Conversations, formatted mail, picture thumbnails, rich-text replies, signatures, drafts, an Outbox, Print, and Save as PDF.
- **Organizing.** Archive, flag, pin, snooze, categories, Focused and Other, rules, and Undo.
- **Search on your computer.** The search box understands `from:`, `subject:`, `has:attachment`, `is:unread` and related words, over mail that has been downloaded.
- **Calendar, tasks and people.** Day, week and month views, meeting invitations, tasks, a To-Do bar, and an address book. CalDAV and CardDAV work with a mail account or on their own (Nextcloud, Baïkal, SOGo, Radicale and other servers that speak those protocols).
- **Privacy.** MailCraft connects to the servers you configure, over TLS, with certificate checks on. Passwords stay in the system keychain. Remote pictures in a message load when you ask them to. S/MIME and OpenPGP can sign and encrypt.
- **Old Outlook data files.** You can open a `.pst` file and export an account to a `.pst`. MailCraft writes its own changes to a `.mailcraft` copy beside a `.pst` you open, and leaves the Outlook file as it was.
- **Your desktop, and a browser build.** Windows, macOS and Linux. A browser build speaks JMAP only. The window can be shown in 19 languages (English, Arabic, German, Spanish, French, Hebrew, Hungarian, Italian, Japanese, Korean, Dutch, Polish, Brazilian Portuguese, Romanian, Russian, Slovak, Turkish, Simplified Chinese and Traditional Chinese) under **File › Options › General › Language**.
- **The same actions from a script.** Every action is a command with an id. The ribbon, keyboard shortcuts, the `mailcraft-cli` program and `--cmd` run those commands.

## Small-business use cases

These are the jobs small businesses ask us about. Each one uses an account and a server you already have.

- **The shop inbox on the counter PC.** `orders@` or `info@` over IMAP, with a local copy so staff can read and file mail when the broadband drops. Sending waits in the Outbox until the line is back.
- **One window for the owner and the bookkeeper.** The business mailbox and a personal mailbox side by side, each with its own password in the system keychain.
- **Search that stays in the office.** Find a quote, an invoice or a customer's thread on the computer that holds the mail, including with `from:` and `has:attachment`.
- **The calendar you already run.** Keep meetings and contacts on the Nextcloud, SOGo or other CalDAV/CardDAV server the business already pays for, in the same window as the mail.
- **A standard reply.** Signatures and **My templates** (bank details, directions, a short answer) so quotes go out in the same words.
- **An old Outlook archive.** Open a `.pst` a previous system exported, read it, and export a mailbox to a `.pst` another program can open, without a Microsoft 365 subscription for that task.
- **A laptop on the road.** Read and file downloaded mail offline. The next sync sends the changes.
- **A paper file.** Print a message, or save it as a PDF, and put it with the job.

## Requirements

### Hardware and system

| Need | What to have |
|---|---|
| Computer | A current office PC or laptop running Windows, macOS or Linux with a graphical desktop. FreeBSD packages are built from `packaging/freebsd`. A machine that already runs a web browser is enough. |
| Graphics | The window uses the Vulkan or OpenGL support already on the machine. The graphics built into an office PC are enough. |
| Disk | A few hundred megabytes for the program, plus the size of the mail, contacts and calendars you keep offline. Leave room to spare. |
| Display | A normal desktop display. The layout is the three panes in the pictures above. |
| Network | Needed to download new mail and to send. Mail, events and contacts already on disk open with no network. |
| Account | An email account you already have. You need the address and a password or app password. Browser sign-in needs the optional client id below. |

### API keys and sign-in

Ordinary use needs **no API key** and no token from Transformaiton.com.

| Way you sign in | What you need |
|---|---|
| IMAP, POP, SMTP, JMAP, CalDAV, CardDAV, ManageSieve, with a password | The address, the password, and the server names when MailCraft does not already know them. No API key. |
| Gmail or Google Workspace | An [app password](https://myaccount.google.com/apppasswords) from the Google account. The source in this repository does not include Google browser sign-in. |
| Sign in with Microsoft, or Sign in with Google | A client id you register with that provider, supplied to the build or the running program as described in [Microsoft and Google sign-in](docs/oauth.md). MailCraft does not sell these ids. |
| This copy, compiled as it stands | Password and app-password sign-in. Outlook.com often refuses a normal mail-app password, so that mailbox needs a build that carries a Microsoft client id, or IMAP turned on at Outlook.com together with a sign-in the host accepts. |

The variables, when you choose to use them, are `MAILCRAFT_MICROSOFT_CLIENT_ID`, `MAILCRAFT_GOOGLE_CLIENT_ID` and `MAILCRAFT_GOOGLE_CLIENT_SECRET`. Details, including redirect URIs, are in [docs/oauth.md](docs/oauth.md).

### What it costs

| Item | Cost |
|---|---|
| The MailCraft program | No license fee. It is free software under the MIT License or the Apache License, Version 2.0. |
| This copy from Transformaiton.com | No charge to download or use. Writing to [info@transformaiton.com](mailto:info@transformaiton.com) does not by itself start a paid engagement. |
| Your email, calendar or contacts host | Whatever you already pay that provider (a mailbox host, Microsoft 365, Google Workspace, or a server you run). MailCraft adds no per-seat mail fee and has no cloud subscription of its own. |
| API keys | None for password sign-in. A Microsoft or Google client id, if you register one, is created in that provider's console under their terms. |
| Building from source | Your computer and a normal internet connection to download the Rust compiler and the libraries named in `Cargo.toml`. The compiler is free. |

## Install

Two ways. The full steps, including build tools and Linux libraries, are in [docs/INSTALL.md](docs/INSTALL.md).

**Installers published by the original project.** The MailCraft project publishes Windows (`.msi` and a portable zip), macOS (`.dmg`), Linux (AppImage, `.deb`, `.rpm`, Flatpak, `.tar.gz`) and FreeBSD builds on its [releases page](https://github.com/ZIDAN44/mailcraft/releases). Those files are built and published by the original project, not by Transformaiton.com. Pick the file for your system, install it the usual way for that format, and start MailCraft.

**Build this copy from source.** You need Rust 1.98 or newer, a C toolchain, and on Linux the libraries listed in [docs/INSTALL.md](docs/INSTALL.md). From this repository:

```bash
cargo run --release -p mailcraft -- --sample
```

`--sample` opens a local fictional mailbox and does not touch a real account. Drop `--sample` when you are ready to add your own.

To keep data beside the program (a USB stick, a shared PC), put an empty `portable.txt` file next to the program. Data then lives in a `MailCraftData` folder beside it. Passwords are still kept in the system keychain when you choose **Remember on this computer**; a portable copy otherwise asks again at each start.

## Quick start

The longer tour is [docs/USAGE.md](docs/USAGE.md).

1. Start MailCraft with `--sample`. You will see mail for Riley Moreno at `riley@studio.example`, including "Storyboard review on Thursday" and a note from Print Shop. Nothing there is a real person or a real business.
2. Open a message in the list. Reply, forward, or file it with Archive, Delete or Move to. Undo is available for actions that can be undone.
3. When you want your own mail, quit and start MailCraft again with no `--sample`. Add the account with **File › Info › Add account…**. Type the email address and the password or app password. MailCraft fills in the servers for many well-known hosts. Open **Server settings** when the host is one it does not already know.
4. Let the first sync finish. New mail arrives in the background after that. **Send / Receive** asks for a sync now.
5. Search from the box at the top. `from:zoe subject:storyboard` is the shape of a query; your own names go in the same places.

The command-line client, once it is built or installed:

```bash
mailcraft-cli --help
mailcraft-cli accounts
mailcraft-cli list
mailcraft-cli search "has:attachment"
```

It reads a password from the `MAILCRAFT_PASSWORD` environment variable or asks on the terminal. It does not store the password.

## Troubleshooting and FAQ

**The program is free. Is there a catch?** The license fee is zero. You still pay your mail host for the mailbox. Transformaiton.com does not operate a mail cloud for this program.

**Do I need an API key?** No, for a normal password or app password. See [API keys and sign-in](#api-keys-and-sign-in).

**Where is my mail stored?** Account list and settings: `%APPDATA%\MailCraft` on Windows, `~/Library/Application Support/MailCraft` on macOS, `~/.local/share/mailcraft` on Linux (or `$XDG_DATA_HOME/mailcraft`). Each account's mail, contacts and calendar: a `.mailcraft` file in **MailCraft Files** under Documents, unless you moved that folder. **File › Options › Data files** shows both folders. Another location: `--data DIR` or the `MAILCRAFT_DATA` environment variable. A portable copy uses `MailCraftData` beside the program.

**Can I read mail with no internet?** Yes, for what has already been downloaded. Sending and receiving wait until the network is back.

**Gmail says the password is wrong.** Use an app password, not the password you type on the web. Turn on 2-Step Verification, then create one at [Google app passwords](https://myaccount.google.com/apppasswords). If that page is missing, 2-Step Verification is off, the account is in Advanced Protection, or a Workspace administrator has not allowed app passwords. For a domain that is not `gmail.com`, set the servers to `imap.gmail.com` port 993 (SSL/TLS) and `smtp.gmail.com` port 465 (SSL/TLS), with the full address as the user name.

**Outlook.com or Microsoft 365 will not take the password.** Hosts in that family often refuse a password typed into a mail program. A build with Microsoft sign-in (a client id, [docs/oauth.md](docs/oauth.md)) opens the browser instead. On Outlook.com you can also turn IMAP on under **Settings › Mail › Forwarding and IMAP**. A work or school account may show **Need admin approval**; an administrator of that organization has to approve the sign-in. This source tree, built with no client id, has password sign-in only.

**The window does not open on Linux.** Install the runtime libraries, especially `libxkbcommon0` and a Vulkan or EGL driver, and on X11 also `libxkbcommon-x11-0`, X11, Xcursor, Xi and Xrandr. The package names are in [docs/INSTALL.md](docs/INSTALL.md). A missing `libxkbcommon-x11` is a common cause of a window that never appears under X11.

**Pictures in a message are missing.** Remote pictures stay unloaded until you choose **Show pictures** for that message.

**I copied the data folders and the password is gone.** Passwords are not in those folders. MailCraft asks for each one again on a new computer. That is intentional.

**A backup might not open.** Copy the settings folder and **MailCraft Files** while MailCraft is quit (**File › Exit**). A copy taken while it is writing can be incomplete. To restore, put both folders back before the next start.

**I need the program on a USB stick.** See portable mode in [docs/INSTALL.md](docs/INSTALL.md).

**Who made the installers on the releases page?** The original MailCraft project, at [github.com/ZIDAN44/mailcraft](https://github.com/ZIDAN44/mailcraft). Transformaiton.com publishes this source copy and these guides.

**Who supports this copy?** Transformaiton.com. See the next section.

More on sign-in failures: [docs/oauth.md](docs/oauth.md). Keyboard shortcuts of your own: [docs/keyboard.md](docs/keyboard.md).

## Built and supported by Transformaiton.com

Transformaiton.com is an AI consultancy for small businesses. We share MailCraft with our customers as a mail program they run on their own computers.

- Website: [https://transformaiton.com/](https://transformaiton.com/)
- Email: [info@transformaiton.com](mailto:info@transformaiton.com)
- GitHub: [https://github.com/Transformaiton](https://github.com/Transformaiton)

For help with this copy (installing it, adding an account, or fitting it into a small-business setup), write to [info@transformaiton.com](mailto:info@transformaiton.com).

An assistant on the same computer can read mail through MailCraft's local MCP server after you turn that on under **File › Options › AI agents**. It is off until you enable it. How it works is in [docs/mcp.md](docs/mcp.md). That server is on your machine. It is not a hosted Transformaiton.com product, and it does not add an API key.

## Credits

MailCraft was written by **Zinadin Zidan and the MailCraft contributors**.

- Original project: [https://github.com/ZIDAN44/mailcraft](https://github.com/ZIDAN44/mailcraft)
- Copyright (c) 2026 Zinadin Zidan and the MailCraft contributors

This repository is Transformaiton.com's public copy. **Transformaiton.com is not affiliated with or endorsed by Zinadin Zidan or the MailCraft contributors.**

The program is built on [mail-parser](https://github.com/stalwartlabs/mail-parser), [mail-builder](https://github.com/stalwartlabs/mail-builder), [imap-proto](https://github.com/djc/tokio-imap), [rustls](https://github.com/rustls/rustls), [html2text](https://github.com/jugglerchris/rust-html2text), [hayro](https://github.com/LaurenzV/hayro) and [egui](https://github.com/emilk/egui). `.pst` files go through MailCraft's own crate, written from Microsoft's published specification.

Microsoft Outlook is a trademark of Microsoft. MailCraft is not affiliated with Microsoft and uses none of its code, icons or assets.

## License

MailCraft is dual-licensed under the MIT License **or** the Apache License, Version 2.0. You may use it under either license.

- [LICENSE-MIT](LICENSE-MIT) — Copyright (c) 2026 Zinadin Zidan and the MailCraft contributors
- [LICENSE-APACHE](LICENSE-APACHE) — Apache License, Version 2.0

Both license files are the original texts and are unchanged. There was no upstream `NOTICE` file. This copy adds [NOTICE](NOTICE) so the original copyright stays attached to the documentation changes, which is how the Apache License, Version 2.0, asks a distributor to mark files it changed.

Keep the copyright notice and the license text with any copy you share.

## Modifications by Transformaiton.com

In this public copy, Transformaiton.com changed customer documentation only:

| File | Change |
|---|---|
| `README.md` | Rewritten as this English customer guide. |
| `docs/INSTALL.md` | Added. Step-by-step install. |
| `docs/USAGE.md` | Added. Everyday use. |
| `docs/images/sample-inbox.png` | Added. Screenshot of this copy running the sample mailbox. |
| `docs/images/sample-reply.png` | Added. Screenshot of a reply in the sample mailbox. |
| `docs/images/sample-search.png` | Added. Screenshot of a search in the dark theme. |
| `ATTRIBUTION.md` | Rows added for the three new screenshots. |
| `NOTICE` | Added. Original copyright, plus the list of documentation changes. |

The mail program's source code is the upstream code. Behavior of the program was not changed.

## More in this repository

- [Install](docs/INSTALL.md) and [everyday use](docs/USAGE.md)
- [What each version added](CHANGELOG.md) (through 0.44.0 in this tree)
- [What comes next](ROADMAP.md) and [what's still missing](docs/gaps.md)
- [How MailCraft is built](docs/architecture.md)
- [How sync works](docs/sync.md)
- [Microsoft and Google sign-in](docs/oauth.md)
- [Keyboard shortcuts of your own](docs/keyboard.md)
- [The local MCP server](docs/mcp.md)
- [MailCraft in an organization](docs/organisations.md)
- [Hosting the web build](packaging/web/README.md)
