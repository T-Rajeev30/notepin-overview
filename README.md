# NotePin: a wearable mic that turns speech into text

Tap it, speak, tap again. Your words appear as text in a web dashboard and in connected apps.

I built NotePin for a client, so the code is private. This page explains what it does and how I approached it.

**Built with:** ESP32-S3, C++, Node.js, WebSockets, Deepgram speech-to-text

## How it works

```mermaid
flowchart LR
    PIN["NotePin<br/>records and compresses speech"] -->|Wi-Fi| SERVER["Server<br/>checks the device"]
    SERVER --> STT["Speech-to-text"]
    STT --> SERVER
    SERVER --> APPS["Dashboard and apps"]
```

## What I built

- **Firmware (C++):** recording, touch control, speech detection, audio compression and Wi-Fi setup from a phone
- **Server (Node.js):** device pairing, live transcription and an API for other apps
- **Dashboard:** add or remove devices and watch transcripts arrive live

## Problems I solved

| Problem | What I did |
|---|---|
| Raw audio uses a lot of Wi-Fi | Compressed it to a quarter of the size, from 32 to 8 kB per second |
| Silence wastes data and transcription time | The device sends audio only when it hears speech |
| The first syllable is lost when you tap and talk | The mic always keeps the last 320 ms, so the start is not cut off |
| Keys stored on a device can be copied | The speech-to-text key stays on the server, and any lost device can be removed |
| Firmware and server can drift apart | Tests run the firmware's own C++ code against the server's and require identical results |

## Current limits

- Audio is not encrypted on its way to the server. Adding TLS is the next step.
- The server keeps only recent transcripts, so connected apps need to store their own.

## Contact

Rajeev Tiwari, software engineer in Bengaluru, India: [GitHub](https://github.com/T-Rajeev30) · [LinkedIn](https://www.linkedin.com/in/rajeev-tiwari-5b45a4247/)
