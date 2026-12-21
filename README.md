# Arun's World — Dr. Arun Korath

Live: https://arunkorath-stack.github.io/aruns-world/ — personal sail-through portfolio; the "Gamified Learning" island opens the Chapter Quiz Hub (`hub.html` → `quiz.html`, teacher panel `teacher.html`).

Open-practice chapter quizzes for Dr Arun Korath's courses (MGMT160, MGMT363, MGMT464).

- `index.html` — "Arun's World": Dr Korath's personal sail-through 3D portfolio (9 island stops); the Gamified Learning stop opens `hub.html`
- `hub.html` — quiz-hub intro (3D particle face, rock intro) with Student / Teacher doors
- `quiz.html` — student site (subject → chapter → Quiz 1 Ideas / Quiz 2 Applied → score + review; anonymised dashboard)
- `teacher.html` — teacher panel (subjects, chapters, question banks, videos, students & attempts, game scores, CSV export); needs the teacher key
- `apps-script/Code.gs` — the Google Apps Script backend (Google Sheet tabs: Subjects, Chapters, Questions, Videos, Students, Attempts, Answers, GameAttempts)
- `config.json` — `scriptUrl` of the deployed Apps Script web app
- `uploads/` + `.github/workflows/generate.yml` + `scripts/generate.py` — drop a chapter deck in, drafts are generated with the Claude API into the Sheet

## Procurement and Supply Chain Management world (with games)
- The hub shows a fourth world, **Procurement and Supply Chain Management** (MGMT3XX), with the 11 course chapters from syllabus v2.0 (text chapters 1, 2, 6, 7, 9, 18, 10, 11, 13, 14, 15).
- Inside the world there are two tabs: **📚 Chapters & quizzes** and **🎮 Games**. Games holds the **Supply Chain Game** (`games/bullwhip/`), a single-player bullwhip-effect simulation that runs in the browser (the student picks a company; the computer runs the other three). Deep link: `quiz.html#games/MGMT3XX`.
- Until the subject is added in the Sheet, the world is built from the chapter list in `quiz.html` (`PSC_CHAPTERS`), needs no sign-in, and shows its quizzes as coming soon. To make quizzes live: teacher panel → Subjects → add the subject (code MGMT3XX or the College's final code; keep "Procurement" or "Supply" in the title), then seed its banks as for the other subjects.
- Add more games to a world in `quiz.html` → `GAMES` (each game names the subject it belongs to).
- Class (multiplayer) version: the separate Bullwhip Lab app (Node.js, e.g. on Render). Put its address in `config.json` → `beerGameUrl` and a "Class game" note appears under the game.

## Principles of Microeconomics world (with games)
- Game-first world (`isMICRO`/`THEMES.micro`), lantern-lit night market skin, built from `MICRO_CHAPTERS` until the subject (code `MICRO`, or any title containing "Microeconomics") is added in the Sheet.
- Games tab holds two single-player games, both ungraded by default (play as many times as you like) but both now able to post a result to the teacher panel — see "Game scores" below:
  - **Saltmarket: island economy** (`games/saltmarket/`) — three levels (diminishing marginal utility, opportunity cost, the demand curve).
  - **Kalba Café Quest: model vs. mess** (`games/cafequest/`) — campus/café sim that ends with an "Academic assessment" (positive vs normative classification review) and a score out of 100. Also still has its own self-contained, local-only "Lecturer desk" (Export team report / Import student JSON reports), for anyone who plays signed out.

## Game scores (Saltmarket, Kalba Café Quest, any future game)
- A game never requires its own sign-in. Instead, `quiz.html` → `openGame()` appends the already-signed-in student's `studentId` and `codename` (and the subject code) onto the game's URL (`sid`/`cn`/`subj`) whenever the student opened it from the course site while signed in — same iframe `src`, "Open full screen ↗" link and "▶ Play the game" link all carry it.
- A game reads those three params on load (`IDENT` in its script) and, when present, posts its result straight to the Apps Script backend itself (`action: 'submitGame'`) the moment a round/game finishes — Saltmarket in `showEnd()`, Café Quest at the end of the quiz phase in `handle()`. This never blocks or slows the game down if it fails (no sign-in, offline, Google briefly down, or the game opened on its own with no `sid` at all) — it's purely additional, best-effort reporting on top of the game's existing local-only behaviour, which is completely unchanged.
- Results land in their own `GameAttempts` Sheet tab (one row per finished round/game: `studentId`, `codename`, `subject`, `game`, `label`, `score`, `outOf`, and an `extra` JSON blob with game-specific detail such as Saltmarket's level/benchmark or Café Quest's profit and per-section marks) — completely separate from the quiz system's `Attempts`/`Answers` tabs, so nothing about the quizzes themselves changes.
- Teacher panel → **Game scores** tab lists every row (student name + ID, codename, game, score, detail), with a CSV export and a Void button, exactly like Students & attempts.
- This needs the updated `apps-script/Code.gs` to be pasted into the Apps Script editor and redeployed (Deploy → Manage deployments → Edit → New version) — GitHub does not auto-deploy Apps Script. The `GameAttempts` tab itself is created automatically on the first score it receives; no need to re-run `setup()`.
- To wire a new game into this the same way: load `../../config.json` for `scriptUrl`, read `sid`/`cn`/`subj` from `location.search`, and POST `{action:'submitGame', studentId, subject, game, label, score, outOf, extra}` as `text/plain` JSON (avoids a CORS preflight) once the game ends.

## One-time setup
1. Create a Google Sheet → Extensions → Apps Script → paste `apps-script/Code.gs` → Run `setup()` once (authorise) → note the TEACHER_KEY in the log.
2. Deploy → New deployment → Web app → Execute as **Me**, Who has access **Anyone** → copy the `/exec` URL into `config.json`.
3. In teacher.html enter the teacher key; add subjects; seed the question banks (JSON); add videos.
4. (Optional) Repo → Settings → Secrets: `ANTHROPIC_API_KEY`, `APPS_SCRIPT_URL`, `TEACHER_KEY` to enable automatic generation on deck upload.

Students' names and IDs live only in the Sheet; the public site shows codenames.

## Student site themes (one world per subject)

| Subject | World | Inspiration |
|---|---|---|
| MGMT160 | **Night Drive** — neon road, car at your last checkpoint | bruno-simon.com |
| MGMT363 | **Idea Island** — low-poly island, drag-to-rotate ring of chapters | joshuasworld.netlify.app |
| MGMT464 | **The Leadership Gallery** — torch-lit, gold-framed chapter plates | adrianleon.art |

Mapping lives in `quiz.html` → `SUBJECT_THEME`. Any new subject code without a mapping cycles through the three themes.

### Game-style quiz
One question at a time, instant feedback (server sends a salted SHA-256 of the correct option, never the answer in clear text), streaks, XP with speed bonus, confetti, keyboard 1–4 / Enter, rank title at the end. The official score is still graded and recorded server-side on submit.

## Question banks and re-syncing the Sheet
- The canonical banks live in `banks/<SUBJECT>/` — `seed_chNN.json` is the merged, ready-to-seed file for each chapter (MGMT160 ×10, MGMT363 ×9, MGMT464 ×10; 1,859 questions).
- Option lengths are balanced: the correct answer is the longest option in only ~30% of questions and the shortest in ~12–33%, so length is not a tell. Options are shuffled per student by the Apps Script.
- To push corrected banks into the Sheet: open `teacher.html`, enter the teacher key, and press **Sync all banks now**. It replaces each chapter's questions (attempts and answers are untouched). If Google interrupts it, press the button again — finished chapters are safe.
