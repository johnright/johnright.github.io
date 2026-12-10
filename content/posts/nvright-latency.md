+++
title = "I made the Neovim GUI I wanted on my work laptop"
date = 2026-11-30
description = "Windows, WSL, Teams, Angular, and a Neovim front end that just flies."
+++

On my personal laptop I run Arch (btw), Neovim in Ghostty, and life is good.
My work laptop runs Windows. I didn't choose that, Teams did. If it weren't
for Teams I'd run Arch at work too, but here we are. So at work Neovim lives in
WSL, inside a terminal.

<!-- more -->

I use heavy LSPs at work. In the terminal it felt responsive enough, at first.
Then I opened Zed. The typing, the scrolling, the text, the characters so sharp
and nice. And back in the terminal, with the LSPs, there were stutters. That
was the thing ruining my life.

"So use Zed", I hear you say. I'd love to. But my day job is Angular, which
means folders full of `*.component.ts`, `*.component.html`,
`*.component.scss`, `*.component.spec.ts`, and I fly through them with
oil.nvim.

One day I was building a form for tracking lab samples. I was late, in full
rush mode, and the stutters I wouldn't even notice on a normal day were driving
me nuts. So I opened VS Code. Not Zed, because of the files thing, and VS Code
was my first editor after Atom, so it's where I run when I panic.

So I started writing my own. The first version was called
right_editor. It's a pun on my name. Very creative, I know. Long live
self-reference. It wasn't meant for anyone else. I got a window to show up,
shoved nvim inside, and not even the keys worked.

The boring stuff goes to an AI. Hey, it's 2026, come on. Life's too short to
type a 76-row table of box-drawing characters by hand, and I'd rather spend
those minutes figuring out why a frame showed up late.

Now it's called [nvright](https://github.com/johnright/nvright). It's still
very rough, but the smoothness while I type is satisfying. OK, maybe my nvim
config has issues, maybe I set up other GUIs wrong, but here it flies.

![nvright demo](/nvright-demo.gif)

The text is drawn by Windows itself, with ClearType, so it looks like it
belongs on the desktop.

Then I got carried away. Smooth cursor and scrolling, floats that fade in, a
scrollbar that shows your search hits and diagnostics. Images right inside
Neovim, through snacks.nvim. A markdown preview next to the buffer, and if you
paste a screenshot into a markdown file it gets saved next to it with the link
already written. Box-drawing characters that actually connect, even with extra
line spacing. Recent files in the taskbar. All of that in about 70 MB of RAM,
which is less than Teams uses to tell me someone reacted with a thumbs up.

And a background image, if you want one. Mine is a photo of my daughter. It
calms me down, and even on the worst Angular days I know I'm doing it for her.

## Trying it

*Update, December 2026: it runs on Linux too now, [here's how that happened](@/posts/nvright-linux.md).*

It's basically an alpha and I'm the only one writing it, so expect rough edges.
But I use it all day at work.

It's free, MIT licensed and Windows only. I built it around Neovim running
inside WSL, that's the setup I use and the one that gets all the attention. A
native Windows Neovim works too, with `--no-wsl`. With
[Scoop](https://scoop.sh):

```
scoop bucket add nvright https://github.com/johnright/nvright
scoop install nvright
```

If something breaks, open an [issue](https://github.com/johnright/nvright/issues).
There's a good chance I already noticed and I'm swearing at it too.
