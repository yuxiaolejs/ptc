# Supported commands

Currently we only support absolute mode for cues, each cue is an absolute state.

## Key encoding:
- c: Chan
- t: Thru
- a: At
- r: Record
- q: Cue
- g: Goto Cue
- d: Delete
- m: Move
- p: Patch
- i: Color
- o: Pos
- u: Focus
- SPACE: `Next Cue \n`, includes a newline to issue the command directly
- Backspace: `Previous Cue \n`, includes a newline to issue the command directly

## Setup commands
- `Patch <type> <At/Color/Pos/Focus> <val> [Chan <total>]`: patch the given type of light (number)'s property with the specified DMX offset, with optional total number of DMX channels specified
- `Patch Chan {<x> [Thru <y>], ...} <type> <offset>`: Patch the logic channel to be specific type of light, starting at offset, and automatically incrementing for subsequent channels in the range based on the total number of channels
- `Delete Chan {<x> [Thru <y>], ...}`: delete the specified channels from the patch

## State management
### Channels
All channel commands starts with `Chan {<x> [Thru <y>], ...} <command>`.
Where `command` can be:
- `At <val>`: brightness at `<val>` percent
- `Color <R> <G> <B>`: color with red `<R>`, green `<G>`, and blue `<B>` components
- `Pos <X> <Y>`: position with X for pan and Y for tilt
- `Focus <val>`: focus at `<val>` percent
### Cues
Encoding is optional, can do only one or two digits
Supported cue commands:
- `Record Cue <x>.<y>.<z>`: record cue at index `<x>.<y>.<z>`, each number < 1000 so that int representation is `x*1000^2 + y*1000 + z`
- `Goto Cue <x>.<y>.<z>`: go to cue at index `<x>.<y>.<z>`
- `Delete Cue <x>.<y>.<z>`: delete cue at index `<x>.<y>.<z>`
- `Move Cue <x>.<y>.<z> <new_x>.<new_y>.<new_z>`: move cue from index `<x>.<y>.<z>` to `<new_x>.<new_y>.<new_z>`
Note currently we don't support relative cue commands so no update cue.
### Playback control
Supported playback control commands:
- `Next Cue \n`: go to the next cue in the sequence
- `Previous Cue \n`: go to the previous cue in the sequence