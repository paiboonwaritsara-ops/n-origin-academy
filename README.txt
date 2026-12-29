N-ORIGIN ACADEMY v0.0.1 | ACD-01 Genesis
Standalone prototype, no external dependencies, no API fees.

Android: extract ZIP, open index.html in a browser that supports local HTML and JavaScript. Some file managers only preview HTML; if controls don't work, use a PC browser or host the folder on an HTTPS static site (e.g. GitHub Pages). No hosted URL is included. Local storage depends on browser/origin and may be cleared by browser settings. No APK yet.
PC: open index.html with Chrome/Edge. No installation required. WebGL 2 is necessary for Graphics Lab.

Acceptance checklist:
1. Open all four tabs and return to home.
2. Open each lesson, mark complete; repeat does not grant duplicate EXP.
3. Quiz all five questions; check feedback and best score.
4. Lab: set 300 objects, run Individual for 5 sec; expect 300 calls/frame, 300 triangles.
5. Same count, run Instanced; expect 1 call/frame, 300 triangles. Compare measured FPS; do not require improvement.
6. Stop mid-run / switch apps; incomplete run must not save.
7. Refresh same browser and check saved progress (if local storage available).
8. Complete all lessons, score >=4/5, both Lab runs at same object count; Genesis complete.
9. Reset only after confirming, verify cleared progress.

Design: standalone Thai-first mobile web prototype. Actual WebGL2 calls and requestAnimationFrame timing, not GPU timing or engine benchmark. No engine source changes. No Android device verification included.
Suggested commit: feat(academy): add ACD-01 Genesis lessons quiz and WebGL draw-call lab
