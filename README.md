**Hi, I’m Denis, a QA engineer.** I test web and mobile apps, investigate API failures, and write automated tests in Python. I also build small macOS utilities.

## Projects

<a href="https://github.com/DenisZhutaev/happ-monitor"><img src="assets/signal.png" width="100%" alt="Happ Monitor · Check latency and repair your connection from the macOS menu bar."></a>

**[Happ Monitor](https://github.com/DenisZhutaev/happ-monitor)** · macOS 13+ &nbsp; / &nbsp; [Quick start](https://github.com/DenisZhutaev/happ-monitor/blob/master/README.en.md) &nbsp; / &nbsp; [Releases](https://github.com/DenisZhutaev/happ-monitor/releases)

<a href="https://github.com/DenisZhutaev/noctra"><img src="assets/noctra-bat.png" width="100%" alt="Noctra · Keep your MacBook awake with the lid closed. Set a timer or wait for a process to finish."></a>

**[Noctra](https://github.com/DenisZhutaev/noctra)** · macOS 14+ &nbsp; / &nbsp; [Quick start](https://github.com/DenisZhutaev/noctra#readme) &nbsp; / &nbsp; [Preview releases](https://github.com/DenisZhutaev/noctra/releases)

<a href="https://github.com/DenisZhutaev/english-daily"><img src="https://raw.githubusercontent.com/DenisZhutaev/english-daily/master/english-daily-icon.png" width="160" alt="English Daily app icon"></a>

**[English Daily](https://github.com/DenisZhutaev/english-daily)** · Android app for learning English · [Download APK](https://github.com/DenisZhutaev/english-daily/releases/tag/v0.1.0-preview)

## How I test

**What happens if the connection drops just after you tap Submit?** I compare the screen with the network trace, check whether the server saved the request, and try again to see if the app creates a duplicate. I use Proxyman and Postman to investigate, then pytest and Playwright to automate repeatable checks.
