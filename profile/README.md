<div align="center">

# famashines

**Shining apps for everyday life.**

Mobile apps that keep your data on your phone, with no ads, no accounts and no tracking,
and open models that anyone can use.

[Website](https://famashines.com) · [Taseen](https://famashines.com/taseen/) · [Pirol](https://famashines.com/pirol/) · [Qaala](https://hadith-tts.famashines.com/) · [X](https://x.com/famashines_app) · [Instagram](https://www.instagram.com/famashines)

</div>

---

## What we build

| | Product | What it does | Status |
|---|---|---|---|
| 🕌 | **[Taseen](https://famashines.com/taseen/)** | Prayer times and the Azan, calculated on your phone, with the Quran and the six books of hadith. | [Free on Google Play](https://play.google.com/store/apps/details?id=app.taseen) |
| 🇩🇪 | **[Pirol](https://famashines.com/pirol/)** | A German course from A2 to B1 that explains each rule through your own language. The first course is for Urdu speakers. | Coming to Google Play soon |
| 🔊 | **[Qaala](https://hadith-tts.famashines.com/)** | An open text-to-speech model for Classical Arabic hadith, with the time of each word. | v0.1 · open source |

### Taseen: never miss a prayer

- Ring, Notify or Off for each prayer
- The 15-line IndoPak mushaf with recitation
- Qibla, duas, tasbih and a zakat calculator

### Pirol: German, in the language you know

- Read, hear and say every sentence
- 28 situations from daily life in Germany
- 615 words, each noun with *der*, *die* or *das*

---

## Open source: Qaala (`hadith-tts`)

> **Hadith, read aloud word by word.**

[**hadith-tts**](https://github.com/famashines/hadith-tts) makes a wave file from Classical Arabic hadith text, together with the start and end time of every word, so an app can highlight each word while the audio plays.

| | |
|---|---|
| **Model size** | ~4.5 M parameters, one 21.4 MB ONNX file |
| **Runtime** | CPU only with ONNX Runtime, no GPU needed |
| **Speed** | 67× real time on one laptop CPU thread |
| **Output** | One voice, 24 kHz, plus per-word timings (JSON) |
| **Input** | Arabic text with full vowel marks |
| **Word timing** | 98.0% of words within 40 ms of a forced alignment |
| **License** | Apache-2.0, free for personal and commercial use |

```bash
git clone https://github.com/famashines/hadith-tts.git && cd hadith-tts
curl -L -O https://github.com/famashines/hadith-tts/releases/download/v0.1.0/hadith-tts-0.1.onnx
uv run synth.py --onnx hadith-tts-0.1.onnx bukhari 1 --speed 0.91 --out out
```

[Listen to it](https://hadith-tts.famashines.com/player.html) · [Read the docs](https://github.com/famashines/hadith-tts#readme) · [Report an issue](https://github.com/famashines/hadith-tts/issues)

> **Please note:** no qualified reader of Classical Arabic has reviewed this model yet, and the vowels have machine checks only. Check the audio with a qualified reader or a reliable recording before you use it. The limits and the roadmap are in the [project README](https://github.com/famashines/hadith-tts#limits).

---

## How we build

Every app we make follows the same rules:

- **No ads.**
- **No accounts.**
- **No analytics or tracking.** Your data stays on your phone.
- **Open models that anyone can use,** such as Qaala, released under Apache-2.0.

Privacy policies: [Taseen](https://famashines.com/taseen/privacy/) · [Pirol](https://famashines.com/pirol/privacy/)

---

## Get in touch

- Questions and feedback: [famashines@gmail.com](mailto:famashines@gmail.com)
- Bugs or ideas for an open-source project: open an issue in that repository
- Security problems in `hadith-tts`: see its [security policy](https://github.com/famashines/hadith-tts/security/policy)

<div align="center">

© 2026 famashines

</div>
