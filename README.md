# Cypher Grid Zero

*Tactical Crossword Action* — a stealth crossword game for Game Boy Color and ModRetro Chromatic.

<p>
  <img src="screenshots/01-title.png" width="260" alt="Title screen">
  <img src="screenshots/02-margin-radio-mast.png" width="260" alt="Radio Mast: pushing letter stones past a sentry and a lookout">
  <img src="screenshots/06-strikethrough-drift-hall-hound.png" width="260" alt="Drift Hall: a hound patrols the frozen archive">
</p>

As QUILL, a field agent on the island fortress of Fort Blank, you hear the clues
over the radio. Then you push letter stones into a crossword laid out on the
floor while guards, cameras and hounds patrol the room. A letter at a crossing
counts for both words, and a finished word locks into the floor so you can walk
on it.

**Download:** [v0.9.0-beta.1 (beta)](https://github.com/gastevens/your-cypher-grid-zero/releases/tag/v0.9.0-beta.1)

## How to play

- **In a browser, including phones:** download `Cypher-Grid-Zero-v0.9.0-beta.1-play.html`
  and open it. Everything is in that one file, and phones get on-screen
  buttons.
- **In an emulator:** load `Cypher-Grid-Zero-v0.9.0-beta.1.gbc` in any Game Boy
  Color emulator, such as SameBoy, Gambatte, mGBA, BGB or Emulicious.
- **On ModRetro Chromatic or a Game Boy Color:** copy the `.gbc` to a flash
  cartridge with MBC5 and battery RAM. *Not yet tested on real hardware.*

## Controls

| Action | Game Boy | Keyboard (browser) |
| --- | --- | --- |
| Walk (diagonals too) / push a stone | D-pad | Arrows or WASD |
| Enter or leave a service hatch | A | Z |
| Undo (up to 12 actions) | B | X |
| Use the equipped item | Select | Shift |
| Pause: Radio / Items / Intel | Start | Enter |

Dr. Gloss reads clues on the radio (141.12). Call her again about the same word
for a hint: first its length, then its first letter.

## Modes

- **Story:** four operations, twenty rooms, with a rank at the end. Progress
  saves itself.
- **High Score:** twelve rooms dealt from a 256-room catalog, three lives, and a
  top-ten table. Share a dispatch number to play the same run as a friend.
- **Training:** five short rooms that teach the mechanics.

## This is a beta

Known issues:
- Some High Score rooms need tight timing around a guard.
- Nobody has tested it on real hardware yet.
- Saves in the browser version may not last.
- Undo only goes back 12 actions.

The full list is in `KNOWN-ISSUES.md` inside the release zip. Bug reports are
welcome in [Issues](https://github.com/gastevens/your-cypher-grid-zero/issues).
