# Freestyle Rhyme Trainer

Single-file browser app (`index.html`, no build step, no dependencies) for practicing rap freestyle.
The user picks a rhyme scheme and a beat; the game scrolls 2 prep bars + 32 bars with the rhyme
words landing on a chosen beat, synced to the uploaded track via a detected beat grid.

Published as a private Claude artifact: https://claude.ai/artifact/CMVgF6WScPG74TWukdbjG5
(republishing `index.html` as that artifact keeps the URL).

## User preferences (decided, don't re-litigate)

- Palette: Spotify dark theme (changed from the old cream look on 2026-10-20), as CSS tokens in `:root`. Page and header
  `#121212`, panels `#181818`, cells `#1f1f1f`, pills/raised `#282828` (hover `#3e3e3e`), performance
  screen `#191414` (Spotify brand black, its official playback-view fallback). Text `#ffffff` / secondary `#b3b3b3` /
  subdued `#7c7c7c`. Accent Spotify green `#1ed760` (hover `#1db954`) with black text on it; selected pills are green.
  Pill-shaped buttons (radius 500px). Warning `#ffa42b`, error `#f3727f`, toast blue `#539df5`.
- Font: Fraunces (Google Fonts, same as the "football explained." page), Georgia fallback, for ALL text incl. buttons, numbers and the grid canvas. No icon fonts.
- Rhyme groups are colored, in order: green `#1ed760`, orange `#ffa42b`, blue `#539df5`, pink `#f3727f`, lavender
  `#b49bc8`, white. A rhyme cell has a 2px outline and word text in its group's color. A hidden ("improvised")
  rhyme box has a fainter, thinner outline in its group's colour (1px at 50%) and shows no word on the setup grid
  and in sessions, not even while the beat indicator lights it (fixed 2026-11-17: the lit box used to write the
  hidden word in for that one beat) (in the builder its word is faded and struck).
- No panel numbering.
- Layout: the top bar with the "freestyle.wtf" wordmark top-left (".wtf" in green, no caption) has no colour of its
  own: it sits on the page background (`#121212`). At 1000px and wider, setup is two columns (rhyme scheme | beat
  library + START SESSION under it, 1.45fr : 1fr, max 1440px, centred) with bigger grids; below that a single 840px
  column. (A fixed bottom-centre START SESSION was tried and reverted on 2026-11-17.) The tabs read Boom bap, then Trap,
  are bigger (15px, 10x20 padding), and every load opens on Boom bap (`LIB_TAB`), keeping the remembered beat only if
  it is a boom bap one, else the first boom bap beat. The session screen (`#perf-screen`, `#191414`) is a full-window overlay
  with its own wordmark row, content centred at about 1040px. Phones (640px and below) get edge-to-edge content and a 50px top bar.
- Keep it minimal: no caption under the scheme pills, no "Beat timing" label or drag instructions (just "← drag →"
  under the rhyme column), no upload instructions (the button says "+ Upload beat"), no notes under the library.
  Under the library only TEMPO (+ DOWNBEAT for uploads) and CHECK (Preview, "Play metronome during session") remain:
  no click-only tempos, no feel / drop / grid-by rows. Button labels: "Preview", "START SESSION". The session screen shows only the beat name and STOP on top, then
  the bar grid with no bar/prep labels, no beat numbers in the cells and no status texts (no PREPARE / SPIT IT!).
  The lit outline is the beat indicator; STOP turns into BACK after bar 32. When the last beat is over
  (`endSession`), the final box goes dark (no indicator left on it), the clock and clicks stop, the beat fades to
  silence over 2 s (`SESSION_FADE`, a linear ramp on `playerBus()`), and the session then closes to the main page
  into the BACK button. `stopPerf` cancels a pending close and resets the bus gain.
- Wants to upload many trap and boom bap beats and have the metronome indicator structured correctly.
- Motion: on every load the page is carved out, not grown. Containers and buttons (`CARVE_SEL`) get a rounded
  outline drawn on as an SVG stroke, then their fill and real border fade in, and the drawn line fades away. Small
  pieces (`ASSEMBLE_SEL`: beat dots, checkbox, drag arrows) fly in and lock into place, and the waveform wipes on.
  All text writes itself in with the football explainer's writing animation (`runIntro`, `carveOutline`, `writeWord`:
  an SVG copy of each word, each letter's outline stroked on then inked; words 1/60 s apart, letters 14 ms).
  Everything is staggered from the top left, and children start 180 ms after their container. The whole page's
  vertical stagger fits the time one screenful takes (`INTRO_PAGE_H`), so everything, the beat library below the fold on
  phones included, animates in together instead of arriving late when scrolled to (2026-11-10/17; a version that
  skipped off-screen parts was replaced, Chris wants the library animated on every viewport).
  Each outline starts at a random point on its edge (rect `pathLength="100"`, a growing dash from a random
  `--off`), about half run counter-clockwise (mirrored rect), and each takes 0.65-0.9 s. A shape fills in when its
  own outline completes (`g.dataset.dur`).
  The intro must end exactly where the page rests: each text run is wrapped in one inline `.wl` span (words as
  `.w` inside it), so in flex boxes like START SESSION or the metronome label the words stay one flex item and don't
  pick up the box's gap. Nothing shifts when the intro hands back plain text.
  Assemble selectors must target icons only (`.tab > svg:not(.carve-svg)`, `.drop > svg:not(.carve-svg)`): a loose
  `.x svg` also catches the drawn copies of words and the outline overlays, which then fly in and snap at the end.
  Once written, the drawn SVG letters stay on screen, inked (`inkWords`), like the football explainer does: swapping
  them for real text made the words look a touch bolder at the last moment. Real text takes over only on a window
  resize (`plainWords`) or when an element's text is replaced. The upload dialog does the same.
  The intro must start from a blank page: the empty starting state is set with transitions switched off (`.notrans`),
  otherwise the finished page visibly fades away first. Outline colours are read before an element is emptied. A
  1px `.paint-dot` in the page colour gives the browser an early paint, so a refresh doesn't keep showing the
  previous page. The session opens as a clip-path circle growing out of START SESSION and collapses into
  the STOP button, or into the freestyle.wtf logo when that is clicked during a session (it goes home).
  The session's logo (`#p-home`) never animates: it has no rise-in, and `startPerf` copies the page logo's
  inked letters into it, so it sits on the same pixels and the bubble's edge passes over it with no visible change.
  `sessionOrigin(el)` snaps the circle's centre onto the element with transitions off first, so it never slides
  across the screen from where it last closed.
- Upload: no upload panel in the library. An upload chip (inline SVG icon) next to the Trap / Boom bap tabs opens
  `#upload-modal` over the page. The page doesn't move or darken: it is only blurred by a frosted-glass overlay
  (`backdrop-filter`), and the dialog is drawn in like the intro (`drawIn`: outlines, fill, written text). Drop files or click to browse.
  Beat style Auto (default, reset each time) / Trap / Boom bap: Auto runs checkFeel, the others setFeel
  (`addFiles(files,feel)`).
- wtf? button top right (plain green text, no outline, not even during the intro: it is not in `CARVE_SEL`, only written in; hover only darkens the green) opens `#guide`, a full-page guide that grows as a circle out of the button with its
  sections rising in: how to use every part of the site, plus "every other freestyle app out there right now is ass"
  under "Why tf does this exist?" (plain body text) and "Who tf made ts?" with "christopher" linking to
  https://www.instagram.com/chriszou.mp4/ (was GitHub until 2026-11-17). The sections are plain text on the background, no boxes. All text (title, lead,
  headings, paragraphs, Got it) shares one left edge; the X close button and the section numbers (green 36px
  circles: 1-4, "?" for the why and who sections) sit in a 36px gutter 14px to its left (`--gut`, `--gap`).
  The guide has its own static logo (`#g-home`, a copy of the page logo's inked letters made in `openGuide`, same spot,
  no animation). It closes around whatever closed it (`closeGuide(e)`, `guideOrigin(el)` snaps the centre): the X, Got
  it, or the logo (home); Esc closes into the wtf? button.
- Session title: the beat name is large (58px, 76px wide, 48px phone; made 50% larger twice on 2026-11-08), with
  line-height 1.3 and .1em bottom padding so descenders (p, g) are never clipped by its overflow:hidden or crowd the boxes.
  It is shown in full (no "…" truncation) and `fitName` scales it down only when it doesn't fit the room beside
  PAUSE / STOP, at session start and on every resize. On phones the name gets its own full-width line, the controls
  the line below, so real names stay at 48px (a 50-character name lands at ~15px).
- The beat name has its own visualizer (`buildNameViz`/`vizName`): an SVG copy of the word laid exactly over the real
  text (measured like the intro's written words; the real text turns transparent and keeps its layout, so nothing moves
  or changes shape). Clipped to the letters it stays white, with green liquid filling it from below the lowest point of
  the text (so there is never white below green) up to a rolling surface: a few travelling sine waves, the same average
  height along the whole word, and a darker, slower wave behind. The average level sits 28% lower than first built (Chris asked twice: -20%, then -10%),
  roughly a third of the cap height above the baseline; it follows a slowly smoothed loudness and the
  swell the bass, loosely, not band by band. The letters stay plain white through the prep bars and fill up when the
  drop is reached (on the session's beat clock; 0.9 s ease-out with an extra slosh, `NV_FILL`). Waves are big (amplitude
  10-30% of the cap height, plus the slosh), wide (peaks ~1.5x apart from the first version) and 30% slower than first
  built; the whole surface drifts slowly rightward (`NV_DRIFT`, 26 px/s). The music shows in the surface bending, not
  the fill jumping: the level follows only a slow loudness, while the bass, mids and highs (each scaled to the song's own
  recent range, `NV.rng`) drive the long swells, middle waves and fine ripple, and each kick drops a ripple that travels
  outward both ways from a random spot and fades (`NV.rip`). Kicks also make the whole liquid hop a little: a damped
  spring (`NV.jy`/`NV.jv`, ~7 px up at 76px, made ~40% stronger on Chris's ask, settling with a slight bounce). Snares and claps
  give a smaller hop (~60% of a kick's): the "snap" band (~1.3-4.4 kHz) near the top of its recent range, at most one
  per 0.2 s so hi-hats don't trigger it (on Flashing Lights 8 of 10 land on beats 2 and 4).
  Every name fits, so it always plays (except with prefers-reduced-motion); rebuilt on resize. The session's boxes pop in, staggered like
  the builder grid (`.bars-scroll.pop`).
- Session visualizer (`#perf-viz`, `vizStart`/`vizFrame`/`vizStop`): a canvas behind everything in the session, driven
  by an AnalyserNode on `playerBus()` (-80..-12 dB so loud masters don't pin it). Mirrored bars rise from the bottom edge,
  the bass on both outer edges (framing the grid) and the highs toward the middle, each one flat colour (no gradient, no
  echo rectangle above it), plus a bloom behind the grid that swells with the bass. Dim on purpose; off with
  prefers-reduced-motion. (A six-scene "go crazy" version was built and reverted on 2026-11-08.)
- Effect colour: every session effect (bars, bloom, the name's liquid with a darker back wave, the ".wtf" of the
  session's logo, and the plain beat indicator's outline via `--beatc` on `#perf-screen`) takes the colour of
  the rhyme group coming up next (`PERF_NEXT[beat]`, filled in `build32Bars` from each rhyme box's `--gc`) and glides
  to the next group's colour over ~0.4 s (`VIZ.rgb`).
- Session controls: PAUSE / RESUME next to STOP (Space toggles it). Pause suspends the AudioContext, so the beat,
  the clicks and the beat clock stop together. Both "2 syllable" toggles say only "2 syllable" and show their state
  by colour (main: green when on; builder: filled in the active rhyme's colour when on).
- Dragging (every preset, incl. the extras under "more"): the rhymes are their own layer (`.rhyme-col`) above a full
  grid of empty boxes, so the boxes they leave stay visible. The layer spans the scheme's columns (`shapeOf`: [0] for
  column schemes, [0,2] for two-beat ones, `--n` columns wide with the middle one empty; only rhyme boxes catch the
  pointer). `G.rhymeCol` is the scheme's last rhyme column (default 3); `lastCol()`/`firstCol()` clamp it per scheme. While held it glides through strong magnetic detents (clings to each column, exponent
  3.4, then jumps across) and resists hard past the ends (x0.12). On release it drops straight into the nearest column
  with no settling motion; only a tap on the hint glides one step. No lean, wobble, vibration or overshoot (Chris asked).
  One state and one rAF loop per column, so a quick re-grab carries on (`setupDrag`). While held, the column it would
  land in, the one it came from included, is shaded green (`.gcell.target`, background only, no outline). The drag hint is a "← DRAG →" capsule below
  the rhyme scheme panel, under the column (`placeHint`; kept inside the panel, with its pointer tip shifted over
  the column). It can be dragged to move the column, and a tap on its left or right half steps the column one beat.
  It fades out on grab and back in after landing.
- Tiles (`.gcell`, `.bcell`, `.pcell`) lift under the cursor by growing to scale(1.05) with a deeper shadow, as if
  brought closer to the viewer (`@media (hover:hover)` only). No sideways or upward movement.
- No text cursor or text selection anywhere (`body{cursor:default;user-select:none}`), except real text inputs.
- Preview beat indicator: during the 8 prep beats no box is lit. Instead, once as the preview starts, a wave lifts
  the tiles (flat, no tilt: each grows to scale(1.08) as if brought toward the viewer, with a deeper shadow, the same
  kind of lift as the hover; Web Animations) diagonally from one corner to the opposite one (crossing in ~0.8
  of a beat, each tile's lift ~1.35 beats, max 780 ms; `waveTiles`). Each Preview click moves the starting corner clockwise (TL, TR, BR, BL; `WAVE_CORNER`). From the
  drop, the current beat's box lights its outline (`lightGridBeat`), starting top left and looping round the 4 bars.
  A plain box lights in the colour of the next rhyme box from that beat on (reading order, wrapping round; `--beatc`
  on `#grid-wrap`), like the session's indicator; a rhyme box in its own group's colour. The draggable
  rhyme column's box lights in its colour. While the column is held mid-preview, the indicator treats it as resting in
  the column it hovers over (`DRAG_COL`, `relightGrid`) and lights the rhyme box there instead of the empty box.
- Beat library list (`.lib`): a scrolling list (230px tall, 340px in the two-column layout) with a thin scrollbar; rows
  keep their full height (~36px). `.lib>*{flex-shrink:0}` matters: `.lrow` has overflow:hidden (for the hover
  waveform), which otherwise lets the flex column squash every row to fit instead of scrolling.
- Hover audition: hovering a library row for 0.5 s plays that beat from where a session's first prep bar starts
  (8 beats before the drop, or the top if the drop comes sooner), without selecting it
  (`audHover`; default beats start loading on hover, quietly). It works during Preview too, which is ducked to 12%
  through `playerBus()`. The row's background becomes a live mirrored silhouette of the sound (`.lwave` canvas, an
  AnalyserNode's frequency bands with a travelling ripple). The silhouette first draws its own quiet floor (amplitude
  0.04, a ~1.4px line) from the row's left edge to its right edge from 0.15 s to 0.5 s (ease in-out), then the beat
  swells it into the waveform. No glow, no separate brighter line. While drawing, the line is evenly green (.30) so
  it reads to the right edge; from the beat's start the right end eases to the original fade (.30 -> .12) in 0.4 s,
  after which it is pixel-identical to the original waveform (Chris asked for that original look to stay). Clicking the
  beat being heard selects it and keeps it playing. It survives list re-renders (`audReattach`) and stops
  on leaving the row or on a click elsewhere in the list. On phones a long press is the hover: hold a row 0.5 s to
  play it, lift (or scroll) to stop; a press of 500 ms+ doesn't select on release (`AUD.noClick`), a quick tap does. Rows
  suppress the long-press menu. Phones only unlock audio on a tap, so the first tap anywhere wakes the
  AudioContext; until then a hover or long press stays silent. iPhones play with the ringer switch off:
  `navigator.audioSession.type="playback"` (Safari 16.4+), else on the first tap a silent looping `<audio>` element
  (a generated half-second WAV) moves the page onto the media channel (`mediaUnlock`, `IOS`). Each audition has a token
  (`AUD.tok`): one still waiting for its audio when it is left (or left and re-entered) never starts, and starting one
  stops any source already playing. Without it, leaving and coming back during a slow first download started a second
  copy nothing could stop (Day 'N' Nite, 2026-11-10).
- Session beat indicator: the current box lights up its outline (border + glow) and is never filled, so a rhyme
  word stays readable (a plain beat in green, a rhyme in its group's color). Timing (2026-11-17, Chris felt Ominous and
  Guitar lag; their grids measured within 2-4 ms of the drum hits, so it was the indicator): `playerTick` also runs every
  screen refresh, the beat is counted from when it is heard (the clock minus `outputLatency`, capped 150 ms) and switches
  on the frame nearest it, and a lit box snaps on with no transition (the old 100 ms fade-in read as lag; it still fades
  off). Measured: a median of 2 ms after the heard beat, against ~40 ms early plus a 100 ms fade before.

## Architecture (all in `index.html`)

- **Setup screen**: one "RHYME SCHEME" panel. Its top is two columns (`.scheme-controls`): scheme chips on the left,
  and on the right a fixed "Show words" cluster with "2 syllable rhyme" under it, behind a divider that never moves.
  The first chip row never changes: AABB (default), AAAA, ABAB, AA_A and a green "more" chip, which turns into "<" in
  place. The extras (A_A_, aAaA, aAbB, aBaB, aA_A, _AaA) open in their own row below (`#scheme-more`, only its height
  glides, `toggleMore`). There is no delay either way, and opening or folding can interrupt each other. Saved custom schemes sit in a row under that. For custom schemes the right cluster dims
  instead of hiding. Below 700px of panel width (a container query) the cluster stacks under the chips. Column schemes (AABB, AAAA, ABAB, AA_A, A_A_): one letter per bar, same letter = same rhyme, _ = none.
  All presets are draggable (see "Dragging"); A_A_ starts on beat 4 like the others. Two-beat schemes (`SCHEMES[k]` is an array of 2 bars):
  per bar the beat-2 letter (lowercase) then the beat-4 letter (UPPERCASE); bars 3-4 repeat the shape with fresh
  rhymes. aAaA = beats 2+4 of both bars one rhyme; aAbB = a new rhyme each bar; aBaB = the 2s rhyme, the 4s rhyme;
  aA_A = bar 2 has no beat-2 rhyme; _AaA = bar 1 has no beat-2 rhyme. Draggable as a pair of columns two beats
  apart: beats 2+4 (default) or 1+3. "Show words" all/first/last
  works per rhyme group for every preset. A single "2-syllable rhymes" button (`#syl-main`, `G.multi`, localStorage
  `fs-syl`) makes preset rhymes 2-syllable; custom schemes set it per rhyme in Build (`#syl-btn`). 4x4 grid, with a
  **Build**
  button, then the beat library (Trap / Boom bap tabs: `LIB_TAB`, by each beat's `feel`; uploads with no feel yet
  show in both) and START SESSION.
- **Scheme model**: every scheme is a list of rhyme groups `{cells:[{r,c,show}]}` over the 4x4 grid (rows = bars 1-4,
  cols = beats 1-4), repeated every 4 bars. Presets are generated as groups (`presetGroups`); custom ones live in
  `G.custom`. `cellMap` + `wordFor` give each cell its word: each group draws from one rhyme family of `BANK`
  (true one-syllable words only, no "routine" or "guarantee": 257 families / 2100 words, families of 3+, generated by
  tools/build_rhymes.py between the `// RHYME1-BEGIN` markers). With "2 syllable" off, every word comes from `BANK`,
  and each 4-bar block moves on to fresh families. Saved schemes are kept in localStorage `fs-schemes`.
  A group with `multi:true` uses 2-syllable words from `BANK2` instead. `BANK2` is generated by
  `tools/build_rhymes.py`, which overwrites the `// RHYME2-BEGIN` ... `// RHYME2-END` block in index.html
  (see "2-syllable rhyme bank" below). It picks a family with at least min(group size, 6) words.
  Every PLAY calls `rerollWords()`: it shuffles the family order for both banks (no repeats until a bank runs out),
  and for each family it uses, a fresh random order of its best-known words (a window of max(group size + 4, 8)).
  A group draws from families with enough words for it (up to 8 for 1-syllable, 6 for 2-syllable). So every
  session deals different rhymes in a different order, and the setup grid shows the last session's words.
- **Rhyme builder** (`#build-screen`): a full-page overlay that opens with a clip-path circle growing out of the Build
  button. Like the guide, it has its own static logo (`#b-home`, a copy of the page logo made in
  `openBuilder`) and closes around whatever closed it (`closeBuilder(into)`, `setOrigin` snaps the centre): the back
  arrow, Confirm, or the logo (home); Esc closes into the Build button. It starts with an empty Rhyme A. Clicking an empty box adds it to the active rhyme (shown); clicking a shown
  word hides it; clicking a hidden one removes it. "+ Create new rhyme" starts the next group, and chips switch or
  delete groups. The "2 syllable" toggle switches only the active rhyme group to `BANK2` words. No instruction text. Confirm applies the scheme;
  Save rhyme scheme stores or updates it by name.
- **Session screen**: 2 prep bars then 32 bars, 4 cells per bar; current cell highlights, rhyme
  word reveals on its beat. Esc or STOP closes it.
- **Beat analysis, two engines.** (1) **Beat This! small** (CPJKU, MIT) running in the browser via
  `onnxruntime-web` (wasm, in a worker); (2) the built-in detector below. Both run on upload: the built-in one
  always (it supplies the onset envelopes for the tempo buttons), Beat This! on top when it can load. See
  "Beat This! in the browser".
- **Built-in detector** (`analyzeBuffer`, `refit`): own JS implementation.
  1024-pt FFT at 100 fps -> 3-band log spectral flux (low 1.0 / mid 0.7 / high 0.3) -> local-mean
  subtraction -> comb-filter sweep over 60-180 BPM with a log-normal prior (center 120, sigma 0.6
  octave, `ALPHA=0.5` length normalization) -> fine refine at 0.02 BPM / 0.25 frame -> downbeat =
  the one of 4 beat phases with the most low-band energy (ties prefer the earliest phase).
  Stores `bpm`, `fd` (first downbeat, seconds), plus the onset/low envelopes so half/double-tempo
  and nudges can refit without re-decoding.
- **Player**: Web Audio. Source starts at `fd` and loops on whole bars; beats are derived from
  `AudioContext.currentTime` in a 20 ms poll (clicks scheduled 100 ms ahead). Not `setInterval` ticks.
- **Library storage**: IndexedDB `freestyle-beats` (blob + analysis), selected id in localStorage.
  All storage access is try/catch'd; falls back to session-only.

## 2-syllable rhyme bank

- Curse words (Chris asked, 2026-11-08): `ALLOW` in tools/build_rhymes.py (fuck, bitch, shit, pussy, dick, hoe, thot,
  ass, slut, glock, tits, cum) skips the dictionary, frequency and blocklist filters, wins its onset slot (so "cum"
  replaces "come" and "thot" replaces "thought", which would be identical rhymes) and goes first in its family, so it
  is always inside the window a session deals from. "pussy" has no pure 2-syllable rhyme, so it is in no family;
  "tits" made a new family (tits, blitz, fritz, wits). "thot" has a hand-given pronunciation (TH AA1 T).
- Obscure words are kept out (2026-11-08, Chris: "apostolic, sarcoma, henna, senna, larval, fauna, theta, claimant"):
  the 2-syllable floor is Zipf 3.25 (was 2.5; applied to the 2-syllable bank only), plus hand lists of technical,
  medical, legal, church, Latin, surname and archaic words that pass it (`EXTRA_BLOCK`: fauna, theorem, vicar, subpoena,
  lymphoma...; `EXTRA_BLOCK1`: thine, thrice, whence, quid, brig, shire, tome...). The 1-syllable minimum family size
  dropped from 4 to 3 so good trios (change/range/strange, earth/worth/birth) survive the blocks, and a family holding
  an `ALLOW` word needs only 2.
- Only pure single-word feminine rhymes for now (fiction/friction, autumn/bottom). Slant, near and multi-word
  rhymes are planned later.
- Sources (cached in gitignored `tools/.cache/`): CMU Pronouncing Dictionary (pronunciations), Hunspell en_US
  (lowercase stems only, which drops names and inflected duplicates), the `wordfreq` package (Zipf >= 2.5), and
  the LDNOOBW blocklist plus `EXTRA_BLOCK`.
- Rhyme key = the phones from the primary-stressed second-to-last vowel to the end (the last vowel must be
  unstressed). Stressed AO counts as AA except before R (cot-caught merger). Unstressed AH0/IH0/UH0 count as
  one schwa.
- Each family keeps one word per onset, the most common one, so no pair is an identical rhyme (diction is dropped
  in favour of addiction). The onset is the stressed syllable's own (`syllable_onset`: a word-initial cluster whole,
  inside a word the longest final run that can start an English syllable, `CLUSTERS`), so circle/encircle,
  courage/encourage, inherent/adherent and patient/impatient count as identical (2026-11-08, Chris asked), while
  play/lay or train/rain stay apart. In the 2-syllable bank, a word that is another word of its family with a whole
  extra syllable in front (the extra letters hold a vowel: `prefixed`) is dropped too: antarctic/arctic, another/other,
  enable/able, disorder/order, recorder/order, surrender/render, arrival/rival. Consonants alone in front make a real
  rhyme and stay (brother/other, thunder/under). Not used for 1-syllable words, where spelling vowels are silent (heart/art). Families left with one word disappear (circle, courage, patient have no pure rhyme now).
- Regenerate with `pip install wordfreq` then `python tools/build_rhymes.py`. Currently 542 families,
  1588 words, 13 KB.

## Drop detection (long intros)
- Every song gets exactly 8 prep beats (PREP_BARS=2) right before the drop: playback starts at drop - 2 bars, bar 1
  of the 32 lands on the drop, and the loop repeats from the drop (never the intro). If the drop comes less than
  8 beats into the song, the missing prep beats are a click count-in (`P.countIn`).
- detectDrop(it,anchor) works per beat on the stored kick/hat/low bands (beatScores). "Full level" = the 75th
  percentile of 4-bar averages. The drop is the first beat whose next 4 bars reach DROP_FULL x full and
  DROP_JUMP x the 4 bars before, with no full 4-bar stretch before it above DROP_QUIET (0.65) x full (a single loud
  opening hit doesn't count). A song that starts full
  gets no drop, so a later breakdown is never picked. Refined to the sharpest 4-beat step.
- anchor=true on fresh analysis (upload, Re-analyze): drops land on a "1", so the grid's downbeat moves onto the
  drop, as far as the groove allows: trap (snare on 3) keeps the grid; boom bap may move the "1" by 2 beats
  (kick 1/3 ambiguity) but never 1; an unclear groove follows the drop. A bar line within a beat of the sharpest
  step wins if it is nearly as sharp (fills and risers). anchor=false after hand edits, Auto and old saved beats: the
  grid stays, and the drop snaps to its nearest bar line.
- Stored as `dropT` (seconds) plus `dropManual`. The DROP row (+-1/+-4 bars, Auto) was removed from the UI on
  2026-11-06 at Chris's request; the code paths (`dropManual`, `regridDrop`) stay. The waveform has no prep shading
  (removed 2026-11-08) and draws bar lines only (green; the drop's line orange), with no beat lines and no labels. During Preview the place is shown only
  by the waveform itself lighting up (no white bar or wash, Chris asked): a beat-wide stretch ending at the playback
  position is brightest, with a two-bar trail fading out behind it; each bar line flares (brighter, wider,
  glowing in its own colour) for 0.7 s after the band crosses it (`songPos()` maps the audio clock to song time
  through `P.song`, loop included); `gvFollow` repaints every frame and scrolls so the playhead stays centred, until the
  strip is scrolled or dragged by hand: then it stays put for the rest of that preview (`GV_FOLLOW`), and the next
  Preview follows again. A plain vertical mouse wheel over the strip scrolls it sideways; a press on its scrollbar is
  left to the browser. It shows the whole song at a fixed 64 px per bar for every beat (`GV_BAR`) in a sideways-scrolling
  strip (`.gv`, scroll, shift-wheel or mouse drag); the canvas is pinned to the view (sticky) and `paintGrid` repaints
  what is visible from peaks computed once per beat/tempo (`GV`). A newly picked beat opens a beat before its prep bars. Picking a beat draws its waveform in like the
  page intro (`gvAnimate`, ~1.1 s, not during the intro itself, which wipes the strip on): columns grow out of the
  centre line from left to right, and the bar lines grow out of the centre line too, just behind them.
- Tested on synthetic beats (boom bap 85-95, trap 140-150, intros of 0/1/4/8/16 bars, hats-only or 25% drums in the
  intro, breakdowns in songs that start full): drop within 2 ms. Drums at half volume in the intro read as "beat
  already in". Not yet tuned on real songs.

## Default beats (for everyone)
- Audio lives in `beats/`. `const DEFAULTS` in index.html holds each beat's pre-analyzed grid: bpm, fd (first downbeat),
  dropT, feel, engine, duration. The library lists them under DEFAULT BEATS, between your uploads and the
  metronomes. New visitors start on the first one.
- ensureBuf() fetches a default's audio the first time it is picked (row shows "loading..."), then caches it in
  BUF for the session. Default beats are read-only: no delete, and `#detail.ro` hides the edit buttons
  (preview and click toggle stay). The fetch needs a web origin, so they don't play in the Claude artifact.
- To add one: copy the mp3 into beats/, run analyzeBuffer + runBT + checkFeel + detectDrop(it,true) on it in the
  browser (localhost), check the result, and add a row to DEFAULTS.
- Current set (analyzed 2026-11-06 with Beat This!): Ominous 134.01 trap, drop bar 9 (14.44 s); J. Cole type 1 93.03
  boom bap, drop bar 8 (20.63 s, moved one bar later by ear); J. Cole type 2 89.17 boom bap, drop bar 5 (10.92 s); Guitar 137.98 trap, drop bar 17
  (28.04 s); 93 103.09 boom bap, drop bar 9 (19.38 s); Still Tippin' 143.16 trap, no intro. Guitar and Still Tippin'
  were re-timed as trap by hand (Beat This! counted them at half speed): setFeel(it,"trap") doubled the tempo and put
  the snare on 3 (confirmed: snare strongest on beat 3).
  J. Cole type 2 was hand-corrected: checkFeel read its busy hi-hats as half-time trap and doubled it to 178.
  Memphis 128.81 trap, drop bar 9 (15.26 s): Beat This! tracks its intro at half speed and the rest at full speed,
  so its grid fails the steadiness check. The built-in grid is used, and was checked against Beat This!'s
  main-section beats (they line up, and 40 of 49 of its downbeats fall on beat 1). Minor 134.8 trap (Beat This!
  said 67.4), snare on 3, drop bar 9 (14.47 s).
  NYSOM 84.48 boom bap, drop bar 9 (22.81 s), set by hand from Chris's ear (~23 s) (checkFeel misread it as half-time trap and doubled it to 169, like J. Cole type 2;
  set to boom bap by hand). Probably the "N.Y. State of Mind" instrumental, a commercial track like Still Tippin'
  and 93; Chris chose to host those.
  Molly 109.95 trap (Beat This! and the built-in detector agree; snare strongly on 3), drop bar 9 (17.46 s).
  Downloaded from a streaming site like Still Tippin'.
  P.I.M.P. 85.17 boom bap (first downbeat at 1.9 s after a pickup, so 6 clicks lead in), no intro. C.R.E.A.M. 90.09
  boom bap, drop bar 9 (21.34 s), set by hand from Chris's ear: its first 8 bars sit at ~72% of full energy, which
  the detector reads as "drums already in".
  Both are commercial instrumentals (50 Cent, Wu-Tang) that Chris chose to host.
  Electric 98.03 boom bap (Beat This!, the built-in detector and checkFeel all agree), drop bar 7 (15.41 s), set by
  hand from Chris's ear (~16 s). The intro is only slightly quieter than the rest, so the detector can't see it.
  From a streaming site, no tags; possibly ATCQ's "Electric Relaxation" (unconfirmed).
  Added 2026-11-08 from Chris's files (commercial instrumentals, all by title; no source tags, 7 are ffmpeg
  conversions of streaming audio, Shabba an FL Studio 9 export tagged 2013 / 120 BPM). Trap: Day 'N' Nite 138.01,
  first downbeat 0.775 s (moved 16 ms earlier on 2026-11-17: its drum hits sat 16 ms before the grid), drop bar 25 (42.511 s, the bar line nearest Chris's 43 s). Re-timed 2026-11-08 after Chris heard
  the clicks off: the old built-in grid (138, fd 1.418) had the right tempo but sat ~196 ms late, on the off-beats (its
  onset comb locked onto the 808/hats). Beat This!'s raw beats (half time, ~69) fit 138.008 with R=0.99 and put every
  downbeat on one phase; on that grid the kick is on 1 and a strong snare/clap on 3. No energy step marks the drop. Versace 132.01, drop bar 5 (7.28 s, auto, Chris 7 s); Shabba 120, drop bar 9 (16.03 s,
  auto); 6 7 168 (Beat This! said 84; checkFeel read boom bap), drop bar 5 (5.75 s, auto); Paris 140, drop bar 21
  (34.37 s, from Chris's 34 s; the detector found 6.9 s); No Hands 131.5 (Beat This! said 65.75), drop bar 10
  (16.65 s, auto). Boom bap: Flashing Lights 90.49, drop bar 9 (21.35 s, from 21 s); Stronger 104.04, drop bar 11
  (23.73 s, from 23 s). Hand drops = the bar line nearest Chris's time (their energy steps are too weak to detect).
  Also trap: Swisher 156 (Beat This! 78), drop bar 3 (3.11 s, auto, Chris 3 s); All of a Sudden 140 (Beat This! 70),
  first downbeat 0.128 s, drop bar 9 (13.84 s, nearest bar line to Chris's 13.5 s). Moved one beat later on 2026-11-08:
  Chris heard the old "1" (fd 1.414) on the song's beat 4. trapDownbeat had put the 1 on the strongest kick, which is a
  pickup on 4; Beat This!'s own downbeat (0.129 s) and Chris's ear agree on the new one. Virtual 150 (Beat This! 75.29 -> 150.58, but 150 fits ~3.5x better: built-in
  grid), drop bar 64 (102.31 s, Chris's 1:42). No source tags on any of these three (ffmpeg conversions).
  Also added 2026-11-08 (no source tags, ffmpeg conversions): Money Longer 136.02 trap (the built-in comb fit; Beat
  This!'s raw beats drift between half and full time there, R 0.13), first downbeat 0.553 s from the snare on 3 (5.5 vs
  3-4 on other beats; kick on 1), drop bar 17 (28.78 s, nearest Chris's 28.9 s). Big Pimpin' 138.16 trap (Beat This!'s
  fit said 139.28, but its raw beats and the comb both give 138.16), first downbeat 0.298 s (Beat This!; the snare-on-3
  check gives 0.291), no intro (Chris: drop at 0 s), so the prep is a click count-in. Shook Ones 93.98 boom bap
  (Beat This! and the built-in agree; snare on 2 and 4), first downbeat 0.416 s, drop bar 9 (20.846 s, nearest Chris's ~21 s; first set at bar 5, 10.63 s, from 11 s).
  Pucci (added 2026-11-10, no source tags) 120.99 trap: Beat This! (R 0.99) and the built-in agree; first downbeat
  0.235 s (Beat This!'s downbeats; snare-on-3 check 0.228; snare on 3 = 10 vs ~4). No drop given and none detected, so
  it starts from the top with a count-in; it gets louder at bar 17 (31.98 s; bars 1-16 at ~70%).
  Hypnotize (added 2026-11-17, no source tags) 93.865 boom bap: Beat This! (R 0.996; the built-in said 140.79, a wrong
  multiple), first downbeat 0.131 s (all 56 of its downbeats on one beat, then 10 ms earlier to sit on the drums), drop
  bar 3 (5.245 s, nearest Chris's 5 s).
  Grid precision pass (2026-11-17): every default's grid was checked against its own drum onsets (the onset envelope
  sampled at grid beats shifted -60..+60 ms, after the drop). 22 sat within 2 ms; Stronger (-17 ms), Big Pimpin' (-15),
  Pucci (-15), Shook Ones (-4) and Money Longer (+5) were shifted (fd and dropT together) and now measure 0 to -1 ms.
  Re-run that check when adding a beat.
  When the beat phase is in doubt, check where the snare lands in the bar (on 3 for trap, 2 and 4 for boom bap):
  Day 'N' Nite's built-in grid sat on the off-beats, and Beat This! can be off too when its raw beats wander.
- Drop detection only sees intros that are clearly quieter than the beat (below 65% of full energy). Drums-in
  intros like C.R.E.A.M., Electric and NYSOM need the drop set by hand in DEFAULTS.
  Ominous, Guitar, both J. Cole type beats, Memphis and Minor are Chris's own Suno tracks.
- Known issue: checkFeel's hi-hat test (FEEL_HAT_FILL) misreads busy-hat boom bap as half-time trap (2 of 4 real
  boom bap beats so far), which doubles the tempo and files an upload under Trap.

## Beat This! in the browser

- Model: `models/beat_this_small.onnx` (2.1M params, 9.4 MB, fp32, dynamic time axis), exported by
  `tools/export_onnx.py` (rotary-embedding cache must be disabled before tracing, see the script).
  Verified against PyTorch to ~1e-6.
- JS pipeline (`const BT` in index.html) reimplements `beat_this.preprocessing` + `inference` + the "minimal"
  postprocessor: 22.05 kHz mono -> 1024-pt FFT, hop 441 (50 fps), 128 Slaney mel bins 30-11000 Hz, magnitude,
  divide by sqrt(n_fft) (torchaudio `normalized="frame_length"`, NOT window energy), `log1p(1000x)`; 1500-frame chunks with
  6-frame borders; peak pick +-3 frames with logit > 0. Matches Python: mel 6e-5, logits 8e-5, identical beats.
- `btToGrid` fits a constant-tempo line to the beats (per-interval index assignment, outlier-trimmed LS) and picks the
  downbeat phase by vote; `snapPhase` then refines the downbeat against the 10 ms onset envelope (+-30 ms) because
  the model's output is quantized to 20 ms. The item stores `engine: "beat-this" | "builtin"`.
- Needs a normal web origin: `import()` of ORT from jsdelivr and `fetch("models/...")`. The Claude artifact's CSP
  blocks both, so there it silently falls back to the built-in detector (the "Re-analyze with Beat This!" button
  was removed from the UI on 2026-11-06). Real use = GitHub Pages: https://zchris07.github.io/freestyle/ and the custom domain https://freestyle.wtf (CNAME file in repo root; domain bought by Chris on Nov 6 2026).
  Pages was enabled 2026-11-05 and deploys from `main` /, so every push to main updates the site within a minute or two.
- Cost: ~16 s for a 40 s track on one wasm thread (GitHub Pages cannot send COOP/COEP headers, so no threads);
  150 s cap means up to ~1 min. Runs in an ORT worker (`env.wasm.proxy`), UI stays responsive, progress shown on the row.
- Tested only on synthetic loops (92 BPM boom-bap-ish, 140 BPM trap-ish with a 6 s silent intro, 44.1 kHz stereo):
  tempo within 0.03 BPM, downbeat within ~4 ms. Needs real tracks.

## Known limits

- Detector verified only on synthetic loops (tempo exact, downbeat within ~2 ms). Real tracks will
  be messier; the UI has half/2x tempo, BPM +-0.1, downbeat +-10 ms and "Next beat = 1" for fixes.
- Octave ambiguity for the built-in detector (a 70 BPM trap beat is detected as 140; prior favors ~120). Beat This! mostly avoids it.
- Only the first 150 s of a track is analyzed. Assumes constant tempo and 4/4.
- Output latency of the audio device is not compensated.

## Ideas not yet built

- Smaller model download (fp16/int8 quantization), WebGPU provider for speed, caching the model in IndexedDB.
- Using Beat This!'s per-beat times directly (variable tempo) instead of a constant-tempo fit.
- Tap-tempo correction, variable-tempo grids, bar-count/length options, saved presets.

## Working on this project

- Local preview: serve the folder over HTTP (the in-app browser blocks `file://`):
  `python -m http.server 8000`, saved as the `freestyle` config in `.claude/launch.json`.
- Test the detector without real audio by synthesizing kick/snare/hat loops into an `AudioBuffer`
  and calling `analyzeBuffer(buf)` from the console (globals are top-level in `index.html`).
- Artifact constraints: external stylesheets/fetches are blocked by CSP, so keep everything inline
  and use text glyphs for icons. The page must work at phone width.
- Tab icon: "wtf" in the wordmark's green (#1ed760) Fraunces 900, on #121212 with rounded corners. `tools/icon.html` is
  rendered at 512px by headless Chrome in `tools/make_icons.py`, which writes favicon-32.png, favicon.ico,
  apple-touch-icon.png (180, full-bleed) and prints a 64px PNG data URI for the inline `<link rel="icon">` in index.html
  (inline so it works in the Claude artifact too). Paste the new URI there after changing the design.
- Search (2026-12-09, Chris wants it found for "freestyle app", "freestyle rap trainer", "freestyle game"...): `<title>`
  "freestyle.wtf – Freestyle Rap Trainer & Rhyme Game", a keyword description, `<link rel="canonical">` to
  https://freestyle.wtf/, WebApplication JSON-LD (free, MusicApplication, author christopher), a visually hidden `<h1>`
  (`.sr-only`; the page shows only the wordmark), `robots.txt` (allows the site, keeps /beats/, /models/, /tools/ out of
  search, points to the sitemap) and `sitemap.xml` (the one URL; bump `lastmod` on big changes). og:title stays
  "freestyle.wtf". Google Search Console (2026-12-10): URL-prefix property https://freestyle.wtf/ in Chris's Google
  account, verified automatically by an existing DNS record (keep it), sitemap.xml submitted, recrawl requested. The
  page was already indexed. After big changes, request indexing again (URL Inspection > Request indexing).
- Link preview: `og-image.png` (1200x630) is rendered from `tools/og-image.html` with headless Chrome (the command is in
  that file). It shows only the freestyle.wtf wordmark and a rhyme grid, no tagline. `og:title` is "freestyle.wtf".
- Commits end with: `Co-Authored-By: Claude <noreply@anthropic.com>`.

## Feel check (trap vs boom bap)
- analyzeBuffer keeps 3 onset bands per item: kick (<150 Hz), snr (150-3000 Hz), hat (3-8 kHz).
- checkFeel(it) runs after every detection (built-in and Beat This!). grooveProfile() gives per-beat kick/snare
  strength and hi-hat strength at each 1/8 of a beat.
- Trap counted at half speed: bpm<100, snare on 2+4 (FEEL_SNARE24) and hats in the 1/8-beat gaps (FEEL_HAT_FILL,
  i.e. 16ths of the real tempo) -> tempo doubled, then trapDownbeat() puts kick on 1 and snare on 3.
- Boom bap counted at double speed: bpm>=120, hats only on the beat (FEEL_HAT8_MAX), one snare per bar -> halved.
- Known gap: trap with only 8th-note hats looks identical to 16th-hat boom bap at half the tempo; the FEEL toggle
  (Trap / Boom bap) in the detail panel fixes it by hand. Older saved beats get the bands via upgradeFeel() on load.
- Tested on synthetic loops only (trap 140/150, boom bap 75/85/90/98); thresholds not yet tuned on real songs.
