# Body Maintenance

A static, single-page reference site on evidence-based health and fitness. No build step, no framework, no dependencies to install.

## Architecture

Three moving parts:

- **`index.html`** — the entire application. Inline CSS and JS, plus a baked-in copy of all content. Loads `marked` and `highlight.js` from CDN, builds the sidebar nav from the manifest, then renders markdown into the content pane on click.
- **`build.py`** — bakes `manifest.json` and every markdown file into `index.html` so it runs from `file://`.
- **`manifest.json`** — the single source of truth for site structure. Nothing appears in the nav unless it's listed here.
- **`content/**/*.md`** — one markdown file per page.

Adding a page means writing the markdown file *and* registering it in `manifest.json`. Neither alone is enough.

## Navigation model (3 levels)

`manifest.json` has a `sections` array. A node's shape determines how it renders:

| Node shape | Renders as |
|---|---|
| `file`, no `children` | Top-level page (e.g. Overview) |
| `children`, no `file` | Collapsible top-level section with an icon (e.g. Diet) |
| `file` + `children` | Mid-level page that also expands to grandchildren (e.g. Mobility & Flexibility) |

Three levels is the maximum `index.html` supports. Sections carry an `icon` (a geometric glyph: ◎ ◈ ◇ ◉).

## Content conventions

Match these when writing or editing pages — they are load-bearing for how the site reads and renders.

- **Evidence tags.** Claims carry `[STRONG]`, `[MODERATE]`, or `[EMERGING]` in brackets. `index.html` post-processes these into styled badges, so the literal bracket syntax matters — and only those three exist. Any other bracketed word renders as plain text.
- **Citations.** Blockquote immediately after the claim: `> [Source: Author (Year) — description](https://pubmed.ncbi.nlm.nih.gov/PMID/)`. Do not invent PMIDs — if the exact ID isn't known, link a PubMed search URL instead.
- **Internal links.** Repo-root-relative paths, not URLs: `[Hips](content/exercise/mobility/hips.md)`. The click handler intercepts these and loads the page in-pane.
- **Structure.** H1 title, short framing paragraph, then `---`-separated sections. Tables for anything comparative. Deep-dive pages end with a `## See Also` list.
- Parent pages do not link down to their children — the nav handles that.

## Content is baked in — rebuild after editing

`index.html` normally can't read local files over `file://` (browsers block `fetch()` there). So `build.py` embeds `manifest.json` and every markdown page into a `<script id="siteData" type="application/json">` block, between the `BUILD:DATA:START` / `BUILD:DATA:END` markers.

**After editing any `.md` file or `manifest.json`, run:**

```
python3 build.py
```

Then just open `index.html` — double-click it, no server needed. The build reports any file listed in the manifest but missing from disk, and any markdown file on disk that no manifest entry points at.

The runtime prefers the embedded copy but falls back to `fetch()` when the page is served over `http://`. So `python3 -m http.server 8000` still works and picks up markdown edits live, without a rebuild — useful while writing. The baked copy is what makes the double-click path work.

The CDN `<script>` tags still need a network connection on first load; the browser caches them afterward.

## In-page links

`renderer.link` tags any href ending in `.md`, optionally followed by `#section`, with `class="internal-link"` and leaves off `target="_blank"`. `renderer.heading` gives every heading an `id` via `slugify`: lowercase, apostrophes dropped, other non-alphanumerics become `-`, so "World's Greatest Stretch" becomes `worlds-greatest-stretch`. The click handler passes the `#section` part to `loadPage`, which scrolls to it after rendering. A bare `#section` link with no `.md` path is treated as external, so always write the full path: `content/exercise/exercise-guide.md#goblet-squat`. A delegated click handler on `#contentInner` intercepts those, looks the path up in `PAGE_INDEX` (a flattened `file -> {item, sectionTitle, subsectionTitle}` map built from the manifest), and loads the page in-pane with a correct breadcrumb. A cross-reference only works if its target is registered in `manifest.json`.

**Browser history.** All navigation (sidebar clicks and in-page links) goes through `navigate(file, anchor)`. It saves the current scroll position into the current history entry, then `pushState`s a new one with the hash `#/<file>#<anchor>`. The popstate handler calls `showFile`, which restores the saved scroll, or else jumps to the anchor, or else goes to the top. A same-page anchor scrolls without re-rendering. Scroll is also saved on a 250 ms debounce so a refresh returns to the same spot. On startup, `loadManifest` opens whatever page the hash names, which makes bookmarks and refresh work. Don't call `loadPage` directly from new UI, or Back will skip that view. Content scrolls inside `#contentScroll`, not the window, so the browser can't restore scroll by itself (`history.scrollRestoration = 'manual'`).

## Sections

- **Exercise** — mobility, cardiovascular, strength, recovery (each with deep-dive children)
- **Diet** — longevity/anti-inflammatory, body composition, gut & metabolic health
- **Mind & Nervous System** — breathwork, emotional awareness

### Strength & Muscle subtree

The strength deep-dives are written around one specific goal: **relative strength** — getting stronger while staying lean, rather than hypertrophy. `content/exercise/strength/gym-program.md` is a 12-month, 2–3×/week plan for a returning lifter using commercial-gym equipment (Vasa). If editing these, keep the framing consistent: heavy loads, low-to-moderate volume, long rests, calories at maintenance. The parent `strength-muscle.md` remains general-purpose and does not assume that goal.

`content/exercise/strength/kettlebell-amrap.md` is the companion conditioning program: a 12-week, 3×/week plan built on 20-minute AMRAPs. Its load-bearing ideas are the three session intents (**Pace** = nasal-breathing aerobic, **Heavy** = one bell up with rest-as-needed, **Push** = beat the log), a fixed **Benchmark** (Session 1 frozen at its week-1 form and run as a nasal-effort test *in place of* a Pace day in weeks 1/4/8/12, not an extra session; a "Week by Week" table spells out all 12 weeks), and the progression order *rounds → load → complexity*. Bell sizes are given by test ("20 clean swings fresh") rather than by prescribed weight, so the page works for any bell collection. The gym program and the kettlebell page cross-link in their See Also sections and share a "Combining With the Gym" scheduling table — if either program's weekly structure changes, check that table still matches.

The 12 weeks run **Pace · Heavy · Push from week 1** because the user already had ~6 weeks of training when starting. Push is capped at 8/10 in weeks 1–2 only, and a note covers true beginners (Pace · Pace · Push until week 5). The warm-up is **mostly bodyweight by the user's choice** (about 5 min: jumping jacks, squats, hip hinges, inchworms, reverse lunges, world's greatest stretch). It ends with a short bell piece that is kept on purpose: 5 deadlifts, then 10 swings, plus 3 clean & presses per side on Heavy day only. Halos and Turkish get-ups are not in the warm-up. Session 3's fourth movement is a one-arm row; halos are never inside the clock.

### My Workouts (the user's actual week)

`content/exercise/my-workouts.md` is the first item under Exercise: a mid-level page with two children, the Exercise Guide and the Kettlebell Log. It is the user's whole training week, written **deliberately bare**: moves and sets only, with every exercise name linking to the Exercise Guide. No cues, explanation, evidence tags or See Also. The user asked for "zero info" so it can be followed mid-workout.

- **Week:** Mon KB Pace · Tue Hip Day · Wed KB Heavy · Thu Hip Day · Fri KB Push · Sat Full-Body Mobility · Sun Rest, plus a daily 7-min **Daily Primer** (wall press-out isometrics, a banded bridge hold, dead bugs, and a knee-to-wall ankle rock) and a **Standing Reset** done through the day. Dead bugs and the reset were added Nov 30 for the lower-back pinch. The ankle rock was added Nov 30 at the user's request for daily ankle work; it's low-load, supports squat depth, and also stays on Saturday. It was called the Hip Primer until Nov 30, and was renamed once it covered core and ankles too. The heading slug is `every-day-daily-primer-7-min`, and Sunday links to it, so update that link if the duration changes
- **Sunday is rest by Claude's choice.** The user asked for hip work on every non-KB day, but tendons need recovery between loading sessions, so only the Primer runs on Sunday
- **The hip work is strength-first.** The user believes strength, not mobility, is their limiter, and the hip plan follows gluteal-tendinopathy management (see the Hip section below)
- **Each KB day opens with a Goal | Last time | Move up when table.** The thresholds come from the program page's Progression Rules. **When logging a session, update that day's "Last time" cell too**, not just the Kettlebell Log. Push's Last time shows total reps, because that's the score to beat
- **It duplicates the kettlebell templates, warm-up and cool-downs** from `kettlebell-amrap.md`. A change to the sessions or the warm-up must be mirrored here. The per-day cool-downs exist only on this page

### Exercise Guide (child of My Workouts)

`content/exercise/exercise-guide.md` has one H3 entry for **every exercise used in My Workouts**, grouped under H2 categories. Each entry has: What it is / Why it's in your plan / How to do it / Common mistakes / Hip note / Progression / Used in / a YouTube *search* link (never an invented video URL). It also holds the **Hip Rules** section.

My Workouts carries no cues or explanations. Every exercise name links to its guide entry. The kettlebell program page's session tables and warm-up link there too. When adding an exercise to My Workouts, add its guide entry and link it. Heading text is the anchor, so renaming a heading breaks links. Link checks: build.py doesn't validate anchors, so re-run a slug check after renaming.

### Kettlebell Log (user's personal data)

`content/exercise/strength/kettlebell-log.md` holds the user's real Benchmark scores. The user reports a result in chat (bell, score like "11 rounds + 10 swings + 3 squats", nasal Y/N, notes); Claude fills that week's row in the current cycle table and runs `python3 build.py`. **Every** session the user reports (Pace, Heavy, Push, Benchmark) also gets a row in the Session Log table: date, session, bell, rounds, notes. Bells are recorded in kg; the user often reports pounds, so convert (1 lb = 0.4536 kg) and keep the original in brackets, e.g. "22.7 kg (50 lb)". Compute **Total reps** as rounds × 30 + partial reps (one Session 1 round = 10 swings + 5 squats + 5 push-ups + 10 rows), and **vs. Week 1** as % change in total reps against the first score *at the same bell*. A bell change starts a new baseline; restarting the 12-week arc adds a new "Cycle N" table. The Session Log also has a Total reps column. Fill it in for Pace (30 reps per round) and Push (46 per round: rounds × 46 + partial reps), and leave it blank for Heavy. If the Session 1 or Session 3 template changes, the per-round figures on the log page must change with it.

**Push metrics (decided by the user):** the Push reps stay as they are (one-arm, 8/side swings, 5/side for everything else). That makes a round about 46 reps and about 2:20 long, an accepted exception to the program's 45–90 sec rule. The first-time target is **6–8 rounds**, then beat your last Push. Push rounds aren't comparable to Pace or Heavy rounds, so a lower Push count is expected, not a regression.

### Hip plan (user-specific, lives in My Workouts)

The user reported a **blocked deep squat, weak/unstable hips, and outer-hip pain when turning the hip outward**. **The right hip is the worse side. The left hip consistently sits higher** (reported Nov 28, 2026). **The user shifts their weight onto the left leg when standing** (Nov 30), which pushes the left hip out and up. That likely explains most of the high left hip, but not the right hip pain. It may also be the user unconsciously avoiding loading the sore right side, and the Tue/Thu side-to-side check should show whether that's so. The mirror self-test for hip height was skipped: the user has no mirror and felt it wouldn't add much. Suggested a physio leg-length check if it persists sitting and standing. **The user sees a chiropractor, who "lengthens the right leg or shortens the left" nearly every visit (reported Nov 29).** That matches the left side sitting higher. Explained that the lying-down leg check chiropractors use is unreliable. An adjustment can't change bone length, and a difference that's back every visit means the cause isn't being fixed. Whether it's a real bone difference or how the pelvis sits is unknown until it's measured standing. No plan change: hip strengthening is the main treatment for outer-hip pain either way, and a heel lift is a clinician's call only if a real difference over about 1 cm is found. The user doesn't notice the difference day to day, **except that it's hard to stand up straight without shifting their weight** onto one leg (Nov 29). Which leg they shift onto is the next open question. If it's the right, that habit hangs on the sore hip and compresses the tendon. Interim advice given: feet hip-width with weight even, or a staggered stance with one foot slightly forward if that's more comfortable, and don't let the hip push out sideways. **The user's lower back also feels pinched** (Nov 29). It pinches when standing straight, and shifting weight helps only a little (Nov 30). Working idea, not confirmed: the back may pinch when standing straight and evenly, and shifting may be how the user escapes it, which would point to a back that's sensitive to arching, with stiff hip flexors and weak glutes. Interim self-test given: stand with soft knees, ribs down and a light glute squeeze, and see whether the pinch eases. Watch for leg symptoms (numbness, tingling, pain below the knee), which mean a physio or doctor, and for back tightness that's worse after the KB swing and deadlift days, which points to a hinge fault (see When to Back Off on the program page). My Workouts says single-leg moves start on the right, with the left matching its reps. If the side-to-side comparison (side plank hold, step-down in the mirror) shows the right is clearly weaker, add one extra set on the right for the side plank, hip hike and lateral step-down. The hip work (the Daily Primer and Hip Days in `content/exercise/my-workouts.md`, plus the Hip Rules and per-exercise progressions in `content/exercise/exercise-guide.md`) is built on gluteal-tendinopathy management (LEAP trial):

- No outer-hip stretching or compressive positions: pigeon, figure-4, 90/90, crossing the legs
- Isometric abduction for pain, then progressive glute loading
- **Dynamic over static alignment.** The plan targets how the hip stays level under single-leg load (pelvic drop, knee caving), which is what loads the outer-hip tendons. The user has no mirror, so the Step-Up, Hip Hike and Lateral Step-Down guide entries carry a **Check yourself** line: film a set on the phone, or feel the hip bones stay level, with the knee over the second toe. Feedback is what changes the movement pattern; strength alone doesn't. Static pelvic asymmetry is not something strengthening changes, and it's common in people without pain
- **Banded standing knee drive (Sat):** the user feels a resistance or limit in the hips near the top, but not pain (Nov 28). Explained this as the gap between active and passive hip flexion, which is normal and trainable and tied to the blocked squat. Asked them to self-test by pulling the knee up by hand on both sides: if it goes noticeably higher, it's a strength limit, so keep training just below it; if it stops at the same spot with a deep front-of-hip or groin pinch, it may be the joint (an FAI flag), so stay below the pinch and consider a physio. **Result (Nov 28): the knee goes higher by hand, so it's a strength limit, not a joint block.** The guide entry now has a Hip note and a progression (1-sec → 3-sec hold → stronger band)
- Pain rule: up to 3/10, no worse that night or the next morning. **Single-leg moves (step-ups, step-downs, hip hikes, lunges) must cause no increase in pain**
- The referral list includes groin/front-of-hip pinch (possible FAI), night or rest pain, trauma, and nerve signs. There's also a self-check: if the outer hip isn't tender to press, a tendon cause is less likely, so see a physio sooner

**No double-dipping across the week.** The kettlebell days own the squat and hinge volume. Hip Days do side-to-side and single-leg glute work the KB days don't:

- **Tue:** lateral walk (band at the feet), kneeling side plank with leg raise, goblet squat with a slow lower and pause (the one dedicated squat-depth slot), low step-up
- **Thu:** no squats or hinges, since it follows Heavy day. Banded bridge, hip hike, lateral step-down, kneeling side plank with leg raise
- **Dec 1 upgrade, at the user's request after a Tuesday Hip Day that "was great":** the lateral walk's old progression (band at the feet) became its starting position. The side plank's baseline is now kneeling on the bottom knee with the top leg straight and raised. Its guide heading was renamed to Kneeling Side Plank with Leg Raise, slug `kneeling-side-plank-with-leg-raise`
- **Hip Day cool-down (added Dec 1 at the user's request), the same on Tue and Thu:** kneeling hip-flexor stretch, adductor rock-back (a new guide entry), and wide-knee child's pose. All three avoid the outer-hip compression ruled out by the Hip Rules, so no pigeon, figure-4 or 90/90. Hip Days are now about 20 min
- **Sat:** deliberately light on glutes, to keep about 48 h between hip-loading sessions

An evidence review (LEAP, Grimaldi, Alizadeh 2023 on resistance training and range of motion) shaped this. The loaded slow-lower goblet squat is what's expected to restore squat depth, since bodyweight and band work alone don't increase range. Before adding hip exercises, check the whole week for overlap.

**Augment, don't replace (user's instruction, Nov 28, 2026):** the user likes the current Daily Primer and Hip Day exercises. New hip findings (alignment, side-to-side differences, range limits) should add to that work, with extra sets, cues or a new move, not swap existing moves out. Still check the whole week for overlap before adding anything. Don't add external-rotation stretches unless the user says the pain is gone. There used to be a separate Hip Routine page; it was folded into My Workouts so only one page needs keeping in sync.

### Working with the user on training

The user does the workouts and **dumps feedback in chat while training**, often without answering Claude's questions right away. Act on each piece of feedback as it comes in, keep a running list of open questions, and don't re-ask. When the user asks for a summary, give numbered feedback points first, then ask the open questions **one at a time**, as the global rule says.

### Open items (as of Nov 30, 2026)

Questions asked and not yet answered:

1. **Tue/Thu side-to-side comparison:** side plank hold in seconds per side, and whether the pelvis drops more on the right in the lateral step-down (filmed, or felt with hands on the hip bones). If the right is clearly weaker, add one extra right-side set for the side plank, hip hike and lateral step-down
2. **Lower back pinch, follow-up:** it pinches when standing straight, shifting barely helps, and tightening the core eases it but is hard to keep up and to remember (Nov 30). Daily dead bugs went into the Primer, plus a Standing Reset entry tied to everyday cues. In a couple of weeks, ask whether the pinch is easing

Declined: an effort (RPE) scale in the Exercise Guide (Nov 30). Don't offer it again unless the user asks.

Reminders:

- **Redo the Benchmark when healthy.** The week-1 score (13 rounds, 16 kg) was taken while sick and only half nasal, so it's a practice run, not the baseline
- Heavy was 4 rounds at 22.7 kg (50 lb), under the 5–8 target. Watch the next Heavy sessions
- Ask the user to report partial rounds on Pace and Push

Remove an item from this list once it's resolved.

**Queue edits when the user asks (Nov 30):** while the user is giving feedback or answering questions, they may ask Claude to queue changes instead of making them. Then keep a numbered list of the queued changes in each reply, and apply them all at once, CLAUDE.md included, only when the user says go.

### Diet: Protein Playbook

`content/diet/protein-playbook.md` is the practical companion to Body Composition, written for a 225 lb lifter with a chaotic eating schedule who wants to keep sweets and snacks and isn't chasing a shredded look. Load-bearing ideas: the target is **1.6 g/kg (~160 g for 102 kg)**, not the 2.2 g/kg ceiling; **anchors** (two shakes + one protein-built meal) instead of meal plans; habits are added **one at a time** with checkbox tracking before gram counting. Fast food and snack values are approximate and labeled that way.

### Cardiovascular subtree

`content/exercise/cardio/running-program.md` is a 12-week, 3×/week Zone 2 running plan. Its load-bearing ideas: sessions are prescribed in **minutes, never distance**; the **HR cap governor** (run until HR crosses the top of Zone 2, walk until it drops ~10 bpm, repeat) is what makes running a Zone 2 activity for a non-runner; volume grows ≤10%/week with every 4th week a step-back; intervals (4×4) appear only in Block 3. The benchmark is **pace at a fixed HR over 30 min**, not a time trial. It has its own "Combining With..." tables pairing it with the kettlebell and gym programs — the three programs' scheduling tables should agree with each other.
