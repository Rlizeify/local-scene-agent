# Configuration

Your profile is `~/.local-scene-agent/users/<id>/profile.yaml`. The onboarding interview writes it; you can edit it by hand. After editing:
```bash
lsa --user <id> profile touch --change 'what you changed'
lsa --user <id> profile validate
lsa --user <id> profile approve
```
The fully annotated example is [`configuration/example-profile.yaml`](../configuration/example-profile.yaml); six more are in [`examples/hypothetical-profiles/`](../examples/hypothetical-profiles/).

## The parts that drive ranking

### Interests (the big one)
```yaml
interests:
  - id: techno
    label: Techno & house          # becomes a digest section heading
    weight: 5                      # rank: top ≈ 5, last ≈ 1
    keywords: [techno, house, acid, warehouse]
    venues: [Small Room, Other Room]       # favorite rooms: strong match + venue bonus
    artists: [Some DJ]                     # followed artists/promoters: strongest match
    promoters: [Some Crew]
    avoid_keywords: [edm]                  # cancels THIS interest's match only
```
An event's interest score = match strength (keywords < favorite room < followed artist) × the interest's rank. Its best interest picks its digest section.

**Standing slots.** Give an interest `min_per_digest: 1` (up to 5) when the user wants that kind of thing offered *every* weekend ("an emo or punk night every weekend"). Every run then searches for it specifically (each keyword × each area on the map, plus its rooms and promoters), its section always appears and is topped up from events below the pick bar, its best option rides along in the push line, and if nothing exists the digest says so instead of quietly leaving it out.
```yaml
  - id: punk
    label: Emo & punk nights
    weight: 4
    keywords: [emo night, pop punk, punk, hardcore]
    min_per_digest: 1
```

### The map
```yaml
home:
  base: Neighborhood, City
  max_drive_minutes: 60            # beyond this, distance scores 0 (not excluded)
  areas:
    - {name: Home, places: [Neighborhood, Next Neighborhood], minutes: 10}
    - {name: Downtown, places: [Downtown, City], minutes: 25}
  excluded_places: [Somewhere]     # hard filter
```
Venues in your directory carry an `area`, so events at known rooms always land on the map even if the listing's city is vague.

### Criteria weights
| id | What it measures |
|---|---|
| `interest` | match to what you love, scaled by rank |
| `distance` | travel time on your map |
| `venue` | your rooms / your directory / marked verify |
| `price` | vs. comfortable and hard max |
| `timing` | late starts (unless `late_nights`), `earliest_start` |
| `novelty` | from your log: loved it, skipped it, "never again", new |
| custom | any id with `positive_signals` / `negative_signals` |

### Size check (turnout)
For markets, flea and vintage fairs, pop-ups, art walks, festivals and theme nights, the crowd or the number of vendors *is* the event, and a tiny one isn't worth the drive. Turn the check on for those interests:
```yaml
evaluation:
  turnout:
    applies_to: [markets, punk]             # interest ids (the event's best match)
    keywords: [market, flea, pop-up, festival, fair]   # or any event that mentions these
    drop_small: true                        # default true: small = excluded
    unknown_max_score: 7.9                  # default: just under top_threshold
    big_bonus: 0.3                          # default 0.3
```
Claude sets each event's `size` (`big` / `mid` / `small` / `unknown`) and `size_evidence` from what it can find: vendor count or posted lineup, years running, recap photos, interested/going counts, the footprint, the organizer's track record. Aggregator-only listings count as no evidence. Small ones are excluded ("too small to be worth the trip"); unknown ones can still be picks, tagged `size?`, but never reach the Top; big ones get a small bump. Small-room shows, classes and run clubs shouldn't be in `applies_to`: small is fine there.

### Rules: hard filters, caps, adjustments
Same shape; fields are any event field (`title`, `venue`, `city`, `price_min`, `age_limit`, `start_hour`, `day`, `tags`, `description`) or a key in `event.extra`. Ops: `contains_any`, `not_contains_any`, `equals`, `in`, `not_in`, `lt`, `lte`, `gt`, `gte`, `missing`.
```yaml
evaluation:
  hard_filters:
    - {field: start_hour, op: gte, value: 19, reason: after bedtime}
  caps:
    - {field: price_min, op: gt, value: 60, max_score: 7, reason: pricey, never top-tier}
  adjustments:
    - {field: day, op: equals, value: sunday, points: -1, reason: Sundays are for resting}
```

### Built-in hard filters
Excluded places, venues marked `closed`, top-level `avoid_keywords`, age limit above `constraints.max_age_limit_ok`, cheapest ticket over `budget.hard_max`, outside the window.

### Built-in bonuses
+0.5 for recurring events when `goals.prefer_recurring`; +0.3 for free events when `budget.free_bonus`. Events matching none of your interests are capped at 4.

## Time: ranked, never hidden
Nobody wants a great show hidden because it starts late or lands on their surf morning. They want to know, and decide. So time only ever **lowers the rank and adds a heads-up**:
```yaml
weekend:
  bedtime: "20:00"          # starts within an hour of it (or after): -late_penalty; ends after it: -half
  late_penalty: 1.5         # default 1.5
  prefer_daytime: true      # evening starts score lower on timing
  earliest_start: "06:00"   # earlier starts score lower on timing
anchors:
  - {label: Surfing, day: saturday, start: "07:00", end: "12:00", conflict_penalty: 0.5}
```
The digest says why: "heads-up: starts 8:30pm, near or past your 8pm bedtime", "heads-up: during Surfing (Sat 07:00-12:00): you'd skip it or leave early". Recurring events get the same heads-ups.

## Themes to skip
`avoid_keywords` excludes on words. `avoid_themes` covers what words miss; Claude judges it from what the listing is about:
```yaml
avoid_themes:
  - political events or overtly political acts
```

## Email and calendar (scheduled runs)
```yaml
user:
  email: you@example.com         # local only
automation:
  email_digest: {enabled: true, to: self, subject_prefix: Weekend picks, reply_to_add: true}
  calendar: {auto_add: true, which: top, title_prefix: "[Scene] ", only_verified: true, default_minutes: 120}
```
Standing opt-ins: the digest email goes only to your own inbox; calendar entries go only on your own calendar, marked free, no guests, no duplicates.

## Calendar pieces
- `anchors`: standing weekly plans (always shown).
- `recurring`: `rule` is `every <day>`, `first|second|third|fourth|last <day>` (or 1st/2nd/3rd/4th), optional `months` for seasonal ones.
- `annual`: `months`; shown under "Coming up" this month and next.
- `fallbacks`: no-plan, walk-in options shown when a weekend is thin.

## Sources and your own guide
```yaml
sources:
  - {name: City alt-weekly, url: https://..., access: search, priority: 1, interests: [indie]}
knowledge_base:
  - {type: notion, ref: <page id>, title: My scene guide, use_for: [venues, sources]}
```
Finding sources for a new place (or a trip): `lsa sources discover [--place 'Eugene, OR']`, see [workflows/source-discovery.md](../workflows/source-discovery.md).

`access`: `fetch` (readable page), `search` (blocks bots / JS-only), `browser`, `app` (you check it; the digest reminds you). The knowledge base is read each run and **never edited** without your yes.
