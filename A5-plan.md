# A5 — Final Project Plan

**Ujjawal Agrawal · HCDE 410**
**Project:** Can a listener's Spotify history predict which Seattle shows they'll actually attend?

## Introduction / Motivation

Seattle has more live shows on any given weekend than anyone can attend. Listeners currently choose through some mix of habit, social feeds, and venue calendars — none of which use the strongest signal available: their own listening history. This project builds a transparent scoring model that ranks upcoming Seattle concerts by how likely I am to attend them, based on my Spotify listening history, adjusted for venue distance and ticket price. Just as important, the project audits where that data fails — which artists, genres, and venue sizes the model cannot see — because a recommendation built on incomplete data quietly inherits those blind spots.

## Background / Related Work

The closest prior work to this project predicts whether an individual will attend a specific event. Nguyen, Karg, Valadkhani, and McDonald (2022) frame event attendance as an individual-level prediction problem and show that machine learning can predict it from a person's past behavior, using a "step-forward" approach that adds predictors in stages. That is the same shape as this project — the unit is one listener, and the question is whether their history says they will show up — except that their predictors come from general event-attendance data, while this project uses one listener's Spotify history as the entire signal. Their work establishes that attendance is predictable at the individual level; this project tests whether listening history alone carries enough of that signal.

A second line of work recommends the concerts themselves rather than predicting attendance. Abel and Goddard (2023) build a live-concert performance recommender that ranks performances from a listener's ideal and "antithesis" setlist preferences — what they want to hear, and what they want to avoid. Their system treats taste as something that can be stated and then matched to a performance, while this project treats taste as something revealed in listening behavior: instead of asking which setlist a listener prefers, it infers preference from how often and how recently they actually played each artist. The two approaches are complementary — Abel and Goddard show that concert choice can be personalized at all, and this project asks whether revealed listening predicts the same choice without any stated preference.

The third piece of the puzzle is location. In location-aware music recommendation, researchers have shown that adding a listener's geographic context — where they are, and where the music is — improves recommendations over content and collaborative filtering alone (Schedl et al., "Location-Aware Music Artist Recommendation," MMM 2014). That finding is the direct justification for RQ2: venue distance is not a footnote to listening, but a signal in its own right, and the plan tests it explicitly by comparing listening-only rankings against listening-plus-distance rankings. The difference from that work is that this project measures distance against a single fixed home point and reports whether the adjustment changes anything at all — if it does not, that is a finding, not a failure.

Together, these three lines of work leave the gap this project sits in: attendance prediction has been shown to work at the individual level, concert recommendation has been shown to work from stated preferences, and location has been shown to improve music recommendation — but no prior work tests whether one listener's streaming history, made fully transparent and validated against the shows they actually attended, predicts their own concert attendance. That is what A5 through A7 do.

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

## References

- Nguyen, J. K., Karg, A., Valadkhani, A., & McDonald, H. (2022). Predicting individual event attendance with machine learning: A "step-forward" approach. *Applied Economics, 54*(27). https://doi.org/10.1080/00036846.2021.2003747
- Abel, E., & Goddard, A. (2023). A live concert performance recommender system utilizing user ideal and antithesis ideal setlist preferences. In *Proceedings of the 2023 15th International Congress on Advanced Applied Informatics Winter (IIAI-AAI-Winter)* (pp. 330–335). IEEE. https://doi.org/10.1109/IIAI-AAI-Winter61682.2023.00067
- Schedl, M., & Schnitzer, D. (2014). Location-aware music artist recommendation. In C. Gurrin et al. (Eds.), *MultiMedia Modeling (MMM 2014), Part II*, LNCS 8326 (pp. 205–213). Springer. https://doi.org/10.1007/978-3-319-04117-9_19
