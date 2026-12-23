# Song recorder

Sing with live effects, record takes, mix and save your song, all in the browser. Free, with nothing to install and no sign-up.

### ▶ [Try it now](https://maheshpatil-portfolio.github.io/song-recorder/)

![Song recorder screenshot](screenshot.jpg)

## What it does

- **Sing live with effects.** Hear yourself in your headphones with clarity, reverb and echo. Presets: Natural, Crisp studio, Big stage, Echo and Dreamy.
- **Sing along** with your own music file or a YouTube karaoke video.
- **Record takes** and keep the best one, or stack them for harmonies. Your voice is recorded clean, so you can change the effects later.
- **Polish your voice** with steady loudness, softer "s" sounds and less room noise.
- **Save** a mastered song as a 320 kbps MP3 or a 24-bit WAV, or save the voice only.
- **Read your lyrics** on the same page while you sing.

## How to use it

1. Open the page in Chrome on a computer and put on headphones. Wired is best, because Bluetooth adds delay.
2. Press **Turn on microphone** and allow access. Pick your mic from the list if you have more than one.
3. Press **Add your music**, or paste a YouTube link and press **Load video**.
4. Turn on **Sing live** to hear your voice with effects.
5. Press **Record**, sing, then save your song at the bottom of the page.

Shortcuts: `Space` plays and stops, `R` records.

## Good to know

- **Private:** your recordings, music and lyrics stay in your own browser and are not uploaded.
- YouTube music plays for singing along but is not part of the saved file. Some video owners do not allow playback outside YouTube.
- Recordings live in browser storage, so save your song when you finish.
- If your live voice crackles, turn off **Fastest live voice**.

## How it is built

One HTML file using the Web Audio API, with no build step. MP3 export uses [lamejs](https://github.com/zhuker/lamejs). To run it on your computer:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765`.

## Licence

[MIT](LICENSE). If you find it useful, a star helps other people find it.
