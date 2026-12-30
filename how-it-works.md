# How it works

The sheet is a grid at half the screen's resolution, kept in a floating-point texture on the GPU. Each cell holds two things: **pigment** (three numbers) and **water** (one number). On every frame the water and pigment move twice, then the sheet is drawn.

This is a much simplified version of the model in Curtis et al., *Computer-Generated Watercolor*.

## Color is what the paint takes away

Watercolor is transparent. Light goes through the pigment, bounces off the paper and goes through again. So pigment is stored as absorbance, the amount of light it removes, and the final color is

    color = paper × exp(−pigment × granulation)

Two colors that meet darken like glazes, instead of averaging into grey as they would in RGB. `granulation` follows the paper's tooth: pigment settles in the valleys, and the ridges stay paler.

## How paint moves

Each cell trades with its four neighbors.

1.  **Fibers.** The paper is full of thin, randomly oriented strands. How easily two cells trade depends on the fibers between them (`fibers`).
2.  **Softening.** Pigment evens out quickly where water was just laid (`diffuseFresh`) and slowly after it settles (`diffuse`). It only moves where both cells are wet.
3.  **The push.** Fresh water on a wet sheet is a small hill, and it flows outward, carrying pigment with it (`burst`). Whatever leaves one cell arrives in the next, so no paint appears or disappears. Where the flow slows down, pigment gathers and the edge comes out darker. The push fades as the water settles, so wet strokes don't dry into hard rings.
4.  **Fingers.** Water runs faster through some channels in the paper than others. That uneven speed splits a round drop into branches (`fingers`, `fingerSize`).
5.  **Wetness.** Extra water sinks in over time (`evaporation`), but the sheet never dries below its own wetness (`paperWet`). This matters more than any other setting. On dry paper, color stops at the edge of the water the brush laid.

## The brush

The brush is a soft tuft, stamped many times along the path so that it reads as one stroke. The idea of a tuft that flattens and changes with movement comes from Chu and Tai's brush model.

- **Speed changes everything.** It is measured in time, not per mouse event. Slow strokes are wide, round, wet and full of pigment. Fast ones are thin, long and dry, with gaps where the bristles skip.
- **Water goes farther than pigment.** The brush wets the paper past its bristles, in uneven lobes, which gives the color somewhere to run.
- **Bristles hold paint at their edge** (`edgePigment`). That edge only shows on paper the brush hasn't just wet. Where a stroke crosses its own water, the color bleeds in evenly.
- **Color comes in waves.** Between them the brush is mostly water, and it opens up the paint underneath. The hue rotates through the palette with distance.
- **Resting and flicking.** A resting brush keeps bleeding into a pool. A fast flick tapers off. The brush runs down over a long stroke and refills when idle.

## What it leaves out

- Water has no momentum, so it blooms and branches but does not swirl.
- There are no true backruns, the cauliflower edges you get when water hits a half-dry wash.
- The bristles don't bend, and there is no pen pressure.

## Sources

- Curtis, Anderson, Seims, Fleischer and Salesin. [*Computer-Generated Watercolor*](https://grail.cs.washington.edu/projects/watercolor/). SIGGRAPH 1997.
- Chu and Tai. [*An Efficient Brush Model for Physically-Based 3D Painting*](https://cse.hkust.edu.hk/VCB/PG02.pdf). Pacific Graphics 2002.
- Chu and Tai. [*MoXi: Real-Time Ink Dispersion in Absorbent Paper*](https://history.siggraph.org/learning/moxi-real-time-ink-dispersion-in-absorbent-paper-by-chu-and-tai-2). SIGGRAPH 2005.
