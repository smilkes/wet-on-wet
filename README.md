# wet-on-wet

A watercolor brush for the web. The paper is already wet, the cursor is a loaded brush, and the color keeps moving after you lift it.

**[Paint with it](https://smilkes.github.io/wet-on-wet/)** · one file · no dependencies · MIT

![Two brush strokes spreading on wet paper. Red, violet, blue and green soften into each other, and a second stroke bleeds into the first.](media/wet-on-wet.gif)

## Use it

Download [`wet-on-wet.js`](wet-on-wet.js), or load it from a CDN:

``` html
<canvas data-wet-on-wet style="display:block; width:100%; height:60vh"></canvas>
<script src="https://cdn.jsdelivr.net/gh/smilkes/wet-on-wet@1/wet-on-wet.js"></script>
```

To change how the paint behaves, tune it in the [demo](https://smilkes.github.io/wet-on-wet/) and press **Copy settings**. You get the same tag with your settings in it. The attribute also takes the name of a paper:

``` html
<canvas data-wet-on-wet="dry"></canvas>
<canvas data-wet-on-wet='{"burst": 8, "palette": ["#10618a", "#d63a17"]}'></canvas>
```

There is an example of paint [behind a headline](https://smilkes.github.io/wet-on-wet/examples/headline.html).

## Papers

![The same stroke on five papers](media/papers.jpg)

The same stroke, left to right:

- `wet` softens and keeps moving. These are the settings I use on [my portfolio](https://smilkes.github.io).
- `damp` feathers along the paper's fibers.
- `dry` stays put and shows the bristles.
- `bloom` carries so much water that it pushes the pigment to the edges.
- `sumi` is black ink on warm, absorbent paper.

## Why I made it

I wanted the top of my portfolio to behave like watercolor. Animated gradients and soft blobs have the colors of watercolor, but they don't act like it. On wet paper, water moves first and pigment follows. Color runs far in fresh water and barely moves once it settles. A slow brush floods the sheet, and a fast one skips over it.

So the brush came from watching paint. My main reference was this [wet-on-wet video by EasyArtwithMana](https://www.youtube.com/shorts/qYCyla6dhDk). Each version was a comparison between the screen and the paper:

- Round stamps looked like circles, and a flat brush looked like a line. A soft tuft that follows the motion finally looked like a brush.
- Pigment laid down the middle of a stroke looked wrong, because bristles release paint around their edge.
- Hard rings formed where strokes dried, but wet paper has no hard rings. Now the outward push fades as the water settles.

I couldn't tune this by describing it, so I used sliders. They were the most useful part of the project, and they are the demo.

[How it works](how-it-works.md) explains the simulation. I directed and tuned the work, and used LLMs, including Claude by Anthropic, as tools to write the code.

## Settings

| Setting | What it does | Range | Default |
|----|----|----|----|
| **Paper** |  |  |  |
| `paperWet` | How wet the whole sheet is. It never dries below this. At 0 the paper is dry | 0 to 0.8 | 0.56 |
| `evaporation` | How soon fresh water sinks in and a bloom stops | 0 to 0.003 | 0.0004 |
| `dryWick` | How fast water creeps into dry paper | 0 to 0.1 | 0.02 |
| `fibers` | How much the paper's fibers steer the paint | 0 to 1 | 0.65 |
| `grain` | Granulation: pigment settling in the paper's valleys | 0 to 1 | 1 |
| `grainSize` | Paper tooth, from smooth to rough | 0.5 to 4 | 1.6 |
| `wetStain` | The faint grey of freshly wet paper | 0 to 0.15 | 0.1 |
| `paper` | Paper color. Keep it light, because the paint is transparent | hex | `#fffefd` |
| **Flow** |  |  |  |
| `burst` | How hard fresh water pushes pigment outward | 0 to 20 | 3.5 |
| `reach` | How far the paint runs out from the brush | 0.2 to 3 | 0.8 |
| `waterSpread` | How fast the water itself spreads | 0 to 0.25 | 0.16 |
| `fingers` | 0 spreads evenly, 1 branches | 0 to 1 | 1 |
| `fingerSize` | Finger detail. Higher gives smaller, more numerous fingers | 0.02 to 0.25 | 0.185 |
| `diffuse` | Slow softening wherever the paper is wet | 0 to 0.06 | 0.036 |
| `diffuseFresh` | Extra softening in fresh water | 0 to 1.5 | 0.15 |
| **Brush** |  |  |  |
| `brushSize` | Brush width, as a share of the canvas height | 0.02 to 0.15 | 0.065 |
| `brushPigment` | How much color the brush releases | 0 to 6 | 3.7 |
| `brushWater` | How much water it carries | 0 to 2 | 1.1 |
| `speedThin` | How much it swells when slow and thins when fast | 0 to 1 | 0.95 |
| `edgePigment` | 0 is even color, 1 gathers it at the edge of the bristles | 0 to 1 | 0.65 |
| `palette` | Colors the brush rotates through | list of hex | seven colors |
| **Page** |  |  |  |
| `washes` | Strength of the pale pools laid on a new sheet | 0 to 2 | 0 |
| `textFade` | 1 makes paint fainter on the left, behind a headline | 0 to 1 | 0 |
| `touch` | `true` lets fingers paint, and stops the page scrolling from the canvas |  | `false` |
| `target` | The element that listens for the cursor (JavaScript only) |  | the canvas's parent |

## From JavaScript

``` js
const sheet = WetOnWet.create(canvas, { ...WetOnWet.presets.damp, touch: true });

sheet.set({ burst: 12 });   // change settings while the paint is wet
sheet.brush(120, 80);       // move the brush yourself, in CSS pixels
sheet.lift();               // take it off the paper
sheet.clear();              // new sheet
sheet.toDataURL();          // the painting as a PNG
sheet.get();                // current settings
sheet.destroy();
```

`create` returns `null` when the browser has no WebGL2, and the canvas stays empty.

## Good to know

- With "reduce motion" turned on, the paint moves only while someone presses and drags.
- The simulation pauses when the canvas is off screen or the tab is hidden.
- It advances once per screen refresh, so paint spreads faster on a 120 Hz display than on a 60 Hz one.
- It has no pen pressure yet. That would be a welcome contribution.

## License

[MIT](LICENSE). Use it, change it, and show me what you paint.
