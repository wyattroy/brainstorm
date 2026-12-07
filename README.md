# Brainstorm

A step-by-step brainstorm facilitator for a laptop or a TV in the room. It shows which of the six steps you are on, how much time is left, and what to do. The colour on screen is the time left: it drains from left to right as the step runs. It chimes at 1:00 left (two notes) and at time's up (a longer run of notes), loud enough to hear over music, keeps the screen awake, and remembers where you were if the page reloads. If the page was closed (or the laptop asleep) for 30 minutes or more, or a step ran 30 minutes past time's up, the page opens on the start screen and offers Resume or Start fresh. Anything that throws a session away needs a second press. The controls stay hidden from the room until you move the mouse or press Tab, and they hide again after 3 seconds.

Open `index.html` or visit https://wyattroy.github.io/brainstorm/ – there's no build step. Fonts are self-hosted in `fonts/`, so the page makes no outside requests.

## Keyboard

| Key | Does |
| --- | --- |
| Space | Start (start screen) / Resume (on "Unfinished session") / pause / resume |
| Right arrow or Page Down | Next step (on "Unfinished session": resume; on the end screen: press twice for a new session) |
| Left arrow or Page Up | Previous step |
| R | Resume an unfinished session (start screen) |
| N, twice | Start over (any screen); on "Unfinished session" it throws the old session away |
| + | Add a minute to the current step (stays paused if paused) |
| O | Overview of the whole session |
| F | Full screen |
| Tab | Show the controls |

A presentation clicker's next/back buttons work the whole way through, including resuming an unfinished session and starting a new one from the end screen (press next twice).

Chrome only allows sound after you click or press a key. If the page was reloaded, a small note at the top asks you to press any key to turn sound back on.

## Fonts

Archivo Black and Inter, both under the SIL Open Font License 1.1 (see `fonts/OFL-ArchivoBlack.txt` and `fonts/OFL-Inter.txt`). The files are subset to Latin and converted to WOFF2.
