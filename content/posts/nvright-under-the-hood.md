+++
title = "Getting a keystroke on screen in one frame"
date = 2026-12-03
description = "Building nvright, a native Windows front end for Neovim running in WSL: where the latency goes, and how the text gets to look right."
+++

[nvright](https://github.com/johnright/nvright) is a Neovim front end for
Windows, written in Rust. The window is native, Neovim runs inside WSL, and the
goal I kept measuring against was simple: when you press a key, the character
should be on screen on the very next frame.

The story of why I wrote it is in [another post](@/posts/nvright-latency.md),
here it's just how it works and the numbers I measured.

<!-- more -->

## The shape of it

nvright starts `nvim --embed` inside WSL through `wsl.exe` and talks to it over
msgpack-RPC on stdin/stdout. It attaches as a UI with `ext_linegrid` and
`ext_multigrid`, so every Neovim window and float is its own grid and the GUI
does the compositing.

Redraw events come in batches that end with a `flush`. The RPC thread only
parses; the whole batch goes to the window thread when the flush arrives, the
grid state gets updated, and one frame is drawn. Nothing is rendered halfway
through a batch, so you never see a frame with half a scroll applied.

Rendering is wgpu (Vulkan by default, DX12 as a fallback), with glyphs
rasterized by DirectWrite and cached in an atlas. Each row of the grid becomes a
list of instances, cached by a stable row id, so scrolling a 2000-line file
mostly moves rows around instead of rebuilding them.

## Where the time goes

There's a `--latency` flag that timestamps every keystroke through the pipeline:
key event, the matching Neovim flush, frame handed to the compositor. With my
full config (treesitter, LSP, blink.cmp, the usual) on a 600-line TypeScript
file:

| | p50 | p90 |
|---|---|---|
| key → frame presented | 3.3 ms | 5 ms |
| of which inside Neovim | 2.6 ms | |

Most of that is Neovim itself, the GUI part is well under a millisecond.

That's when the frame is handed over though, not when you see it. On Windows
every windowed app goes through the compositor (DWM), which shows a new frame
once per refresh. To see what you
actually get, I wrote a small tool that sends real keystrokes with `SendInput`
and polls the screen until the pixels change. On a 75 Hz monitor, maximized
2560×1369 window:

| | p50 | p90 | p99 | missed a frame |
|---|---|---|---|---|
| `nvim --clean` | 14.1 ms | 15.8 ms | 18.9 ms | 0.2% |
| my full config | 14.2 ms | 16.1 ms | 18.2 ms | 0.6% |

One refresh at 75 Hz is 13.3 ms. So almost every keystroke lands on the next
composited frame, and the median is basically the compositor's clock. There
isn't much left to gain inside the app below that. What can still go wrong is
missing a refresh, so that's the number I watch.

A few things keep it there:

**Never wait for vsync on the window thread.** The swapchain uses Mailbox with
at most one frame in flight. `present` returns right away, the newest frame
wins, and what reaches DWM is what was just drawn, not something queued two
frames ago.

**Only tick when something moves.** Animations (cursor, smooth scrolling,
floats fading in) need one frame per refresh. That tick comes from a separate
thread blocked in `DwmFlush`, which pokes the event loop and gets parked as soon
as nothing is animating. When you're just typing there's no timer at all: a
frame is drawn when Neovim flushes, and that's it.

**Measure on the real machine.** On my laptop, a hybrid Intel/NVIDIA one, DX12's
`present` sometimes stalled for 8–23 ms, probably the cross-adapter copy. With
Vulkan I haven't seen it again, which is why Vulkan is the default now. Without
the timings in `--latency` I would have blamed Neovim.

## Making the text look right

Latency was mostly a matter of not doing things. Text took me longer, it's a
lot of small details.

**ClearType, properly.** Glyphs are rasterized by DirectWrite with ClearType,
so you get the same subpixel shapes as the rest of Windows. Subpixel coverage is
three alpha values per pixel, one per channel, and regular alpha blending can't
do that. The shader uses dual-source blending, so each color channel gets its
own weight:

```wgsl
// dst = color + dst * (1 - weight), per channel
struct FragmentOut {
    @location(0) @blend_src(0) color: vec4<f32>,
    @location(0) @blend_src(1) weight: vec4<f32>,
};
```

On top of that comes the gamma and contrast correction DirectWrite applies
depending on the text color. Without it, light text on a dark background looks
thin and dark text looks bold. I tuned it against screenshots of Zed until the
ink matched.

**Box drawing that touches.** I like extra line spacing, and with `linespace`
the box-drawing glyphs from the font only cover their own line, so vertical
borders turn into dashed lines. nvright draws U+2500–U+259F itself, sized to the
whole cell: light and heavy lines, dashes, rounded corners, diagonals, blocks.
Diagonals bleed a pixel sideways, or the corners between rows show tiny notches.

**Ligatures anchored to cells.** Text is shaped per run with cosmic-text and
cached, but every glyph still belongs to a grid cell. Ligatures look like
ligatures, and the cursor still moves one cell at a time.

## Memory

About 70 MB in Task Manager with my full config. The Rust heap is around
1.3 MB; the rest belongs to the GPU driver. The same window on DX12 sat around
120 MB, one more reason Vulkan is the default.

## Try it

nvright is MIT licensed and on [GitHub](https://github.com/johnright/nvright).
If something feels slow, run it with `--latency` and open an issue with the
output. Most of the fixes in this post started from one of those.
