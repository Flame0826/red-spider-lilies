# Red spider lilies, typed in code

**Live: https://flame0826.github.io/red-spider-lilies/**

[![Five red spider lilies made of characters, next to the code that draws them](preview.jpg)](https://flame0826.github.io/red-spider-lilies/)

Five red spider lilies (*Lycoris radiata*, higanbana) drawn live in the browser from 85,761
characters of the page's own source code. They are typed in white, open, and then bleed red
from the throat to the tips. After that the field has a heartbeat, and at the end it lets go
and starts over. The long threads are written with the countdown `1000-7=993-7=986…`
instead of code.

## Controls

| | |
|---|---|
| Drag | orbit |
| Scroll or pinch | zoom |
| Double-click or double-tap | reset the view |
| Space | pause and play |
| `r` | start over |
| The bar under the code | scrub through the build |
| The speaker | sound (off until you ask) |

## How it works

Everything is in one file, [`index.html`](index.html): no libraries, no build step, no
network requests. It needs WebGL 2, which every current browser has.

- Each petal, thread and stalk is a sheet of points computed in JavaScript and handed to
  the graphics card as a texture.
- Text is laid along the sheets, denser where they curve. Every character is placed and
  lit once per frame in a vertex shader (shadow map, cavity shading, a depth test so whole
  characters are hidden and none are cut), then drawn as a small quad that adds its light
  to the picture.
- The panel on the left quotes the script of the page itself, line by line, as each part
  of the picture is made.
- The scene is drawn at the screen's resolution or above, never below. A graphics card
  that cannot fill every refresh of a fast screen draws on every second one instead.

## Credit

The sheet-stack technique, the lighting model and the text layout are a browser port of
[FORM//FLUX](https://github.com/Sxnjiq/formflux) by Sxnjiq, which renders pieces like this
to video in Python. The type is DejaVu Sans Mono.

## License

MIT, see [LICENSE](LICENSE). The embedded font subset is under
[its own free license](LICENSE_DEJAVU.txt).
