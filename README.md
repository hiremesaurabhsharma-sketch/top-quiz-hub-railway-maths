# Top Quiz Hub — Railway Maths — Extracted Content

Source: Top_Quiz_Hub_Railway_Maths_Hindi_Complete.html (59.6 MB, from Google Drive folder 1n4fkcSwh2NkOaY9DGu3AssfPnJ2TZEoe)
Extracted: 2026-11-27

## What is here
- `questions.json` — all 5,697 questions with chapter, set, exam tag, correct answer (A/B/C/D), question-image and solution-image filenames.
- `images/` — 11,390 WebP images:
  - 5,697 question images (question + 4 options rendered as image, Hindi)
  - 5,693 solution images (4 questions have no solution image)
- `logo.jpg` — Top Quiz Hub logo
- `photo1.png`, `photo2.png` — creator photos used in the app

## Structure
- 25 chapters (HCF & LCM, Simplification, Ratio & Proportion, Percentage, Profit & Loss, Discount, SI, CI, Partnership, Mixture & Alligation, Average, Ages, Work & Time, Pipes & Cistern, Time Speed & Distance, Boat & Stream, Algebra, Geometry, Mensuration, Coordinate Geometry, Trigonometry, Heights & Distances, Mean/Median/Mode, Probability, Data Interpretation)
- 232 sets of ~25 questions each
- Each question carries its exam tag, e.g. "NTPC CBT - II (GL) 13/10/2025 (Afternoon)"

## Important limitation
- Question text and options are NOT stored as text in the file — they exist only inside the images. `questions.json` therefore has empty question_text/options. To get text, the images need OCR (Hindi + maths).

## Website data (hosted, public)
- GitHub repo: https://github.com/hiremesaurabhsharma-sketch/top-quiz-hub-railway-maths
- CDN base: https://cdn.jsdelivr.net/gh/hiremesaurabhsharma-sketch/top-quiz-hub-railway-maths@main/
- Questions data: https://cdn.jsdelivr.net/gh/hiremesaurabhsharma-sketch/top-quiz-hub-railway-maths@main/questions.json (2.5 MB, array of 5,697 objects)
- Question/solution images: CDN base + `images/` + filename, e.g. `images/img_00001.webp`
- Logo: CDN base + `logo.jpg`
- Each question object: `{no, chapter_no, chapter, set, set_label, set_range, exam_tag, answer ("A"/"B"/"C"/"D"), question_image ("img_XXXXX.webp"), solution_image ("img_XXXXX.webp" or null), question_text ("", always empty), options ([], always empty)}`
- The question image itself contains the question text + the 4 options (a/b/c/d) rendered in Hindi. The app must show the question image, show 4 answer buttons A/B/C/D, check against `answer`, and show the solution image on demand.
- Intended quiz flow (same as the original app): home shows the 25 chapters with question counts → chapter shows its sets (25 questions each) → start a set as a 25-question test → result/score at the end with solutions.

