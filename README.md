# The Otterlings' Holt

A little painted room where your AI helper agents live. Tiny otter clerks in waistcoats potter about the study between jobs. They nap, climb the ladder, read at the filing cabinet and tap at the laptop. When your Claude sends a helper (a sub-agent) off on a real task, that otter walks to its station and works there until the job comes back.

It shows only true status. When nothing is running, the otters just potter.

![The Holt](backdrop.webp)

## What's in it

- An isometric painted room with cut-out layers, so the animals can walk behind the desk, chair and lamp.
- Five animals with painted walk, climb, sit, sleep, read, type and talk animations, each told apart by a coloured bow tie.
- **Dispatch:** a roster with portrait cameos. A lamp glows while an animal is working.
- **Tasks, Day-book and Scheduled:** a parchment ledger showing what is running, what has finished, and what recurs.
- **Otter Council:** press the wax seal and everyone walks to the rug, takes turns talking, then goes back to work.
- Music, room sounds tied to what the animals are actually doing, and five colour themes.
- **Edit the room:** drag route points, draw cut-out masks and set the ground lines for depth. Then export them.

## Running it

The Holt is a single HTML page with its pictures and sounds beside it.

- **As a Claude artifact (recommended).** Ask Claude to publish this folder as an artifact with a database. The live jobs feed and the room editor's saving both use the artifact database. You can then install it as a desktop app: in the Claude desktop app, open the artifact's title menu and choose **Install as app**. Put it on your second monitor.
- **Anywhere else** (GitHub Pages, a local server): it runs and the animals potter, but there is no live feed, and room edits are kept by exporting them.

## Make your own holt

Every place to change is marked `✎ MAKE IT YOURS` in `index.html`.

1. **Paint your room.** Use an isometric view, an open floor and no characters. Save it as `backdrop.webp` (the code expects 1448×1086).
2. **Cut-outs.** Make `foreground.webp` with the furniture animals should pass behind. Then open **Edit the room** and paint the masks and ground lines.
3. **Route points.** In the editor, drag the points onto your floor, then **Copy as text** and paste the points into `DEFN`.
4. **Stations and animals.** Edit `ST` (what each spot is for) and `OT` (names, colours, favourite stations, usual work).
5. **Sprites.** Add one still per pose (`stand`, `step_front`, `walk_away`, `sit`, `sleep`, `climb`) at 240px tall. Action animations are sprite sheets whose frame ranges live in `SEG`. The otters were painted once and recoloured per bow tie.
6. **Theme.** Copy a theme line, change the colours and add it to the `TH` list.

Claude is very good at doing all of this with you. Hand it this README and your paintings.

## The live jobs feed

See [AGENT_FEED.md](AGENT_FEED.md). Paste it into your Claude project's instructions or memory, so that every time Claude sends out a sub-agent it logs the job and an animal goes to work.

## Credits and licence

- Room, otters and animations painted by **Sera** (© Sera, all rights reserved; see [ART_LICENSE.md](ART_LICENSE.md)).
- Code, movement and room editor written with Claude. The code is MIT licensed ([LICENSE](LICENSE)).
- Music and sound effects generated with ElevenLabs.
- The house rule: nobody is mean to the otters.
