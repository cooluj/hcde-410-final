# A5 — Final Project Plan

**Ujjawal Agrawal · HCDE 410**
**Project:** Can a listener's Spotify history predict which Seattle shows they'll actually attend?

## Introduction / Motivation

Seattle has more live shows on any given weekend than anyone can attend. Listeners currently choose through some mix of habit, social feeds, and venue calendars — none of which use the strongest signal available: their own listening history. This project builds a transparent scoring model that ranks upcoming Seattle concerts by how likely I am to attend them, based on my Spotify listening history, adjusted for venue distance and ticket price. Just as important, the project audits where that data fails — which artists, genres, and venue sizes the model cannot see — because a recommendation built on incomplete data quietly inherits those blind spots.

## Background

Streaming platforms already predict listening (e.g., Spotify's own recommendation systems), but they optimize for streams, not for physical attendance, and their models are opaque. Ticketing platforms list events but rank by date or popularity, not by personal listening. This project sits in the gap: a small, fully transparent, single-listener model whose every input and weight can be inspected, tested against a popularity-only baseline, and checked against ground truth (the shows I actually attended).

## Research Questions

- **RQ1:** Which listening signals — play frequency and recency per artist — best predict which shows I attend?
- **RQ2:** How much do venue distance and ticket price change the prediction once listening is accounted for?
- **RQ3:** Where does the data fail — which artists, genres, and venue sizes are underrepresented or missing entirely?

## Data

1. **My Spotify listening data.** Primary source: the Spotify Web API's top-artists endpoints (short-, medium-, and long-term), available immediately, plus recently-played data. I have also requested the full streaming-history export from Spotify's privacy page; if it arrives in time, per-artist play counts and recency will be recomputed from the export. The raw export will never be committed to this public repo — only aggregated per-artist counts and recency values.
2. **Ticketmaster Discovery API** — upcoming Seattle events: artist, venue, date, and price ranges where available. This supplies the candidate shows and the price input for RQ2. (Free developer API key.)
3. **Spotify Web API artist metadata** — genres and the 0–100 popularity score. Popularity is the baseline the listening model has to beat.
4. **My attended-shows list** — the shows I actually went to in the study window. This is the ground truth for validation.

Venue distance for RQ2 is computed from the venue location to a fixed home reference point (my neighborhood in Seattle), using straight-line distance as an approximation.

## Methodology

**Scoring model (RQ1).** Each artist gets a listening score combining frequency and recency:

- Every play of an artist contributes a recency weight of 0.5^(days since the play / 90) — a 90-day half-life, so recent listening counts more than old listening, but nothing is fully forgotten.
- The artist's listening score is the sum of those weighted plays. (With API top-artists data instead of the full export, the same idea is approximated with the short/medium/long-term rankings as recency tiers.)

**Adjustments (RQ2).** Each candidate show's listening score is adjusted by two transparent penalty factors:

- Distance factor = 1 / (1 + miles / 10)
- Price factor = 1 / (1 + price in dollars / 50)

I will compare three rankings — listening only, listening + distance, listening + distance + price — and report how much the rankings, and their agreement with ground truth, actually change. If an adjustment doesn't change anything, that is a finding, not a failure.

**Baseline.** A popularity-only ranking using Spotify's 0–100 popularity score, with no personal listening data. The listening model only means something if it beats this.

**Validation.** Candidate shows from the study window are labeled attended / not attended from my attended-shows list. For each ranking (baseline, listening, adjusted), I report where the attended shows land — their median rank and how many fall in the top 5 and top 10. With dozens of attended shows, this is a sanity check on the ranking, not proof of a general model, and the report will frame it that way.

**Coverage audit (RQ3).** For all candidate shows, I report: the share with no Ticketmaster price, the share whose artist has no genre metadata in Spotify, and the distribution across venue sizes. Shows at small/DIY venues that Ticketmaster doesn't list at all will be counted from venue calendars where feasible, or explicitly named as a known gap. Missing data is reported, never silently dropped.

## Timeline

- **Nov 16–23:** Data collection and cleaning — Ticketmaster Seattle events, Spotify metadata, attended-shows list assembled.
- **Nov 24–30:** Build the scoring model; run the popularity-baseline comparison.
- **Dec 1–6:** Validation against attended shows; RQ3 coverage audit.
- **Dec 7–8:** A6 mini-presentation prep (5 slides, 5 minutes).
- **Dec 9:** A6 mini presentation (in class).
- **Dec 10–11:** A7 full report, written in this repo's notebook with the required report headings.

## Limitations (anticipated)

Single listener (me), so findings describe one person's behavior, not listeners in general. Ticketmaster skews toward larger venues, which is itself part of RQ3. If the full Spotify export does not arrive before the analysis window closes, the API top-artists approximation is used and that substitution is stated in the report.
