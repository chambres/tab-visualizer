# Tab Visualizer

Turns MIDI, tabs, and Guitar Pro files into playable fingerings for **guitar**
and **violin**, right in the browser. No build step, no dependencies — just open
`index.html` and pick an instrument.

## Guitar

`guitar.html` — paste an ASCII tab, import a MIDI, or load a Guitar Pro file
(`.gp3/.gp4/.gp5/.gpx/.gp`) and watch it play out on the fretboard.

- Full Guitar Pro parser (tracks, tuning, capo, rhythm)
- MIDI import that picks sensible string/fret fingerings
- Step through note-by-note or play it back with audio

![Guitar](guitar-example.png)

## Violin

`violin.html` — load a MIDI file and see each note mapped to a string and finger
position on the fingerboard.

- Maps MIDI notes to the closest string + finger
- Note timeline, frame view, and playback

![Violin](violin-example.png)

## Running

It's all static. Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
```

Then go to `http://localhost:8000`. Both pages have an **Example** button so you
can try it without a file of your own.
