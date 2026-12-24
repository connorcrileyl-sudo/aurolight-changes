# Every change, and why

“CSS sections” are the numbered parts of `changes.css`. All of this is for light
mode only.

## The long-term fix: a design system

### Fix it once, for every page
- Kind: **Most important**
- The other changes fix the pages you have now. But every new page can drift again, because your AI has no list to follow. A design system is that list: your sizes, colours, buttons and cards. Your AI reads it first, so new pages match from the start, and you change a thing once instead of on every page. It also keeps the social posts you make with AI looking like AuroLight. Your AI can help you make one.
- How: see `FOR-AI.md`

## Your call

### How much green, and which green?
- Kind: Your call
- The old edges and hovers were hard to see over the sky, so I used a soft green. You may not want it everywhere, so it is your call.
- CSS sections: the colours at the top, 25 and 34

### How should the page tabs show where you are?
- Kind: Your call
- The curled line looks like a button with its sides missing. A flat line is the usual sign for “you are on this page”.
- CSS sections: 1, 13, 27

## Book covers

### What happens when you point at a book
- Kind: Just my taste
- Yours is quick and tilts in 3D. I tried calmer ones with softer easing. Not a suggestion, just my taste.
- CSS sections: 6

### White strips on the cover images
- Kind: UI standard
- Some covers have white strips at the sides, which look like a mistake. I filled them with the cover’s own colour.
- No CSS here, this one needs a decision, code or image changes

### Lettering on the palest covers
- Kind: Your call
- The titles were hard to read on the shelf, so I made the lettering brighter or darker. This would mean changing the image files.
- No CSS here, this one needs a decision, code or image changes

## Search, buttons and cards

### Buttons you can see over the sky
- Kind: UI standard
- The buttons almost vanished over the sky, so I made them a bit whiter, with a thin edge.
- CSS sections: 2, 28, 35, 54

### A real search box
- Kind: Ease of use
- Search was only a line, and it swept across the whole page when you clicked. Now it has a soft white inside, a thin edge and a soft glow.
- CSS sections: 3, 13

### Search and Ask Olier: one box, softer shadow
- Kind: Ease of use
- The box jumped and changed size between the two pages, and had a heavy shadow. Now it stays put, with a light one.
- CSS sections: 11, 19

### Picked and pointed at look different
- Kind: UI standard
- It was hard to tell which button was picked and which one you were pointing at. Now the picked one is filled and small buttons get a thin outline when you point.
- CSS sections: 5, 25, 31, 51

### Clearer Continue reading cards
- Kind: Ease of use
- The cards looked washed out over the sky, so I made them whiter, with the same thin green edge as the other cards.
- CSS sections: 4

### Cards: the bookmark button always shows
- Kind: Ease of use
- You only saw the bookmark button when you pointed at a card, so it was easy to miss. Now it always shows. The hover and the edge are also the same on every card.
- CSS sections: 29, 39, 52, 57

### The “...” menu: bigger text
- Kind: Ease of use
- The text was small and the rows were far apart. I made the text bigger and the menu a little tighter, and fixed “Listen Olier”.
- CSS sections: 30

## Sidebar and logo

### Open and close the sidebar in one click
- Kind: Ease of use
- On desktop the button was a hamburger, then a pin, then close. The pin is gone and the icon is now a sidebar. One click opens it, one click closes it.
- CSS sections: 10, 20 (icons only). **The one click needs code:** see `NEEDS-CODE.md`

### Settings menu: opens as one piece
- Kind: Ease of use
- The panel came from the left while its rows came from the right, one by one, and some did not move at all. Now it all fades in together, like a normal menu.
- CSS sections: 53

### A calmer sidebar
- Kind: Ease of use
- The words slid to the right, and the closed bar changed colour all over. Now only the button you point at changes.
- CSS sections: 9, 22

### eLibrary in the sidebar takes you back
- Kind: Ease of use
- Inside a book, clicking eLibrary did nothing. Some people go to the menu instead of the back arrow, so it’s good to have both.
- Needs code: see `NEEDS-CODE.md`

### A logo that is easier to read
- Kind: Ease of use
- “Powered by Olier” was tiny, and the logo grew when you pointed at it. Now it’s bigger and stays still.
- CSS sections: 21, 24

## Page layout

### Knowledge Bank: room for all three tabs
- Kind: Ease of use
- On smaller windows the buttons covered The Timeline. Now they shrink to icons there, so all three tabs fit.
- Note: The buttons don’t move. My Bookmarks stays in the top corner here and in the eLibrary, just as you had it.
- CSS sections: 32

### The Timeline in smaller pieces
- Kind: Ease of use
- It was one page about 140 screens long, with small text and half of most rows empty. Now you pick a time frame, then a year. The text is bigger and events sit side by side.
- Note: Your last two time frames already show events side by side. I used that for all of them.
- CSS sections: 55. It also needs small code changes: see `NEEDS-CODE.md`.

### Top buttons that don’t cover the page
- Kind: Ease of use
- When you scroll, the buttons shrink and float over the words. They still shrink, but now they sit on a solid strip and the page slides under it.
- CSS sections: 56

### Filters that are always there
- Kind: Ease of use
- The filters were hidden behind an icon. There is room on a computer, so they always show.
- Note: Only on computers. Phones and tablets keep the icon, because space is tight there.
- CSS sections: 16, 17, 18

### My Space tabs that do not collide
- Kind: Ease of use
- The two sets of tabs ran into each other on narrow windows. Now the small ones get their own line.
- CSS sections: 14

### My Space: one style for the small filters
- Kind: UI standard
- The small filters had three different styles. Now they all look the same.
- CSS sections: 45

### “Write a note” looks like a place to write
- Kind: UI standard
- It looked like plain text, so you couldn’t tell you could type there. Now it’s a box.
- CSS sections: 46

### Empty pages that match
- Kind: UI standard
- Each empty page was a little different, with small text. Now they all match.
- CSS sections: 12, 15, 47

### Things line up
- Kind: UI standard
- Things were a few pixels off from each other. Now they share one edge.
- CSS sections: 7, 8, 23, 36

### Side space on wide windows
- Kind: UI standard
- On a wide window everything ran from edge to edge, so your eyes had far to travel. Now it stops at 1360px and sits in the middle, like your Search page already does.
- Note: Smaller windows don’t change. In your code it is one setting: `--catalogue-gutter`.
- CSS sections: 58

![Edge to edge now, centred with side space after](diagrams/side-space.svg)

## Reading

### Text sizes: one set, slightly large
- Kind: UI standard
- The CSS has 28 text sizes, and about half of the settings are under 14px. I made one short list, a little bigger for older readers.
- CSS sections: 26, 33, for some of the text. The full list of sizes is in `NEEDS-CODE.md`

### Reading: shorter lines
- Kind: UI standard
- Lines ran up to 150 characters in articles and 100 in books, so it was easy to lose your place. Now they are about 80.
- CSS sections: 42, 43

### People cards that wrap
- Kind: Ease of use
- The photo left a tall empty strip. Now the text wraps around it.
- CSS sections: 41

### Daily Inspiration: smoother change between quotes
- Kind: Ease of use
- When you went to another day, the quote card went blank and jumped sideways. Now the next card fades in.
- Needs code: see `NEEDS-CODE.md`

## Phone and tablet

### Daily Inspiration: words you can read on a phone
- Kind: UI standard
- The words shrink with the picture until you can’t read them. Now the card is taller, with big words on the picture.
- CSS sections: 40

### Easier search buttons on a phone
- Kind: UI standard
- The buttons were small and pushed to one side. Bigger ones are easier to tap.
- CSS sections: 38

### Phone: clearer top bar
- Kind: UI standard
- The page name was smaller than the headings under it, and some round buttons had no edge. Now the name is bigger and the buttons match.
- CSS sections: 44, 48, 49, 50

## Other things noticed, not changed

- **The Timeline link:** Its web address opens the main Knowledge Bank page instead.
- **The dot on the menu button:** It means unread news, but nothing says so.
- **Clicking a video card:** In Knowledge Bank you can click anywhere on a card. In My Space, clicking the blank part of a video card does nothing.
- **Dark mode:** It turns on by itself when someone’s phone or computer is in dark mode. Nothing here touches dark mode. All of this is for light mode.
- **Heavy logo files:** The four logos and symbols are PNG pictures, 870 KB together, but show at 56px wide or less. As SVG they would be tiny and sharp at any size. Redrawn SVGs, with two versions of Olier to pick from, are in `logos/`. Use your original artwork if you have it, and check the symbols first.
