<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Window" width="100%">

# KCU Window

**Open an app from your Windows PC in the browser, from your phone or from another PC.**

**English** · [Português (Portugal)](README.pt-PT.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-window/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-window/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-window/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [How it works](#how-it-works)
- [Ways to use it](#ways-to-use-it)
- [What it does](#what-it-does)
- [Requirements](#requirements)
- [Install](#install)
- [Configuration (`kcu-janelas.json`)](#configuration-kcu-janelasjson)
- [Security](#security)
- [Notes](#notes)
- [Episodes](#episodes)
- [FAQ](#faq)
- [More from KCU Lab](#more-from-kcu-lab)
- [💬 Community](#-community)
- [Licence](#licence)

</details>

> **This is an idea, not a product.** It is a way to open your PC's apps on your phone. It is here for free for anyone who wants to take it and adapt it to their own setup. No support and no warranty.

Open **one app from your Windows PC in the browser**, without a remote desktop: the page shows only that app's window, and you use the app with mouse, keyboard or touch, from your phone or from another computer.

![The PC's Voice Studio open in the browser through KCU Window: only the app's window, with the KCU Window bar on top (sound, microphone, camera, files, keyboard)](img/kcu-window-voicestudio.webp)

*The PC's Voice Studio, open in the browser through KCU Window. On top, the KCU Window bar: start, sound, microphone, camera, files, paste, keyboard and settings.*

## How it works

```mermaid
flowchart LR
    subgraph aparelho["📱 Phone or laptop"]
        pag["Page in the browser<br/>video · mouse · keyboard · touch"]
        cam["Camera and microphone"]
    end

    vpn{{"🔐 HTTPS proxy<br/>(e.g. Tailscale)"}}

    subgraph pc["💻 Windows PC"]
        kj["kcu-janelas.exe<br/>only listens on 127.0.0.1"]
        app["The app<br/>(Obsidian, Voice Studio…)"]
        obs["OBS Virtual Camera"]
        cabo["Virtual audio cable"]
        pasta["📁 Downloads"]
    end

    pag <-- "WebSocket with key" --> vpn
    vpn <--> kj
    kj -- "opens and closes" --> app
    app -- "window image (H.264 or JPEG)<br/>and sound" --> kj
    kj -- "clicks and keys" --> app
    cam -- "camera" --> kj --> obs --> app
    cam -- "microphone" --> kj --> cabo --> app
    pag -. "files" .-> kj -.-> pasta
```

Each page shows **one** app. You close the tab and the app closes by itself after a few seconds.

## Ways to use it

Save each app as a bookmark or shortcut on your phone, or add one card per app to a home page such as [Homepage](https://gethomepage.dev). One tap and the app opens on the PC and appears on the phone's screen.

```mermaid
flowchart LR
    home["🏠 Homepage<br/>PC Apps group"] --> kj["🪟 KCU Window"]
    kj --> ecra["🖥️ PC screen<br/>the whole monitor, with sound"]
    kj --> dev["💻 Code<br/>Zed · OpenCode · Antigravity<br/>Freebuff · Alethe"]
    kj --> cria["🎨 Create<br/>Voice Studio · Kdenlive · ArtCraft"]
    kj --> ia["🤖 AI<br/>LM Studio"]
    kj --> notas["📝 Notes<br/>Obsidian"]
```

- **[Zed](https://zed.dev), [OpenCode](https://opencode.ai), [Antigravity](https://antigravity.google), [Freebuff](https://github.com/CodebuffAI/freebuff) and [Alethe](https://github.com/Kc1t/alethe-agents):** code and talk to agents from the sofa.
- **[Voice Studio](https://github.com/debpalash/VoiceStudio), [Kdenlive](https://kdenlive.org) and [ArtCraft](https://github.com/storytold/artcraft):** AI voices, editing and images.
- **[LM Studio](https://lmstudio.ai):** try local models.
- **[Obsidian](https://obsidian.md):** the notes.
- **PC screen (`/?app=ecra`):** the whole main monitor, for when you need more than one app. It sits next to [Chrome Remote Desktop](https://remotedesktop.google.com), for when you need more.

## What it does

- **One app per page.** Each app has its own address (`/?app=obsidian`). You can have several open at the same time, and each page always shows its own app, even when another one is in front on the PC.
- **Opens and closes the app by itself.** When you open the page, the app starts on the PC (maximised). When you close the tab, the app closes after a few seconds.
- **Smooth video.** With an NVIDIA card and `ffmpeg`, the image goes as H.264 (up to 60 FPS), decoded in the browser with WebCodecs. Without that, it uses JPEG.
- **Made for phones too.** A tap is a click, a long tap is the right button, and a two-finger pinch zooms in on the image (up to 6×). It has a button for the keyboard and another to paste text.
- **Full screen.** `/?app=ecra` shows the whole main monitor (with sound from the whole PC), instead of one app. It does not open or close anything. `"ecra": false` in the config turns it off.
- **Administrator prompts.** In full screen, the Windows administrator prompts (UAC), the lock screen and Ctrl+Alt+Del appear on the page and you accept or refuse them with the mouse and keyboard. It is optional: see [Administrator prompts](#administrator-prompts-uac).
- **Files.** Drag files onto the page (or use the Files (Ficheiros) → Send (Enviar) button) and they land in the PC's Downloads. The same panel shows the files from the PC's Downloads and Desktop; tap one to download it. The key goes in a header, and each download uses a one-time password that lasts 2 minutes.
- **Your device's camera in the app.** With [OBS Studio](https://obsproject.com) installed on the PC (it does not need to be open), the camera button sends the phone's or laptop's camera to the "OBS Virtual Camera": in the app (Chrome, Teams, Zoom, Discord…) choose that webcam. Turn the camera on in the page **before** you choose it in the app. Tap the preview to switch between the front and the back camera. `"camara": false` in the config hides the button.
- **Customisable page.** The page shows the app's real icon and an FPS counter. A side panel lets you change the colour, the background, the window fit and the quality. The choices are saved on each device.
- **Requests for a PC dashboard.** No page, for another program (for example [kcu-painel-pcs](https://github.com/KCUuLAB/kcu-painel-pcs)). All of them need the key in the `x-chave` header and an address in `permitidos`:
  - `GET /miniatura?w=480`: JPEG image of the main monitor, taken on the spot (160 to 1920 px wide).
  - `GET /estado`: CPU, memory, uptime, C: drive, NVIDIA graphics card (temperature and usage, through `nvidia-smi`) and the network card the internet goes through (type, speed and traffic).
  - `POST /desligar` and `POST /reiniciar` (in 30 s), `POST /cancelar-desligar`, `POST /suspender` and `POST /bloquear`.
  - `GET /processos`: the programs in your session that use the most CPU and memory, grouped by name.
  - `POST /terminar` (`{"nome": "...", "forcar": false}`): closes a program, first gently (like the window's X) or by force. Windows processes, security processes and KCU Window itself never show up and never close.
  - `POST /limpar`: deletes temporary files older than 3 days (the user's Temp and Windows Temp), never following folder shortcuts.
  - `/terminar` and `/limpar` only accept requests coming from the addresses in `limpar_de`. With the environment variable `KCU_JANELAS_ENSAIO=1`, the requests that shut down, close or delete are only written to the log (for testing).

## Requirements

- Windows 10/11 (uses Windows Graphics Capture and `SendInput`).
- [Rust](https://rustup.rs) to build it.
- Optional: [ffmpeg](https://ffmpeg.org) with `h264_nvenc` (NVIDIA card) for H.264 video.
- An HTTPS proxy in front, for example [Tailscale](https://tailscale.com) (`tailscale serve`). The program only listens on `127.0.0.1`.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Install

**The easy way:** download the ready-made `.exe` from the [latest release](https://github.com/KCUuLAB/kcu-window/releases/latest), extract the zip and follow the `LEIA-ME.txt`. The `.exe` is not signed, so Windows SmartScreen may warn you: *More info* → *Run anyway*.

**Or build it yourself.** The program is called `kcu-janelas.exe` (the original name, in Portuguese).

```powershell
git clone https://github.com/KCUuLAB/kcu-window
cd kcu-window
cargo build --release
```

1. Copy `target\release\kcu-janelas.exe` to a folder, for example `C:\kcu-janelas\`.
2. Copy `kcu-janelas.exemplo.json` to that folder with the name `kcu-janelas.json` and edit it (see below).
3. (Optional) Extract the app icons: `powershell -File extrair-icones.ps1 -Config C:\kcu-janelas\kcu-janelas.json`
4. Make it start **inside your Windows session**, with a scheduled task of the *Interactive* type. If it runs as a service, or is launched over SSH, the apps open without a window.

   ```powershell
   $a = New-ScheduledTaskAction -Execute 'C:\kcu-janelas\kcu-janelas.exe' -WorkingDirectory 'C:\kcu-janelas'
   $t = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
   $p = New-ScheduledTaskPrincipal -UserId $env:USERNAME -LogonType Interactive
   Register-ScheduledTask -TaskName 'KCU-Janelas' -Action $a -Trigger $t -Principal $p
   Start-ScheduledTask 'KCU-Janelas'
   ```
5. Open the HTTPS, for example with Tailscale: `tailscale serve --bg --https=3095 http://127.0.0.1:3095`
6. Open `https://<o-teu-pc>:3095/?app=obsidian#t=<a-tua-chave>`. The key goes after the `#`, so it never reaches server logs. The page keeps it in the tab.

### Administrator prompts (UAC)

Windows shows the administrator prompts, the lock screen and Ctrl+Alt+Del in a separate environment (the "secure desktop"), where only the SYSTEM account can enter. Without this step, the full screen freezes while one of these screens is open. Tools like Chrome Remote Desktop solve this with a system service. KCU Window does the same with its own `.exe`:

- `kcu-janelas.exe --guarda <config>` runs as SYSTEM (a scheduled task at PC startup) and keeps a helper alive in your session.
- The helper (`--seguro`) only listens on `127.0.0.1:3096`, asks for the same key and only shows the image and accepts mouse and keyboard **while** the secure desktop is open. In the normal environment it refuses everything.
- The page does not change: when a prompt appears, the image comes from the helper and goes back to normal by itself.

In a PowerShell window **as administrator**:

```powershell
$a = New-ScheduledTaskAction -Execute 'C:\kcu-janelas\kcu-janelas.exe' -Argument '--guarda C:\kcu-janelas\kcu-janelas.json' -WorkingDirectory 'C:\kcu-janelas'
$t = New-ScheduledTaskTrigger -AtStartup
$p = New-ScheduledTaskPrincipal -UserId 'NT AUTHORITY\SYSTEM' -LogonType ServiceAccount -RunLevel Highest
$s = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -RestartCount 999 -RestartInterval (New-TimeSpan -Minutes 1)
Register-ScheduledTask -TaskName 'KCU-Janelas-Seguro' -Action $a -Trigger $t -Principal $p -Settings $s
Start-ScheduledTask 'KCU-Janelas-Seguro'
```

To turn it off: `Unregister-ScheduledTask KCU-Janelas-Seguro -Confirm:$false` and close any `kcu-janelas.exe` that is left running.

**Important:** this task runs the `.exe` as SYSTEM, so its folder can only be changed by administrators (for example `C:\Program Files\...`, or remove write access from normal users). If a normal account can swap the `.exe`, it gets SYSTEM. Also protect the key file: whoever knows the key can approve administrator prompts.

## Configuration (`kcu-janelas.json`)

```json
{
  "porta": 3095,
  "chave": "troca-isto-por-uma-chave-longa-e-aleatoria",
  "permitidos": ["100.64.0.10"],
  "inicio": "https://o-teu-painel.exemplo",
  "ffmpeg": "C:\\ffmpeg\\bin\\ffmpeg.exe",
  "apps": {
    "obsidian": {
      "nome": "Obsidian",
      "exe": "C:\\Users\\<tu>\\AppData\\Local\\Programs\\Obsidian\\Obsidian.exe",
      "processo": "Obsidian.exe"
    }
  }
}
```

| Field | What it is |
|---|---|
| `porta` | Local port (only `127.0.0.1`). |
| `chave` | Access password, at least 16 characters. Alternatively, `"segredos": {"ficheiro": "...", "campo": "..."}` reads it from another JSON file. |
| `permitidos` | IPs that can get in (the last one in the `X-Forwarded-For` that the proxy adds). |
| `inicio` | Optional: address for the page's "Start" button. |
| `ffmpeg` | Optional: path to `ffmpeg.exe` with NVENC. Without it, the video goes as JPEG. |
| `apps.<id>.processo` | Process name (`Obsidian.exe`) or full path, to tell apart programs with the same name. |
| `apps.<id>.fechar` | `false` to never close the app when leaving the page (for example, apps with terminals at work). |
| `limpar_de` | Optional: addresses that can ask for `/terminar` and `/limpar` (for example, only your dashboard's server). Empty = nobody. |

The config sits next to the `.exe`, or at the path in the `KCU_JANELAS_CONFIG` environment variable. The log (`kcu-janelas.log`) and the icons (`kcu-janelas-icones\<id>.png`) go in the same folder as the config.

## Security

- It only listens on `127.0.0.1`. Anyone coming from outside goes through your HTTPS proxy, has to be in `permitidos` and has to know the `chave`.
- Whoever gets in controls the app as if they were sitting at the PC. Use a strong key and do not expose this to the open internet: prefer a private network like Tailscale.
- With the [administrator prompts](#administrator-prompts-uac) turned on, whoever has the key can also accept administrator prompts and type on the lock screen, as in Chrome Remote Desktop with the PIN. The SYSTEM helper only listens on `127.0.0.1` and only acts while the secure desktop is open.
- Whoever has the key can also shut down, restart, suspend or lock the PC through the dashboard requests. Closing programs and deleting temporary files also needs an address in `limpar_de`.

## Notes

- Apps built with Electron or WebView2 start with options that stop them from ceasing to draw when another window covers them.
- Keyboard and mouse reach the app by bringing its window to the front. With two people using different apps at the same time, they compete for the front window.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Episodes

The YouTube series shows the tool being used and improved with no cuts. Each episode has a version of the code (`ep01`, `ep02`…) so you can see exactly what appeared in the video.

| Ep. | Video | Code | What changed |
|---|---|---|---|
| 00 | *coming soon* | [ep00](../../tree/ep00) | First public version |

What changed in each version is in the [CHANGELOG](CHANGELOG.md).

## FAQ

**Does it work on Mac or Linux?**
KCU Window itself is only for Windows 10/11. For the Mac there is a small version that shows the whole screen and lets you use the mouse and keyboard: it is in the [`mac/`](mac) folder. Linux, no. On the viewing side, any modern browser works (phones included).

**Do I need an NVIDIA card?**
No. Without one the video goes as JPEG: it works, but less smoothly.

**Can I open this to the internet?**
You should not. Use a private network like Tailscale. Whoever gets in controls the app as if they were sitting at the PC.

**The app opens without a window.**
The program is running outside your Windows session (as a service or over SSH). Use the *Interactive* scheduled task from step 4.

**The camera does not show up in the app.**
Turn the camera on in the page **before** you choose the "OBS Virtual Camera" in the app.

**I have an idea or a question.**
Go to the [Discussions](https://github.com/orgs/KCUuLAB/discussions). Ideas that go in appear in the CHANGELOG with your name.

## More from KCU Lab

Other tools at [github.com/KCUuLAB](https://github.com/KCUuLAB) and the videos on [YouTube](https://www.youtube.com/@KCUuLab).

## 💬 Community

| | |
|---|---|
| 💬 **[KCU Estúdio Discord](https://discord.gg/PB48nVT9Ze)** | Chat, ask questions and get private help by ticket. |
| 💡 **[Ideas on GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Suggest improvements: the good ones go in, with your name. |
| ▶️ **[KCU Lab on YouTube](https://www.youtube.com/@KCUuLab)** | Full videos, from start to finish, with no cuts. |

<div align="right">

[![][voltar]](#readme-top)

</div>

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): you can use, study, change and share this **for personal, non-commercial use**. Selling, reselling or using this in a business needs permission: talk to us on Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Brand and images:** the KCU name, the logos and the product images belong to KCU Lab, all rights reserved. The licence covers only the code and the documentation. See [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/BACK_TO_TOP-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Store-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-window?style=flat-square&labelColor=black&color=E2B04A&label=updated
