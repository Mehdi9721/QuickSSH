# QuickSSH

**A fast, friendly SSH client for Windows that remembers your servers.**
Save a server once with an alias, then connect with a single click. No more typing the username and password into PuTTY every time.

*Built by **Mehdi**.*

<!-- Add a screenshot: save it as docs/screenshot.png and uncomment the next line -->
<!-- ![QuickSSH screenshot](docs/screenshot.png) -->

---

## Download and install (no coding needed)

1. Go to the **[Releases page](../../releases/latest)** of this repository.
2. Under **Assets**, download **`QuickSSH_0.1.0_x64_en-US.msi`**.
3. Double-click the downloaded file to install it.
4. If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. This warning appears because the installer is not code-signed. See [Why does Windows show a warning?](#why-does-windows-show-a-warning) below.
5. Open **QuickSSH** from the Start menu.

That is all. You do not need to install Rust, Node.js or any other tool to *use* the app.

**Requirements:** 64-bit Windows 10 or 11. On an older Windows 10 machine, the installer may download Microsoft's WebView2 component, so keep an internet connection for the first install.

### Optional: verify your download

In PowerShell, run this in the folder with the file and compare the result with the checksum published on the release page (if one is listed):

```powershell
Get-FileHash .\QuickSSH_0.1.0_x64_en-US.msi -Algorithm SHA256
```

---

## Quick start

1. In the left panel, fill in **Add / update server**: alias (for example `prod-web-01`), IP or hostname, port (default 22), username and password.
2. Click **Save**. The form clears and the server appears under **Saved servers**.
3. Click the server's name. QuickSSH connects and logs in automatically, and a terminal tab opens.
4. Open more servers the same way. Each gets its own tab, and all active sessions are listed under **Connected** at the top of the panel.

---

## Features

| Feature | What it gives you |
|---|---|
| **Saved servers with aliases** | Store host, port, username and password once, connect with one click. |
| **Search** | Filter your saved servers by alias as you type. |
| **Connected list** | A live list of open sessions that is always visible, with a green dot for connected and red for dropped. Click one to jump to its tab. |
| **Tabs** | Work on several servers at once. Close a tab with the ✕ on it. |
| **Real terminal** | Full colors and proper terminal resizing, so tools like `vim`, `htop` and `nano` work. |
| **Collapsible side panel** | Hide or show the whole left panel with the ☰ button or **Ctrl+B** for a bigger terminal. |
| **Light and dark themes** | Switch with the 🌓 button. Your choice is remembered. |
| **Custom text color** | Pick your own default terminal text color with the color swatch, and reset it with ↺. |
| **Toast notifications** | Small, unobtrusive messages for saved, connected, disconnected and error events. |
| **Secure password storage** | Passwords are kept in the **Windows Credential Manager**, not in a plain text file. |

---

## Where your data is stored

| What | Where |
|---|---|
| Passwords | Windows Credential Manager (Control Panel → Credential Manager → Windows Credentials). Entries contain `ssh-vault` in their name. |
| Server list (alias, host, port, username) | `%APPDATA%\com.mehdi.quickssh\hosts.json` |

Nothing is sent anywhere. QuickSSH only talks to the servers you connect to.

**Moving to another PC:** copy `hosts.json` to the same folder on the new machine. Passwords do not move with it, so re-enter them by saving each server again.

---

## Limitations (version 0.1.0)

Please read these before using QuickSSH on important systems:

- **Password login only.** SSH key files and passphrases are not supported yet.
- **No host key verification.** QuickSSH does not check whether a server's identity matches what you saw before, which is a security gap on untrusted networks. Use it on trusted networks or VPNs until this is added.
- **No SFTP or file transfer** yet.
- **Windows x64 only.**

These are planned for future versions. Contributions are welcome.

---

## Why does Windows show a warning?

Windows SmartScreen warns about installers that are not signed with a paid code-signing certificate. QuickSSH is open source and the MSI is built from the code in this repository, but it is not signed. To continue, click **More info**, then **Run anyway**. If you prefer, build the MSI yourself from source (below) so you know exactly what you are running.

---

## Uninstall

Open **Settings → Apps → Installed apps**, find **QuickSSH** and choose **Uninstall**.

To remove saved data as well, delete the folder `%APPDATA%\com.mehdi.quickssh` and remove the `ssh-vault` entries in Credential Manager.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| "Connection failed" right after clicking a server | Check the host, port and that the server is reachable (try `ping` or `Test-NetConnection host -Port 22` in PowerShell). |
| "Authentication failed" | Re-save the server with the correct username and password. The server must allow password login. |
| Server uses key-only login | Not supported yet. Enable password authentication on the server, or wait for key support. |
| Blank window or app won't start | Install the [WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/). |
| Old icon still shows after an update | Run `ie4uinit.exe -ClearIconCache`, then restart Windows Explorer. |

---

## Build from source

Only needed if you want to change the code or build the MSI yourself.

### Prerequisites (one time)

- **[Visual Studio Build Tools](https://visualstudio.microsoft.com/downloads/)** with the *Desktop development with C++* workload
- **[Rust](https://rustup.rs/)** (default install)
- **[Node.js LTS](https://nodejs.org/)**
- **[Strawberry Perl](https://strawberryperl.com/)** (needed to build the bundled OpenSSL)

Close and reopen PowerShell after installing, then check with `node -v`, `cargo -V` and `perl -v`.

### Build the MSI

```powershell
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
npm install
npx tauri icon app-icon.png
npx tauri build --bundles msi
```

The first build takes 10 to 20 minutes because Rust compiles everything from scratch. Later builds are much faster. The installer is created at:

```
src-tauri\target\release\bundle\msi\QuickSSH_0.1.0_x64_en-US.msi
```

To run the app without building an installer (handy while developing):

```powershell
npx tauri dev
```

### Use your own app icon

Replace `app-icon.png` in the project root with a square PNG (1024×1024 recommended), then regenerate the icons and rebuild:

```powershell
Remove-Item -Recurse -Force src-tauri\icons
npx tauri icon app-icon.png
npx tauri build --bundles msi
```

If the old icon still appears, run `cargo clean` inside `src-tauri` first and uninstall the previous version before installing the new MSI.

### Build errors

| Error | Fix |
|---|---|
| `perl not found` or OpenSSL build error | Install Strawberry Perl and reopen the terminal. |
| `link.exe not found` | Add the *Desktop development with C++* workload in the Build Tools installer. |
| WiX or `light.exe` error | Install the **VBSCRIPT** optional Windows feature (Settings → System → Optional features), then rebuild. |
| `failed to read and decode source image` | `app-icon.png` is missing from the project root. Add a PNG with that exact name. |

---

## Tech stack

- [Tauri v2](https://v2.tauri.app/) for the lightweight native Windows shell
- Rust with [`ssh2`](https://crates.io/crates/ssh2) for SSH connections
- [`keyring`](https://crates.io/crates/keyring) for Windows Credential Manager storage
- [xterm.js](https://xtermjs.org/) for the terminal
- Plain JavaScript with Vite for the interface

### Project layout

```
index.html            App layout and styles
src/main.js           Interface logic (tabs, themes, toasts, lists)
src-tauri/src/main.rs SSH engine, saved servers, credential storage
src-tauri/tauri.conf.json  App name, publisher, installer settings
app-icon.png          Source image for all app icons
```

---

## Publishing a release (for maintainers)

1. Build the MSI as shown above.
2. On GitHub, open **Releases → Draft a new release**.
3. Create a tag such as `v0.1.0` and give the release a title.
4. Drag `QuickSSH_0.1.0_x64_en-US.msi` into the **Attach binaries** box.
5. Optionally paste the SHA256 checksum from `Get-FileHash` into the release notes.
6. Click **Publish release**. The download link in this README now works.

---

## Roadmap

- [ ] SSH key and passphrase authentication
- [ ] Host key verification
- [ ] SFTP file browser and transfer
- [ ] Folders and tags for servers
- [ ] Import and export of the server list
- [ ] Code-signed installer

---

## Contributing

Issues and pull requests are welcome. For larger changes, please open an issue first to discuss what you would like to change.

---

## License

Released under the [MIT License](LICENSE). Add a `LICENSE` file to the repository root (GitHub can create one for you via **Add file → Create new file → name it `LICENSE`** and choose a template).

---

**QuickSSH** · built by **Mehdi**
