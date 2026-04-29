# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Chemdas Study Guide — a single-page, client-only web app for the Torah School of Greater Washington's *Chemdas Handbook 5784* (Yedios Klaliyos program, grades 3–6). Students pick a grade, study topics with Hebrew memorization texts and Q&A flashcards, and earn points by passing quizzes.

## Running / Development

There is **no build system, no package manager, no tests, and no lint config**. The app is two static files served as-is.

- Open locally: just open `index.html` in a browser, or
- Serve (recommended for `localStorage` consistency across reloads): `python3 -m http.server 8000` from the repo root, then visit `http://localhost:8000/`.

External dependencies are loaded from CDNs at runtime (Google Fonts: Inter + Material Icons Round). No offline bundling.

## Architecture

Only two files; the split is **shell vs. content**:

- `index.html` — the entire app shell: all CSS in one `<style>` block, all UI logic in one `<script>` block. Defines two top-level constants used everywhere:
  - `CATEGORIES` — ordered array of `{id, name, icon, color}`. The `id` is the join key against each topic's `category` field. The array order controls display order on Home / All Topics / Progress.
  - `GRADE_POINTS` — per-grade point targets (3→600, 4→800, 5→1000, 6→1200) used to compute the progress bar.
- `data.js` — a single global `const STUDY_TOPICS = [...]`. This is the entire curriculum and the file you'll touch most often. Loaded via a plain `<script src="data.js">` before the app script, so `STUDY_TOPICS` is just a global.

### Topic schema (each entry in `STUDY_TOPICS`)

```js
{
  id: "kebab-case-unique-id",      // used as localStorage key for completion/scores
  title: "עברית",                   // Hebrew display text (NOTE: field is misnamed)
  hebrewTitle: "Transliteration",   // English/transliteration shown as the heading (also misnamed)
  category: "berachos",             // MUST match a CATEGORIES[].id
  points: 60,                       // awarded once when quiz first scored ≥70%
  grades: [3,4,5,6],                // which grade selectors show this topic
  cdTrack: "1 & 2",                 // optional, displayed as "CD Track …"
  description: "...",
  memorizeText: "...",              // optional; rendered RTL in a special box
  studyItems: [ { question, answer }, ... ]   // drives both the study cards and the quiz
}
```

Naming gotcha: `title` holds the Hebrew string and `hebrewTitle` holds the transliteration. The UI consistently treats `hebrewTitle` as the primary heading and `title` as the subtitle — preserve that convention when adding/editing topics.

### Rendering rules worth knowing

- The whole `memorizeText` block is rendered RTL. Inside it, lines that match `/^(Endings|After )/` are flipped to LTR/English styling — that's how the bracha endings are formatted (see `index.html` ~line 322). If you add a memorize text with English notes, prefix them with `Endings:` or `After …:` to get this treatment, otherwise they'll render RTL.
- Hebrew content uses `'` (geresh / `U+05F3`) and other Hebrew punctuation directly in source strings (e.g. `ה׳`, `כ״ד`, `ש״ס`). Don't auto-replace these with ASCII apostrophes/quotes.
- Quizzes shuffle `studyItems` and take up to 15. Scoring ≥70% marks the topic complete (irreversibly via the quiz path; the user can still toggle complete/incomplete from the topic page).
- Categories are sectioned in `data.js` by `// ===== CATEGORY =====` comment banners. There's a tail section `// ===== TORAH (continued) =====` because parashah summaries were appended later; new content in an existing category can go in either spot, but keep the comment banners in sync.

### State

All persistence is `localStorage`, written by `save()` in `index.html`:

- `grade` — currently selected grade (3–6).
- `completedTopics` — JSON array of topic `id`s.
- `quizScores` — JSON object `{ topicId: bestPercent }`.

There is no server, no auth, no sync — wiping site data resets everything (which is what the Settings → Reset button does).

## Common edits

- **Add a topic**: append an object to `STUDY_TOPICS` in `data.js`. The `category` must be an existing `CATEGORIES[].id` in `index.html`; no other registration step.
- **Add a category**: add an entry to `CATEGORIES` in `index.html` (id, name, Material icon name, hex color), then create topics with that `category` id. Empty categories are auto-hidden by `renderHome` / `renderTopics`.
- **Change point targets**: edit `GRADE_POINTS` in `index.html`.
- **Source-of-truth check**: when totals look off, remember `earnedPoints()` only sums topics that match the *current grade* (`gradeTopics()`), not all completed topics globally.
