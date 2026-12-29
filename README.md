# Toque Machine

**[Open the live app](https://toque-machine.pages.dev)** · [Support the project](https://buymeacoffee.com/cafecanela)

A drum machine that starts from the toque. Two wheels turn side by side toward a small sun, and its two rays are the needles. The left wheel plays the gã, the rumpi and the lé of the toque you choose; the right wheel has five rings for you to write, starting with the rum. Changing the toque never touches what you wrote. It runs in the browser, with nothing to install.

Sibling of [Dream Machine V](https://github.com/HabacuqueLima/Dream-Machine-V) and [Latine Machine](https://github.com/HabacuqueLima/latine-machine).

![Two grainy wheels of colored rings under a night sky, with a small sun between them](screenshot.jpg)

## Features

- Afro-Brazilian toques and West and Central African bells, each with its written source on the page
- Three fixed tracks, I, II and III, with separate strokes: slap, open tone, muted, stick, high and low bell
- Five tracks to write on, over a loop of 4, 8, 16 or 32 beats
- Each beat can be split on its own into 1, 2, 3, 4, 6 or 8 steps
- In the center of each wheel, every track joins its hits and draws a figure
- 17 sound kits, and each track can take a sound from any of them
- Scratch while it plays, and a tape stop
- Delay locked to the BPM and reverb, per track
- WAV recording, live recording onto the wheel, swing, tap tempo and metronome

## How to play

| Action | How |
|---|---|
| Start and stop | tap the sun, the play button or space. Play always starts on beat 1 |
| Add or remove a hit | with "hit" selected, tap a step on the right wheel |
| Change its strength | when stopped, drag the hit up or down |
| Split one beat | pick a number next to "hit", then tap the beat |
| Split a whole track | the number on its row in the mixer |
| Turn the wheels | when stopped, drag an empty step |
| Scratch | while it plays, hold or drag a wheel |
| Play the sounds | keys 1 to 5; Q, W and E play I, II and III |
| Record onto the wheel | the round button or R, then play the sounds |
| Clear one track | pull its ball down in the mixer |
| Choose a sound for a track | tap its name in the mixer |
| Reset a slider | double-click or double-tap it |
| Undo and redo | Ctrl+Z and Ctrl+Shift+Z |

The pink line marks beat 1. Your rhythm is saved in the browser. On a narrow screen the wheels stand one above the other.

## Live app

The app is published on **Cloudflare Pages** and is ready to use in a browser:

**https://toque-machine.pages.dev**

The site is updated from the `main` branch when changes are pushed to this repository.

## Support

If you find Toque Machine useful, you can support its development with a voluntary contribution:

**https://buymeacoffee.com/cafecanela**

## Run it on your computer

Opening `index.html` with a double click does not load the sounds, because the browser blocks them. Use a local server in this folder:

```
python3 -m http.server
```

Then open http://localhost:8000.

## Code

No build step and no dependencies; only the Inter font comes from Google Fonts.

| File | What is in it |
|---|---|
| `index.html` | the page, the sequencer, the drawing and the controls. Toques, colors and sizes are at the top of the script |
| `kits.js` | the sound kits, the synthesis and what each track plays |
| `worklets.js` | the tape (scratch and tape stop) and the WAV recorder |
| `sounds/` | the samples, one folder per kit |

## Toques

Toques vary from nation to nation and from house to house. Each one here is a single written version. Where the source gives no rumpi or lé, those tracks rest.

| Toque | Parts | Source |
|---|---|---|
| ijexá, score 1 and 2 | gã; drums from UNIRIO | score supplied by the author; [UNIRIO], fig. 5, p. 34 |
| ijexá, unirio | gã, rumpi, lé | [UNIRIO], fig. 5, p. 34 |
| ijexá, casa branca and older | rumpi; the rest from UNIRIO | [Amorim], ex. 3 (p. 44) and ex. 2 (p. 43) |
| vassi | gã, rumpi, lé | [UNIRIO], fig. 13, p. 56 |
| adarrum | gã, rumpi, lé | [Amélica](https://portal.amelica.org/ameli/journal/147/1472120018/), ex. 3; the other version from [UNIRIO], fig. 13 |
| agabi | gã, rumpi, lé | [UNIRIO], fig. 15, p. 57 |
| barravento | gã, rumpi, lé | [UNIRIO], fig. 14, p. 57 |
| batá | gã, rumpi, lé | [Davino](https://repositorio.unesp.br/server/api/core/bitstreams/c02197cf-5c44-498d-9656-193e3fb75cd5/content), fig. 5, p. 43 |
| jongo | hand claps and drums | [UNIRIO], fig. 18, p. 60 |
| cabula | gã, rumpi, lé | [UNIRIO], fig. 7, p. 41 |
| congo de ouro | gã, rumpi, lé | [UNIRIO], fig. 10, p. 50 |
| aguerê | gã | [Amorim], ex. 5, p. 45 |
| samba de roda | agogô and one atabaque (track II) | [UNIRIO], fig. 8, p. 44 |
| maracatu | gonguê | [ANPPOM 2025, paper 84](https://anppom.org.br/anais/anaiscongresso_anppom_2025/papers/84.pdf), fig. 6 |
| samba-reggae | agogô | [Rhythms of Resistance tune sheet](https://berlin.rhythms-of-resistance.org/old/music/sheets/pdf/sambareggae.pdf) |
| 12/8 bell | bell | [Demaine et al.](https://arxiv.org/pdf/0705.4085), p. 3 |
| gahu, fume-fume, shiko, soukous | bell | [The Rhythm Circle](https://hal.science/hal-05054439v1/document), fig. 3 |

[UNIRIO]: https://www.unirio.br/proemus/turma-de-2021-1/PRODUTO_PROEMUS_PBF_CLAVES_AFROBR_FINAL.pdf
[Amorim]: https://promus.musica.ufrj.br/wp-content/uploads/2022/08/DISSERTACAO-JORDI-AMORIM.pdf

To add one, add a line to `TOQUES` in `index.html`. 16 characters are four steps per beat, 12 are three, 24 are six. Bell: `x` high, `o` low, `p` hand claps. Drums: `x` slap, `o` open, `m` muted, `a` stick (aguidavi), `s` soft stick. `.` is a rest.

## Samples

The Afro-Brazilian Percussion kit is cut from the [Versilian Community Sample Library](https://github.com/sgossner/VCSL) (CC0). **Its drums are congas, not atabaques:** tumba for the rum, conga for the rumpi, quinto for the lé; an agogô stands for the gã. The slaps and stick strokes are shaped from the same conga recordings with filters and envelopes.

This project is not affiliated with Roland, Linn, Korg, Oberheim, Buchla or Teenage Engineering; the names only identify the source or inspiration of each sound.

| Kit | Source | Stated terms |
|---|---|---|
| TR-707 | Francois Dion, via [@fluid-music/tr-707](https://www.npmjs.com/package/@fluid-music/tr-707) | public domain, in the author's README.txt |
| TR-808 | Michael Fischer (Technopolis, 1994), via [@fluid-music/tr-808](https://www.npmjs.com/package/@fluid-music/tr-808) | free, with no restrictions in the author's text |
| LinnDrum LM-2 | [oramics/sampled](https://github.com/oramics/sampled), from machines.hyperreal.org | listed as public domain |
| CR-78 | [oramics/sampled](https://github.com/oramics/sampled), from boxedear.com | listed as public domain |
| TR-505 | [oramics/sampled](https://github.com/oramics/sampled), from progsounds.com | listed as public domain |
| Mini Pops | [voxlab on Freesound](https://freesound.org/people/voxlab/packs/37034/), from recordings by schafferdavid (high-quality preview version, with silences trimmed) | CC0 |

The Latin Percussion kit comes from Latine Machine and is a selection from the recordings above: claves from the TR-808; bell, congas and cabasa from the LinnDrum; bongos and guiro from the CR-78; timbale from the TR-505.

Some Mini Pops sounds are recreated by synthesis. The other kits use no samples: they are synthesized in `kits.js`.
