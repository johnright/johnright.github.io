+++
title = "nvright runs on Linux and nobody told me"
date = 2026-12-09
description = "I wrote a Neovim GUI for Windows. One evening I tried it on my Linux laptop, mostly as a joke."
+++

The roadmap of [nvright](https://github.com/johnright/nvright) had a line under
"Not planned": native Linux builds. I wrote that line myself. The whole point
was Windows, WSL and ClearType, because that's my work laptop.

<!-- more -->

At home I have CachyOS and a tiling window manager, and I live in Ghostty. One
evening I was bored and asked myself the obvious question: does it even start
on Linux?

It compiles there, I knew that much. But I had never opened the window. Not
once.

So I tried. First inside WSL, where there is no Vulkan driver, and it died
before showing anything. One line later it fell back to OpenGL and there it
was: my config, my colorscheme, the markdown preview next to the buffer. Drawn
by the CPU, so slow, but there.

Then the real laptop, with a real GPU. Clone, `cargo build`, run. The window was
up in about a quarter of a second.

## What it took

Twelve lines, at first.

- OpenGL when there is no Vulkan.
- `Ctrl+Shift+V`. On Windows the GUI reads the clipboard itself. On Linux it
  just asks Neovim for the `+` register, which already knows how to do it.

Then I used it for ten minutes and the touchpad felt slow. On Windows a
touchpad sends fractions of a line, on Linux it sends pixels, and I was
scrolling one line per cell of finger travel. Now there's a `touchpad-speed`
option and I stopped thinking about it.

The last thing was the text. It was grayscale, and next to ClearType on the
work laptop it looked soft. Now it's subpixel on Linux too. All together it's
about a hundred lines.

Everything else was already working: the text, the animations, the scrollbar,
the preview, images. winit, wgpu and cosmic-text did the hard part long before
I asked.

## What doesn't work

I'm not going to pretend it's the same thing as on Windows.

- Dropping a file on the window does nothing.
- Pasting a screenshot into a markdown file, no.
- Jump list, taskbar progress, acrylic blur: those are Windows things and they
  stay there.

Windows is still where nvright gets all the attention, because that's where I
spend eight hours a day. But I use it at home now, so the Linux side will get
fixed the same way the Windows side did: something annoys me, I fix it.

## Trying it

On Arch or CachyOS there's a PKGBUILD in the repo:

```
git clone https://github.com/johnright/nvright
cd nvright/pkg/arch
makepkg -si
```

Anywhere else you need Rust and that's it:

```
git clone https://github.com/johnright/nvright
cd nvright
cargo build --release
./target/release/nvright
```

If it doesn't start on your setup, open an
[issue](https://github.com/johnright/nvright/issues) and tell me what you run.
I only have one laptop to test on.
