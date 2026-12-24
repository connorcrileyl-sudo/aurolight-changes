# AuroLight: suggested changes

Ideas to make AuroLight easier to read and use.

**[See the before and after](https://aurolight-changes.dawn-boat-e04e.workers.dev)**
and keep, discard or comment on each change. At the end, **Copy for your AI**
copies your answers so you can paste them into your AI.

## What’s new

New suggestions will be added here, newest first.

- **24 December 2026:** a note on
  [keyboard use and accessibility](CSS-ISSUES.md#10-keyboard-use-and-accessibility-not-tested-yet),
  which still needs testing.
- **24 December 2026:** [your logos as SVG](logos/README.md), with two versions
  of Olier to pick from.
- **24 December 2026:** [every change in one list](ALL-CHANGES.md), small ones
  included, for your AI.
- **24 December 2026:** [changes that need code](NEEDS-CODE.md). CSS alone
  can’t do these, like opening the sidebar in one click with no pin.
- **24 December 2026:** [side space on wide windows](CHANGES.md#side-space-on-wide-windows)
  (only here, not on the before and after page), a few diagrams, and
  [how these were decided](#how-these-were-decided).
- **24 December 2026:** logos as SVG, and lighter pictures.
- **24 December 2026:** softer white on the cream pages, and a note on which
  differences are on purpose.
- **24 December 2026:** first version.

## The long-term fix: a design system

The changes in here fix the pages you have now. But every new page can drift
again, because your AI has no list to follow.

A design system is that list: your sizes, colours, buttons and cards.

- Your AI reads it first, so new pages match from the start.
- You change a thing once, instead of on every page.
- You stop fixing the same small problems again and again.
- Social posts you make with AI match too: same colours, fonts and feel.

There isn’t one in here. It should be yours, and your AI can help you make it.

```mermaid
flowchart LR
  A["Your design system<br/>sizes, colours, buttons, cards"] --> B["Your AI reads it first"]
  B --> C["New pages"]
  B --> D["New cards and buttons"]
  B --> E["Social posts"]
  C & D & E --> F["Everything looks like AuroLight"]
```

## Give this to your AI

Open your AI in the AuroLight code and paste this:

> Read FOR-AI.md, CSS-ISSUES.md, ALL-CHANGES.md, CHANGES.md, NEEDS-CODE.md and
> changes.css in
> https://github.com/connorcrileyl-sudo/aurolight-changes
> Then look through our code and help us make our own design system. Show us a
> short plan before you change anything.

## What is in here

| File | What it is |
| --- | --- |
| [FOR-AI.md](FOR-AI.md) | Basic steps for your AI, and why things were changed |
| [CSS-ISSUES.md](CSS-ISSUES.md) | General problems, like small text, too many sizes and heavy logos |
| [CHANGES.md](CHANGES.md) | Every suggested change and the reason |
| [ALL-CHANGES.md](ALL-CHANGES.md) | Every change in one list, small ones included |
| [NEEDS-CODE.md](NEEDS-CODE.md) | The parts CSS can’t do, and how to do them |
| [changes.css](changes.css) | The exact sizes and colours |
| [logos/](logos/README.md) | Your four logos as SVG |

Nothing on your real site was touched. Take what you like and skip the rest.
Everything here is for light mode. Dark mode was not touched.

## How these were decided

1. Connor went through the live site page by page, as a user and a web
   designer, and wrote down what felt hard to read, crowded or uneven.
2. He talked each one through with an AI (Claude), which tried the change on a
   copy of the page.
3. They compared before and after, and changed or dropped what didn’t feel
   right. Many went through several rounds.
4. Where it could be measured, it was: text sizes, contrast, line length,
   overlaps and file sizes, at computer and phone widths.
5. Each change was marked as a UI standard, ease of use, your call, or just
   taste, so you can see which ones matter most.

It was not tested with AuroLight’s own readers, and nobody saw your code. You
know both better, so your view comes first.
