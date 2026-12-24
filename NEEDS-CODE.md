# Changes that need code, not just CSS

`changes.css` can’t do these on its own. They worked in the test version
with small scripts, but in the real code each one is a small edit.
Nothing here needs to happen before launch.

## Sidebar: one click, no pin

- **Now:** the button goes open, then pin, then close. It has a
  `data-pinned` state.
- **Change:** one click opens it and it stays open. One click closes it.
- **How:** opening sets it to pinned straight away, and closing clears both.
  You can then remove the separate pin step.
- **Label:** use “Close sidebar” when it is open, for the tooltip and for
  screen readers.
- CSS sections 10 and 20 only change the icon. **Without this edit the
  button would show a close icon but still pin on the first click.**

## Sidebar: go back from a book or article

- **Now:** inside a book, clicking eLibrary does nothing, because you are
  already in that section. Knowledge Bank articles do the same.
- **Change:** clicking the section you are in does the same as the back
  arrow.

## Text sizes: the whole site, not only some places

- CSS sections 26 and 33 only cover some of the text. The rest was raised
  by a script that moved every size up to the nearest step, never down.
- **In your code:** make the steps shared settings, then replace each size.

| Size in the code now | New size |
| --- | --- |
| 9 to under 11px | 13px |
| 11 to under 12px | 14px |
| 12 to under 14px | 15px |
| 14 to under 16px | 16px |
| 16 to under 18px | 17px |
| 18 to 19px | 19px |
| over 19 to 21px | 21px |
| over 21 to 24px | 24px |
| over 24 to 28px | 28px |
| over 28 to 32px | 32px |

Sizes under 9px or over 32px were left alone.

## Daily Inspiration: smoother and faster

- **Now:** the card goes blank, moves 20px sideways, then fades back in.
- **Change:** keep the old card on screen until the new one is drawn, then
  fade between them over about half a second. Nothing moves sideways. Skip
  the fade for people who ask for less motion.
- **Hidden cause of the stutter:** every new card is turned into an image
  file of about 4.5 MB straight away, twice per click, which freezes the
  page for a moment. Look for `toBlob`. Make the file only when someone
  shares or saves, or at least wait until the card has settled.

## Daily Inspiration: words you can read on a phone

- CSS section 40 makes the card taller and puts the quote on it as real text.
- **It also needs:** `--daily-art` set to the picture the reader picked, a
  light text colour on the dark pictures, and `inert` removed from the quote
  on phones.

## The Timeline

- Picking a time frame and then a year needs new parts on the page. CSS
  section 55 styles them and names what it expects: `data-tl-strip`,
  `data-tl-year` and `data-tl-grid`.

## Book covers

- The white strips and the pale lettering are in the image files. They
  need new images, not CSS.
