<!--
Written by Transformaiton.com (2026) for customers of this public copy.
The program is MailCraft, copyright (c) 2026 Zinadin Zidan and the MailCraft
contributors, under the MIT License or the Apache License, Version 2.0.
See ../NOTICE, ../LICENSE-MIT and ../LICENSE-APACHE.
Transformaiton.com is not affiliated with or endorsed by the original authors.
-->

# Use MailCraft

Everyday use of [MailCraft by Transformaiton.com](../README.md), after [install](INSTALL.md). The window described here is the original MailCraft program.

## Try the sample mailbox first

The sample mailbox is fictional mail for a studio that does not exist. Addresses use the reserved `example` domains, so nothing in it is a customer, a password, or a live server. It is the safest way to learn the window.

Start the installed program with the sample flag:

```bash
mailcraft --sample
```

From a source checkout:

```bash
cargo run --release -p mailcraft -- --sample
```

Or, with the command-line client, create the same mailbox in a data folder:

```bash
mailcraft-cli --data /tmp/mailcraft-sample sample
mailcraft-cli --data /tmp/mailcraft-sample list
```

What you should see:

- An account for **Riley Moreno**, `riley@studio.example`.
- An Inbox with a conversation **Storyboard review on Thursday** (Zoe Park, then Sam Okafor) and a message from **Print Shop** about a poster proof.
- Folders such as Drafts, Sent Items, Junk Email and Deleted Items.
- A calendar and people that belong to the same sample, including a studio calendar.

Click a message to read it. The ribbon has **Reply**, **Reply all**, **Forward**, **Archive**, **Delete** and **Move to**. Actions that can be undone offer **Undo**.

Leave the sample with **File › Exit**. Its data is kept apart from any real account you add later. Starting with `--sample` again opens that same sample data.

`--light` or `--dark` starts in that theme. The theme can also be changed in **File › Options**.

## Add your own account

1. Quit the sample, or start MailCraft with no `--sample`, so you are in your normal data folders.
2. Open **File › Info**.
3. Choose **Add account…**.
4. Type the email address and the password.
   - **Gmail and Google Workspace:** use an app password. Turn on 2-Step Verification in the Google account, create a password named MailCraft at [https://myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords), and paste those 16 letters here. The usual Google password will be refused.
   - **A host MailCraft already knows** (many large mailbox providers): the server names are filled in from the address.
   - **Your own domain or a smaller host:** open **Server settings**. You need the IMAP host (usually port 993, SSL/TLS) and the SMTP submission host (usually port 465, SSL/TLS, or port 587 with STARTTLS), plus the user name the host gave you. The same dialog can add POP, JMAP, or Exchange (Microsoft Graph or on-premises EWS) when that is what the host provides.
5. Finish the dialog and wait for the first sync. The folder list fills as the server answers. A large mailbox takes longer and needs the disk space described in the [README](../README.md#requirements).
6. Open the Inbox and read a message you recognize. Send a mail to yourself to confirm SMTP.

**Send / Receive** runs a sync immediately. After the first sync, MailCraft keeps checking in the background.

Passwords are stored in the system keychain (Windows Credential Manager, macOS Keychain, or a Secret Service such as GNOME Keyring on Linux) when you ask the program to remember them. They are not written into MailCraft's data files or into its log.

Several accounts can be added the same way. The folder list can show one account or **All Inboxes**.

Calendar and contacts only, with no mailbox: **Add account…** can be pointed at a CalDAV and CardDAV server (Nextcloud, Baïkal, SOGo, Radicale and others). Give the server address, the user name and the password that server expects.

Microsoft 365 and Outlook.com often refuse a password typed into a mail program. Browser sign-in needs a client id in the build. The steps, and what to do when a work account says **Need admin approval**, are in [oauth.md](oauth.md).

## Everyday mail

- **Read.** Select a message. Unread mail is marked in the list. Opening a message marks it read.
- **Write.** **New mail** starts a message. **Reply** and **Forward** quote the one you have open. **Save draft** keeps it in Drafts. Drafts also save on their own while you write, every few minutes, while that option is on (**File › Options › Mail**).
- **Send.** **Send** puts the message through SMTP, or through the account's send path. If you are offline, it stays in the Outbox until a later sync can send it.
- **File.** **Archive**, **Delete**, **Move to**, or drag the message onto a folder. **Report junk** files it as junk.
- **Follow up.** Flag a message, pin it, or snooze it from the ribbon. Categories color a message so a job or a customer stands out.
- **Rules.** **File › Info** includes rules for the selected account, for mail that should be filed as it arrives.
- **Signatures and templates.** A signature can be set for the account. **My templates** holds reusable pieces (bank details, a standard answer) and inserts them at the cursor.
- **Pictures in HTML mail.** Remote pictures stay unloaded until you choose **Show pictures** on that message. That is a deliberate step, so opening mail does not contact the sender's web server.
- **Print and PDF.** **Print**, or save the message as a PDF, when a job file needs a copy.
- **Search.** The box at the top searches mail that has been downloaded. Useful words:
  - `from:ada@customer.example`
  - `subject:invoice`
  - `has:attachment`
  - `is:unread`
  - a quoted phrase, `"site visit"`
  - a minus sign to exclude a word
- **Language.** **File › Options › General › Language** switches the interface. The message text stays in the language it was written in.
- **Shortcuts.** The ribbon actions have keyboard shortcuts. A `keymap.json` beside the settings can bind your own keys. The format is in [keyboard.md](keyboard.md).

## Calendar, tasks and people

The icons along the bottom of the folder pane switch between Mail, Calendar, People, Tasks and Notes.

- **Calendar** shows day, week and month. Create an event, invite guests, and answer an invitation from the message that brought it.
- **Tasks** are lists you can tick off, including lists synced from a CalDAV server that has them (Nextcloud Tasks, SOGo, and others).
- **People** is the address book. Cards sync with CardDAV when that server is configured. A contact can have a picture.
- **Notes** are pages of their own, beside the mail.

A colleague's free/busy time appears when the calendar server shares it and the account is allowed to see it.

## Offline and more than one computer

MailCraft keeps the mailbox on disk. On a laptop with no network you can read downloaded mail, file it, and write replies. Those changes sync the next time the program reaches the server.

Each computer has its own copy and its own keychain entry. Add the account on each machine. There is no Transformaiton.com account that ties them together.

## Command line

`mailcraft-cli` is the same mail store without the window. It is useful for a quick check or a small script.

```bash
mailcraft-cli accounts
mailcraft-cli sync
mailcraft-cli list --limit 20
mailcraft-cli read KEY
mailcraft-cli search "from:accounts@ has:attachment"
mailcraft-cli send --to you@yourdomain.example --subject "Test" --body "Hello"
```

`KEY` is the id printed by `list`. `sync` downloads new mail (it gives up after 15 minutes). `send` sends one message.

The password comes from the environment variable `MAILCRAFT_PASSWORD`, or from a prompt on the terminal. The CLI does not save it.

`mailcraft-cli commands` prints every command id as JSON. `mailcraft-cli run ID '{"json":"params"}'` runs one command against the local store. Changes to mail are sent to the server on the next `sync`.

The desktop program accepts the same ids at startup:

```bash
mailcraft --cmd 'list.open={"key":"sample:1:1:INBOX"}'
```

That example opens a folder in the sample mailbox. Your own account ids are different; `mailcraft-cli accounts` shows them.

## Back up the mail on this computer

MailCraft does not run a scheduled backup of its own. Copy two folders while MailCraft is quit (**File › Exit**):

1. The settings folder (the table in [Install](INSTALL.md#where-the-installed-program-keeps-data)).
2. **MailCraft Files** in Documents (or the folder you moved it to).

A copy taken while the program is writing can fail to open. Put both folders back in place before the next start, on this computer or another. Passwords are not in the copies, so MailCraft asks for each account again.

**File › Open & Export › Export to Outlook data file** writes a `.pst` that other mail programs can open. Opening someone else's `.pst` in MailCraft keeps MailCraft's changes in a `.mailcraft` file beside it and does not write into the `.pst`.

## Privacy habits worth keeping

- MailCraft talks to the servers you added. Certificate checks stay on. If a server's certificate is one you choose to trust by fingerprint, that choice is per server and is asked again when the certificate changes.
- Remote images and other remote content in HTML mail load only after you ask.
- An attachment opened in another program is handed over as a file in a temporary folder and removed when MailCraft closes (a file handed over in the last two minutes is left until a later close, so the other program has time to open it).
- AI assistants are off until you turn them on: **File › Options › AI agents › Let AI agents use MailCraft**. The assistant then talks to a server on this computer only. Details are in [mcp.md](mcp.md).

## When something looks wrong

| What you see | What to do |
|---|---|
| The sample mailbox, and you wanted your own mail | Exit, and start MailCraft without `--sample`. Add the account under **File › Info › Add account…**. |
| Gmail rejects the password | Use an app password, as in [Add your own account](#add-your-own-account). |
| Outlook.com rejects the password | See [oauth.md](oauth.md). IMAP may be off, or the host may require browser sign-in. |
| Folders stay empty | Wait for the first sync. Use **Send / Receive**. Check the address, the password and **Server settings**. `mailcraft-cli test` signs in and lists folders, and gives up after 60 seconds. |
| You can read but not send | Check the SMTP host, port and security (465 with SSL/TLS, or 587 with STARTTLS). Some hosts use a separate app password for SMTP. |
| Search finds nothing | Search covers mail that has been downloaded. Let sync finish, then try a single word you can see in a message. |
| The window never opens on Linux | Install `libxkbcommon-x11` and a Vulkan or EGL driver. See [Install](INSTALL.md#linux-and-freebsd-libraries). |
| A certificate warning | Read the name on the warning. A hostname or a changed certificate needs a decision from you. MailCraft does not offer a switch that turns certificate checks off for the whole program. |
| You moved PCs and passwords are missing | Expected. The keychain did not move with the files. Enter each password again. |

Support for this copy: [info@transformaiton.com](mailto:info@transformaiton.com). The original program and its issue list live at [https://github.com/ZIDAN44/mailcraft](https://github.com/ZIDAN44/mailcraft). Transformaiton.com is not affiliated with or endorsed by the original authors.
