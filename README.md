<div align="center">

# OASys

**Operative Agentic System**

Deterministic agentic programs. The program owns the loop; the model is one instruction.
Your machine, your keys.

[Download](https://github.com/WorldSlice/OASys-Releases/releases/latest) &nbsp;|&nbsp; [Web app](https://oasys.run)

[![OASys in motion](.github/media/hero.gif)](https://oasys.run)

[![Watch the demo](.github/media/demo-poster.jpg)](.github/media/demo.mp4)

<sub>▶ Click the poster to play the demo, or watch it live at [oasys.run](https://oasys.run).</sub>

</div>

---

This repository publishes the **OASys desktop app**: installers for every platform and the signed
bundles the app uses to update itself. It holds binaries only.

## What the desktop app adds

The web app at [oasys.run](https://oasys.run) runs your devices in the cloud. The desktop app runs
them **on your machine**:

- **Local models and files.** Devices reach your local LLM servers (Ollama and others) and your
  working folders, which never leave the machine.
- **Lend your machine to your org.** Connect it in one click from *Runtimes*; each device chooses
  where it runs, and nothing is shared until you lend it.
- **Same account, same devices.** Sign in with your OASys account; what you build in the browser is
  here too.

## A look inside

One support-triage Device, four views of the same source. The model labels the ticket; the program
routes it.

**Interactive** — the Device's own screen. Widgets observe execution and hold no data.

![Interactive view](.github/media/interactive.png)

**Visual** — pages, lines and cells on the grid, each cell showing its last value.

![Visual view](.github/media/visual.png)

**Textual** — the `.os` source that both other views compile from.

![Textual view](.github/media/textual.png)

**Run log** — every run, a per-cell timeline, and the typed input/output of the AI cell.

![Run log](.github/media/run.png)

**Evals** — pass rate per metric across benchmarked Devices.

![Evals](.github/media/evals.png)

## Install

Download the file for your platform from the
[latest release](https://github.com/WorldSlice/OASys-Releases/releases/latest).

| Platform | File |
| --- | --- |
| macOS, Apple Silicon | `OASys_<version>_aarch64.dmg` |
| macOS, Intel | `OASys_<version>_x64.dmg` |
| Windows | `OASys_<version>_x64-setup.exe` (or `.msi`) |
| Linux | `OASys_<version>_amd64.AppImage` (or `.deb`) |

**First launch.** The installers are not notarized yet, so the operating system asks once:

- **macOS:** if it says the app cannot be opened, go to *System Settings > Privacy & Security* and
  click **Open Anyway**.
- **Windows:** on the SmartScreen prompt, click **More info > Run anyway**.

## Updates

You install once; after that OASys keeps itself current.

- **On launch** it checks for a new version and asks: **Update now** or **Later**.
- **While it is open** it checks every few hours and shows **Restart to update** in the sidebar. It
  never restarts by itself, so runs on your machine are not cut off.
- **Every update is verified** against the signing key built into the app before it is installed.
  A bundle that fails the check is discarded.

You can also check by hand from the app menu or from *Runtimes*.

<details>
<summary>Verify a download yourself</summary>

Each update bundle ships with a `.sig` file signed with this minisign public key:

```
RWRwyECSYik2Iu7/8Q123/T9SNNbCrGBRbN59c7nH1PMMjsTRrnR7PJc
```

</details>

## Issues and security

- Bugs and questions: open an issue in this repository.
- Security reports: please do not open a public issue; write to the maintainers privately through
  GitHub's *Report a vulnerability* on this repository.

## License

OASys is Fair Source, distributed under the Functional Source License 1.1, ALv2 Future License
(FSL-1.1-ALv2): free to use for any purpose except a competing commercial offering, and each release
becomes Apache License 2.0 two years after it ships.
