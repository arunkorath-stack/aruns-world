# Arun's World — Dr. Arun Korath

Live: https://arunkorath-stack.github.io/aruns-world/ — personal sail-through portfolio; the "Gamified Learning" island opens the Chapter Quiz Hub (`hub.html` → `quiz.html`, teacher panel `teacher.html`).

Open-practice chapter quizzes for Dr Arun Korath's courses (MGMT160, MGMT363, MGMT464).

- `index.html` — "Arun's World": Dr Korath's personal sail-through 3D portfolio (9 island stops); the Gamified Learning stop opens `hub.html`
- `hub.html` — quiz-hub intro (3D particle face, rock intro) with Student / Teacher doors
- `quiz.html` — student site (subject → chapter → Quiz 1 Ideas / Quiz 2 Applied → score + review; anonymised dashboard)
- `teacher.html` — teacher panel (subjects, chapters, question banks, videos, students & attempts, CSV export); needs the teacher key
- `apps-script/Code.gs` — the Google Apps Script backend (Google Sheet tabs: Subjects, Chapters, Questions, Videos, Students, Attempts)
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
- Games tab holds two single-player games, neither of which is graded or server-recorded — both are separate from the Students & attempts tab:
  - **Saltmarket: island economy** (`games/saltmarket/`) — three levels (diminishing marginal utility, opportunity cost, the demand curve). Scores stay on the student's own device.
  - **Kalba Café Quest: model vs. mess** (`games/cafequest/`) — campus/café sim that ends with an "Academic assessment" (positive vs normative classification review). Has its own self-contained, local-only class record: students use its **Export team report** button to download a JSON file of their team name, score and profit; the teacher opens the game's own **Import student JSON reports** screen (inside the same page, not `teacher.html`) and loads those files to build one combined leaderboard. There is no student-ID field and nothing here reaches the Google Sheet or `teacher.html`'s Students & attempts tab.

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
