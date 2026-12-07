# From Circuits to Solid Models: SolidWorks Portfolio

**Author:** Raymundo "R@y" Olguin
B.S. Electrical & Computer Engineering (Electrical Engineering focus) · Minors: Planetary Science, Mathematics, Computer Engineering, Italian
BE-221 Introduction to CAD · University of Arizona · Fall 2026
**Live site:** https://rayolguinm.github.io/SolidWorks/

## What this is
An interactive web portfolio of 12 homework sets and 2 projects: 84 SolidWorks part files, 12 assemblies and 24 ANSI drawings. It has a four-viewport 3D studio, engineering analysis typeset in LaTeX, a referenced validation audit, and a phone layout for iPhone.

Every model, mesh and drawing sheet was extracted directly from the original `.SLDPRT`, `.SLDASM` and `.SLDDRW` binaries. Nothing was redrawn by hand. The card thumbnails are isometric renders of those same extracted meshes (see below). One labelled exception: the four Toolbox parts in Project 2 (30T gear, 80T gear, thrust bearing, M8 screw) use the geometry stored inside the assembly file, because the Toolbox library files only store a generic preview.

## Page architecture
The page tells one story in two parts.

**Part I · The story**
| Block | Anchor | Content |
|---|---|---|
| Hero | `#overview` | Title, author byline, major and minors, headline counts |
| Prologue | `#story` | Why an electrical engineer learns CAD; one card for the EE major and each minor (Computer Engineering, Mathematics, Planetary Science, Italian); clickable semester timeline |
| Act I · From sketch to solid (*Dallo schizzo al solido*) | `#act1` | HW1 to HW4 |
| Act II · The language of drawings (*Il linguaggio del disegno*) | `#act2` | HW5, HW6 |
| Act III · Parts that move together (*Parti che si muovono insieme*) | `#act3` | HW7, HW8 |
| Act IV · Designing for production (*Progettare per la produzione*) | `#act4` | HW9, HW10, HW11, HW12 |
| Act V · From file to object (*Dal file all'oggetto*) | `#act5` | Project 1, Project 2 |
| Vocabulary · The technical language | `#vocab` | 133 terms for HW1 to HW12, Project 1 and Project 2 |

Each act opens with a short story paragraph and an "Electrical engineering lens" that ties the work back to EE. Each homework section lists its models (click to open in the 3D studio) and drawings (click to open in the zoomable sheet viewer).

**Part II · The evidence**
| Appendix | Anchor | Content |
|---|---|---|
| A · Technical skill map | `#skills` | Feature counts read from the files, capabilities list |
| B · 3D viewport studio | `#studio` | Third-angle 4-up viewports, section, explode, display modes, mass properties |
| C · Engineering analysis | `#analysis` | C.1 to C.13 (projections, SE(3) transforms, mass properties, tessellation, rack and pinion, four-bar, spring, threads, 3D printing, gear trains, tolerance stacks, equations and design tables, the four-gear box) |
| D · Drawing set | `#drawings` | All 24 sheets |
| E · Validation audit and references | `#refs` | Claim-by-claim audit and APA 7 reference list (peer-reviewed papers, reference books and standards; no Wikipedia) |

The sticky navigation highlights the act or appendix you are reading.

## What is new in this version
- **Clean card thumbnails (Dec 2026).** All 80 part and assembly thumbnails were re-rendered from the extracted meshes. The old SolidWorks-embedded previews carried sketch planes ("Plane1"), named reference axes and planes (AX_SHAFT, Axis1, CBORE_BOTTOM, GEAR FACE), dimension callouts, and inconsistent saved view orientations; five assembly cards showed a whole drawing sheet instead of the model. Every thumbnail now uses one standard: true isometric view along $(1,1,1)$ with $+Y$ up (the same view the 3D studio opens in), orthographic projection, the studio's own materials and lights, feature edges above $28^\circ$, and a fit to the visible geometry with clear space around it so the PART and ASSEMBLY badges never cover the model. Colours match the 3D studio exactly: brass for the vise jaw and jaw plate, the Project 2 assembly colours for the housing, cover, gasket and lubricating nipple, and the studio palette for assembly components. To restore the previous thumbnails, copy `_backup/previews_v1/*` back over the files of the same name.

### Earlier update (vocabulary)
- **Technical vocabulary (Part I · The vocabulary, `#vocab`).** 133 professional terms, each listed under the homework or project where it was first needed, with a short definition and, where it applies, a note on where the term appears in the files. The section has a search box and two orders: by assignment and A to Z. Every homework and project header now shows its term list with a link to the definitions. The terms are stored with each assignment in the page data (`vocab`), so adding a term means adding one line.

### Earlier update (HW12 and Project 2)
- **HW12 · Design Intent: Global Variables, Equations & Design Tables.** A three-hole plate and a three-boss block driven by one global variable (`box_height = 50`), with 12 and 19 equations read from the files, plus two parts driven by embedded Excel design tables (6 and 3 configurations). 4 parts, 9 configuration previews.
- **Project 2 · 4-Gear Box.** Two-stage spur-gear reducer (module 2, 30T and 80T, 20° pressure angle, 7.11 : 1 on 110 mm centers) in a gray cast iron housing with cover, gasket, three shafts, lubricating nipple, four thrust ball bearings and fourteen M8 socket head cap screws. 1 assembly with 29 placed components, 10 part files, 1 exploded BOM drawing.
- **3D studio.** Opens on the gear box. Its housing and cover are translucent, as in the SolidWorks file, and its explode slider separates the parts along the shaft axis in the order of the exploded drawing. Part masses use the densities stored in the part files.
- **Analysis C.12:** the equation-driven plate as a function of one variable, with an interactive solver (slider) and both design tables with closed-form volumes.
- **Analysis C.13:** gear geometry, train value, contact ratio, reflected inertia, thread engagement and masses for the gear box.
- **Validation:** 6 new closed-form volume checks (19 total, max error still 0.51%), 11 new audit rows, 3 new peer-reviewed references (Lin, Gossard & Light 1981; Simpson 2004; Camba, Contero & Company 2016).
- **Story:** HW12 joins Act IV and Project 2 joins Act V (nav label "V Projects"). Counts, share image and page text are updated everywhere.

### Earlier update (HW10 and HW11)
- **HW10 · Compound Gear Trains & Motion Study.** Two-stage (Project 10-11, 7.11 : 1) and three-stage (Project 10-15, 18.96 : 1) spur-gear reducers with Toolbox 16DP 14.5° gears, 24:64 gear mates and a rotary motor motion study. 2 assemblies, 5 unique parts, 2 exploded BOM drawings.
- **HW11 · Tolerancing & Worst-Case Stack-Up.** Step block (Figure P8-2), three-hole plate with chain vs baseline dimensioning (Figure P8-5), and Box Top / Box Bottom fit check (Project 8-12). 4 parts, 3 drawings.
- **Analysis C.10:** gear geometry, train value, contact ratio, a pinion interference note, and the inertia the motor sees (reflected inertia from the meshes).
- **Analysis C.11:** worst-case and root-sum-square tolerance stacks, with the EE resistor-divider analogy.
- **Validation:** 7 new closed-form volume checks (13 total, max error 0.51%), 7 new audit rows, 3 new peer-reviewed references (Greenwood & Chase 1987; Chase & Parkinson 1991; Pasch & Seering 1984).
- **Story architecture:** new hero, prologue, five acts with Italian titles, timeline, Part I / Part II structure, active-section navigation, Italian minor added everywhere.
- **Share image:** `og-image.png` regenerated with the new title and counts.

## Files
| Path | Purpose |
|---|---|
| `index.html` | The page. Open Graph / Twitter tags in `<head>` give LinkedIn its preview. |
| `og-image.png` | 1200 × 627 share image that LinkedIn shows with the link. |
| `README.md` | This file. |
| `assets/*.txt` | Compressed triangle meshes (base64 of zlib-deflated binary: header, float32 positions in meters, int8 normals, uint32 indices). |
| `assets/*_prev.png` | Card thumbnails: isometric renders (640 × 480, transparent background) of each extracted mesh. |
| `_backup/previews_v1/` | The previous thumbnails (SolidWorks-embedded previews), kept so the old look can be restored. Not linked from the page. |
| `assets/*_sheet.png` | Drawing sheets extracted at native resolution. |
| `assets/*_user.png`, `*.jpg` | Sketch screenshots and renders. |

New assets follow the same naming pattern: HW12 files start with `assets/HW12_Olguin_` (configuration previews end in `_cfgN_Name.png`) and Project 2 files start with `assets/P2_Olguin_`.

## Publish on GitHub Pages
1. In the `rayolguinm/SolidWorks` repository, upload `index.html`, `og-image.png`, `README.md` **and the whole `assets` folder** (Add file > Upload files, drag them in, commit). Existing asset files are unchanged; the new ones are added alongside them.
2. Settings > Pages: Branch `main`, folder `/ (root)`.
3. After the green check, open the site and hard-refresh.
4. LinkedIn caches previews. To show the new share image, paste the link into https://www.linkedin.com/post-inspector/ and click Inspect.

## Roll back to the previous version
This update only adds files to `assets` and replaces `index.html`, `README.md` and `og-image.png`; no existing asset changes. GitHub keeps every earlier commit: open the repository's commit history, pick the commit from before this upload, and use "Browse files" to download the three earlier files, then upload them again to restore the previous site.

## Notes
- If a file is not found in `assets`, the page also looks for it next to `index.html`, so the site keeps working when a new asset was uploaded to the top level of the repository by mistake.
- The 3D studio needs WebGL and loads Three.js and MathJax from the jsDelivr CDN, so the page needs an internet connection.
- Opening `index.html` directly from disk will not load the meshes because browsers block `fetch` on `file://`. Use the live site or a local server (`python -m http.server`).
- The gear interference note in C.10 is a design observation about ideal 14.5° full-depth gearing. It does not change the assemblies or the ratios.

Modeled, drafted and written by Raymundo "R@y" Olguin.
