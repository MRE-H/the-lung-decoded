# The Lung Decoded — Companion Site (GitHub Pages pilot)

A static companion site for The Lung Decoded YouTube channel (@Dr.MagedElhaddad). Each page pairs one episode's YouTube embed with a short bedside summary and its key numbers, written as plain text so search engines can index the teaching, not just the video. No build step, no JavaScript frameworks, no external assets besides the YouTube embeds. Styling is one shared file, `style.css` (brand navy #0B1F3A, cyan and coral accents, mobile-friendly).

Channel slogan: "Don't Just Memorize Medicine. Decode It."

## How to publish on GitHub Pages

1. Create a new GitHub repository (for example `the-lung-decoded-site`). A public repo is fine; the site is public teaching material. If you want the site at `https://<username>.github.io/`, name the repo `<username>.github.io`; any other repo name serves it at `https://<username>.github.io/<repo-name>/`.
2. Copy the contents of this folder into the repo root: `index.html`, the 61 episode pages, `style.css`, and the `images/` folder. Keep the folder structure exactly as it is (pages reference `images/...` and `style.css` by relative path).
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

| tamponade-pocus-shock.html | Tamponade — POCUS for Shock Ep 7 | nLxq3jA9DgY |
| lvot-vti-measuring-stroke-volume.html | LVOT VTI: Measuring Stroke Volume | zqLImlFSdz4 |
| lung-ultrasound-knobology.html | Lung Ultrasound Knobology: Depth, Gain, TGC, Focus & Frequency | OGeXyAj9on8 |
| pleural-effusion-on-ultrasound.html | Pleural Effusion on Ultrasound: PLAPS, Curtain Sign & the Jellyfish | 3vjzf30yLSg |
| mechanical-ventilation-from-zero.html | Mechanical Ventilation Explained From Zero | HIfRVTBUYko |
| refractory-hypoxemia-ards-rescue-ladder.html | Refractory Hypoxemia in ARDS: PEEP, Proning, and the Rescue Ladder | Ysn-GEywEN8 |
| patient-ventilator-asynchrony-waveforms.html | Patient-Ventilator Asynchrony: How to Read the Waveforms | ZX1RFohQtTs |
| sedation-analgesia-paralysis-icu.html | Sedation, Analgesia and Paralysis in the ICU | YuNr16pbbwU |
| how-to-read-a-chest-ct-part-1.html | How to Read a Chest CT, Part 1: First Pass and Nodule Distribution | gDQnRJJvrJ4 |
| chest-ct-ggo-mosaic-air-trapping.html | Ground-Glass Opacity, Mosaic Attenuation, Air Trapping & Emphysema on Chest CT | D_cbkQjotWA |
| perfusion-defect-vs-mosaic-attenuation.html | Perfusion Defect vs Mosaic Attenuation | s_UJwJjAZB8 |
| bronchial-tree-and-lung-segments.html | Bronchial Tree and Lung Segments | qFa69Cbqru8 |
| hepatopulmonary-syndrome.html | Hepatopulmonary Syndrome: Why Oxygen Drops When You Sit Up | dnXRZzcj33Y |
| plastic-bronchitis.html | Plastic Bronchitis: The Child Who Coughed Up a Tree | nx7Zc4SFyxg |
| pulmonary-embolism-on-ct.html | Pulmonary Embolism on CT: Saddle, Webs, Acute vs Chronic | QSMMqUPpz8s |
| right-middle-lobe-syndrome-egpa.html | Right Middle Lobe Syndrome in an EGPA Patient | b3N6CwW5P34 |
| bronchiectasis-on-ct-traction-or-real.html | Bronchiectasis on CT: Traction or Real? How to Tell. | PTNwkeETA5g |
| ntm-lung-disease-on-ct.html | NTM Lung Disease on CT: Nodular or Cavitary? | 6H3lLBwcnxg |
| empyema-or-lung-abscess-on-ct.html | Empyema or Lung Abscess? Find the Pleural Space on CT | K1idQGhRijs |
| secondary-pulmonary-lobule.html | The Secondary Pulmonary Lobule: The Foundation of ILD Interpretation | sFFGgSDSGRI |
| mosaic-attenuation-not-always-hp.html | Mosaic Attenuation Is Not Always HP: Reading ILD on CT | YhOkdEKFLPw |
| lymphocytic-interstitial-pneumonia.html | Lymphocytic Interstitial Pneumonia (LIP): Thin-Walled Cysts, Sjogren Syndrome and What To Do | 0aGzG_FzZRc |
| pulmonary-alveolar-proteinosis.html | Pulmonary Alveolar Proteinosis (PAP): Crazy-Paving CT, Anti-GM-CSF Antibody, Whole Lung Lavage | 04hAomJhI48 |
| nerandomilast-jascayd-who-qualifies.html | Nerandomilast (Jascayd): Who Qualifies | WCQFUd3IPms |
| septic-shock-early-goal-directed-therapy.html | Septic Shock: Did Early Goal-Directed Therapy Actually Help? — ProCESS, ARISE, ProMISe | ZX0O5WpDWwg |
| low-tidal-volume-arma.html | Low Tidal Volume Ventilation in ARDS: The Trial That Set the Standard — ARMA (ARDSNet) | vCnUlXNhxwA |
| sepsis-fluids-which-how-much.html | Sepsis in the ICU: Which Fluid, How Much, and When to Stop | x28U_Jao3Hk |
| hydrocortisone-in-septic-shock.html | Hydrocortisone in Septic Shock: Who, When, and When to Stop? | xc3E8vVE6EE |
| ultrasound-guided-central-line-right-ij.html | Ultrasound-Guided Central Line: Right Internal Jugular | aK2HRScO2K8 |
| spirometry-fev1-fvc-068.html | Spirometry Explained: Is an FEV1/FVC Ratio of 0.68 Abnormal? | faSOzHEdKXs |
| flow-volume-loops-explained.html | Flow-Volume Loops Explained: Normal, Scooped, Flat (and the Arrow Trick) | sJXGw-9oIUE |
| bronchodilator-response-explained.html | Bronchodilator Response Explained: 10% of Predicted vs 12% and 200 mL | k5gHbMIp1ns |
| lung-volumes-body-box.html | Lung Volumes Explained: TLC, RV, Body Box, Helium and Nitrogen Washout | 8Q-x7ZhhJ4A |
| pft-interpretation-stepwise-read.html | PFT Interpretation: The Complete Stepwise Read | 9oQr5IZghaU |
| pleural-fluid-analysis-lights-criteria.html | Pleural Fluid Analysis: How to Interpret Light's Criteria, pH, and Cell Counts | FaU1mcKXaoQ |
| empyema-drain-tpa-dnase-or-surgery.html | Empyema: Chest Drain, tPA + DNase, or Surgery? | Ag_XCHDIBIU |
| abg-mixed-acid-base-normal-ph.html | ABG Interpretation: Mixed Acid-Base Disorders With a Normal pH | snZFGutWAD8 |
| vbg-vs-abg-when-to-stick-the-artery.html | VBG vs ABG, SpO2 to SvO2: when to stick the artery | DuSE0spOewM |
| lung-rads-v2026-made-simple.html | Lung-RADS v2026 Made Simple: Pulmonary Nodule Categories and Follow-Up | tegc3-_1Obw |
| bronchoalveolar-lavage-trap-vs-syringe.html | Bronchoalveolar Lavage (BAL): Trap vs Syringe, From Wedge to Specimen | 4BKwRsh61TQ |
| transbronchial-biopsy-cryobiopsy-era.html | Transbronchial Biopsy in the Cryobiopsy Era | rlKQxyup3Sw |
| ebus-tbna-station-map-part-1.html | EBUS-TBNA Station Map, Part 1: The System, the Technique, and the Right Side (2R, 4R, 7, 10R, 11R) | fUP9h3PFBR0 |
| ebus-tbna-station-map-part-2.html | EBUS-TBNA Station Map, Part 2: The Left Side, the Honest Map, and Modern Staging (2L, 4L, 10L, 11L) | PHFqxrHEF30 |
| pet-scan-lung-cancer-staging.html | PET Scan in Lung Cancer Staging: What Every Pulmonologist Must Know | Tib1-IUYzWI |
| bipap-copd-why-push-air.html | BiPAP in COPD: Why Push Air Into a Full Chest? (EPAP, IPAP, Auto-PEEP) | dlVTFnNutxk |
| bipap-settings-in-copd.html | BiPAP Settings in COPD: CO2 Still High, Which Dial? (IPAP, EPAP, Oxygen) | gt_YIgdPxrE |
| bipap-troubleshooting-in-copd.html | BiPAP Troubleshooting in COPD: CO2 Still High? Leak, Asynchrony, When to Intubate | D4zZk4SoC1Q |
| bipap-hospital-to-home.html | BiPAP for COPD Exacerbations: Hospital Care to Home Follow-up | Ws6bq0zkpjk |
| bronchiectasis-treatment-macrolide-brensocatib.html | Bronchiectasis Treatment: Macrolide, Inhaled Antibiotic, or Brensocatib? | syb3eq3K7wE |

## Accuracy note

Every number on these pages comes from the episode's own published description, script, or production package in the channel workspace. Pages without a cover image: the POCUS Ep 1 cover could not be confirmed from the workspace records (several candidate covers exist), no cover file was found for MV Ep 12, and no confirmed shipped cover was found for the LIP, Secondary Pulmonary Lobule, Mosaic Attenuation (ILD Ep 3), ARDS Rescue Ladder, MV From Zero, EGDT, ARMA, PAP, Sepsis Fluids and EBUS Station Map Part 1 and Part 2 episodes (the EBUS folders hold several candidate cover versions), so those pages ship without an image rather than with a guessed one. The LVOT VTI and Tamponade pages use the POCUS for Shock series' treatment-C2 covers, the design Maged chose for the whole series in the covers note of 10 Dec 2026. Three pages are written thin, from the episode title and series context only, because no description, script or package text for them could be found in the workspace: Low Tidal Volume Ventilation in ARDS (ARMA), Pulmonary Alveolar Proteinosis (PAP), and Sepsis in the ICU: Which Fluid, How Much, and When to Stop. Their summaries carry no episode-specific numbers.
