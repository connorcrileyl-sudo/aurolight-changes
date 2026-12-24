# Every change in one list

For your AI. This is everything that was tried, small things included.
Reasons are in `CHANGES.md`, exact values in `changes.css`, and the parts
that need code in `NEEDS-CODE.md`.

## CSS, by section number in `changes.css`

There is no section 37. Sections 6 and 24 to 25 include taste and colour
choices, so check `CHANGES.md` before using them.

- **1.** Active tab: flat line, no curled ends
- **2.** Controls: soft white, subtle mint edge
- **3.** Search: normal width, soft glow, no sweeping line
- **4.** Continue reading: soft cards with the same thin mint edge as every
  other card and button
- **5.** One hover colour and one timing everywhere
- **6.** Books: plain hardcovers. No fake page edge, spine shine or shelf
  strip, and a small light shadow (was 5px 8px 11px at 35%). On hover: a
  soft green outline, a tiny lift and 4% brighter, no shadow. The site clips
  each book to its own box, which cut off the hover ring.
- **7.** Continue reading: cards line up with the search box and heading
- **8.** Top right controls share one right edge and one height
- **9.** Sidebar: the bar stays still, only the button under the mouse
  lights up
- **10.** Expand button: a sidebar icon instead of a hamburger, with the
  same size and hover as the buttons below it. Icon: Lucide
  "panel-left-open" (ISC licence).
- **11.** Softer shadows everywhere, and no second heavy shadow under the
  main page search box while it has the cursor
- **12.** Empty Bookmarks page: bigger text, more room, brand green
- **13.** Every page: flat line under the active tab or title, and the same
  search box as the eLibrary
- **14.** My Space, narrower windows: the small tabs get their own line, so
  neither set of tabs is cut off. An open sidebar takes 208px, hence the
  second rule.
- **15.** Empty pages: a bigger, green icon with a lighter line
- **16.** Filters: real boxes that line up with their labels, all on one
  line when there is room
- **17.** Sort and filter buttons: white like the eLibrary ones, filled only
  while they are open
- **18.** Filters are always there on desktop, so no button to open them
- **19.** Search and Ask Olier: the same box in the same place
- **20.** Open sidebar: a "close" icon instead of the pin. Icon: Lucide
  "panel-left-close" (ISC licence).
- **21.** Logo text: big enough to read
- **22.** Sidebar words stay still on hover; only the colour changes.
- **23.** Open sidebar, narrower windows: tighter eLibrary tabs, so
  "Mother's Agenda" is not cut off.
- **24.** Logo: no growing on hover. The word turns green and the round
  symbol gets a soft mint ring; its own colours are not touched.
- **25.** One hover rule for every button: not picked = light mint with
  green text; picked = mint, one step deeper on hover.
- **26.** Small text raised: nothing under 14px except the little count.
- **27.** Page tabs: plain words side by side on one thin line. No boxes and
  no fills. Picked = heavier green text and a thick green line; hover =
  green text and a mint line. Outlines are only for buttons.
- **28.** Search and Ask Olier boxes, Recent and "..." buttons: white with
  the same mint edge as the eLibrary.
- **29.** Cards and pictures stay still on hover. Only the title turns
  green. Library books: see section 6.
- **30.** "..." menu: bigger text, a little tighter, same hover as other
  buttons.
- **31.** My Space and Knowledge Bank: every button follows the one hover
  rule (section 25), and the glass buttons get the same mint edge as
  elsewhere.
- **32.** Knowledge Bank: the buttons stay in the top corner. On smaller
  windows they shrink to icons (the site already does this on scroll), so
  all three tabs fit. Pointing at an icon still shows its name. Joined
  eLibrary tabs, open sidebar, narrow window: a little tighter. From 1100px
  there is room to breathe. Words on the buttons again from 1440px, with
  slightly tighter tabs. Smallest computer windows, sidebar open: no icons
  in the tabs, and My Bookmarks in the eLibrary is an icon too.
- **33.** One size per kind of title. Empty page 28, section 24, card and
  book 19, buttons 16, small tabs 15.
- **34.** The leftover greyish green is the same fresh mint everywhere.
- **35.** Buttons that were missing the mint edge, and white cards. Daily
  Inspiration: icons and "View Quote" line up with the card. Book reader:
  the same mint edge on its top buttons.
- **36.** Books line up with their titles and the heading above.
- **38.** Phone: Match Words and Seek Meaning fill the search box, half
  each.
- **39.** My Space and Knowledge Bank: every card answers the mouse the same
  way. Soft mint fill, green title, no new outline, nothing moves. Channel
  tiles get the same white card and thin border as the others.
- **40.** Daily Inspiration on phones: the words are part of the picture and
  shrink with it. Here the card is taller, shows the art without words, and
  the quote sits on it as large real text. Needs code: set --daily-art to
  the picture the reader picked, use a light text colour on the dark ones,
  and drop "inert" from the quote on phones.
- **41.** People cards: the text wraps around and under the photo, so a
  narrow window has no empty column, and no stretched gaps between words.
- **42.** Knowledge Bank articles, like the big blogs: one centred column
  with larger text (about 80 characters a line, was about 150), and pictures
  a little wider than the words.
- **43.** Book reader: a narrower page, about 85 characters a line (was
  102).
- **44.** Phone and tablet: the round icon buttons that had no edge now
  match the ones beside them.
- **45.** My Space, the row under the page tabs: one pill for all of them
  (All notes, General notes, Images, Auroville and so on). White with a thin
  mint edge, picked = filled. The line is only for the big page tabs.
- **46.** "Write a note" is a white box like the search boxes; no line
  sliding across on hover.
- **47.** My Space empty pages: same title size and spacing on all of them.
  A circle looks smaller than a square, so the video icon is a bit bigger.
- **48.** Phone and tablet: the page name at the top (My Space, eLibrary
  ...) was 22px, smaller than titles further down the page.
- **49.** Phone and tablet: the menu button gets the same edge as the other
  round buttons at the top.
- **50.** Phone and tablet: the "All books" menu gets the mint edge too.
- **51.** Small buttons where one is always picked (Match Words, filters,
  the list/shelf switch): filled = picked, thin outline = pointing at it.
  The sidebar and single buttons keep the light fill when you point. The
  filters already have a 1px border, so they need less. The list/shelf
  switch: the outline follows its round ends.
- **52.** Knowledge Bank cards: the bookmark button always shows. It used to
  appear only when you pointed at the card.
- **53.** Settings, profile and sidebar menus open as one piece: a short
  fade and an 8px slide. Before, the panel came from the left while its rows
  came from the right, each with its own delay, and some rows didn't move.
- **54.** One white for every box and button: halfway between the old
  see-through 35% and pure white. Pop-up menus, the book page and covers
  stay solid, because they sit on top of other text. Big empty boxes look
  brighter than small buttons in the same white, so the search boxes and
  Continue reading cards are a little softer. Pages with a plain cream
  background (Knowledge Bank, My Space): white stands out more there than
  over the sky, so search, filters and sort are softer.
- **55.** The Timeline: pick a time frame, then a year, instead of one page
  about 140 screens long. Events sit two across, like their own last two
  time frames, so no half is empty. Text is 14px and up, left-aligned. Needs
  code: [data-tl-strip], [data-tl-year] and [data-tl-grid]. Phones: the logo
  stays at the top, so the row of years stops under it.
- **56.** Buttons that stay on screen while you scroll sit on a solid strip,
  so the page slides under them instead of showing through. They still
  shrink.
- **57.** Cards and other big boxes share one edge: as thick as the
  buttons', but softer, because a big outline looks stronger. Pointing at
  one brings the full green back.
- **58.** Wide windows: the eLibrary, Knowledge Bank and My Space stop
  growing at 1360px and sit in the middle, like Search and Daily Inspiration
  already do. Only the site's own side margin setting changes. 284 and 76
  are the open and closed sidebar. Below about 1690px (open) nothing
  changes.

## Code, not CSS

- Sidebar opens and closes in one click, with no pin step
- Clicking eLibrary or Knowledge Bank inside a book or article goes back
- Every text size on the site moved up to one short list
- Daily Inspiration fades between quotes and doesn’t move sideways
- Daily Inspiration makes its 4.5 MB image later, not twice on every click
- The Timeline: pick a time frame, then a year

## Images

- White strips at the sides of some book covers filled with the cover’s
  own colour
- Brighter or darker lettering on the palest covers (a preview only, it is
  your artwork)
- Four logos redrawn as SVG, with two versions of Olier (see `logos/`)

## Noticed, not changed

- “Listen Olier” should say “Listen to Olier”
- The Timeline’s web address opens the main Knowledge Bank page
- The dot on the menu button doesn’t say it means unread news
- The blank part of a My Space video card does nothing when clicked
- Small channel pictures and daily backgrounds are sent bigger than needed
- Dark mode was not touched or checked
- Keyboard use and accessibility were not properly tested (see
  `CSS-ISSUES.md`, part 10)
