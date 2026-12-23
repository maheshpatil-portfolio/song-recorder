# Song recorder

Sing with live effects, record takes, mix and save your song, all in the browser. Free, with nothing to install and no sign-up.

### ▶ [Try it now](https://maheshpatil-portfolio.github.io/song-recorder/)

![Song recorder screenshot](screenshot.jpg)

## What it does

- **Sing live with effects.** Hear yourself in your headphones with clarity, reverb and echo. Presets: Natural, Crisp studio, Big stage, Echo and Dreamy.
- **Sing along** with your own music file or a YouTube karaoke video. Search by song name, then drag the video in.
- **Check your mic** in 13 seconds. It tells you in plain words if the gain, noise, hum or tone needs fixing.
- **Record takes** and keep the best one, or stack them for harmonies. Your voice is recorded clean, so you can change the effects later.
- **Build a best take.** Sing the song a few times, then pick the best take for each line.
- **Fix the pitch gently** with one knob. Vibrato and slides are kept.
- **Polish your voice** with noise removal, automatic tone correction, steady loudness, a doubler, less room echo, and softer breaths, pops and "s" sounds.
- **Save** a mastered song as a 320 kbps MP3 or a 24-bit WAV, or save the voice only.
- **Read your lyrics** on the same page while you sing.

## How to use it

1. Open the page in Chrome on a computer and put on headphones. Wired is best, because Bluetooth adds delay.
2. Press **Turn on microphone** and allow access. Pick your mic from the list if you have more than one.
3. Press **Mic check** and follow its advice.
4. Press **Add your music**, or type a song name and press **Search YouTube**.
5. Turn on **Sing live** to hear your voice with effects.
6. Press **Record**, sing, then save your song at the bottom of the page.

Shortcuts: `Space` plays and stops, `R` records.

## Good to know

- **Private:** your recordings, music and lyrics stay in your own browser and are not uploaded.
- **YouTube** is contacted only when you search for a video, load one, or have recent songs showing.
- **No delay in your headphones:** if your audio interface has Direct Monitor, turn it on and tick **Zero delay**.
- Pitch fix, Less room and breath control work on recordings, not on the live voice.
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
