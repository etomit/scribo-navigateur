# Scribo in the browser

**Transcribe meetings and interviews in your browser, with nothing to install.**
Open **https://etomit.github.io/scribo-navigateur/**, record, and get the transcript. Whisper runs on your own
graphics card (WebGPU): the audio never leaves your PC.

**English** · [Français](README.fr.md) · Part of [Scribo](https://github.com/etomit/Scribo), the local AI meeting-minutes app for Windows.

## How to use it

1. Source "PC audio" → **Start**. Chrome asks what to share: choose "Entire screen" and tick
   "Share system audio" (Teams, Zoom or Meet in the browser…).
2. **Stop and transcribe**: Whisper (large-v3-turbo) transcribes on your GPU.
3. **Copy for Google Docs** (or paste anywhere).

## Good to know

- **100 % local**: the sound is transcribed on your machine; only the model is downloaded the first time
  (about 1 GB, then kept by the browser). No account, no server.
- Needs a recent **Chrome or Edge** with hardware acceleration enabled, and a decent graphics card.
- Built-in business vocabulary (CODIR, KPI, GDPR/RGPD, roadmap…) to spell acronyms right. The interface and
  vocabulary are in French today.
- Always tell participants they are being recorded.

Want speaker names, meeting minutes written by a local AI, your own lexicon and templates?
Use the desktop app: **[Scribo for Windows](https://github.com/etomit/Scribo)**.

## License

[MIT](LICENSE) © etomit
