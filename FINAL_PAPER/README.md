# OrthoScan AI — Client 2 (Vaishnavi Valecha's team): FINAL_PAPER

Built 2026-12-09. This folder holds the second research paper (in `1_Research_Paper/`) and, added on 2026-12-11, the project reports, log book and presentation of this team (numbered sub-folders below).

| File | What it is |
|---|---|
| `1_Research_Paper/OrthoScan_Paper2_IEEE.pdf` | The paper, IEEE two-column conference format, 10 pages, 53 references |
| `1_Research_Paper/OrthoScan_Paper2_IEEE.docx` | The same paper as a Word file (single column, 14 pages in Word; same text, tables, figures and reference numbers) |
| `1_Research_Paper/OrthoScan_Paper2_IEEE_latex_source.zip` | LaTeX source, ready to upload to Overleaf (compiled on its own before zipping: 0 undefined references, 0 overfull boxes) |
| `1_Research_Paper/LaTeX_source/` | The same source, unzipped: `main.tex`, `references.bib`, `main.bbl`, `figures/` |

## The paper

**Title:** *Knowing When Not to Grade: Abstention, Conformal Grade Sets and Input Refusal for Knee
Osteoarthritis and Scoliosis Screening from Radiographs*

It is a different study from the first paper (`FINAL_PAPER/1_Research_Paper`), not a rewording of it. The first
paper asks "how accurate is the system?"; this one asks "when should the system refuse to answer?". The first paper
is cited as an unpublished companion manuscript (reference [10]) and its results are not repeated.

Main results (every number is computed by the scripts named below and checked against their output):

| Question | Result |
|---|---|
| Which knee networks to serve | Validation-selected 3-network ensemble: 69.0 % five-class accuracy, weighted kappa 0.83 on 1,656 test knees. Not significantly better than the earlier 9-network ensemble (67.6 %, McNemar p = 0.16); which networks get chosen depends on a tie-break, but the accuracy is stable (68.8 % ± 0.7 over 500 resamples) |
| Abstaining on doubtful knees | Passing the least confident fifth raises exact-grade accuracy to 77.3 % and the OA present/absent accuracy from 86.5 % to 93.0 %; about two thirds of abstentions are KL 1 / KL 2 |
| Conformal grade sets | 90 % target: true grade covered for 91.9 % of test knees with 1.76 grades per set; middle grades are under-covered (stated) |
| Spine | A margin of about 1.4° round the 10°/25°/40° band edges separates band calls that are 93.5 % right from ones near chance |
| Refusing wrong uploads | Scope gate alone still grades 52 of 425 out-of-scope web images; the full cascade grades 0, and 10 (2.4 %) when its supervised layer is re-fitted out of fold |
| Cost of refusing | All 500 sampled test knees and 398 of 400 synthetic spine films pass; 37 of 338 real spine films (10.9 %) are refused, 24 of them spondylolisthesis films |

## Still to be filled in by the authors

1. **Author block.** Filled in, in this order: Avinash Changdev Taskar (Assistant Professor, Dept. of Computer Science
   and Engineering, Sandip University, Nashik), Vaishnavi Suresh Valecha, Aditya Vijay Savkar, Aman Lovekush Mourya
   (the three students: Dept. of Computer Science, Sandip University, as supplied). No corresponding author is marked yet.
   Edit the `authcell` lines in `1_Research_Paper/LaTeX_source/main.tex`, or the table at the top of the Word file, to change anything.
2. **Venue.** No conference or journal is chosen. 10 pages is longer than many conference limits (often 6 to 8);
   the paper can be shortened once the venue is known.

## Civora Nexus references

Six pages of the founder's blog on `shubham.civoranexus.com` were opened and read on 2026-12-09 and are cited where
their text supports the sentence (engineering practice for served models; who the company and its founder are).
They are references **[25]–[30] of 53**, i.e. in the middle of the list, not at its start or end. The paper says in
Section II-C and in the Acknowledgment that these are self-published pages of an organisation connected with the
project. That disclosure is deliberate: a disclosed self-citation is ordinary, a concealed one is what reviewers
and ethics checks object to. Page-by-page evidence: `13_second_paper/literature/civora_refs_report.md`.
If Shubham Dighe is added as an author of this paper, one sentence of Section II-C must change to first person
("one of the authors is its founder").

## Checks done, and what they do not replace

| Check | Result | File |
|---|---|---|
| Every number in the paper against the saved results | 100 checks passed, 0 failed | `13_second_paper/checks/check_numbers.py` |
| Shared wording with the first paper | 4 shared 7-word sequences of 6,749 (0.06 %); longest common run 8 words | `13_second_paper/checks/overlap_report.md` |
| Shared wording with the abstracts of 31 cited works | 0 shared 7-word sequences; longest common run 5 words | same file |
| References | 46 resolved from DOI / arXiv records, 6 web pages opened and read, 1 companion manuscript; none typed from memory | `13_second_paper/literature/` |
| LaTeX source compiled from the zip contents alone | 10 pages, 0 undefined, 0 overfull | `13_second_paper/tools/package_final_paper2.py` |

The overlap check is a local one (first paper + abstracts only). It is **not** a Turnitin / iThenticate report; the
college's or the venue's similarity check still has to be run on the PDF.

## Rules for submitting two papers from one project

- Send the two papers to **different** venues, never the same paper to two venues at once.
- Keep reference [10] (the companion manuscript) and tell the editor about it in the cover letter; update it to the
  published citation when the first paper appears.
- The AI-use statement in the Acknowledgment must stay (most publishers require it).

## Reference papers (`Reference_Papers/`)

The open-access PDFs of the papers cited in this paper: 34 PDFs, grouped as `1_Base_Papers/`,
`2_Important_Related_Papers/` and `3_Other_References/`, with `README.md` listing every cited paper, its DOI and the
file name. 10 cited papers are not included (paywalled, or the site blocks automatic download); the index gives their
DOI links. The Civora Nexus web pages cited in the paper are web pages, not papers, and are not in this folder.

## Where everything was made

| Item | Location |
|---|---|
| Paper source and build | `13_second_paper/draft/` (`main.tex`, `build.sh`) |
| Bibliography pipeline | `13_second_paper/literature/` (`refs_paper2.py`, `build_bibliography.py`, `make_bib.py`, `civora_refs.bib`) |
| Reliability analysis (ensembles, calibration, abstention, conformal sets, spine margins) | `03_experiments/code/reliability_eval.py` → `03_experiments/results/e13_reliability/report.json` |
| Refusal analysis | `03_experiments/code/refusal_layers_eval.py`, `inscope_pipeline_eval.py` → `03_experiments/results/e14_refusal/` |
| Figures | `07_figures_tables/paper2/` |
| Word converter and packaging | `13_second_paper/tools/` |


## Project reports, log book and presentation for this team (added 11 Dec 2026)

Team: Vaishnavi Suresh Valecha, Aditya Vijay Savkar, Aman Lovekush Mourya; project guide Avinash Changdev Taskar
(Assistant Professor). Sandip University, B.Tech Computer Science and Engineering. These are separate from the other
OrthoScan team's `FINAL_PAPER/` folder, which was not changed.

| Folder | Files |
|---|---|
| `2_Project_Report_Stage-I/` | `OrthoScan_Stage-I_Report.pdf` (83 pages), `.docx` (71 pages in Word), LaTeX source zip |
| `3_Project_Report_Stage-II/` | `OrthoScan_Stage-II_Report.pdf` (123 pages), `.docx` (101 pages in Word), LaTeX source zip. Annexure A is this team's paper (the 10-page PDF in `1_Research_Paper/`) |
| `4_Project_Log_Book/` | `OrthoScan_Project_Log_Book.pdf` / `.docx` (Sandip University layout, 3 Aug - 10 Dec 2026). Yellow entries are drafts from the project plan and must be corrected by the team |
| `5_Project_Presentation/` | `OrthoScan_Project_Phase-I_Presentation.pptx` / `.pdf` (15 slides, Sandip "GroupID-Project Presentation" format) |

The project content (system, experiments, results, screenshots) is the same as in the other OrthoScan team's reports;
only the front matter (team, guide, university, department, degree, acknowledgement), the footer, the Annexure A paper
and the log book/presentation title data differ.

**Still to fill in:** the three PRNs (shown as blank lines / `________`), the Head of Department's and the Dean's name,
the presentation date on the deck (group ID is CSE-A22), the similarity percentages in Annexure B, and the
guide's remarks and signatures in the log book. The project guide's title (Dr./Prof.) was not given, so none is printed.
Mr. Shubham Bhausaheb Dighe (Civora Nexus) is kept as technical guide in the acknowledgement and log book, as in the
Acknowledgement of the paper; delete those lines if he does not guide this team.
No poster or demo video was made for this project (the poster/video task excluded Scoliosis).
Build sources: `E:\Reaserch_Paper_work\Scoliosis_Client_2\` (`apply_team.py`, `patch_docx_conv.py`, report and log-book scripts).
