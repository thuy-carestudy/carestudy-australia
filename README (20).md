# CareStudy Australia – aged-care-learning

This GitHub-ready starter project reorganises the uploaded CareStudy prototype. The existing five-module introductory course, 15-question quiz, Mrs Thompson scenario and browser-based progress/certificate features remain available from `index.html`.

## Folder guide

- `index.html` – working introductory course.
- `assets/css/` and `assets/js/` – extracted styling and JavaScript.
- `free-course/` – free-course landing page and lesson/quiz/simulation placeholders linking to the working prototype.
- `premium/cert-iii-individual-support/` – proposed unit-by-unit study content structure.
- `student/` – dashboard and student-area page scaffolds.
- `membership/` – membership page scaffolds.

## Publish on GitHub Pages

1. Create a GitHub repository named `aged-care-learning`.
2. Upload the contents of this folder (not the outer ZIP folder) to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published URL and test the free course on desktop and mobile.

## Important limitations before taking payments

- Login, registration and payment pages are placeholders; Memberstack is not connected.
- Do not store passwords or payment details in front-end JavaScript.
- The existing free-course progress uses `localStorage`, so it is saved only in the current browser/device and is not a secure student record.
- Hiding premium links in HTML/JavaScript does not protect paid content. Before selling subscriptions, serve premium materials through a properly protected membership-aware platform or backend and test access controls.
- The project does not include the image files or app icons referenced as future assets; add licensed/original assets to `assets/images/` and `assets/icons/`.
- The nine core-unit folder names are a proposed structure. Verify the current CHC33021 packaging rules, unit titles and requirements against the official training package and your RTO's delivery plan before publishing. This website is study support and does not itself deliver an AQF qualification or nationally recognised training.

## Local testing

You can open `index.html` directly for basic testing. For service-worker/PWA testing, use a local web server or GitHub Pages (service workers require HTTPS or localhost).
