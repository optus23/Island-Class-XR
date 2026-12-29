# XR Island — working rules

A gamified 3D voxel course portal in the shape of a Super Mario World overworld,
for two near-identical VR/AR courses at UPC CITM. Static site, no backend.

- **Live:** https://optus23.github.io/Island-Class-XR/
- **Repo:** https://github.com/optus23/Island-Class-XR
- **Stack:** Three.js (plain, no React) + Vite (multi-page) + Tailwind v4 / DaisyUI 5
  (CSS-first config, no PostCSS file). GitHub Actions → GitHub Pages.

Priority order, in this order, always: **performance first, visual polish second,
simple for one person to maintain third.**

**This file is public on purpose, and it is the only working note that is.**
Since 9 September 2026 `handoff.md`, `docs/` and `.claude/` are gitignored: the
students read this repository and none of that was written for them. `CLAUDE.md`
stays because it is what stops the next session repeating a mistake, and it is
only useful sitting next to the code it is about. So write it for a stranger:
no marks, no student names, no unpublished exam material, and nothing about the
user a colleague of theirs should not read. The teacher-facing documentation is
`README.md`, including the fork guide at the end of it.

---

## Hard constraints

These come from the brief and are not negotiable without the user saying so.

- **No dates anywhere in map data.** No schedules, no holidays, no week numbers.
  `scripts/validate.mjs` fails the build on a stray `date` / `week` /
  `deadline` field in a level. **Read that as "in MAP DATA", because that is
  what it says and what it protects**: `levels.json` describes the shape of
  the course, not when it happens.
  The exceptions both live in `public/progress.json`, the hand-moved file
  `/admin` writes and everyone else reads — teacher state, never map data:
  1. the manual progress marker, and
  2. **the optional class timetable** (`schedule`, added 13 September 2026 at
     Marc's request — he asked for it twice and I flagged the tension twice
     before building it). `levelId -> "YYYY-MM-DDTHH:mm"`, wall clock in
     Europe/Madrid. See `lib/schedule.js`.
     - **The marker is DERIVED, not advanced.** Every browser works out where
       the class is from the published timetable, so a session opens at the
       minute it is due on every student's phone at once — no token, no
       commit, no two-minute rebuild. That was the point: "no tener que cada
       día sacar el móvil y poner el token y darle a completar".
     - **A manual marker further along always wins.** A timetable is a plan;
       pressing "Completar y avanzar" because the class got ahead must not be
       undone by the clock five minutes later.
     - Times are Madrid wall clock resolved through `Intl`, so 10:00 is 10:00
       in October and in March alike, and the "repeat every N days" filler
       steps plain calendar dates for the same reason.
     - `validate` rejects a schedule key that is not a main-path session: an
       entry that can never fire is worse than no entry, because the marker
       stops halfway through the term and nobody knows why.
  3. **the season calendar** (`seasons`, added 22 November 2026): which skin
     the island wears when, as RECURRING month-day ranges with no year
     (`{season, from: "MM-DD", to: "MM-DD"}`, may wrap the new year). It is
     about how the map LOOKS, never about the course. See "Seasonal skins".
- **No grade percentages anywhere in map data, either.** The island is for
  activities, not for grades — Marc publishes the real weighting separately, in
  each block's own guía docente on the university's platform. There used to be
  a `gradeWeight` field and a "Peso" row in the portal's assessment strip
  (`ui/portal.js`) and the VR panel's rows (`lib/labels.js`); both are gone, and
  `scripts/validate.mjs` fails the build if `gradeWeight` reappears on a level.
  **THERE IS NO EXCEPTION, INCLUDING THE ONE THIS FILE USED TO GRANT.** A
  deliverable's flag carried a `weight` — a percentage — for one round, printed in its
  hover tooltip, on the reasoning that a tooltip is not always-visible chrome.
  That was the rule being broken, not bent, and it came straight back:
  "estoy viendo que en la entrega has puesto que es el diez por ciento del
  curso". The flag now carries `deliverable.kind` instead — a WORD, `graded`
  or `optional` — and `validate` rejects `deliverable.weight` by name.
- **No dates in the COPY either, not just in the fields.** The same tooltip
  said "fecha límite de esta actividad". The island has no relationship with
  the calendar, so what a hand-in has is a **sesión límite** — the last
  SESSION to hand it in. A student navigating this map moves through sessions;
  telling them about a date is telling them about something that is not here.
  Applies to every string in `lib/i18n/*.js`, not only to level data.
- **NO EM DASH IN ANYTHING A READER SEES.** Marc, 1 November 2026: "quita
  estos símbolos, ya que denotan el uso de inteligencia artificial." That is
  the whole reason, and it is about how the course material READS to a
  student, so the rule covers everything they can see: `public/content/**`,
  the prose in `levels.json`, the interface strings in `lib/i18n/*.js`, what
  `/admin` renders, and the `<title>` and `<meta description>` of the three
  HTML entry points. 639 of them came out in one pass.
  **The replacement is chosen by CONTEXT, never globally**, because a single
  substitute gets most sites wrong: a plain hyphen in a citation separator
  (`[Autor - Título](url)`) or an attribution, a colon after a short label or
  before a subtitle, parentheses around an aside, and a comma everywhere
  else. Two traps found by running it: a colon is wrong when the sentence
  already has one or when the next word is a conjunction ("solved: so now"),
  and an aside closed with `)` still needs the comma the second dash was
  doing. The middle dot `·` is NOT affected; it is the separator this UI
  already uses, and it is what the chrome strings became.
  Code comments and `console` lines keep theirs, deliberately: nobody reads
  those in the page, and so does this file, which is a working note and not
  course material.
- **No backend, no database.** Everything is static files plus the GitHub
  Contents API for the one marker write.
- **The admin GitHub token never touches source or the build.** It lives only in
  the `localStorage` of whoever uses `/admin`. The repo-side token lives in the
  gitignored `.env` as `GH_TOKEN` — never `VITE_`-prefixed, because Vite inlines
  `VITE_*` into the public bundle.
- **There are exactly two hand-moved data files, and `/admin` is where you sign
  in for both**: `public/progress.json` (where the class is, AND whether the
  sessions ahead are hidden — `lockAhead`) and `public/npcs.json` (which students
  walk the island). The MARKER controls are not on `/admin` — they live in the
  map's legend, because pressing "Avanzar" while staring at a form read as a
  dead button. The ROSTER editor is on
  `/admin`, because it is data entry with nothing to watch while you type. That
  split is the rule; do not move either one back.
- **The roster holds a display name and a session id. Nothing else.** No marks,
  no points, no counters, no emails, no dates — the no-calendar rule covers it
  and `validate` enforces both. The repository is public, so `/admin` says in as
  many words to use a nickname or a first name plus an initial.
- **Block 1 is two INDIVIDUAL exercises and a group one. Blocks 2 and 3 are
  group work throughout, and those groups are re-formed each block.** So 1-1
  and 1-2 are `groupMode: "individual"`, and 1-3 is `"per-group-per-block"`
  and **engloba the other two** — the group picks one member's project and
  carries it to the end, which is why its own text is the only one in the
  block written in vosotros. Blocks 2 and 3 stay `"per-group-per-block"`, and
  that label says the re-forming out loud because it is the part students ask
  about. **This has moved twice, so do not "restore" it from an older note**:
  individual-within-group until 12 September 2026, group throughout until
  16 September 2026, then this split, Marc's call — "las actividades 1-1, 1-2
  son individuales. La 1-3 es en grupo y engloba las otras dos". The enum lives
  in three places that must agree — `GROUP_MODES` in `validate.mjs`,
  `groupLabel` in `lib/labels.js` (which maps each value to a `group.*` key in
  `lib/i18n/`, so a new mode is four edits, not one), and the data. **The
  reason the groups may change is the hardware count, and the hardware count is
  not published**: do not write the number of headsets into the repository, the
  decks or the map.
- **The island ANNOUNCES a hand-in; it does not collect one and it does not
  grade one.** "En XR Island simplemente avisamos, pero no evaluamos" — the
  hand-in itself is uploaded on the university's own platform, on the session
  the deliverable flag stands on. Same reasoning as the no-grades rule: what
  lives here is the shape of the course, not its bookkeeping.
  **A BLOCK HANDS IN ONCE, AT THE END — NOT ONCE PER EXERCISE.** Block 1's
  hand-in is at session 2-1, after all three exercises are done, so 1-1 and
  1-2 submit nothing at all and **every reference to a hand-in is out of
  them**: "elimina la entrega de esto. Todas las referencias a una entrega,
  elimínalo." Two mechanisms carry that, and both were added for it:
  `submissionMethod: "none"` — which is NOT `null`, that still means "not
  decided yet" and prints «por decidir» — drops the Delivery row from the
  assessment strip, and a todo's `deliverable` is now OPTIONAL, dropping its
  section from the card. **"Cómo se evalúa" slides are out too**: "no hace
  falta explicar aquí evaluaciones".
- **Block 1 has NO starter repository, and no text may promise one.** It was
  going to be a repo with a branch per exercise — `01-plane-detection`,
  `02-image-tracking`, `03-libre` — and `starterRepo.url` sat at `null` for
  weeks while the portal said "pendiente de publicar". On 16 September 2026 the
  call went the other way: **the students build the Unity project from scratch
  in class**, AR Foundation install included, so `starterRepo` is gone from the
  three block-1 levels and every reference to a branch is out of their
  `starting_point`, `deliverable` and decks. The FIELD survives in the model
  (`validate.mjs`, `portal.js`, and the README documents it) because a fork may
  want it. **An absent `starterRepo` is the right shape here, not a `url` of
  `null`**: null renders a branch name the student cannot clone.
  **1-3 IS NOW ALLOWED TO NAME A FALLBACK PROJECT, AND IT IS STILL NOT A
  `starterRepo`.** From 30 September 2026 exercise 1-3 points at
  `pomedas/ArMobile` for anyone who did not finish 1-1 or 1-2 (see the
  no-answers rule below for why). It lives in the DECK and in the todo's
  `starting_point` — Marc asked for it "en instructions" — and deliberately
  NOT in the `starterRepo` field, which renders on the first panel and would
  read as "this is where the exercise starts" to the whole class. 1-1 and 1-2
  still promise nothing and still build from scratch in class.
- **No live in-browser AI calls, no API keys on the client.** The slide decks
  are a Markdown→HTML pipeline run at build time, not generation.
- **The course publishes no answers.** The todos are the instructions and that
  is the whole deliverable — "you send the flat-pack and the instructions, not
  the assembled furniture" (Marc, round 9). An earlier round built a global
  answer lock; it was removed rather than hardened, because the repo is public
  and `git log` keeps whatever was ever committed to it. Do not reintroduce an
  answers surface.
  **THE "SEPARATE REPO, DISCUSSED FIRST" HAS NOW HAPPENED, AND IT IS A LINK,
  NOT A SURFACE.** On 30 September 2026 Marc asked for
  `github.com/pomedas/ArMobile` — his own solved project for exercises 1-1 and
  1-2 — to be named in 1-3's Instructions, both as the solutions to those two
  and as a starting point for anyone who could not finish them, so that nobody
  is blocked on the BLOCK's single hand-in by an exercise that did not come
  out. That is his call and it does not weaken the rule: the solutions live in
  **another repository**, nothing is vendored here, and there is still no
  answers surface in this one. **Do not "restore" the rule by deleting that
  link.** Anything beyond a link — copying the project in, adding a per-level
  `solution` field, building a solutions tab — is still the thing the rule
  forbids, and would need asking again.
- **Do not authenticate against or embed Atenea Virtual.**
- **Two licences, and they do not cover the same files.** The SOFTWARE is MIT
  (`LICENSE`); the COURSE MATERIAL — `public/content/**` and the sessions in
  `src/data/levels.json` — is CC BY-NC-SA 4.0 (`LICENSE-CONTENT`). Chosen
  deliberately: the engine should be free for any teacher to fork, and the
  teaching material should be reusable with attribution but not sellable.
  **A new file lands on one side of that line, so say which.** Content moving
  into `src/` or code moving into `public/content/` silently changes its
  licence, which is why neither should happen. Third-party material is LINKED,
  never vendored — nothing in this repo is the author's to relicense but his
  own, and no third-party asset is bundled today (the island is generated).
- The content is public. The README must keep flagging that it needs a
  copyright / student-data review before publishing.

---

## Shipping

Every round of feedback ships the same way, and is not done until it is live:

```bash
git checkout -b feature/NN-name develop
# work, then:
npm run validate && npm run build
git checkout develop && git merge --no-ff feature/NN-name
gh pr create --base main --head develop
gh pr merge N --merge
gh run watch <id> --exit-status
```

Then **verify on https://optus23.github.io/Island-Class-XR/, not on localhost.**
The user checks the deployed site. Work sitting in the working tree is not done.

**The legend shows the commit the page is running** (`build <sha>`, dim, at the
bottom). Use it before believing a bug report about a fix you just shipped: JS
filenames are content-hashed, so a phone holding a cached `index.html` loads the
OLD bundle, which is still on Pages and still works. A shipped fix and a stale
page look identical from the outside. One round was spent re-diagnosing
something that was already fixed. Ask for the build id first.

**Merge-to-main is granted PER ROUND, and the grant expired on 14 September
2026.** Since then Marc has said "haz tú el merge a main" round after round and
it has been done for him each time — but he says it each time. The default is
still: push `develop`, open the PR, and stop. **Do not read a past round's
"sube esto a main" as a standing permission**; it was given for that work.

Pushing: Git Credential Manager caches an under-scoped credential and 403s
without re-prompting. Push with the helper reset inline:

```bash
git -c credential.helper= -c credential.helper='!f(){ echo username=x-access-token; echo "password=$GH_TOKEN"; };f' push origin <branch>
```

`npm run validate` runs as part of `npm run build`. It checks the level model,
path orthogonality, buried nodes, bonus-node clearance and the no-dates rule.
`npm run decks` runs before it (as `prebuild`) and compiles the Marp decks into
the gitignored `public/decks/`.

**If the round touches `public/progress.json` or `public/npcs.json`, merge
`main` back into `develop` first.** `/admin` and the legend write both files
straight to `main`, so `main` always carries commits `develop` has never seen.
Eleven PRs merged cleanly only because nothing on `develop` had touched
`progress.json`; the first round that did hit a conflict mid-ship. Resolve in
favour of `develop`'s shape, keeping `main`'s values — the marker is the
teacher's live position and the roster is the students actually on the island,
and neither may be rolled back.

---

## Three languages

English is the base. Everything a reader sees resolves through one of two
mechanisms, and they are deliberately NOT the same mechanism, because the two
kinds of text have different owners.

| | Interface chrome | Course content |
| --- | --- | --- |
| Where | `src/lib/i18n/{en,es,ca}.js` | `levels.json`, `public/content/**.md` |
| Read through | `t('portal.slides')` | `levelTitle()` / `loadMarkdown()` |
| Shape | flat key → string | `{en, es, ca}`, or a plain string |
| Missing a language | **fails the build** | listed by `validate`, falls back |

- **`en.js` is the file that must be complete.** `validate` compares the three
  key sets in BOTH directions on every build: a key added to one and forgotten
  in the others fails, and so does a stale key left after a rename. That is
  what "cuando modifique algo, se modifique en los tres idiomas" means here.
  It is checked — delete a Catalan key and the build stops.
- **Content is allowed to be half-translated, on purpose.** A plain string is
  how a new session gets written: add the line in whatever language it comes
  to you in, the site shows it in all three, `validate` prints it under "still
  to translate". Requiring three up front would mean a half-written session
  cannot be committed, which is how a course ends up edited in a scratch file.
- **`.md` files translate by SUFFIX**: `w1-01.md` is the base,
  `w1-01.es.md` and `w1-01.ca.md` are the translations, and they sort next to
  each other so a missing one is visible in the folder listing. A compiled
  Marp deck follows the same rule — `w1-arf-01.es.md` builds `w1-arf-01.es`.
- **A 404 IS NOT THE ONLY WAY A TRANSLATION IS MISSING.** The dev server
  answers an unknown path with `index.html` and a 200, so the first cut of
  the loader thought every translation existed and rendered the page's own
  HTML source into the exercises panel. `fetchMarkdown` checks the content
  type AND sniffs the body for a doctype. Do not simplify it back to a status
  check.
- **EVERY prose field in `levels.json` takes both shapes, the todos included.**
  `title`, `summary`, `contents`, and a todo's `objective`, `starting_point`,
  `steps[]`, `steps_note` and `deliverable` all render through `localized()`.
  `validate` counts the steps as ONE line per todo rather than one per step;
  ninety entries saying the same thing is a list nobody reads.
  **World 1 is complete in all three languages** — the four exercises with real
  content (1-1, 1-2, 1-3 and the Mono/Stereo activity), fifty steps between
  them, done 23 September 2026. **Blocks 2 and 3 are not, deliberately**: that
  content is months away and still a draft, and Marc supplies his own deck per
  session before an exercise is written, so translating it three ways now is
  work that gets thrown out.
- **A DECK IS COURSE TEXT TOO, AND `validate` CHECKS IT.** This is the one that
  bit: a missing `w1-arf-01.es.md` looks exactly like a deck that needs no
  translation, because `deckIdFor` falls back to the base file **in silence**.
  Four decks shipped single-language that way and came back as "las
  instrucciones están solo en inglés". There is a **decks still to translate**
  section on every run now — its OWN section, because the prose list truncates
  at 25 and the decks sorted to the bottom of it, which is exactly where this
  was hiding. Like the prose list it is a REPORT, never an error: a block
  half-written in one language still has to be committable.
- **Switching language reloads the page, and that is not laziness.** The
  villagers' name plates, the VR level card and the gaze pad hint are painted
  into GPU textures once; the Marp decks are fetched as compiled HTML.
  Re-rendering the panels leaves every one of those speaking the old
  language. A reload is the only thing that cannot half-apply. The opening
  flight is skipped when `?lang=` is present, since that is a re-entry.
- The flags in the picker are **inline SVG** (`ui/flags.js`). Windows does not
  render regional-indicator flag emoji at all — Chrome draws 🇬🇧 as the letters
  "GB" — and Catalonia has no flag emoji to render in the first place.

---

## How the map is built

Nothing is hardcoded per node. Reshape a world by editing data, not geometry.

| File | Owns |
| --- | --- |
| `src/config/worlds.js` | World centres, camera presets, orthogonal path control points. **Data, not geometry.** |
| `src/config/theme.js` | Every colour in the project. Single source of truth. |
| `src/data/levels.json` | The sessions. Order matters; nodes are spread along the curve at runtime. |
| `src/three/terrain.js` | **The** answer to "how high is the ground here". Everything anchors through `groundHeightAt()`. |
| `src/three/paths.js` | Node distribution by arc length, boss-slot splitting, connectors. |
| `src/three/nodes.js` | Road ribbon, stairs, node discs, castles, bridges. |
| `src/three/props.js` | Prop recipes and placement. All props bake into ONE InstancedMesh. |
| `src/three/island.js` | Terrain cap/band/body, water shader, backdrop, void pits. |
| `src/three/villagers.js` | The honoured students: bodies, circuits, name plates. |
| `src/three/intro.js` | The opening flight, its title plate and its pacing. |
| `src/three/clouds.js` | Voxel clouds. Intro-only, by design. |
| `src/three/cameraRig.js` | Bounded per-world follow camera. |
| `src/lib/levels.js` | The sequence, and **the one place the lock rule lives** (`statusFor`, `safeTitle`). |
| `src/lib/githubData.js` | The write path for both public data files. |

**Session count is fixed by the calendar**, and the calendar is the user's
Whimsical board — <https://whimsical.com/upc-citm/calendar-upc-citm-3b62v2g9JvyWZxCXwZhSRR>.
Do not add or remove sessions without re-reading it.

**Read the FALL table, never the Spring one.** They used to be identical and the
note here used to say so. They are not any more: as of 12 September 2026 Fall is
the one the user maintains and Spring is a stale copy of the older shape — it
still carries the Mono/Stereoscopic practical as its own session. Reconciling
Fall from Spring would undo this round.

**TELL THEM APART BY THE DATES, NEVER BY THE ORDER THE API RETURNS THEM.** This
note used to say "Fall is the first one" — the first one *on the board*. The
MCP fetch does NOT return them in board order: it hands back Spring first, and
a whole round was spent mapping deliverables off the wrong table before the
user spotted it. **Fall runs September 2026 → February 2027 (id
`Fs4xFx5ucnFJE2uJEfSKmk`); Spring runs February → June 2027 (id
`QwVyWF7fJsj6hMhewGzsfR`).** Fetch the table, look at the first date, and only
then believe it. They differ in ways that matter: Spring lists an "Entrega
Presentació (Actitud 10%)" that Fall does not have at all, and puts the
Mono/Stereoscopic hand-in one row earlier than Fall does.

**NO NUMBER IN THIS SECTION IS SETTLED ANY MORE, INCLUDING THE TOTAL.** The
board gave 31 rows = 28 sessions, two holidays and the re-evaluation, and that
was right when the term was planned. It has since moved twice in a single week
— the midterm forward to session 12, and then two post-exam sessions merged
into one and a third was dissolved, which took the course to **26**. Both were Marc's call and both are
normal (see the board-versus-island note below). So **`levels.json` is the
answer to every count question**, never this paragraph and never the board:
`mainSequence.length` is what the nav prints, so "Sesión N / 27" followed the
data with nothing to edit. Read this section for the SHAPE — three worlds, two
castles, a re-evaluation hanging off the last one — and measure the rest.

**What `levels.json` holds today**: 25 levels = **23 on the main path**
(**7 / 9 / 7** per world, including the two castles) plus **2 optional** — the
Mono/Stereoscopic "Actitud" activity (`w1-att-01`) and the re-evaluation. Of the
23, **21 are classes** and 2 are exams; the nav reads "Sesión N / 23". A second
"Actitud" node (`w2-att-01`, "Activitat: Presentació") existed until
13 September 2026, when Marc dropped it from the syllabus — removed rather than
kept-but-unlisted, so it does not linger as dead, unreferenced data.

**THE BOARD IS A PLAN; THE ISLAND IS THE COURSE. WHEN THEY DISAGREE, THE
ISLAND IS RIGHT.** Marc's own framing, 12 October 2026: Whimsical was used to
lay the term out before it started and is **not a living document** — nobody
goes back and edits it — whereas XR Island "está al pie del cañón" and has to
be live, because it is the frontier between the students and the course. So
the two drifting apart is NORMAL whenever the term hits a setback: a cancelled
class, a recap repeated, a public holiday, an exam brought forward. **Do not
treat a mismatch as a bug, and never "reconcile" the island back from the
board.** Read the board for what it is good for — the session COUNT and the
Deliverables column's shape — and take the running order from the island and
from Marc. The counts below still come from the board; the order no longer
does.

**WORLD 2 NO LONGER MATCHES THE BOARD'S ORDER, AND THAT IS DELIBERATE.** On
12 October 2026 Marc moved the two theory days to slots **2-2 and 2-4**, by
swapping each with the practical in front of it: `w2-02` changed places with
`w2-pre-03`, and `w2-04` with `w2-post-03`. The term had slipped — a class
cancelled, a recap repeated, and the 12th itself a public holiday — and the
alternation he wanted was practice, theory, practice, theory, practice, exam.
The board still lists the old order, and that is the stale copy now.

**AND THEN THE MIDTERM MOVED FORWARD A SESSION, the same day.** The exam was
four classes away, which put it on **2-5**, so the castle took that slot and the
stretch before it dropped from five dots to four. **Nothing was deleted**:
`w2-post-03` moved to 2-8, the world still holds 11 sessions and the term still
holds 28. World 2 now reads 2-1 practice · 2-2 THEORY · 2-3 practice ·
2-4 THEORY · **2-5 exam** · 2-6 the XR challenge · 2-7 use cases · 2-8 Building
Blocks features, and the Meta Building Blocks hand-in moved a week later, onto
2-11. **The midterm is therefore global session 12, not 13.**

**THE MAP SERVES TWO DEGREES, AND THAT IS WHY WORLD 2 LOST A SESSION.** Marc,
13 October 2026: the island is used by **two** classes — videogames and digital
art — and the digital-art group has no "Reto XR y taller de empresa". So that
session and "Casos de uso, concept design" were **merged** into one theory day,
**`Casos de uso XR`** at 2-6: the companies still come, but they come to
lecture, so it counts as theory and both groups sit the same day. "Quiero que
las dos clases vayan a la vez y no haya problemas de malentendidos." The merge
freed a slot, world 2 went 11 → 10 and the course 28 → 27.
**`w2-05` is the surviving level and `w2-07` is gone**, deleted rather than
kept-but-unlisted, the same way `w2-att-01` was. **Remember the two audiences
before writing anything into a session**: content only one of the two degrees
can do has to be reframed so both can, or it does not belong on the map.

**AND THE FINAL PROJECT STARTS A CLASS DAY EARLIER.** Still 13 October: the
project is **50% of the mark** and Marc judged it had too few days, so `w2-09`
("XRITK Socket XR y el concept del proyecto") was **dissolved** rather than
moved. Both its halves had somewhere better to go — Socket XR folded into 2-8's
contents, and the project concept was always world 3's own first session — so
world 2 ends at 2-9 and **world 3 moved up into the freed class day**, opening
on 18 November instead of 23. Every world-3 date shifts one class day earlier
and 21 December falls off the end. The course is **26**.

**AND WORLD 3 LOST THREE DEVELOPMENT DAYS.** Marc, 9 December 2026: four
yellow dots left counting that day, then the castle. 3-3 became the VR Game
Design class, the set up moved to 3-4 and 3-5 (its hand-in flag with it, on
3-5), 3-6 is the one development day (and how to present the project), and `w3-07`..`w3-09` were deleted. The
course is **23**. His DAY 18 cover reads "Session 18 / 22": the numerator is
still one behind, so the 22 is his count, not the island's.

**WHEN A HAND-IN FLAG MOVES, ITS LINE OF COPY MOVES WITH IT.** The Meta
Building Blocks flag went from the dissolved level to 2-9, and `w3-xrit-02`
carried an "Entrega Meta Building Blocks" bullet in its own `contents` — so the
bullet moved too. The flag is what says "this is the session to hand it in on";
a bullet left behind on the session before it says something different, and the
student believes whichever they read first. Grep `contents` for the label
before deciding a flag move is done.

**AND THEN IT MOVED BACK TO 2-7, BECAUSE THE FLAG HAD NOT FOLLOWED THE
DELETIONS.** Marc, 18 November 2026: the Meta Building Blocks hand-in is at
**2-7**, `w2-post-03`, the block's own last exercise, and the class had
already handed it in. The flag was still sitting on 2-9 because sessions were
removed in front of it and nothing moved it back. Its "Entrega Meta Building
Blocks" bullet went with it, and so did the 2-7 deck and todo, which used to
say "on the session its flag stands on, not here". **A flag does not follow a
reorder or a deletion on its own. After any change to the running order,
check every `deliverable` against Marc, not against the board.**

**THE CASTLE DID NOT MOVE, AND NOTHING HAD TO BE DONE TO KEEP IT STILL.** Marc
asked for it to stay put and for the remaining nodes to respace evenly, and both
are free: `worlds.js` pins world 2's boss to `path.bossSlotIndex` — a reserved
control point — and `paths.js` splits the route there into `pre` and `post`,
distributing each half by arc length. Take a node out of the `pre` half and the
other four spread themselves along the same curve while the castle stays on its
own point. Measured before and after: the castle sits at `x = 0, z = -18` in
both. **If the castle ever does need to move, change `bossSlotIndex` — never the
level order.**

**THE DATES BELONG TO THE SLOT, NOT TO THE SESSION**, which is the part that is
easy to get wrong. Marc's words: "las fechas en las que se desbloquea para el
alumno siguen estando igual, lo único que cambia es el contenido". So the two
pairs' `schedule` entries in `progress.json` were swapped along with them. This
is not cosmetic — `effectiveMarker` takes the FURTHEST session whose time has
come, so a timetable left behind would have fired the session at 2-3 on 2-2's
date and skipped 2-2 entirely, opening a session two days early and never
marking the one before it. **The invariant is that the timetable runs forward
along the main path**; check it after any reorder.

**MARC'S DECK COVERS ARE STALE TOO, AND THEY ARE OFF BY A SESSION NOW.** Every
`DAY N - ARVR.pdf` used to be global session N, and that held through DAY 10.
Since the midterm moved forward to 2-5 on 12 October, it does not: **DAY 12 is
the 2-6 class**, because session 12 is the exam and the exam has no deck. The
cover still reads "Session 12 / 28" against a course of 26, exactly as DAY 10's
read "Session 10 / 28". **The TOTAL has since been corrected and the NUMBER has
not**: DAY 13 is the 2-7 class, global session 14, and its cover reads
"Session 13 / 26" - right denominator, wrong numerator, which reads more
plausible than the old one and is just as wrong. **Decide which session a deck
belongs to from what it is ABOUT, never from its cover or its filename**, and
when the deck covers two things check the level's own `contents` before
splitting it: DAY 12 is use cases AND the final-project kickoff, and `w2-05`
already listed both.

**The board's own text is not all safe to copy.** Its Content column carries
scheduling notes — "Teacher absent – class to be rescheduled September 31",
"Holiday – no class" — and a holiday row is not a session. The no-dates rule
covers those: a date inside a `contents` string is still a date in map data.
Holidays are skipped and the rescheduling note is dropped.

**Never place anything by hand.** If an object needs a position, derive it from
the path template or the node list so reshaping a world moves it too.

---

## Established visual vocabulary

Changing any of these is a design decision, not a refactor.

- **One cream road** (`world.path`) with a dark brown outline, the same in all
  three worlds. The outline is what keeps it readable over sand and over snow.
- **Terrain is flat plateaus.** `PLATEAU = 2` near the route, `TIER = 4` further
  out. Fine height steps read as scratches, not as terrain — see below.
- **Wooden treads** where the road climbs from one plateau to the next, in road
  colour, two chunky steps per plateau.
- **A landmark beside each session** — toad house (red and lilac, both spotted),
  well, warp pipe, cannon, signpost, crates. Close enough that standing on the
  disc feels like arriving somewhere.
- **Deliverable flags.** A Mario-style pole-and-pennant beside a session that
  carries a hand-in (`three/nodes.js`, `createDeliverableFlag`) — **not** the
  small pennant every castle flies from its own roof, which is a separate
  flag with its own colour rule; see the Castles bullet below. **This
  pennant flies its KIND's colour**: orange (`palette.flagPending` — it was
  gold, Marc's call to move it) for a graded hand-in, the optional nodes' own
  lilac (`palette.optional`) for a voluntary practical
  — so "this one is voluntary" reads from across the map without opening
  anything, in the colour the map already uses for voluntary. Green
  (`palette.completed`) once the marker passes it, whichever kind it was.
  Hoverable, with its own tooltip: the label, then `graded` / `optional` in
  words and "sesión límite para entregarla". **No percentage and no date** —
  see the two rules above; both were in this tooltip and both were wrong.
  **Which session gets one is `level.deliverable` (`{label, kind}`), set by
  hand — never derived from an "Entrega…" bullet in `contents`.** That was
  tried first and put the AR Foundation flag on the block's last exercise,
  which is wrong: the calendar's Deliverables column records the grade a week
  to a week and a half AFTER the block finishes, on whatever class happens to
  fall on that row. Match that row literally; don't assume the deliverable
  lands on the day the work does.
  **Positioned tight against the node it belongs to** (`offset = 2.2`, barely
  past the disc's own rim) — pushed further out, an off-path node's flag
  walked onto the mound its own landmark stands on, since only an on-path node
  gets a `clearGroundAround` pad. A boss is the one exception: `createBossCastle`
  never rotates its group, so the gate and its stairs always face world +Z
  regardless of the road's tangent, and the final boss's plinth alone reaches
  8.05 units from its centre (3.5 × scale 2.3) — the flag stands at `offset =
  10` on the -Z (back-wall) side, the one side with nothing sticking out further.
- **Castles**: grey stone, red roofs. The final boss is 2.3× the midterm's.
  **`palette.boss` IS that stone**, not a marker colour — `nodes.js` repaints
  every castle part not flagged `keepColor` with `resolveNodeColor()`, so
  setting it red once turned both castles solid red. The only exam that is red
  is the re-evaluation, which is `bossTier: 'extra'` and gets `bossAccent`.
  **A locked castle keeps that stone**: `resolveNodeColor` checks `boss` BEFORE
  `locked`, because `palette.locked` is a lighter grey and a castle wearing it
  read as a different building. The padlock and the hidden title are what say a
  session is closed; the stone is the material.
  **Every castle also flies its own small pennant from its roof** — `keepColor`,
  so `resolveNodeColor()` never touches it, and unrelated to the ground
  `flagPending` flag above. The final boss's is yellow (`0xf2c14e`, unchanged —
  it is already the biggest building on the island and needs no picking out).
  The midterm and the re-evaluation share the `else` branch in
  `createBossCastle` and so share a colour too: blue (`CASTLE_FLAG_EXAM`,
  `0x2f6fed`), Marc's call, so the two exam castles read as exams first.
- **The biome seams are interleaved, not cut.** `biomeKeyAt(x, z)` picks per
  column near a boundary: the seam wanders in Z, a mid-frequency term throws
  fingers of one biome across it, and a per-column hash salts single voxels at
  the edges — snow reaching into the desert and sand into the snow. It replaced
  `worldAtX`, which is nearest-centre and therefore exactly a vertical cut,
  and made the island read as three slabs. **It must stay deterministic and
  position-only:** the terrain cells, the props planted on them and the
  backdrop all call it separately, and the moment it disagrees with itself you
  get cactus growing on grass.
- **The voluntary "Actitud" activities are their own nodes**, hanging off the
  class day on a dashed connector, lilac. The day itself keeps its ordinary
  theory or practice colour — it is an ordinary class. Do not go back to
  recolouring the day.
  **A DECLARED `anchorAfter` IS THE ANSWER, NOT A PREFERENCE.** The placement
  search may pick a side and a distance; it may NOT pick a different session.
  It used to be allowed to drift two sessions for 1.5 points of score, and the
  Mono/Stereo activity duly landed 22.2 units from its anchor — further than the
  14.1 between whole sessions — sitting beside session 1 while belonging to
  session 3. Worse, drifting rewrites `anchorId`, which is what draws the dashed
  connector, while the LOCK still follows `anchorAfter`: the line pointed at one
  session and the reveal came from another. That is the bug behind "esta
  actividad extra se debería de revelar cuando te sitúas en la sesión que está
  pegada por la línea discontinua". **The line and the lock must never
  disagree.**
  **An optional branch belongs on its anchor's SHELF.** A whole plateau below
  reads as a separate place however flat the ground is, so the shelf term
  outweighs flatness. Scoring the branch's own clearing would be circular — the
  pad would move the placement that decided where to put the pad — which is why
  off-path nodes still get no pad and the score reads the terrain instead.
  **That is a SCORE, not a lift.** The placement also used to raise the branch
  to its anchor's height outright (`Math.max(ground, anchor.y)`), which only
  ever fired when the branch legitimately sat lower — and then left it hanging
  by exactly that plateau. It floated the re-evaluation castle 2 units the
  moment it moved onto the cliff beside the final castle. A branch takes its
  height from `groundHeightAt` and nothing else; `validate` asserts every
  off-path node sits on its own terrain **across its footprint**, because the
  centre was never the part that floated.
  **A DECLARED `offsetDistance` IS THE ANSWER TOO.** The search tries 6..16
  units, which is right for an "Actitud" beside its class and cannot reach
  anywhere worth putting the re-evaluation: that one belongs out by the cliff,
  and the nearest buildable ground there is 26 units from the final castle
  (measured — further out the terrain starts stepping down to the shore and a
  castle would sit on a 12-unit height spread). Declared, the search may still
  pick a side; it may not pick a distance. The field existed and was read into
  a variable that nothing used.
  **THE DASHED LINE TURNS A CORNER, IT DOES NOT CUT A DIAGONAL.** Every road
  here is orthogonal, so a branch drawn straight from anchor to node is the
  only diagonal on the island and reads as a mistake — obvious once the
  re-evaluation moved out to the cliff and the line became a long, slightly
  off-axis slash. It is an L now, short leg first. A branch already square-on
  (every "Actitud") keeps its single straight line rather than growing a
  one-unit jog.
  **The re-evaluation's dashes are RED, not lilac.** Lilac is the voluntary
  "Actitud" colour and the re-evaluation is not voluntary work, it is an exam —
  `bossAccent`, the red its own castle is built from. Per-instance colour via
  `setColorAt`, so `vertexColors` stays OFF (see the InstancedMesh trap).
  **`offsetAlong` slides a branch up or down the route**, signed along the
  route's own direction of travel. The perpendicular offset is all an ordinary
  bonus node needs, but the re-evaluation hangs off the FINAL castle and the
  only perpendicular there points straight back from it — behind 8 units of
  plinth and a building taller than the camera, which is the whole of "lo has
  puesto justo detrás del examen final, y es que prácticamente no se ve". It
  shifts the whole search, so the side and distance are still chosen and the
  anchor is still untouched.
  **Work out "to the right" by MEASURING the screen axes, never from the
  camera preset.** Deriving them from `camera.offset` got the Z sign wrong and
  sent the castle off the bottom-right of the frame. Project the anchor, then
  project it again plus 10 units of world X and of world Z, and read the two
  screen deltas off the running camera.
  **Mono/Stereoscopic has no class of its own and must not get one back.** It
  used to be session 2, a practical day. The dates stopped fitting the content,
  so the session was deleted and every practical moved one slot earlier; the
  activity is now EXPLAINED inside the second theory day (`w1-03`) and handed in
  from home. The lilac node survives unchanged and anchors there — the exercise
  itself was never in question, only the day that carried it.
- **Boulders, not blocks** (`island.js`, `createRelief`). Rock outcrops on the
  open ground, well away from the route, to break up the plains the flat
  terrain leaves behind. They were stacks of grid-aligned cubes painted in the
  terrace's own `band`, and were duly reported as bugs — "bloques raros que no
  aportan... yo creo que eran árboles antiguos". Two things did that, and both
  are the rule now: **they are `biome.boulder`, never `band`** (the palette has
  carried a stone colour per biome all along and this never used it — a block
  in the terrace's colour reads as hillside that broke off), and **each outcrop
  has a yaw of its own.** Everything else in a voxel world is axis-aligned
  because it was built or grown; the rock is the one thing that was neither, so
  it is the one thing that must not line up with the grid.
  **Scenery must be kept off the BUILDINGS, not just off the road.** The only
  rule was distance from the path, and an off-path node has no path beside it —
  a rock grew 3.6 units from the re-evaluation castle, whose plinth reaches
  3.33. `nodeFootprints()` is the keep-out list for every node, on-path and
  off; it is NOT `nodeClearings()`, which flattens ground and deliberately
  skips off-path nodes.
- **Two round crossings** on the route: one water, one a chasm with a dark
  bottom, each with a small wooden bridge. Different sizes and offsets — they
  must not read as one feature mirrored. The island stays **one landmass**; an
  attempt to split it into three with a river was rejected.
- **UI chrome**: solid plates, hard black outline, bright inner rim, plated title
  bars, gold level tiles, Fredoka. Dark, but in the same language as the island.
  The full-screen level portal is a separate, calmer design and is approved as-is.
- **The language picker and the avatar wardrobe share ONE top-right row**
  (`ui/hudRail.js`), language first. They had a corner each — avatar below
  language — and the language menu opens downward, so it dropped its list
  under a floating button that then sat on top of its own options. Both menus
  are positioned absolutely off the rail rather than expanding it, or opening
  the 15rem wardrobe would shove the language button sideways every time.
  **Only one of the two is open at a time**; they are wide enough to reach
  across the rail, so two at once overlap whatever the anchoring.
  On a phone the index (`.nav-panel`) drops BELOW that row rather than sharing
  the line with it — three panels were laid out as if each had a corner of its
  own, on a screen with room for one.
- **The wardrobe shows the figure it is dressing** (`ui/avatarPreview.js`), and
  it is an **SVG built from the avatar's own boxes**, not a second Three.js
  scene: a 70px preview is not worth a second renderer and a second render
  loop next to the island. Every rectangle is the `w, h, x, y` of the matching
  box in `three/player.js`, so a seasonal hat added to `SLOTS` draws itself
  here with no change. The map avatar was meant to be enough and is not — the
  camera follows the class marker, so a student dressing themselves from the
  far side of the island was changing something they could not see.
- **The avatar's wardrobe is the student's own, and the headset never comes
  off.** Hat, visor colour, shirt, trousers and shoes are chosen from
  `lib/avatar.js` and kept in that browser's `localStorage` — never in the
  repository, never seen by anyone else. **The headset is not a choice**: it
  is half of what tells the avatar apart from the villagers pacing the discs
  (see the next bullet), so letting someone take it off and pick a
  villager-ish shirt would let them make a second classmate out of
  themselves. The lens COLOUR is a choice; the headset is not. Adding a
  seasonal extra — a santa hat in December — is one line in the `hat` list
  and appears in the picker with nothing else changed.
- **The honoured students are villagers, not a second avatar.** A voxel
  classmate pacing a slow, lopsided circuit beside the session they earned, with
  a name plate over their head. They must never be mistaken for the AVATAR, which
  is the one figure the viewer drives: no red shirt and no cyan visor in the
  recipe, and their walk is a stroll that keeps drifting to a near-standstill
  rather than the avatar's bouncing march. They are decoration — never clickable,
  never on the disc, never carrying course meaning.
  **EVERY VILLAGER IS DRESSED AT RANDOM, AND THE RANDOM IS ITS ROSTER ID.**
  Shirt, trousers, skin, hair, shoes and a hat, each picked by hashing
  `npcs.json`'s id — so a student looks the same on every load and on everybody
  else's screen, and the roster still holds nothing but a name and a session.
  **Never mix the roster INDEX into that seed** to spread looks out: adding one
  student would restyle everyone after them.
  - **The hats are there because COLOUR WAS NOT ENOUGH.** 640 colour
    combinations and they still read as copies, because at the distance the
    follow camera sits at you see a silhouette, not a palette. Six one-box
    shapes plus a bare head (`HATS` in `villagers.js`, colours in `theme.js`
    like every colour here), `HAT_CHANCE` 0.55 — measured over 4000 generated
    ids at 55.1% hatted, every shape within 8.6% of an even sixth.
  - **NO HAT MAY BE VISOR- OR HEADSET-SHAPED**, ever. That is half of what
    tells the avatar apart from them.
  - Every villager carries the SAME number of boxes — a bare head is a
    zero-sized one — because the instance index is
    `ci * BOXES_PER_VILLAGER + bi` and a shorter list on one villager would
    shift every villager after it onto somebody else's matrices.
  - **The name plate hangs from each figure's OWN top, derived not written.**
    A stovepipe reaches 2.95 against a bare head's 2.31, so one number for
    everybody either floats every plate half a metre too high or lets a hat
    poke through one.
- **The plate over the avatar dismisses itself, and never covers a panel.**
  Touch anything that is not the plate — the map, the course list, the legend,
  the VR button — and it goes. On a desktop, hovering the node the avatar is
  standing on brings it back; on a phone the way back is tapping that node,
  which enters the level, and that is fine. It also refuses to sit on an open
  panel: if the space above the avatar is taken it drops below instead. Before
  this it stayed up through everything, so opening the course list left you
  reading one UI through the other.
- **One node, one label.** The hover tooltip is suppressed for the node the
  avatar is standing on, because the plate is already there, says the same
  thing, and is in the same place.
- **The site opens with a flight, not with the map.** Blue sky, voxel cloud, the
  title, and a fall onto the island that ends exactly where the follow camera
  already sits — Marc's reference is the Simpsons title sequence. It plays on
  every visit, and it is skipped for reduced motion, for a shared `?level=` link
  and for `?vr=1` / `/vr/`.
- **The road behind the class is YELLOW, the road ahead is cream.** It was amber
  (0xe0a032) and came back as "demasiado naranja". The replacement was SEARCHED,
  not nudged: `pathDone` is squeezed between `path` (0xf6dfa6, or the trail stops
  reading) and `nodeRim` (0xf2c14e — the XR badge gold — or the ring around every
  disc vanishes into the road it sits on), so the new value is the yellow nearest
  that gold which still holds the separation the old one had: 13.3 ΔE from the
  rim, 41.4 from the cream, hue 38 -> 49. Counted after: 8 vertices of 1906 on
  session 1, 936 of 1906 at the midterm, 1900 at the end. Re-run that search
  before changing it again. Still NOT green, whatever the hue drifts to: green
  is the completed NODE, and reusing it makes the whole route read as one
  enormous completed thing.
- **A session past the marker is LOCKED, and locked means its NAME is hidden.**
  Grey disc, padlock in the course list, "Sesión 7" instead of the title.
  Several titles are plot points, so the list read on day one is the spoiler.
  Course-wide switch in the legend, written to `progress.json`; anyone holding
  an admin token is exempt, and "Ver como alumno" drops that exemption locally.
- **The exemption is its own switch and needs no token.** `/admin` opens on
  "Ver todo el mapa"; `?ver=todo` / `?ver=alumno` does the same in a link, and
  is stripped from the address bar once read. It is one `localStorage` key
  (`xrisland:see-all`) in `src/lib/teacherView.js`, which the map reads on boot
  ahead of the token. Showing the island to a colleague must never mean handing
  them a token with write access, and must never mean turning `lockAhead` off —
  that is the COURSE rule, so it spoils the term for the real class for as long
  as the demo lasts, and costs a commit and a deploy each way. A browser that
  has been given the view gets a cut-down "Profesor" block in the legend with
  only the switch that turns it back off: without it there is no way out of the
  teacher's view from the map, and the person being shown the island is exactly
  the one who does not know `/admin` exists.
- **Bosses** close the screen through a horned silhouette instead of a circle.
- **BLOCK 1 WRITES NO CODE, AND THE EXERCISE COMES OFF MARC'S OWN DECK.** The
  students are not ready to write a raycast — "eso de que ellos escriben un
  script y tal, aún no están preparados, así que no lo pongas". Day 2 starts
  from Unity's **AR Mobile** template (Unity Hub → *Core*), which already
  carries the spawner, the object menu and the UI, and the whole exercise is
  done in the **Inspector**: duplicate `CubeVariant`, swap its `Visuals` mesh
  and material, drag the prefab into `Object Spawner`'s **Object Prefabs**
  list, duplicate `Button (Cube)` and change the `SetObjectToSpawn` index.
  **Two rounds were spent writing the wrong exercise** — first installing AR
  Foundation package by package, then a hand-written `TapToPlace.cs` — because
  the exercise was reasoned about instead of asked for. Marc has a deck per
  session with the TODOs numbered on it; **ask for it before writing steps.**
  - **THE STEPS ARE HIS TODO NUMBERS, NOT A BETTER SET.** Day 2 is TODO 1–8 and
    the checklist says `0/8`, because a student holding the projected deck has
    to be able to say "I'm stuck on 6" and have it mean the same thing in both
    places. Expanding each one with the why and the gotcha is welcome; renumbering
    is not.
  - **BLUE GOBLIN IS NARRATIVE, NOT AN ASSET IN THEIR PROJECT.** "Una narrativa
    chorra para que los alumnos tengan un punto de innovación." A goblin got
    into Marc's house in the intro; what the STUDENT builds is a 3D object of
    their own choosing — the "solution to deal with the blue goblin". Do not
    write the goblin into the starting scene, and do not require a particular
    model: the choice is the point.
- **THE PORTAL HAS THREE TABS, AND SLIDES IS ALWAYS FIRST: Slides,
  Instructions, Bibliography.** Settled 16 September 2026 after shipping it
  wrong: "deberían de quedar tres tabs solo... En el de Slides ha de estar
  Canva, en el de Instructions ha de estar el MARP". A theory day and a
  practical day open the same way, because that is the order a session happens
  in — lecture, then instructions, then reading. There was a fourth,
  "Ejercicios", and practical days used to lead with the todos instead of the
  slides; both are gone.
  - **SLIDES IS THE LECTURE AND ONLY THE LECTURE** — the Canva, embedded.
    The generated Marp deck used to win this panel and pushed the session's
    own Canva down to a small outline link above it, which is how "pon la
    diapositiva de Canva" got asked for a deck that was already in the data
    under the exact id sent. A link button is not "puesta".
  - **INSTRUCTIONS IS THE MARP DECK ON TOP OF THE CHECKLIST**, and they are the
    same document at two speeds: the deck is what the class is walked through,
    the list under it is the same steps to tick off afterwards. **The numbering
    MUST agree between the two** — the troubleshooting slide says "step 4", the
    student in the room says "I'm stuck on 12", and both mean a row of
    `todos[].steps`. Adding a slide means adding the step to `levels.json`, and
    the counter (`0/18`) is what you check it against.
  - **THE SLIDES TAB GOES AWAY ONLY WHEN A LEVEL SAYS SO**, with
    `slidesHidden: true`. Added 20 September 2026 for `w1-arf-02`, whose only
    material is its Instructions deck and which was carrying a placeholder
    Canva shared with `w1-arf-03`. **Do NOT turn this into "hide it when there
    is no deck"**: thirteen levels have no deck — every project day, both
    exams, the re-evaluation — and for those the panel's contents list is the
    ONLY thing the session has, so the rule would leave `w3-02` and its
    neighbours with no tabs at all. `validate` rejects the flag beside a deck,
    and rejects a level whose every tab is hidden.
  - **`handIn` PUTS THE HAND-IN ON THE FIRST PANEL**, which is a different job
    from the todo's `deliverable` and not a duplicate of it. The deliverable is
    the last line of a walkthrough, read once the work is done, in Instructions;
    `handIn` is what a student sees the moment the level opens, before deciding
    whether to start — what it is for and what they owe. Only a session handed
    in on its OWN gets one: a block exercise does not, because block 1 hands in
    once at the end. Today that is `w1-att-01` alone. It renders on every
    branch of `renderSlides`, deck or no deck, so it cannot silently vanish
    when a Canva is added later.
  - **A LEVEL MAY RENAME THAT TAB, with `slidesLabelKey`** — an **i18n key**,
    never a literal, or it becomes the one label on the page that cannot be
    translated. `w1-att-01` calls it "Activity" (`portal.activity`) because its
    panel holds the session's own description and not one slide. Per level, and
    deliberately not a rule derived from "has no deck": see the bullet above for
    why that rule breaks thirteen other levels. `validate` rejects a key that is
    not in `en.js`, and rejects a label on a hidden tab.
  - **A level's `exercises` file is now ONLY the deck's source.** It no longer
    renders as prose anywhere. Every level that has one compiles to a deck
    (8 of 8, checked), so nothing was lost — but a new exercise file WITHOUT
    `marp: true` at the top is invisible. That is the trap now.
  - The i18n key is still `portal.activities`; only the words changed. It was
    "Actividades"/"Activities" until this round.
  - **The course is taught in ENGLISH and `DEFAULT_LANG` has always been `en`**,
    so English is the BASE of every file: `w1-arf-02.md` and `w1-arf-03.md`
    were Spanish and are now English, with the Spanish Marc wrote preserved
    verbatim in their `.es.md`. "La plataforma está en inglés y yo estoy
    leyendo aquí cosas en español" was said once about the chrome/content
    mismatch and once about the decks; both are fixed for world 1.
- **The level portal is ONE scrolling page.** Header, tags, tabs and content all
  scroll away together; only the back button stays (it is `position: fixed`, and
  without it a phone user has no way out — there is no Escape key). Three
  attempts at a fixed header over a scrolling body all failed, because on a
  phone held sideways the header IS the screen: 273 px of 390.
- **The iris is the only transition, in both directions.** Entering a level is
  circle in → the "MUNDO 1-6" card on the black → circle out onto the portal;
  leaving reverses it. The card must never fade: it lives above the iris
  (`z-index: 80`, appended to `body`, not `#ui`) and is only ever shown while
  the wipe is already closed. A fade anywhere in that sequence is the bug.

---

## Seasonal skins

Added 12 October 2026, for Halloween. `src/config/seasons.js` owns it.

- **THE ORDINARY MAP IS A SEASON, AND IT IS `default`.** Nothing in `theme.js`
  was edited to add Halloween: the values there still describe the island
  exactly as it looked that morning, and a season is a PATCH laid over them in
  place. So going back is **one word**, `SEASON = 'default'` — not a
  restoration, not a revert, nothing to remember. Marc asked for a copy of the
  current map precisely because he expects to switch back ("cuando acabe
  Halloween lo voy a cambiar otra vez al actual"), and this is that copy. There
  is also a git tag, `pre-halloween-2026`, on the commit that was live before;
  it is belt and braces, not the mechanism.
- **A SEASON MAY ONLY CHANGE HOW THE ISLAND LOOKS, NEVER WHAT IT MEANS.**
  `palette.completed` stays green, the category colours stay put, the lock grey
  stays grey, and the road's own three colours are untouched because the
  separation between them was SEARCHED (see `world.pathDone`). The only
  `palette` entries Halloween moves are `boss` and `bossStone`, and only
  because `theme.js` says at the field itself that the castle's stone is a
  material rather than a status. **`bossAccent` is deliberately left alone**:
  it is doing double duty as the roofs AND as the whole stone of the
  re-evaluation castle plus its dashed line, and that second job is semantic —
  the re-evaluation is red because it is an exam. The haunted roofs are
  recoloured inside `createBossCastle` instead, where only the roof is
  listening.
- **`?season=halloween` / `?season=default` previews without a deploy.** Read
  once on load, written nowhere. It is how you show someone the other island,
  and how the two were compared when this was built.
- **It must stay Node-safe.** `applySeason` runs while `theme.js` is still
  evaluating — which is what guarantees no module can observe the unpatched
  values — and the URL read is guarded, because the deck build and anything
  else that touches the config under Node has no `window`.
- **THE SEASON IS PICKED BY DATE NOW, NOT BY HAND** (22 November 2026, Marc:
  "que no tuviera que pedírtelo yo para que cambiara el estado del mapa").
  `/admin` has a "Temporadas del mapa" card that writes `seasons` into
  `progress.json`; every browser works out today's season from it on load, in
  Madrid days, both ends inclusive. Order of precedence: `?season=` in the URL,
  then the calendar, then the `SEASON` constant, which is now only the fallback
  for a day the calendar leaves empty and should stay `default`.
  - **THE CALENDAR IS BAKED INTO THE BUNDLE, NOT FETCHED.** A season patches
    `theme.js` while that module is still evaluating, before any mesh exists,
    so it cannot wait for a fetch. `vite.config.js` reads the field into
    `__SEASON_CALENDAR__` at build time. That is free in practice: a save from
    `/admin` is a commit to `main`, and a commit to `main` rebuilds. What is
    baked is the CALENDAR, so the switch itself still happens on the day with
    no deploy. Under Node the define is absent, so `validate` always checks
    the island as the ordinary one.
  - **OVERLAPS ARE AN ERROR, NOT A TIE-BREAK**, and `checkSeasonCalendar` is
    the ONE function both `/admin` (before saving) and `validate` (on build)
    run. A calendar the page can save and the build refuses would take the
    site down, which is the castle-in-the-roster trap again.
  - Adding a summer theme is: a patch and flags in `SEASONS`, its id in
    `CALENDAR_SEASONS`, a name and icon in `admin.js`. Nothing else asks.
- **CHRISTMAS IS BUILT** (22 November 2026), and its design in one line is
  **the caps go white and the cliffs stay**. Every biome's walkable cap is
  snow, the bands and rock faces keep their own colours, and that is what
  keeps three worlds apart on an island that is white from end to end. Light
  is the BLUE HOUR, not night: dark enough for the lamps, the star on each
  Christmas tree and Santa's light to read as light, never so dark the snow
  goes grey. What it adds, each behind its own `seasonFlags` entry: snowed-in
  pines with one decorated Christmas tree in seven, snow-capped cacti in the
  desert, presents and candy canes in the flowers' slot, snowmen in the
  set-piece band, snow on every landmark roof and boulder (`snowOn` derives it
  from the recipe's own boxes rather than a second copy of eleven recipes),
  candy-striped lampposts, snowy castles with a wreath, elves and reindeer
  walking the road, falling snow and Santa's sleigh.
  - **SANTA'S LIGHT COMES OUT OF THE SIX, NOT ON TOP OF THEM.** The sleigh owns
    one PointLight; `createSeasonLights` is told to `reserve` it. The budget is
    a phone decision. The other reindeer glow by colour, like the pumpkins.
  - **THE SLEIGH'S LANE IS MEASURED OFF THE CAMERA.** The first cut flew 17
    units up and a little behind the avatar and the follow camera put it on
    the top edge of the frame: in the sky, never seen. It now walks the
    camera-to-avatar ray down to its altitude and flies through that point,
    and the crossing is as long as the view is WIDE there plus a margin, so it
    enters at one edge and leaves at the other at any zoom.
  - **Falling snow moves entirely in the vertex shader** and wraps round a box
    that follows the avatar in WORLD space, so flakes never slide sideways as
    you walk. Point size is multiplied by the group's world scale for VR.
  - **FOOTPRINTS RUN IN EVERY SEASON**, on whatever ground is snow
    (`seasonFlags.footprints`): world 3's summit in the ordinary map and at
    Halloween, the whole island at Christmas. They are blue-grey soles pressed
    into the cream road (the road keeps its colours), and they shrink away over
    the last ten of their 32 seconds, the way new snow fills a track.
- **THE SEASONAL WARDROBE.** An option in `lib/avatar.js` with `season:` is in
  the picker only while that season is on, marked 🎃 or 🎄, and its `boxes`
  are extra parts in the avatar's model space (a jacket's belt and trim, an elf
  boot's curled toe). `lookBoxes` is the one list both the 3D figure and the
  SVG preview draw. **No seasonal hat may cover the visor**: they all start
  above the strap, and the pumpkin sits ON the head like a hat.

**What Halloween actually changes**, and the two things that had to be measured
rather than guessed:

- **Night is carried by the LIGHT, not by repainting every surface** — sky,
  fog, ambient, sun. Dimming the lamps keeps every colour relationship the map
  depends on intact, which is why the road never had to move.
- **It is violet, never black.** Black flattens a voxel scene into silhouettes
  and the terracing stops reading, which is the one thing this island cannot
  afford to lose.
- **THE SNOW WAS THE PROBLEM, AND IT WAS NOT OBVIOUS.** World 3's cap went to
  0x9aa8c4 on the first pass and was by a wide margin the brightest thing on a
  night island: the eye went straight to the far right and the whole map read
  as lit from the wrong end. Snow is only ever as bright as what is lighting
  it. All three biome stacks move down TOGETHER so the cap/band/cliff spacing
  survives — that spacing is what makes a plateau read as a plateau.
- **A BARE TREE NEEDS TO BE LIGHTER THAN THE GROUND, NOT DARKER.** The first
  `deadTree` was dark bark and roughly the leafy tree's size, and from the
  overview camera the island looked like it had litter scattered over it: a
  leafless silhouette has no canopy to catch the moon, so a dark trunk simply
  is not there. It is taller now, the branches are a shade lighter again than
  the trunk, and it carries a second pair of limbs on the other axis — one pair
  reads as a signpost whenever the prop's own yaw turns it edge-on.
- **The lit pumpkins are a COLOUR, not a light.** A `PointLight` per pumpkin
  would be a per-fragment cost across the whole terrain for a prop that exists
  by the dozen. A near-white yellow on a face that sticks out of the body reads
  as lit against this sky and costs what the unlit one costs. Which pumpkins
  are lit is a SECOND hash, independent of the one that placed them — reusing
  the placement hash correlates the two and every pumpkin in the rare tail
  comes out lit, which is a gradient across the island instead of a mix.
- **Every walker reserves `BOXES_PER_WALKER` instances** (`three/enemies.js`),
  for exactly the reason every villager carries the same number of boxes: the
  index is `ci * BOXES_PER_WALKER + pi`, so a shorter recipe would shift every
  walker after it onto somebody else's matrices. The spare slots are parked at
  zero scale once at build time and `update` never touches them.
- **The bats are the only thing in the air**, and `createBats` returns an empty
  group plus a no-op update outside Halloween — so the ordinary map pays one
  import and nothing else, and there is no branch in `main.js` to forget to
  remove in November.
- **THE ISLAND HAS REAL LIGHTS NOW, AND THE BUDGET IS THE WHOLE DESIGN.**
  Night was carried entirely by the ambient at first and came back as "no se
  aprecia de la oscuridad que hay": a dark island with nothing actually
  glowing on it reads as under-exposed rather than as night. So Halloween adds
  **lampposts** (`props.js`, `planLamps` — one per session, at the roadside,
  on the verge the landmark did not take) and a small pool of real point
  lights that follows the avatar (`three/seasonLights.js`).
  **`seasonFlags.lights` is a COUNT, not a switch**, and 0 is the ordinary
  map, which has a sun and needs none.
- **three.js does no light culling whatsoever.** The shader loops over EVERY
  light for EVERY lit fragment, whether that light reaches the pixel, sits
  behind the camera or is on the far side of the island. The price is
  therefore `lights x pixels` and nothing else — geometry does not come into
  it. Measured on an RTX 3060 at 786k pixels: 0 lights 0.52 ms, 4 → 0.58,
  8 → 0.69, 16 → 0.89, 32 → 1.38, 64 → 2.43. And it scales with pixel count:
  the same 26 lights cost 0.58 ms at 786k, **2.24 ms at 3.1M and 4.80 ms at
  7.1M**. A phone has roughly 3M pixels and a GPU the better part of ten times
  slower, which is what turns "26 lights is 11% of a frame" on a desktop into
  most of a frame there. **Six is the number; raising it is a phone decision,
  not a desktop one.** Final cost measured in place: **0.084 ms, 0.5% of a
  60 fps frame.**
- **THE POOL IS FIXED AND NOTHING IS EVER ADDED, REMOVED OR HIDDEN.** The
  light count is compiled into the shader program, so changing it recompiles
  every material in the scene — invisible in a frame average, very visible as
  a stutter the moment you walk past a lamppost. **`visible = false` counts as
  removing it**, because an invisible light is not in the list the renderer
  builds: the first version flipped `visible` and recompiled on the first
  pick. A slot with nothing to light is parked at `intensity = 0` instead,
  still in the list, still paying its loop iteration. That is the price of
  never recompiling, and it is why an A/B that only zeroes the intensity
  measures nothing at all.
- **A `PointLight` IS PHYSICAL SINCE THREE r155 AND INTENSITY IS IN CANDELA.**
  With `decay: 2` it falls off with the square of the distance. A lamp head
  sits 4.26 units above the road, so an intensity of 5.5 — which sounds like
  plenty — arrives at the ground as 5.5 / 4.26² ≈ 0.3. The first build lit
  nothing: the posts were visible and the road under them was not. The working
  figure is **45** for a lamp and **9** for a pumpkin, tuned against
  screenshots rather than computed.
- **`MeshLambertMaterial` IS PER-FRAGMENT in r185**, not per-vertex as it was
  for years — the shader uses `lights_fragment_begin` and there is no
  `vLightFront` left in the build. So point lights land smoothly on voxels
  with no corner blotching, and the cost lives in pixels rather than vertices.
  Do not plan around the old behaviour.
- **`light.distance` is a WORLD-space radius**, so the diorama's ~0.005 scale
  would make one lamp light the entire tabletop map in VR. `repick` multiplies
  it by the group's own world scale — the same trap the water shader fell
  into, and the reason anything measured in world space gets checked in VR.
- **Counted, at the same camera**: 86 draw calls against the ordinary map's 81,
  and 59,633 instances against 55,322 — +7.8%, nearly all of it the dead tree's
  16 boxes against the leafy tree's 7. Re-measure if a season adds more.

---

## Traps that cost real time

Every one of these was diagnosed the hard way. Do not re-derive them.

**Git**

- **`git rm --cached` does not keep the file on disk.** It keeps it at the
  moment you run it. The deletion is still a deletion in the commit, so the
  ordinary `git merge` that carries it into `develop` — or any checkout crossing
  that commit — **removes the working-tree copy**, gitignored or not. That is how
  `docs/`, `handoff.md` and `.claude/` were deleted from the user's disk seconds
  after being deliberately preserved. Restore with
  `git show <sha-before>:<path> > <path>`, and check the files are still there
  after the merge, not only after the `rm`.
- **`git push` and `gh` can disagree about who you are.** `gh auth status` showed
  a valid token with `push: true` from the API, and every push 403'd, because the
  API reports the *account's* repo role, not the *token's* grants. The token that
  works is `GH_TOKEN` in `.env`, and the Bash tool's shell does not load it:
  `export GH_TOKEN="$(grep '^GH_TOKEN=' .env | cut -d= -f2- | tr -d '[:space:]')"`
  before pushing. Never print it; pipe command output through
  `sed -E 's/(gh[po]|github_pat)_[A-Za-z0-9_]+/[redacted]/g'`.

**WebXR** (live on every page; the button is the bridge)

- **VR is reachable from every URL. What `?vr=1` and `/vr/` still control is
  when the WebGL context is made XR-compatible, and that is the whole safety
  property — do not collapse the two paths into one.**
  - Without them, the context is created exactly as it was before any WebXR
    work existed. The only addition is one `isSessionSupported()` call — a
    capability query that creates and migrates nothing — and a button if it
    says yes. `renderer.xr.enabled` stays off until entry.
  - With them, the context is XR-compatible from the first frame, so entry can
    never hit a GPU migration. This is the guaranteed path.
- **`makeXRCompatible()` on a live context can lose that context**, on any
  machine whose headset is on a different GPU than the one Chrome picked —
  every Quest Link setup with two adapters. Three then calls
  `new XRWebGLBinding` on a dead context and throws `InvalidStateError`. So the
  lazy arming in `scene.js` reports `'ready' | 'lost' | 'failed'`, and `vr.js`
  reloads into `?vr=1` on anything but `ready`. A standalone headset has one
  GPU and never takes that path — which is the case that matters, because that
  is where students run it.
- **Never make the plain map create an `xrCompatible` context on load.** That
  is what put every visitor one GPU migration away from a lost context, and
  three answers each one by rebuilding ~14k instanced voxels, the shore
  DataTexture and every shader.
- **The `/vr/` door is read off the document, never off `location.pathname`.**
  The deploy base comes from `GITHUB_REPOSITORY` and can be overridden with
  `BASE_PATH`, so a path-sniffing gate would quietly stop arming XR after a
  repo rename. `vr/index.html` is a third Vite entry that shares the `main`
  chunk byte for byte.
- **Stereo only. Never reintroduce a mono mode.** Two implementations were
  tried and both left the right eye facing the wrong way; stereo works
  perfectly. Leave `renderer.xr.cameraAutoUpdate` at its default.
- **Anything measured in world space breaks in VR.** The diorama scales the
  whole group by ~0.005, so a shader reading `modelMatrix * position` — the
  water's shore lookup did — falls out of range and goes flat. Derive from
  local position plus the object's own offset instead.
- **Size the diorama from a measured `Box3`, never a guessed constant.** The
  sea is 2.4x the island's width and 3.4x its depth; a scale tuned to the
  island alone put the viewer *inside* the water, 1.3 m of it behind them.
- **Rotation turns the viewer, not the model.** Spinning a two-metre model in
  front of someone reads as self-motion however centred the pivot is.
- **NEVER CACHE THE GAMEPAD OFF THE `connected` EVENT.** `vr.js` used to keep
  `e.data.gamepad` in the controller's `userData` and read the sticks from it
  all session. Three re-binds a controller's POSE from the live input source
  every frame, so that snapshot going stale does not stop the ray tracking — it
  only stops the axes ever changing again. The symptom is therefore precisely
  **"rays and trigger work, the thumbsticks do nothing"**, reported off a Quest 3
  over Link. Read `session.inputSources` each frame instead; it cannot go stale
  and costs one pass over a two-element list. `hasControllers()` reads it too,
  because the same staleness would drop a Quest wearer into the gaze reticle.
- **Take the thumbstick as a PAIR, chosen by the gamepad's own axis count.**
  `xr-standard` puts it at axes 2/3 with 0/1 left for a trackpad, but a
  controller reporting only two axes has it at 0/1. The old code picked each
  axis separately with `axis(gp,2) || axis(gp,0)`, so x could come from one slot
  while y came from the other — a stick that only moves in an L. Four axes means
  2/3, two means 0/1, and only if BOTH of 2/3 read zero is 0/1 tried as a
  fallback. Entering a session logs one line naming what the runtime offered;
  ask for it before theorising about the next stick bug.

**Rendering**

- `vertexColors: true` on an `InstancedMesh` that uses `instanceColor` multiplies
  by a missing per-vertex attribute and renders **everything black**. Don't set it.
  It IS the right tool on a plain Mesh with no instanceColor — that is how the
  road ribbon carries the amber trail on one draw call. The road stairs are an
  InstancedMesh and use `setColorAt` instead. Two meshes, two mechanisms, and
  swapping them breaks one of them.
- **Every road sample carries its arc length along the WHOLE route**, which is
  only true because `createPathRibbon` assembles the curves in route order —
  world, bridge, world, bridge, world — rather than all worlds then all
  connectors. Colouring the finished stretch is then a comparison against one
  number per vertex. Break that ordering and the trail paints the wrong half.
- **Count the lift that the mesh you are measuring actually has.** The border
  ribbon sits at (max-of-5 ground) + 0.34; the road surface adds ROAD_LIFT 0.44
  on top. A check that added both to the border reported 48 floating run ends
  where there were 4, because every flush end came out at 0.78 — comfortably
  over a 0.55 threshold, and entirely imaginary.
- **Colour buffers are LINEAR, the hex you wrote is sRGB.** `new THREE.Color(hex)`
  converts on construction, so a test that compares a colour attribute against
  the raw hex components reports nonsense — cream came back as "amber" for a
  whole round of checking. Build the reference through `THREE.Color` too.
- Camera `near` matters more than `far`. At `0.5` with the camera ~90 units out,
  almost the whole depth buffer is spent on empty space. It is `12`.
- `lookAt()` has no defined roll when forward is parallel to up: crossing the pole
  flips the world 180° in one frame. The rig keeps a floor under the offset's
  horizontal component (`MIN_HORIZONTAL`).
- The road ribbon is built **per straight run**, each extended past its ends by
  half the road's width. One strip across a 90° corner produces a twisted quad
  whose triangles fold under the ground — that is the green wedge.
- Ground height near the route comes from the **lowest** road height within
  `SHELF_LOOK`, not the nearest. The nearest gives a diagonal plateau boundary
  across every corner, which cuts the road and the node in half.
- Backdrop markings must be projected onto the mound's ellipsoid surface, or they
  float in front of it like balloons.
- **The road hangs in the air at 61 of its 953 cross-sections, and that is the
  terrain rules agreeing to disagree.** `sampleRoad` takes the HIGHEST ground
  across the ribbon's width so a quad cannot slice into a terrace; the ground
  beside the route settles on the LOWEST road height nearby so a plateau
  boundary cannot cut the road at a corner. Both are load-bearing. Where they
  differ the ribbon stands a full plateau proud of the grass — 28 sections
  floating on BOTH sides, worst 2.34 units — and from above it reads as a brown
  slab hanging in the sky. `createRoadSkirt` fills it. **Do not "fix" it by
  changing either height rule**; that is how the green wedge and the sliced
  discs come back.
- **The ribbon's boundary is its two sides AND the transverse edge at each run's
  ends.** The first skirt sewed up only the sides, which left four run ends open
  — including the two beside w1-05, the biggest gap on the island at 2.34 units,
  and the one that came straight back as "ahí aún hay un techo". A run is padded
  half a road's width past each end, so at a corner that pad sticks out into open
  air and its end face is a hole you look into. Sides: 89 of 89 covered. Ends: 4
  floating, 4 capped. Both numbers are the check.
- **The skirt is coloured as TERRAIN, not as road.** One flat brown wall turned
  the floating slab into a slab on a plinth. Painted in the local biome's `band`
  over `rock` — the same stack every terrace uses — it stops being a wall and
  reads as the ground coming up to meet the road. It is therefore the one part
  of the road that changes colour per biome.
- **THE TWO ROAD RIBBONS MUST SAMPLE THEIR HEIGHT ACROSS THE SAME WIDTH.**
  `sampleRoad` takes the highest ground across the ribbon's own width, so the
  1.6-wide dark border could see a terrace the 1.2-wide cream missed and settle
  a FULL PLATEAU above its own road — measured at 2.0 units beside w1-05. The
  outline then floated over the road it outlines and read as a brown box dumped
  next to the session. Both now sample across 1.6, which is also `ROAD_FOOT`, so
  the border, the cream, the treads, the node discs and the villagers are all on
  one surface. They keep their own WIDTHS; only the probe is shared.
- **AND EACH RIBBON IS PADDED BY ITS OWN HALF-WIDTH. THAT PAD *IS* THE CORNER
  TILE.** There is no corner geometry and none is needed: consecutive runs meet
  at a shared point (measured, the gap is 0.000), so two runs each padded by
  their own half-width contribute exactly half of the corner square and their
  union is that square. The cream was given the BORDER's pad — 1.6 while being
  1.2 wide — on the worry that a shorter one would leave the border's overlap
  showing at a bend. **It does not, and the longer one is a bug**: it sticks two
  tongues of cream 0.4 deep out of every corner, and those tongues reach exactly
  the border's outer edge, so the brown outline was covered by its own road and
  vanished for a couple of units at every single bend. Reported off four photos.
  Counted: of the 46 outward corner edges on the route, **44 had no outline at
  all**; with each pad matched to its own width, every one of them does, at a
  constant 0.4. If you ever change a ribbon's width, change its pad with it.
- **Treads may not stand on a session disc either.** They had never been checked
  against that rule. Unifying the ribbon heights created one new step exactly at
  w3-03 and put a wooden slab on the circle — caught by raycasting straight down
  at all 26 ordinary sessions and asserting the disc is what answers. Keep that
  check: `createRoadStairs` takes the node positions and skips any tread within
  2.1 of one. The step itself is hidden by the disc standing on it.
- **A node disc stands on the ROAD, and the road is not at ground height.**
  `sampleRoad` takes the HIGHEST of five samples across the ribbon's width so a
  quad crossing a terrace does not slice through it, so beside a step the road
  rides up to 2 units above the terrain under its own centre line. A disc placed
  from a single `groundHeightAt()` sank under it and the ribbon was drawn over
  the node. On-path discs use `roadTopAt() + ROAD_SURFACE_LIFT + DISC_CLEARANCE`;
  off-path bonus nodes keep the plain ground lift.
- **Clearance is not only geometry.** The road carries `polygonOffset -4/-8`
  against the terrain, and that bias also pulls it in front of anything just
  above it — 0.18 of a unit vanished at a grazing angle. Discs and rims carry a
  STRONGER bias (`-6/-12`) so they always win against the road they stand on.
- **Nothing may stand above a session disc.** On a switchback the cell beside a
  node belongs to a different run of the route, one plateau higher, and its
  column leans over the circle. `terrain.js` keeps a registry of clearings —
  `clearGroundAround()` — that clamps the ground within four units of each
  on-path node to that node's own shelf, downward only. **Register them before
  building the island mesh**: the mesh is sampled from `groundHeightAt`, so a
  pad registered afterwards moves the placement logic and leaves the geometry
  untouched. `validate` registers the same ones and asserts the invariant.

**The patrolling creatures**

- **A CREATURE NEVER CROSSES A CORNER.** Its patrol span is cut at every bend
  in the road, so it walks one straight stretch up and back and the only turn
  it ever makes is the half-turn at each end. Verified by measuring the settled
  heading over 3000 frames: each of the four now holds exactly TWO headings,
  180 degrees apart, and there is no 90-degree turn anywhere on the island.
  This is Marc's own suggestion after the easing below did not fully settle it
  — "que solo caminen hacia adelante y hacia atrás, que no giren hacia la
  derecha ni izquierda en ningún momento" — and the measurements had already
  pointed the same way: the two creatures he reported as fine were exactly the
  two whose spans happened to be straight. Splitting the spans at build time
  also keeps `update` as cheap as it was.
- **They EASE their facing, along the SHORTEST arc.** They used to turn in zero
  frames. The facing was never WRONG — measured over 2000 frames it disagreed
  with the direction of travel for at most one frame, the frame it reverses on
  — but a rotation nobody can see is one the eye invents, and it invents the
  long way round. That is the whole of "hace 270 grados sin querer". Re-wrap
  the difference through `atan2(sin, cos)` before easing or a turn across the
  +/-pi seam unwinds the wrong way. Still needed for the 180 at each end.

**Villagers, and anything else that walks off the road**

- **A dynamic `import()` in the console is a SECOND copy of the module, and
  `terrain.js`'s clearing registry is module state.** The copy's registry is
  EMPTY, so `groundHeightAt` reports the unclamped ground — every pad looks like
  it has a two-unit lump leaning over it, which is precisely the bug
  `clearGroundAround` exists to fix. Three rounds of measurement in one session
  said the villagers were walking through terrain; they never were. When probing
  terrain from the console, call
  `clearGroundAround(nodeClearings(allLevels))` on the copy FIRST, or compare
  against Node instead. **But check before believing it**: in dev, importing the
  same URL the app used (`/src/three/terrain.js`) gave the SAME module instance
  with its registry already seeded — verified by sampling `groundHeightAt` at a
  node and getting its own shelf back. Probe first, then trust the probe.
- **The road's surface is its CENTRE LINE height, at every point across its
  width.** `nodes.js` gives both edges of every ribbon quad the same `top`, so a
  figure standing at the road's edge belongs at the centre-line height —
  `terrain.js`'s `roadTopAt` evaluated at the figure's own off-centre position is
  a different and wrong number. Read it off `buildGrandPath()`, which is the
  polyline the avatar already walks.
- **Never smooth a finished walk height.** Averaging the heights around a
  villager's loop to soften a terrace step also averages the ramp where the loop
  climbs onto the road, and the road rides up to 2.44 units above the ground
  beside it: it sank a villager 1.37 units INTO the ribbon at one session and
  floated it half a unit over it at another. Sample the ground and blend the road
  on top; do not smooth the sum.
- **Terrain sampling has a price list, and page load pays it.** `groundHeightAt`
  is 37 microseconds (it scans every road polyline), `roadTopAt` is 190 because
  it is five of those. Sampling `roadTopAt` 144 times per villager put a full
  SECOND of blocked main thread in front of the map. Count the calls before
  adding anything that samples terrain per object.
- **The flat pad is four units wide but only guaranteed to 3.4.** Pads overlap,
  `groundHeightAt` returns the FIRST clearing containing a point, so a
  neighbour's pad one plateau higher can win. `validate` asserts nothing rises
  within 1.6, 2.2, 2.8, 3 and 3.4 of every on-path node — widen `RING` in
  `villagers.js` and those radii have to follow.
- **Castles have no room beside them.** Villagers placed at a boss node were
  swallowed by the building, with only the edge of a name plate showing past the
  wall. So `/admin` offers 26 of the 28 main-path sessions — every one except the
  two castles. That list exists THREE times: the picker in `admin.js`,
  `VILLAGER_SESSIONS` in `main.js`, and the roster check in `validate.mjs`. They
  have to agree, and the picker is the one that matters: offering a castle there
  lets the teacher save a roster that FAILS THE BUILD, which takes the site down
  until someone edits the file by hand. It shipped that way for one deploy.

**The teacher's writes (the GitHub Contents API)**

- **Every API GET must be `cache: 'no-store'` AND cache-busted.** The Contents
  API answers with `Cache-Control: public, max-age=60, s-maxage=60`, so a plain
  `fetch` reads the file's sha out of the browser cache — the sha from before
  the last press wrote a commit — and the PUT comes back
  `409 <path> does not match <sha>`. "Completar y avanzar" followed by
  "Retroceder" reproduced it every time, and the teacher saw GitHub's own
  English sentence about a hash. `no-store` handles the browser; the `_` stamp
  handles the shared cache in front of the API. `public/progress.json` is
  fetched by the map with the same pair of precautions.
- **A 409 is retried once against a freshly read sha**, because GitHub's own
  read-after-write is eventually consistent. Safe here only because both files
  are whole documents written from state the caller is holding, not patches
  applied to whatever happens to be there. Do not copy the retry onto anything
  that merges.
- **`explain()` wins over GitHub's `message`** for statuses we know. The raw
  message for a sha clash names a hash and nothing else.
- **THE WRITE AND THE READ DO NOT GO TO THE SAME PLACE.** "Completar y avanzar"
  writes a COMMIT through the GitHub API; the map reads the `progress.json`
  that **GitHub Pages** is serving, and Pages keeps serving the old one until
  Actions has rebuilt the site — a minute or two later. So a browser that polls
  in between reads its OWN pre-press value and helpfully corrects itself: the
  avatar walks BACKWARDS, then forward again when the deploy lands. Reported as
  "le he dado a completar y avanzar y a los treinta segundos me ha vuelto del
  1-5 al 1-3", plus the version that fires the instant you switch back to the
  tab, which is the `focus` handler doing the same read early.
  `notePendingWrite()` remembers what this browser wrote and the poll keeps
  that value until the served file agrees (or a 15-minute safety valve expires,
  so a failed deploy cannot pin the map forever).
  **It was never about two people watching**, which is what it looks like. A
  second viewer only ever READS the deployed file, so viewers always agree with
  each other; the fight is between one tab and its own pending commit. Don't go
  looking for a multi-user bug here.
- **The legend's Profesor block carries the only link to /admin**, and it has to
  keep carrying it. With the marker controls on the map, a teacher who already
  has a token has no way of discovering that page — and the roster of honoured
  students lives there. That was reported as "no recuerdo cómo entrar como
  administrador" one round after the roster shipped.

**The opening flight**

- **It blends toward the RIG's live pose, it does not animate to a remembered
  one.** Every frame the hook runs after `rig.update`, so the camera already
  holds this frame's resting pose; the intro lerps from a sky pose toward that.
  At t = 1 it is writing the rig's own numbers back, so the hand-over cannot
  mismatch and there is nothing to cut. Measured across the last frames: 0.125
  units of camera travel, then 0. Keep it that way — an intro that animates to a
  pose captured at load will drift the moment anything about the rig changes.
- **The camera opens LEVEL, not looking down.** The first cut opened 290 units
  up looking at the island, and from there the whole cloud band is below the
  camera against the sea: a voxel cloud seen from above is a white slab floating
  on the water. Level, the island is 60 degrees below a 40-degree frame and the
  shot is sky. The island is revealed by the TILT, which is what Marc asked for.
- **The clouds are UNLIT.** The scene's ambient is a HemisphereLight whose
  ground colour is `world.terrainEdge`, dark green — good for cubes standing on
  grass, wrong two hundred units up. Lit, they came out grey with a green rim
  along every underside and read as rock. They are also seen from below for half
  the flight, which is the side lighting leaves darkest.
- **Position and aim are eased separately.** One easing for both gives one long
  slide: front-loaded travel threw the title out of frame before it could be
  read, and a single spread-out tilt left the island hidden until the last
  second with an empty middle. Travel is ease-in-out with a slow linear creep
  under it; the aim holds the opening framing to t = 0.28 and lands at 0.86.
- **The title plate ignores depth.** Clouds are scattered from a hash and one
  will sometimes park itself between the camera and the title on the opening
  frame — the one frame that has to read.
- **The clouds do not survive the intro.** The overview camera pulls back a
  couple of hundred units and looks almost straight down, so a permanent cloud
  layer would put a lid on the one shot meant to show the whole map.
- **`#ui` must ship hidden, not be hidden by JS.** `is-intro` (opacity 0) lives
  on `#ui` in `index.html`. It used to be added in `boot()` AFTER the nav and
  legend were mounted — but `#ui` had already been painted at opacity 1 during
  the network wait, so adding the class fired the 700 ms transition and the HUD
  faded OUT over the first frames of the flight, then back in at the end. The
  fade is now on `is-revealing` alone, added by `intro.finish()`; `boot()` only
  ever REMOVES `is-intro` (immediately, no fade) when there is no flight. Reported
  as "se ve un momento la UI, luego la animación, y vuelve a aparecer la UI".

**Locking the sessions ahead**

- **`statusFor` is the only place the rule lives, and `safeTitle` is the only
  place a title is masked.** Nine surfaces print a level's name — map, course
  list, tooltip, avatar plate, portal, level card, VR card, screen reader,
  shared link — and a lock that is enforced in eight of them is not a lock.
- **`selectLevel` is the single gate.** Disc tap, course-list row, arrow key, VR
  controller ray and deep link all pass through it, so the guard sits there once
  rather than at each door. The two that do NOT pass through it are the load-time
  `?level=` read and `onRouteChange` (Back/Forward restoring an older URL); both
  carry their own check for exactly that reason.
- **Locked is silent otherwise, so say something.** A tap on a grey disc that
  does nothing reads as a broken button; it raises the tooltip at the last
  pointer position for a couple of seconds instead.
- **Optional nodes inherit the lock from their anchor**, or an "Actitud" hanging
  off session 9 gives away session 9. `validate` guarantees the anchor is a
  main-path level, which is what stops `statusFor` recursing.
- **`lockAhead` absent means OFF.** A course already running with everything
  visible must not have half of it vanish because a new field shipped.

**Input**

- `touch-action: none` on the canvas is what lets touch gestures reach the page at
  all. Without it the browser claims one finger as scroll and two as page zoom.
- Track every pointer in a `Map`. One variable means the second finger overwrites
  the first and a pinch registers as one enormous jump.
- `setPointerCapture` **throws** for a pointer the browser does not consider
  active. Call it last, wrapped in try/catch, or it takes the gesture with it.
- **Orbit is Unity's Alt + left-drag, and the camera moves OPPOSITE the
  pointer on both axes.** Drag left, the camera swings right; drag down, you end
  up looking from above. It should feel like grabbing the island and turning it.
  Both signs in `rig.orbit()` are therefore negative — a positive one means that
  axis is inverted. This has now been reported twice; don't re-derive it on
  paper, measure it: `rig.orbit(100, 0)` then compare `camera.position` against
  the camera's own right vector from `matrixWorld.extractBasis`.
- **THE MOUSE DRIFT IS TRACKED ON THE WINDOW; THE RAYCAST POINTER IS NOT.**
  The panels live in `#ui`, a SIBLING of `#app`, so a pointermove over the
  course index never reaches the canvas's listener and `#app` fires
  `pointerleave` the moment the pointer crosses onto a panel. That handler used
  to zero the drift, which snapped the camera back to centre — sweeping the
  mouse on and off a panel made it lurch every time ("la cámara se vuelve un
  poco loca"). Listening on the window makes crossing a panel edge a non-event.
  What must NOT follow the pointer there is the raycast pointer and
  `pointerInside`, or hovering the legend lights up whatever node sits behind
  it. Only leaving the WINDOW (`pointerout` with a null `relatedTarget`) eases
  the drift home. The drift stays mouse-only: a finger dragging the camera must
  not also slide the world.
  The amounts are deliberately small — `parallax.maxOffset` 1.1 and `maxTilt`
  0.025, halved on 13 September 2026. It is there to give the island depth, not
  to move the map.
- **`__step` must hand the rig the REAL parallax pointer** (`app.parallaxPointer`),
  which it did not: it passed a hardcoded `{x:0, y:0}`, silently disabling
  mouse parallax in every embedded browser. Since `document.hidden` is true
  there and rAF never fires, `__step` is the ONLY way to run the loop — so the
  one tool for reproducing this bug was the one thing guaranteed to hide it.
  A stepper that does not drive what the real loop drives is testing a
  different program.
- **There is no on-screen camera pad, and adding one back needs a reason.** One
  shipped — a D-pad in the corner driving the same `rig.orbit`/`rig.zoom` — and
  was removed a round later: on a desktop the drag and the wheel already do both
  verbs better, and on a phone the finger drag and the pinch do, so it was
  chrome over the island everywhere. Two things learned on the way out are worth
  keeping if it ever comes back:
  - **An arrow button is not a drag.** A drag is a GRAB — pull right and the
    island follows your hand — so feeding a pad's directions straight into
    `rig.orbit` gives a camera that goes the wrong way on both axes. Measured,
    not reasoned: hold for 45 frames, dot the camera's travel with its own right
    vector from `matrixWorld.extractBasis`.
  - **Repeat from the render loop, never a timer**, and clear held buttons on
    `blur` and `visibilitychange` or a tab switch mid-press leaves the camera
    turning by itself.
- **NO HTML CONTROL IS REACHABLE INSIDE A HEADSET. An immersive session paints
  no DOM** — only the WebGL layer reaches the display — so this is true on a
  Quest and on a phone alike. A Quest has the thumbsticks; a phone in a
  Cardboard holder has neither sticks nor DOM, and its screen is against the
  wearer's face. That case is `three/vrGazePad.js`: a world-space strip of
  buttons driven by where the viewer is looking, shown only on the
  no-controller path, plus a world-space hint because nobody arrives knowing
  that looking at a button is what presses it.
  - **ARM ON A DWELL, THEN RUN.** The first cut acted on the frame the reticle
    touched a button, and the strip hangs below the diorama — so every glance
    down, and every sweep across it, turned or zoomed the map. Reported as "el
    gaze presiona los botones instantáneamente, y es molesto". It now needs
    `PAD_ARM_MS` (2 s) of rest before it starts, and then keeps acting while the
    gaze stays: a dwell per nudge would make a quarter turn take half a minute,
    which is why this is not simply `GAZE_MS` again.
  - **A button that does nothing for two seconds must say it is counting**, or
    the wearer concludes it is broken and looks away at about 1.5. The reticle
    ring fills AND the cell grows a bar. `setCharge` is quantised to twelfths,
    so a 2 s dwell costs 12 canvas uploads rather than 120 — verified.
  - **The pad is hit-tested BEFORE the nodes and swallows the frame**, or the
    disc behind it keeps charging its own dwell ring under the button being held.
  - **IT TRAILS YOUR FACING, AND FREEZES THE MOMENT IT IS AIMED AT.** Four
    designs; keep all four reasons, because the wrong ones look right.
    **(1) World-locked**, placed once on entry: aimable, and useless for going
    anywhere — the map moved out of view while your head stayed pointed at one
    corner of the room ("no hay forma de mirar hacia delante").
    **(2) Yaw-following**: worse. The cells are laid out HORIZONTALLY, so
    choosing one means turning your head sideways, and a strip that follows yaw
    turns with you — the target walks away at exactly the speed you chase it, and
    only the middle cell is ever reachable ("esquiva el target del gaze").
    **(3) An angular deadzone** fixes the dodge and strands the strip: with
    hysteresis wide enough for the ±21° of aiming, it settles up to 12° off and
    the next turn under 55° does not re-trigger — measured stuck 46° to one side,
    permanently.
    **(4) Freeze while aimed at**, which needs no threshold at all: `aim()`
    already knows, so the strip trails your facing while nobody is looking at it
    and stops dead when the reticle lands on a cell. It sits 25.5° below the eye
    (measured), so looking forward never engages it. Verified: 0° of trailing
    error, all five cells reachable, and **exactly zero movement while aimed**.
    The release grace is counted in `dt`, not against `performance.now()` — a
    wall clock mixed into frame-driven code behaves differently whenever the
    frame rate does.
  - **It fades back when you look up** (to 0.22, never to 0 — a control nobody
    can see is a control nobody knows exists). "Completamente estática" was half
    about it never reacting to anything.
  - **One mesh, one canvas, hit-tested by `uv.x`.** Five planes would be five
    draw calls and five raycast targets for buttons that never move relative to
    each other.
  - **Volume buttons are NOT available to a web page** and were asked for twice.
    Android gives those keys to the system, not the document, and the old
    Cardboard trick of watching `volumechange` on a muted `<audio>` died when
    they stopped touching the element's own `.volume`. Do not try again.
- **THE GAZE PICKS A SESSION BY ANGLE, NEVER BY RAYCASTING THE DISC.** Measured
  from the entry pose, a session disc subtends **2.72 degrees** — and seen from
  above it is a foreshortened ellipse, which is where "solo funciona de la mitad
  para la izquierda" came from. Controllers can raycast it; a wobbling head
  cannot. `gazePick` takes whichever node the view direction comes CLOSEST to
  inside `GAZE_CONE`. Nearest-wins is what makes a generous cone safe: it can
  only change whether something is picked, never pick a neighbour in preference
  to what you are looking at. **Neighbouring sessions are 4.9 degrees apart at
  the median and 1.8 at the tightest** — not the 15 that a first estimate
  assumed — so the cone is 3 degrees. Re-measure before changing it.
- **The VR card hangs over the SESSION, not over the middle of the map.** It sat
  above `pivot.position`, so it floated in one spot whatever you looked at. Over
  the node it behaves like the 2D hover tooltip and like the villagers' name
  plates: it belongs to the thing it describes. It is sized to hang over one
  session (0.44 m, ~18 degrees) rather than the 0.62 it was.
- **The card names the input the wearer actually has.** It said "Gatillo para
  ENTRAR" to a phone in a holder, which has no trigger — telling exactly the
  audience it was built for that the thing does not work. `panel.setGaze()`
  follows `hasControllers()`, and because the text is baked into the texture it
  forgets `shownId` to force a repaint.
- **The backdrop stays visible in VR.** It was hidden for two reasons and only
  one was ever about looks: it was also the widest thing in the scene while the
  scale was fitted to the bounding box. The scale comes from the avatar now, so
  it costs the model nothing, and a map with no horizon read as floating in a
  void. The rows sit behind the island only, so from the far side they are thin
  — but they are real mounds, not a painted card.
- **THE DIORAMA'S SCALE COMES FROM THE AVATAR, NOT FROM THE ISLAND.** Fitting
  the whole world into 2.4 m made the avatar **14.2 mm tall** — measured — and
  that one number is the whole of "la cámara se sitúa muy, muy alejado de la
  isla, se ve la isla de fondo". The camera was never far; the model was too
  small to read as anything but a backdrop. So `AVATAR_TARGET_H` picks how tall
  the avatar should be and the scale is derived from its own measured height.
  At 8 cm the island comes out ~5.7 m across with sessions ~0.37 m apart: a
  god's-eye map you stand over, which is what was asked for.
- **That map is BELOW the viewer, and it has to stay there.** A 5.7 m model at
  the old -0.55 m drop puts the sea plane at waist height and sweeps it through
  you on every turn — the same bug that cost a round when the sea was first
  measured. `DIORAMA_DROP` is -1.05 so you look down at it.
- **The VR zoom range is a plain constant, and two attempts at deriving it both
  shipped broken.** Against the map's horizontal reach it was computed in MIXED
  UNITS — `Box3.expandByObject` refreshes world matrices, so a box taken after
  the group was rescaled came back in metres and got multiplied by the scale
  again — and the ceiling collapsed onto the floor, where `clamp` pins the scale
  and neither button does anything: "me deja rodar, me deja hacer todo lo demás,
  pero el Zoom no". Against the model's height it came out at 0.67 with entry at
  1.0, so the first press was already against the stop. **A fixed span cannot go
  degenerate, which is the property that matters.** The constraint those were
  protecting against belonged to a tabletop at chest height and no longer
  exists.
- **Measure the diorama BEFORE re-parenting anything.** One space, worldGroup
  local units, group at the origin and unscaled. Every mixed-unit bug above came
  from measuring after the move.
- **The gaze dwell is 1 s** (`PAD_ARM_MS`), below `GAZE_MS`: moving the map is a
  smaller commitment than opening a level, so it must not cost more. Two seconds
  read as sluggish in the headset; acting instantly fired on every glance across
  the strip. The gaze buttons are also deliberately large — the head does not
  hold still, so a cell is a comfortable target rather than a minimum one.

**Layout** — every one of these was found on a phone, none on a desktop

- **Size from the WIDTH. Never `h-full`.** The portal is one scrolling page, so
  its height is auto and `100%` of it is nothing. This broke three separate
  things in three consecutive rounds: the Marp viewer, then the Canva iframe,
  then the contents lists. Anything that needs a box uses `aspect-video`
  (16/9 content) or an explicit `h-[Nvh]` (a PDF page is portrait), capped by
  `max-w-[121vh]` so it never grows taller than the screen.
- **`place-items: center` does not centre an item that OVERFLOWS.** The browser
  falls back to start alignment to avoid losing content. A 1280 px slide in a
  914 px stage therefore sat at `left: 0`, and scaling from its centre pushed it
  183 px right and off the edge — while working perfectly on a desktop, where
  nothing overflows. Pin at `0,0` and scale from `0,0`: the arithmetic is then
  the same at every width.
- **Marp scopes its whole compiled theme as `div.marpit > section`.** The build
  step emits bare `<section>` elements, so the viewer MUST wrap them in a
  `.marpit` parent or not one rule applies — the slide falls back to black text
  on the near-black plate and reads as a blank panel. It shipped that way and
  went unnoticed for four rounds because the deck was only ever verified as
  data: slide counts and class names, never looked at.
- **THE IMPORTED MARP THEME ZEBRA-STRIPES TABLES FOR A WHITE DECK, AND THE
  COLOUR THAT WINS IS ON THE ROW.** `@import 'default'` brings
  `section table tr { background-color: var(--bgColor-default) }` and
  `tr:nth-child(2n) { var(--bgColor-muted) }`, both near-white. On this dark
  ground the pale `--xri-ink` text landed on a pale band and vanished —
  reported as "no se lee" off the first table any deck had ever used. **Styling
  `th`/`td` is not enough**; `scripts/marp-theme.css` overrides the `tr` rules
  with the same selectors, which win on order because that file is appended
  after the import. If a future Marp bumps that theme, check the `tr` rule
  first.
  **It shipped because the deck had only ever been verified as DATA** — slide
  counts, language parity, backtick counts, all green on a table nobody looked
  at. That is the same hole the missing `.marpit` wrapper sat in for four
  rounds. **Look at new slides; do not only count them.**
- **Strip the Marp front-matter before the prose renderer.** The exercise files
  are decks now; `marked` has no idea the YAML block is metadata and drew it as
  a rule plus a paragraph, so every exercise opened with a literal
  `marp: true theme: xr-island paginate: true`.

**CSS**

- **A SCROLL CONTAINER CLIPS ITS CHILDREN'S SHADOWS, AND A SQUARE ONE CLIPS
  THEM SQUARE.** The `max-height` + `overflow-y: auto` cap that keeps the
  legend on a short laptop sat on `.nav-panel`/`.legend-panel` — the square
  wrapper — while the rounded plate is the `.nav-card`/`.legend-card` inside
  it. `--xri-edge`'s hard black ring and drop shadow are painted OUTSIDE the
  plate's box, so they were sliced flush against that square and what was left
  at each corner was a dark wedge poking past the curve: "las esquinas no
  acaban de ser redondeadas... se ven como cortadas". Put the cap on the PLATE
  — an element's own overflow never clips its own shadow — and keep
  `overflow-x: hidden` there so the header bar still rounds into it.
  It is invisible until the UI is scaled up, which is why it shipped.
  **Diagnose this class of bug by colour-coding, not by reasoning.** Three
  hypotheses (the spread shadow's corner radius, an `outline` instead, the
  header's own radius) all looked right on paper and all survived a
  screenshot. Painting the wrapper lime, the plate red and the header blue
  named the culprit in one frame. And **keep the crop size fixed when
  comparing two scales** — the same corner looks rounder in a crop that covers
  more of a smaller panel, which cost a wrong conclusion here.
- `--iris-r` must be registered with `@property` or the wipe snaps instead of
  animating.
- Commit pending styles with a **forced reflow**, never `requestAnimationFrame` —
  rAF does not fire in a hidden tab, which left the wipe unresolved and the portal
  never opened.
- "Everything except this shape" needs two mask layers with
  `mask-composite: exclude` (`-webkit-mask-composite: xor`). A single mask image
  hides the element outside its own box, which is the opposite. `subtract`
  composites the other way and gives the effect inside out.

**Anything driven by the render loop**

- **`setAnimationLoop` gives ZERO callbacks in a hidden tab** — measured, not
  "throttled to 1 fps". So anything whose ENDING depends on a frame arriving
  must also carry a wall-clock `setTimeout`, because timers do fire in the
  background. The curtain in `ui/hud.js` has had that guard since round one; the
  opening flight shipped without it and left a background tab showing an
  invisible UI under a full-screen catcher until it was focused. Learned twice.

**Tooling**

- **A SLIDE DECK'S BIBLIOGRAPHY MAY BE INVISIBLE TO EVERY TEXT EXTRACTOR.** All
  six links in DAY 12 are PDF link ANNOTATIONS sitting on images, and not one
  of them is written out on a slide, so `pdftotext` and `pymupdf`'s
  `page.get_text()` both return a deck with no sources in it. Read
  `page.get_links()` as well, and de-duplicate: those six came back as 26
  annotations, one of them repeated thirteen times across the template. The
  nearby text box (`get_textbox` around the link rect) is what names the link,
  since the anchor itself is usually a picture with no caption.
- `scripts/validate.mjs` runs under **Node**, so anything it imports must not pull
  in `levels.json` through a plain import — Node needs `with { type: 'json' }`.
  Keep level data out of `paths.js` and `terrain.js`.
- **VITE'S HOT RELOAD MAKES A SECOND COPY OF A MODULE, AND THREE'S LIGHT CACHE
  IS KEYED BY `light.id`.** Object ids come from a counter that lives in the
  module, so a module reloaded by HMR starts its own numbering and hands out
  ids that collide with objects the running scene already has.
  `WebGLLights.setup` then looks a PointLight up and gets the HemisphereLight's
  uniforms back, which have no `color`, and throws
  **`Cannot read properties of undefined (reading 'copy')`** from inside
  `renderer.render`. It looks exactly like a bug in whatever light you just
  wrote. **It is not reproducible on a clean load**: instrumenting `frame`
  showed 2422 consecutive frames with no failure while the console still
  carried the error. Two things cost the time here, and both are the lesson:
  **a dynamic `import('three')` from the console is also a second copy** — use
  the dep URL the app itself loaded — and **this tooling's console buffer
  survives navigation**, so an error from the page before can be read as the
  page in front of you. Check a stale-looking render error in a FRESH TAB
  before believing it.
- **A long-lived `npm run dev` leaks badly.** After hours of hot reloads it was
  at 10.5 GB with 3 GB free on the machine, and the symptom was not an error:
  page loads stalled, Chrome said "la página no responde", the browser
  extension dropped its connection and a background task was killed — then the
  server died outright. It looked exactly like a code bug, and correlated with
  plugging in a headset only because Quest Link's own footprint was what tipped
  the machine over. **Check `Get-Process node` memory before believing a hang
  is yours.** A restart takes 2.5 s.
- **A window Chrome opened normally runs rAF at full speed, so anything that
  plays once on load is over before a tool call can look at it.** The opening
  flight had to be examined by calling `app.stop()` and replaying a fresh
  `createIntro` frame by frame through `rig.update` + `intro.update` + `render`.
  `__step` drives the after-camera hook (`app.tickAfterCamera`) for the same
  reason — without it the flight is unobservable in the embedded pane too.
- In the in-app browser pane `document.hidden` is `true`, so `requestAnimationFrame`
  is throttled to about 1 fps. Drive the loop with `window.__step(frames)` when
  testing; a walk that "never finishes" is usually just this. **The same window
  never runs the rendering steps, so NO `ResizeObserver` fires in it either** —
  not even a fresh one made for the test. Anything that reacts to a size change
  is unobservable there; measure it by re-rendering at the new size instead.
- **Backticks inside a template literal end it.** Writing a CSS or HTML comment
  with `` `place-items` `` inside a `` ` `` string is a parse error several lines
  later, and the message points at the wrong place. This cost time three times
  in one round. Grep for backticks in generated markup before building.
- Debug globals (`__app`, `__map`, `__player`, `__villagers`, `__selectLevel`,
  `__setOverview`, `__step`) exist in **dev only**. They are absent on Pages, by
  design — which is why anything that has to be checked on the deployed site is
  checked through the DOM and the scene graph instead.

---

## Working with this user

Feedback arrives as long dictated Spanish paragraphs bundling eight to twenty
separate items, usually with New Super Mario Bros. world-map screenshots attached.
Split the message into an explicit checklist before starting, and do the input and
playability bugs first — the blocking one is often buried mid-paragraph.

The stated cause is a hypothesis, not a finding. "Z-fighting on the path" has so
far turned out to be quantisation contours, a twisted corner quad, a patrolling
Goomba, and a diagonal plateau boundary — none of them z-fighting. Toggle meshes
in the running scene to identify the culprit before changing anything.
