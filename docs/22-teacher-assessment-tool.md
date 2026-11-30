# Teacher assessment tool ("Paper and Scan")

*Last updated: 30 Nov 2026 · Not final · Recorded idea, not yet scheduled*

The first piece of a free platform that helps teachers with their daily work. Version one does two jobs well: **make an MCQ test** from a question bank, and **mark it**, either online or by scanning printed answer sheets with a phone. Later tools (see section 9) plug into the same classes, students and question bank.

Free and open, sign in with Google. Same design rules as [06-technology.md](06-technology.md): mobile first, low bandwidth, Urdu and English, syllabus aware.

## 1. The problem

- Making a fair MCQ paper takes a teacher hours: picking questions, balancing difficulty, typing, formatting, printing.
- Marking 50+ bubble sheets by hand is slow and error-prone. Board-style OMR machines are out of reach for ordinary schools.
- Students copy from each other when everyone has the same paper in the same order.

## 2. Who uses it

| User | What they do |
| --- | --- |
| Teacher | Sets up classes, builds tests, prints or shares them, scans answer sheets, sees results |
| Student | Takes online tests on a phone with a per-student link and password; never needs an account |
| Contributor / teacher reviewer | Adds and reviews questions in the shared bank |
| Admin | Manages subjects, boards, syllabus tree, abuse reports |

## 3. Flows

### 3.1 Classes and students

- A teacher creates a class (e.g. "9th B, Physics, 2026-27").
- Adds students by hand or imports an Excel/CSV file: **roll number** and **name** (optional: father's name, phone for results).
- Import shows a preview with errors (duplicate roll numbers, empty names) before saving.

### 3.2 Question bank

- Each MCQ: question, 4 options (A–D), correct option, explanation (optional), **subject, class, board, chapter, topic, difficulty** (easy, medium, hard), language, source.
- Maths and science need formulas: questions are stored as Markdown with **LaTeX** (rendered with KaTeX on screen and in print) and may include an image.
- Urdu-medium papers need right-to-left text and a Nastaliq font in print.
- Two layers: the teacher's **private bank**, and a **shared public bank** that contributors fill and reviewers approve. A teacher can copy any public question into a test.

### 3.3 Build a test

1. Pick class, subject, chapters (e.g. 9th Physics, chapters 1–3).
2. Pick the number of questions (e.g. 100) and a difficulty mix (e.g. 30% easy, 40% medium, 30% hard).
3. The tool picks questions at random within those rules. The teacher can swap any question, lock some, or add their own.
4. Set marks per question, negative marking (on/off), time limit (online only).
5. Choose **variants** (anti-cheating):
   - 1 variant: everyone gets the same paper.
   - K variants (e.g. 3 or 5): students are spread across them.
   - One per student: every paper is different.
   - Each variant shuffles **question order** and, optionally, **option order**. The tool keeps an answer key per variant.
6. Choose the delivery: **print**, **online**, or both.

### 3.4 Print delivery

- One click prints, per student or per variant: the **question paper** and an **answer sheet**.
- Answer sheet layout (like a board exam sheet: numbered bubbles A–D in columns):
  - Four **corner markers** (solid squares) so the scanner can find and straighten the sheet.
  - A **QR code** holding: test id, variant number, and (for per-student sheets) the roll number. Signed, so a sheet from another test is rejected.
  - A **roll-number grid**: one column of bubbles 0–9 per digit, for sheets that are not pre-printed per student.
  - Name line (for humans only; never read by the scanner).
  - Answer area: numbered rows with bubbles A–D, sized to the test length (up to 100 or more per page).
- PDF output, A4, printable on an ordinary office printer, photocopy safe.

### 3.5 Online delivery

- The test gets a URL. Each student gets a short password (or a personal link), printable as slips or sent by WhatsApp.
- The student opens it on any phone, sees their own variant, answers, submits. Works on weak connections: the paper loads once, answers save locally and sync.
- Time limit, one attempt, auto-submit at the end. Results are instant for the teacher; shown to students when the teacher releases them.

### 3.6 Scan mode (the core idea)

The teacher logs in on a phone, fixes it on a stand above the desk, and feeds sheets one after another, like a barcode scanner at a grocery checkout.

1. The camera runs a live preview. Every frame the phone looks for the four corner markers.
2. When all four are found, the sheet is **sharp and still for about 1 second** (not 5–6: a still, sharp sheet is enough), it captures the frame.
3. On the phone: straighten the sheet (perspective correction), read the QR (test, variant, roll), read the roll-number grid if there is no roll in the QR, read every bubble (fill ratio per bubble).
4. Grade against that variant's answer key. **Beep + vibrate** and show "Roll 23 · 41/50" big on screen. A different sound for problems.
5. The teacher swaps the sheet. The next one starts immediately.
6. Edge cases are flagged, never guessed:
   - Two bubbles filled, or none, or a faint mark: marked "check" with the cropped row image for the teacher.
   - A roll number already scanned: asks to replace or skip.
   - QR missing or from another test: rejected with a different sound.
7. Results sync to the server when online. The scan itself works **offline**; only the small result (roll, variant, answers, score) is uploaded, not the photo (optional: keep the photo for disputes).

**All image processing runs on the phone, not the server.** This keeps our hosting cost near zero, works with bad internet, and keeps student sheets off our servers.

### 3.7 Results

- Per class: score list, export to Excel/PDF, print result slips.
- Per question: how many got it right, which wrong option was most chosen. This also feeds back a measured difficulty into the bank.
- Optional later: send each parent their child's score on WhatsApp.

## 4. How scan mode is built

| Step | Working choice | Alternatives |
| --- | --- | --- |
| Camera | Browser `getUserMedia` in the PWA, rear camera, highest resolution the phone gives | Native app (only if the web camera proves too weak on cheap Androids) |
| Find and straighten the sheet | **OpenCV.js** (WASM) in a Web Worker: threshold, find the 4 corner squares, warp to a fixed size | Pyodide + OpenCV (as Bubble Sheet Auto-Mark does; much heavier); small hand-written JS (fragile) |
| Read the QR | `BarcodeDetector` where the browser has it (Chrome on Android), a JS/WASM decoder elsewhere (iOS Safari has no `BarcodeDetector`) | Only the JS decoder everywhere |
| Read bubbles | We print the sheet, so we know every bubble's exact position: measure the dark-pixel ratio in each one. No OCR, no AI | ML model (not needed for our own sheets) |
| Sharp and still | Compare consecutive frames plus a blur score; capture after ~1 s stable | Manual shutter button as fallback |
| Feedback | Web Audio beep + `navigator.vibrate`, big result on screen | — |

- OpenCV.js is about 8 MB: download once, cache it with the service worker, so it is offline from then on.
- **No handwriting OCR.** The roll number is either in the QR (pre-printed per student) or bubbled in a digit grid. Handwritten digits are unreliable and are not read.

## 5. Platform

- SvelteKit, installable PWA, offline-first, strict TypeScript.
- API first: every action (classes, bank, tests, results) is an HTTP API the web app uses; a CLI or MCP for admins and contributors can follow.
- Sign in with Google for teachers. Students never need an account.
- Student data is about minors: store only roll number and name (phone optional), never sell or share, teacher can delete a class and all its data.

## 6. Similar tools

| Tool | What it does | Why not just use it |
| --- | --- | --- |
| ZipGrade, GradeCam, Akindi (commercial) | Phone/web scanning of bubble sheets | Paid, not syllabus aware, no Urdu, no question bank for Pakistani boards (not re-checked in 2026) |
| [OMRChecker](https://github.com/Udayraj123/OMRChecker) (GPLv3, Python + OpenCV) | Reads OMR sheets from photos | Developer tool, runs on a computer; good reference for the image pipeline |
| [Bubble Sheet Auto-Mark](https://wdconinc.github.io/bubble-sheet-auto-mark/docs/) | Browser, on-device scanning via Pyodide + OpenCV | Closest to our scan mode; heavy runtime; reference for the approach |
| [OpenMCR](https://github.com/iansan5653/open-mcr) | Desktop OMR | Desktop only |
| Google Forms quiz mode | Online MCQ test, auto-graded | No variants per student, no print + scan, no shared bank |
| [QuizNama](https://hundred.org/en/innovations/quiznama) (Punjab, classes 3–8) | Question bank, printable papers, offline (self-reported) | Narrow grades |

Licence note: GPL/AGPL code can be read for ideas; copying it into our code ties our licence choice.

## 7. Roadmap and task list

### Phase 0 · Validate (1–2 weeks)

- [ ] Print a hand-made answer sheet (corner markers, QR, roll grid, 50 rows) and test scanning with OpenCV.js on 2–3 cheap Android phones and one iPhone.
- [ ] Measure: read accuracy on 100 sheets, time per sheet, lighting tolerance, pencil vs pen.
- [ ] Talk to 5 teachers (start with physics, classes 9–10): how they make and mark tests today.
- [ ] Decide the name, code home, answer-sheet types, photo retention and first question sources.

### Phase 1 · MVP: bank + print + scan

- [ ] Repo, `dev`/`staging`/`prod` branches, Docker dev setup, deployment.
- [ ] Google sign-in, teacher profile.
- [ ] Classes: create, add students, Excel/CSV import with preview.
- [ ] Question bank: private questions with LaTeX, images, tags (subject, class, board, chapter, difficulty).
- [ ] Seed the bank: 9th–10th physics, chapters 1–3, a few hundred reviewed MCQs.
- [ ] Test builder: chapters, count, difficulty mix, swap/lock questions.
- [ ] Variants: 1, K, or per student; shuffle questions and options; answer key per variant.
- [ ] Print: question paper and answer sheet PDFs (corner markers, signed QR, roll grid).
- [ ] Scan mode: camera, auto-capture, OMR, beep, flagged rows, offline queue, sync.
- [ ] Results: class list, per-question stats, Excel/PDF export.

### Phase 2 · Online tests

- [ ] Test link + per-student passwords or links; password slips.
- [ ] Student test page: own variant, timer, offline answers, auto-submit.
- [ ] Release results to students.

### Phase 3 · Shared bank and AI help

- [ ] Public shared bank with contributor submissions and reviewer approval.
- [ ] AI drafts MCQs from a chapter; a teacher reviews before use (rule: a human checks it).
- [ ] Measured difficulty from results updates the bank's difficulty tags.
- [ ] Urdu-medium papers (RTL, Nastaliq print).

## 8. Risks

- Cheap phone cameras and bad classroom light may hurt accuracy: phase 0 exists to test this first.
- Printing: photocopied sheets can skew or blur; corner markers and thick bubbles help.
- Question quality: a wrong answer key marks a whole class wrong. Every shared question needs review.
- Copyright: questions copied from textbooks or guides cannot go into the public bank.

## 9. The wider teacher toolkit (later)

Tools that reuse the same classes, students and question bank:

| Tool | What it does |
| --- | --- |
| Gradebook and result cards | All tests per student per term; printable report cards |
| Attendance | Tap-to-mark per class, monthly sheet |
| Parent messages | Scores and notices to parents on WhatsApp |
| Worksheet and homework generator | Board-aligned practice at 3 levels with answer key (see 06-technology) |
| Short-answer papers | Board-style papers with short and long questions, printed with a marking scheme |
| Lecture prep brief | Topic + grade in, one-page teaching brief out (see 06-technology) |
| Past-paper bank | Board past papers tagged by chapter, usable in tests |
| Student practice | Students revise the bank on their own, with short drills |
