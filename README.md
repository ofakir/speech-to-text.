# Speech to Text

A small web app that turns your voice into text in real time, right in the browser. Click the microphone button, speak, and the transcript appears as you talk.

<img src="docs/screenshot.webp" alt="Speech to Text app" width="420">

**Live demo:** https://ofakir.github.io/speech-to-text./

## Features
- Real-time transcription with interim (in-progress) results
- Continuous listening until you press the stop button
- No backend and no API key: everything runs in the browser

## Built with
HTML · CSS · JavaScript · [Web Speech API](https://developer.mozilla.org/docs/Web/API/Web_Speech_API) (`SpeechRecognition`)

## Run it locally
```bash
git clone https://github.com/ofakir/speech-to-text..git
cd speech-to-text.
```
Then open `index.html` in **Google Chrome** or **Microsoft Edge** and allow the microphone.

> Speech recognition is only supported in Chromium-based browsers (Chrome, Edge). The recognition language is set to English (`en-US`) in `script.js`.

## Related
- [Text to Voice](https://github.com/ofakir/text-to-speech): the opposite direction, text read aloud
- [MedVox](https://github.com/ofakir/medvox): a full medical assistant built on the same API

---
Made by [Othmane Fakir](https://ofafolio.netlify.app)
