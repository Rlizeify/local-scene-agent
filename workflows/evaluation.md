# Evaluation: is this worth going to?

## The rule score (deterministic)
`lsa evaluate --events-file <file>` (or `-` for stdin). Add `--no-window` for an event outside the current weekend.

Pipeline:
1. **Hard filters → `excluded`:** excluded places, venue marked closed, top-level avoid-keywords, age limit above `constraints.max_age_limit_ok`, cheapest ticket over `budget.hard_max`, outside the window, and the profile's `evaluation.hard_filters`.
2. **Weighted criteria (each 0–1; unknown = 0.5 and listed in `unknowns`):**
   - `interest`: best-matching interest × that interest's rank. Keyword hits, favorite rooms and followed artists/promoters all count; an interest's own `avoid_keywords` cancels it.
   - `distance`: travel time from the user's area map (≤15 min = 1.0, sliding to 0.2 at `max_drive_minutes`, 0 beyond).
   - `venue`: one of their rooms (1.0), in their directory (0.8), marked verify (0.5).
   - `price`: free (1.0) down to 0 at the hard max.
   - `timing`: late starts for non-night-owls, anything before `earliest_start`.
   - `novelty`: from the log: "wouldn't go back" (0.1), skipped before (0.3), loved it (0.9), new (1.0).
   - custom criteria: positive/negative signal words.
   - **Size check** (if `evaluation.turnout` applies to the event): `size: small` → `excluded` ("too small to be worth the trip"); `unknown` or missing → listed in `unknowns` and capped below the Top bar; `big` → +`big_bonus`.
3. **Adjustments:** +0.5 recurring (if `prefer_recurring`), +0.3 free (if `free_bonus`), plus the profile's own.
4. **Caps.**
5. **Verdict:** `top` ≥ top_threshold, `pick` ≥ pick_threshold, `maybe` within 1.5 below, otherwise `skip`.

The result names the interest it matched (`interest`), which decides its digest section.

## Sizing an event (before you score it)
When the profile has `evaluation.turnout`, set `size` and `size_evidence` on every event it applies to (markets, fairs, pop-ups, art walks, festivals, theme nights). Look for:
- the vendor count or posted lineup on the organizer's own page or posts ("60+ vendors");
- how long it has run (years, edition number, "monthly since 2019");
- recap photos or press from past editions showing a real crowd, or an empty room;
- interested/going counts on the ticketing or RSVP page;
- the footprint: a park, street closure or hall vs. one bar patio or a parking-lot corner;
- the organizer's other events.

`big` = 50+ vendors, a street closure, or a well-known event · `mid` = about 20–50 vendors or clearly established · `small` = under about 20 vendors, a first edition with no lineup, or past photos of an empty room · `unknown` = nothing found. A listing that exists only on an aggregator (no organizer page, no lineup) is `unknown`; a nice flyer is not evidence. Never invent a vendor count. When the user reports a dead one ("nobody was there"), log it with `--return no` so novelty sinks it too, and treat that series as `small` until a specific edition shows otherwise.

## Your judgement (the fit score)
The rule score can't read a lineup or a vibe. Adjust it using:
- **Their rules of thumb** (`goals.operating_rules`): e.g. "recurring beats exceptional" or "go alone" means small, regular, solo-friendly rooms beat a big one-off.
- **The specific ask:** "something chill" or "with my parents" re-weights for this request only; say so.
- **Quality signals you can see:** a headliner they follow, a sold-out warning, a last-minute venue change, terrible reviews of a new promoter.

When your fit score differs from the rule score by 2+ points, say why in a few words. To record it: `lsa log add --events-file <file> --fit-score 8.5 --why '...'`.

## Answering "is this worth it?"
Lead with yes / maybe / skip and one line why, in terms of *their* taste. Then the facts (when, where, price, age, travel time) and anything unverified. If it's a yes, offer to log it as `going`. Never buy or RSVP without an explicit yes.
