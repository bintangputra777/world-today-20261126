# Dossier — make.fun bounty "Sum up 26 November's world news in one image"

## Bounty (verified 27 Nov 2026, ~07:55 WIB)

- Bounty: **Sum up 26 November's world news in one image** — https://make.fun/bounty/news-image-20261126
- Slug: `news-image-20261126` · Prize: **$100, 50 places paid** (1st $20, 2nd $12, 3rd $6, 4th–10th $2 each, 11th–50th $1.20 each), USDC on Solana. (The task body's $250 figure is stale for this edition — the live board lists $100, same as the 21–25 Nov editions.)
- Deadline: **Saturday 28 Nov 2026, 07:00 WIB** (2026-11-28T00:00:00Z).
- Judging: an AI judge that can see images compares entries two at a time; the image itself must show the day's news (the judge has no news feed).
- Same format as the accepted 19–25 Nov entries (world-today-20261119 … world-today-20261125); this build reuses their verified render pipeline.

## The image — five stories (checked 27 Nov against OneTurn 26 Nov, Algenom Daily Briefing 26 Nov, AP wire and BBC, all dated 26 Nov 2026)

1. **KUWAIT — Two Italians killed in Kuwait drone attack.** Two Italian technicians were killed in a drone strike in Kuwait on Thursday; Italy and Kuwait blame Iran, which denies any role.
2. **ECB — Spain's Hernandez de Cos to lead the ECB.** Eurozone leaders chose Spanish economist Pablo Hernandez de Cos to succeed Christine Lagarde as president of the European Central Bank.
3. **GAZA — Israeli strikes kill 10 in Gaza.** Israeli strikes killed 10 people in Gaza, including a Hamas political official and his wife, Palestinian officials said.
4. **EBOLA — DR Congo Ebola outbreak passes 12,000.** Confirmed Ebola cases in DR Congo passed 12,000, the second-largest outbreak on record, as violence forces some responders to evacuate.
5. **IBIZA — Diesel tanker capsizes off Ibiza, one dies.** The Maltese-flagged tanker Med Emre capsized off Ibiza early Thursday carrying up to 7,000 tonnes of diesel; one crew member died.

Design: same newspaper front-page style as the earlier entries — navy masthead "THE WORLD TODAY / THURSDAY · 26 NOVEMBER 2026", five numbered colour-tagged rows, footer citing major news outlets. Rendered in code with Python/PIL (`scripts/render.py`) — no AI image generator.

## Program

`main.ts` copies `assets/entry.png` to `/output/entry.png` — deterministic, no network. Verified locally: two runs byte-identical and equal to the source asset.
