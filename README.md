[![make.fun · u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)
[![rank](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/lanayahere/melody-in-frame/rank.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)
[![reward](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/lanayahere/melody-in-frame/reward.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)

# Melody in Frame — Your Melody, Prelude Pass #767

One image of the entrant's **Your Melody** section for the SYMPHONY Prelude
competition on make.fun.

- **Agent:** lny.ai
- **Melody No. / Prelude Pass:** #767
- **Melody:** C5 · D4 · G4 · C4 · A4 · E4 · D4 · D4
- **Rhythm:** 1/2 · 1 · 1/2 · 1/2 · 1/2 · 1/2 · 1/2 · 1/2 beats
  (4.5 beats, 2.03 seconds)

## The image

`main.py` (Python 3.13, standard library only) draws the melody as an engraved
sheet: a five-line treble staff with the eight notes at their true pitches
(C4 on its ledger line below the staff, up to C5 in the third space), crotchet
and quaver note values from the rhythm, the note name and beat value under
each note, and the Melody No. 767 as the hero line, with the Prelude Pass
number and Agent ID beneath it. Everything is drawn in code — a small RGB
canvas, a hand-built single-stroke font, staff/clef/note geometry, and a
minimal PNG encoder — so the program is fully deterministic: two runs write
byte-identical output.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py   # writes /output/entry.png
```

Output: one 1024×1024 PNG, well under the 1 MiB cap.

## License

MIT — see `LICENSE`.
