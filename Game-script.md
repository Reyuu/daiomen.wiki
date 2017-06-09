Game script makes up for the entire game. It loads dialogues and game sequences in the order given. They end in `.gms`
## How to script?
### Transisting to dialogue
```
dialogue <dialogue script> <background>
ex.
dialogue 001_RinaConsta_TEST.dia data/menu_bg02.png
```
### Transisting to game
```
game
```
### Jumping to lines
```
jump <line number>
ex.
jump 5
```
You can't jump to previous lines.
### Opening other files
```
open <filename>
ex.
open 1_DIFFRENT.gms
```
## Example file
```
dialogue 001_RinaConsta_TEST.dia data/menu_bg02.png
game
```