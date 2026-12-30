# The Lung Decoded — Companion Site (GitHub Pages pilot)

A static companion site for The Lung Decoded YouTube channel (@Dr.MagedElhaddad). Each page pairs one episode's YouTube embed with a short bedside summary and its key numbers, written as plain text so search engines can index the teaching, not just the video. No build step, no JavaScript frameworks, no external assets besides the YouTube embeds. Styling is one shared file, `style.css` (brand navy #0B1F3A, cyan and coral accents, mobile-friendly).

Channel slogan: "Don't Just Memorize Medicine. Decode It."

## How to publish on GitHub Pages

1. Create a new GitHub repository (for example `the-lung-decoded-site`). A public repo is fine; the site is public teaching material. If you want the site at `https://<username>.github.io/`, name the repo `<username>.github.io`; any other repo name serves it at `https://<username>.github.io/<repo-name>/`.
2. Copy the contents of this folder into the repo root: `index.html`, the 12 episode pages, `style.css`, and the `images/` folder. Keep the folder structure exactly as it is (pages reference `images/...` and `style.css` by relative path).
3. Commit and push to the `main` branch.
4. In the repo on GitHub: Settings → Pages → under "Build and deployment", set Source to "Deploy from a branch", Branch to `main` and folder to `/ (root)`. Save.
5. GitHub publishes within a few minutes and shows the live URL on the same Pages settings screen. Open it and click through two or three episode pages to confirm the videos embed and the covers load.

Nothing in this folder publishes itself; the files stay in the workspace until someone does the steps above.

## Pages

| Page | Episode | YouTube |
|---|---|---|
| index.html | Site home: channel intro and the full episode list | Channel: youtube.com/@Dr.MagedElhaddad |
| pocus-in-shock-five-windows.html | POCUS in Shock: The Five Windows Exam, Ep 1 | Z8hDWFlVn00 |
| pulmonary-embolism-2026-guideline.html | Pulmonary Embolism: The 2026 A–E Guideline and When to Lyse, Ep 3 | qbpp7N7GAxw |
| chest-ct-tree-in-bud.html | How to Read a Chest CT, Part 3: When Tree-in-Bud Isn't in the Airway | qjt4rb4A4pg |
| rv-failure-diagnosis-echo.html | Right Ventricular Failure: Diagnosis with Echo, TAPSE and McConnell Sign, Ep 1 | 3ugF_wXj9P4 |
| dlco-clear-ct-low.html | Lung Diffusion Capacity (DLCO): Clear CT, So Why Is It Low? (PFT 05) | OH_MovOcITs |
| resistance-vs-compliance-peak-plateau.html | Resistance vs Compliance: Peak 42, Plateau 27 (MV Ep 12) | sd759ccmZBo |
| gastric-ultrasound-safe-to-intubate.html | Gastric Ultrasound: Is This Stomach Safe to Intubate? | mWVjXKnoock |
| shock-decision-making.html | Shock Decision-Making: One Patient, Every Call in Order | mJetfWOzEi8 |
| ebus-tbna-diagnosis-sarcoidosis-lymphoma-tb.html | EBUS-TBNA for Diagnosis: Sarcoidosis, Lymphoma and TB | jgjbcDr62zg |
| transbronchial-cryobiopsy.html | Transbronchial Cryobiopsy: Radial EBUS for a Lung Nodule and EBUS Cryobiopsy of a Lymph Node | VqFs4-e9P_M |
| hemodynamic-monitoring-static-dynamic.html | Hemodynamic Monitoring in the ICU: Static and Dynamic Methods | --J40mPRZyQ |
| vasopressors-and-inotropes.html | Vasopressors and Inotropes in the ICU: What to Start, Add and Wean | XHZGgN8cT3w |

## Accuracy note

Every number on these pages comes from the episode's own published description, script, or production package in the channel workspace. Two pages carry no cover image: the POCUS Ep 1 cover could not be confirmed from the workspace records (several candidate covers exist), and no cover file for MV Ep 12 was found, so both pages ship without an image rather than with a guessed one.
