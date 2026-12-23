# CurioNova Muzic

Sing karaoke, hear your voice with studio effects, record it and save it, all in the browser. Free, with nothing to install and no sign-up.

### ▶ [Try it now](https://maheshpatil-portfolio.github.io/song-recorder/)

![CurioNova Muzic screenshot](screenshot.jpg)

## What it does

- **Find a karaoke track.** Type a song name, or paste a YouTube link. The lyrics video plays right on the page. You can also use a music file from your computer.
- **Hear yourself with studio effects.** Twelve voice sounds: Studio, Natural, Warm, Bright, Pop, Film, Ghazal, Bhajan, Stage, Echo, Dreamy and Radio, with knobs for reverb, echo, clarity and pitch fix, and a boost button when you need more volume. Switch between them while your recording plays.
- **Feels alive.** Smooth animations and soft button sounds tuned to your Sa. The sounds are always silent while you record or listen, and you can turn them off.
- **Waves that follow the song.** With your own music file, the waves move with the real sound. With a YouTube song, tap along with the beat and they lock to it.
- **See your sur in Sargam.** Sa Re Ga Ma, with komal and tivra swaras, moves across the screen as a line while you sing and shows if you are in tune. Press **Sing my Sa** to set your own Sa, or pick it from C to B.
- **Or see yourself.** Switch to your camera and sing beside the lyrics. It is only a mirror, and it is never recorded.
- **Remove room noise** such as a fan, AC or hiss with one switch.
- **Check your mic** and get advice in plain words.
- **Record takes** and keep the best one, or combine the best lines from several.
- **Save** as MP3 or WAV: your voice with effects, your plain voice, or your voice mixed with your own music file.

## How to use it

1. Open the page in Chrome on a computer and put on headphones. Wired is best, because Bluetooth adds delay.
2. **Choose your song.** Type a name and press **Find karaoke**, or paste a YouTube link.
3. **Set your voice.** Turn on **Microphone**, allow access, then turn on **Hear myself**.
4. Press **Record** and sing. Press **Stop** when you finish.
5. **Listen and save** your song at the bottom of the page.

## Good to know

- **Private:** your recordings and music stay in your own browser and are not uploaded. The camera picture is not saved or sent anywhere.
- **YouTube music cannot be saved,** so those songs save your voice only. To save voice and music together, sing with a music file from your computer. Some video owners do not allow playback outside YouTube.
- **The Sargam view** shows if you are exactly on a swara. It cannot tell if it is the right swara for the song.
- **No delay in your headphones:** if your audio interface has Direct Monitor, turn it on and tick that option under **More sound controls**.
- Pitch fix and room echo removal work on your recording, not in your headphones while you sing.
- Recordings live in browser storage, so save your song before you clear your browser data.
- If the sound crackles, turn off **Fastest headphones sound**.

## Terms and privacy

Please read the [terms of use](https://maheshpatil-portfolio.github.io/song-recorder/terms.html) and the [privacy policy](https://maheshpatil-portfolio.github.io/song-recorder/privacy.html). Use only music you have the right to use, and check a track's licence before you post a song in public. YouTube videos follow the [YouTube Terms of Service](https://www.youtube.com/t/terms).

## How it is built

Plain HTML using the Web Audio API, with no build step. The fonts and the MP3 maker are kept in this repository, so only YouTube is loaded from outside. To run it on your computer:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765`.

## Licence

The app's own code is under the [MIT](LICENSE) licence. MP3 export uses [lamejs](https://github.com/zhuker/lamejs), based on [LAME](https://lame.sourceforge.net), under the LGPL 3.0 licence. The fonts, Figtree and Mukta, are under the SIL Open Font License. The licence texts are in the `lib` and `fonts` folders.

If you find it useful, a star helps other people find it.
