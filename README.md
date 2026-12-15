# Korea Transit Pass & Trip Budget Calculator

A single-page, no-dependency web tool for travellers to Korea. It compares a **T-money card** with Seoul's **Climate Card short-term pass** on published 2026 fares, adds the Incheon Airport train (AREX), and turns the choice into a whole-trip budget in Korean won and US dollars.

Live: https://qjfjwl2156.github.io/korea-transit-calculator/

## What it does

- **Pass comparison** — T-money pay-as-you-go against the cheapest combination of 1, 2, 3, 5 and 7-day Climate Card passes for the length of stay, including airport-train legs.
- **Break-even line** — how many subway rides a day make the pass pay for itself on the selected trip.
- **Trip budget** — transport on the cheaper pass, the one-off card price, and planning ranges for food, stay and activities at three travel styles, shown in ₩ and $ with an editable exchange rate.
- **Explanations** — input assumptions, the Climate Card's coverage limits, the Incheon Airport one-way rule, and a list of official sources.

## Fares used (checked 16 December 2026)

| Item | Fare |
| --- | --- |
| Seoul subway, adult transport card | ₩1,550 |
| Seoul trunk / branch bus | ₩1,500 |
| Climate Card 1 / 2 / 3 / 5 / 7-day pass | ₩5,000 / 8,000 / 10,000 / 15,000 / 20,000 |
| AREX all-stop, Seoul Station ↔ Terminal 1 | ₩4,750 |
| AREX Express | ₩13,000 |
| TMONEY Travel Card / plastic Climate Card | ₩4,000 / ₩3,000 |

Sources are listed at the bottom of the page and are linked from there. Fares change — check the source before relying on a number.

## Run it

Open `index.html` in a browser. There is no build step and no external request: all CSS, JavaScript, the favicon and the logic are inside the one file.

## Notes

- Food, stay and activity figures are planning ranges, not official prices, and are labelled as such on the page.
- The page is informational. It is not affiliated with the Seoul Metropolitan Government, AREX or T-money.
- Published by Korea Field.

## Files

- `index.html` — the whole tool
- `og-transit.jpg` — 1200×630 share card used for `og:image` / `twitter:image`
