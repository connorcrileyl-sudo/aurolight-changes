# General issues: CSS and file sizes

These are patterns, not single bugs. A design system fixes most of them,
because each one comes from picking a new number every time.

Counted in the CSS the live site loaded in December 2026 (44 style files). It
is not the source code, so the AI should check the numbers again there.

| What | Now | A good aim |
| --- | --- | --- |
| Text sizes | 28 | 7 or 8 |
| Text smaller than 14px | about half of all size settings | none |
| Corner sizes | 19, from 2px to 26px | 3 or 4 |
| Shadows | 45 | 2 or 3 |
| Animation speeds | 31 | 3 |
| Screen widths where the layout changes | 22 | 3 or 4 |

## 1. The text is too small

12px and 13px are the two most used sizes, and some text is 9 to 11px. That is
hard to read, most of all for older readers and on phones.

**Fix:** nothing under 14px, and 16px or more for reading.

## 2. Too many text sizes

There are sizes like 11.5, 12, 12.5, 13 and 13.5px. Nobody sees these as
different on purpose. They only make pages feel a bit uneven.

**Fix:** one short list, each size with a name and a job (small print, details,
buttons, reading, card title, section title, page title).

![28 text sizes now, compared with a short list](diagrams/text-sizes.svg)

## 3. The same thing has many styles

On 12 pages there were 9 sizes of card title and 9 button heights. Many pages
have their own style for a card, a toolbar, a search box or an empty page.

**Fix:** one shared component for each, used everywhere.

## 4. Corners, shadows and speeds are picked one by one

Corners use almost every size from 2 to 10px. There are 45 shadows, and
animation speeds like .14, .15, .16 and .18 seconds.

**Fix:** a few named values. The site already has `--radius-control` and
`--radius-panel`. Use them everywhere and do the same for shadows and speeds.

## 5. Too many layout widths

Most of the layout changes at 900px and 600px, which is good. But there are
about 20 more one-off widths, and things overlap in between. The Knowledge
Bank buttons covered The Timeline tab, for example.

**Fix:** keep 600 and 900, add one or two for bigger screens, and let things
wrap by themselves.

## 6. Some things are hard to see over the picture

See-through white buttons and pale edges almost vanish over the sky.

**Fix:** check text and buttons on top of the real background, not on plain
white. Text needs a contrast of 4.5 to 1.

## 7. Long lines and long pages

Article lines ran up to 150 characters, and the Timeline was about 140 screens.
Article text is also stretched to both edges, which leaves uneven gaps.

**Fix:** about 80 characters a line, lined up on the left only, and long pages
split up.

## 8. The logos are much heavier than they need to be

They are PNG pictures, far bigger than the size they show at:

| Logo | File now | Real size | Shows at (up to) | Small WebP instead |
| --- | --- | --- | --- | --- |
| Olier | 349 KB | 486 x 512 | 24px wide | about 10 KB |
| The Mother’s symbol | 206 KB | 1166 x 959 | 56px wide | about 2 KB |
| AuroLight | 189 KB | 512 x 512 | 48px wide | about 10 KB |
| Sri Aurobindo’s symbol | 126 KB | 1237 x 925 | 56px wide | about 1 KB |

That is 870 KB, and it could be about 22 KB.

**Fix:** use SVG. It stays sharp at any size, and the design system and social
posts can use the same file. The original artwork is best. If you don’t have
it, there are redrawn SVGs in [logos/](logos/README.md). The symbols have a set
shape and meaning, so have someone who knows them check those first. A WebP
about three times the size it shows at is also fine.

## 9. Small pictures sent at full size

Some channel pictures are 900 x 900 and show at 48px. The Daily Inspiration
backgrounds are up to 329 KB each.

**Fix:** save each picture near the size it shows at (two or three times, for
sharp screens), and give each type a limit. For example, 20 KB for a small
round picture and 150 KB for a big background.

## 10. Keyboard use and accessibility: not tested yet

This was not properly checked, so please test it yourselves. After launch is
fine.

- Use the Tab key on every page. You should always see where you are.
- Every icon button needs a name for screen readers.
- Text needs a contrast of 4.5 to 1. Outlines that show where you are need
  3 to 1.
- Buttons should be easy to tap on a phone, about 44px.

**Watch out in `changes.css`:** sections 3, 6 and 24 replace the outline on
the search box, books and logo with something softer. Books and logo use a very
pale green (`#b7dfcd`), which is probably too faint for keyboard users. Keep the
soft look for the mouse, and use a strong outline for the keyboard, like
`outline: 2px solid var(--action)` on `:focus-visible`.

## What is already good

- The code is light: about 140 KB is sent when the site first opens.
- Book covers are small, about 9 KB each.
- Files are saved in the browser, so the second visit is fast.
- Shared colours and variables are already there, so a design system has a
  real start.
- Text can be made bigger in the settings.
- Many animations turn off for people who ask for less motion.
- Most buttons show clearly when you use the keyboard.
