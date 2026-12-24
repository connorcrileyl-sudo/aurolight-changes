# For the AI working on AuroLight

**The most important thing here is a design system. It is the long-term fix.**
The other changes only fix today’s pages. Without one shared list to follow,
new pages will drift apart again. There is none yet, so your job is to help
the team make their own. The other changes come after that.

Read these first:

- `CSS-ISSUES.md`: general problems to look for
- `CHANGES.md`: every suggestion and why
- `ALL-CHANGES.md`: every change in one list, small ones included
- `NEEDS-CODE.md`: the parts CSS can’t do, like the one-click sidebar
- `changes.css`: the exact values

Everything here is for light mode only. Dark mode was not touched or checked, so
plan it separately.

## Your job

1. **Read the AuroLight code first.** Do not change anything yet. Find where
   colours, text sizes, buttons, cards, search boxes, page tabs, menus and page
   layouts are defined, and list what is repeated or slightly different.
2. **Compare it with `CSS-ISSUES.md` and `CHANGES.md`.** They were made from
   the live website, not from the code, so trust the code when they disagree.
   Tell the team about anything that doesn’t fit.
3. **Show the team a short plan** and ask which changes they want.
   Nothing here is decided yet.
4. **Then write the design system in the AuroLight code:** one short rules
   file, the values as shared variables, and one shared component for each thing
   (button, card, search box, tabs, menu, empty page).
5. **Point your own instructions file at it** (for example AGENTS.md or
   CLAUDE.md), so every new page or card starts from it.
6. **Make it work for social posts too.** The team also makes posts with AI, so
   add a short part with the colours, fonts, logo use, picture style and tone,
   written so it can be pasted into an image or text tool.
7. **Move pages over one at a time,** on a branch, checking computer, tablet
   and phone each time.

`changes.css` was laid over the live site, so it matches built class names
loosely and uses `!important`. Use it to see the exact values. Don’t paste it
in. Move the values into the real components. When two sections set the same
thing, the later one is right.

## Who made this

Connor, a web designer who lives in Nepal. Not part of the AuroLight team.

These are suggestions from someone who cares about the work. The team decides.

## Why these changes

- **The main reason:** the same thing looks different from page to page. On
  12 pages there were 9 sizes of card title and 9 button heights.
- **Older readers:** much of the text was very small, so it is all a little
  larger.
- **Easy to see:** buttons and edges almost vanished over the sky picture.
- **Calm:** fewer things jump, slide, grow or cast heavy shadows.
- **Easy to use:** things look clickable, line up, and stay where they were.
- **Shorter pages and lines:** the Timeline was about 140 screens long, and
  lines of text ran up to 150 characters.
- **Not pushed:** how much green to use is the team’s call. The way books move
  is only the designer’s taste.

## Basic starting points

These are not a design system, only ideas for one. What the team wants comes
first. The exact values are in `changes.css`.

- One short list of text sizes, with nothing under 14px.
- One button, one card, one search box, used on every page.
- One set of colours, with one look for “pointed at” and one for “picked”.
- One speed for everything that moves, and nothing that grows or jumps.
- Text people can read over the sky picture: contrast of 4.5 to 1 or more.
- Lines of about 80 characters at most, and very long pages split up.
- One widest size for page content (1360px here), centred, with side space.
- Check computer, tablet and phone every time.

### Different on purpose

Not everything should get the same white and the same edge. These differences
are deliberate, so please keep them:

- **Big things are softer than small things.** The same white or green looks
  stronger on a big box than on a small button.
- **White depends on what is behind it.** White stands out more on the plain
  cream pages than over the sky.

| What | White | Edge (all 1.5px) |
| --- | --- | --- |
| Buttons | 68% | full soft green |
| Search boxes over the sky | 50% | full soft green |
| Search, filters and sort on cream pages | 22% | full soft green |
| Continue reading cards | 50% | same green at 65% |
| Other cards | 68% | same green at 65% |
| Pop-up menus | solid | |

![Small things are clearer, big things are softer](diagrams/big-and-small.svg)

Write these down as named levels with a reason, not as one value for all.
Matching means the same kind of thing looks the same on every page.
