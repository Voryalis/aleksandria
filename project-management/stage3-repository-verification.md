# Stage 3 — Repository verification and resource mapping

**Team:** ALEKSANDRIA | **Module:** Big Data and Connectionist AI  
**Review date:** 2 December 2026  
**Repository:** https://github.com/Voryalis/aleksandria  
**Baseline inspected:** [118a2afb962a20283127e8624995535790e14f35](https://github.com/Voryalis/aleksandria/commit/118a2afb962a20283127e8624995535790e14f35)

This is a technical review record, not the complete assessment submission report. Record the actual final commit and snapshot date after the reviewed changes and final educational files are merged.

## Revision summary

| Problem identified during repository review | Revision | Location and verification |
| --- | --- | --- |
| README described Stage 2 as the current release and the mini-lecture as future work | Clarify the three stages, learner route, available versions and final submission requirements | [README](../README.md); inspect against Stage 3 requirements |
| Chapter map did not accurately reflect the expanded chapter headings | Replace the outdated outline with a reading map based on actual chapter headings | [Module map](../docs/chapters.md); compared with headings in Chapters 1–4 |
| Video guide referenced removed PDF files | Link to existing guide Markdown and slide PPTX; retain historical version details | [Video guide](../videos/Aleksandria_Stage2_VideoGuide.md); destinations checked against repository tree |
| Task tracker described the obsolete digit mini-lecture topic | Record the approved voice topic separately from the digit case study | [Task tracker](task-list.md); compare README and tracked topic |

## Resource mapping

The mapping uses the supplied Stage 3 guide and slide index and the retained test bank. Full content consistency and final video verification remain outstanding.

| Markdown source | Study Guide / Test Bank | Slides | Video |
| --- | --- | --- | --- |
| [Chapter 1](../docs/01-big-data.md): five Vs, formats, infrastructure, processing, ethics | Big Data; Prepare the scan archive; Activity A; Q41, Q45 (related ethics) | Slides 4–13 (Big Data, quality, visualization, privacy) | Video 01: pixel preparation and data quality; infrastructure and industry not selected |
| [Chapter 2](../docs/02-connectionist-ai.md): artificial neurons, layers, architecture, limitations | Artificial neurons; How layers make a prediction; Activity B; Q42, Q44 | Slides 14–23, 40–41 (neurons, filters, architectures) | Video 02: network prediction; advanced architecture not selected |
| [Chapter 3](../docs/03-neural-networks-learning.md): prediction, loss, gradients, optimizer, generalization | Training and evaluation; Gradient descent; Activities C/D; Q43 | Slides 24–34 (prediction, loss, training, data splits) | Video 02: prediction, loss, gradients, update and held-out examples |
| [Chapter 4](../docs/04-case-study.md): digit preparation, prediction and evaluation | Handwritten-digit recognition; Activity C; Q46 | Slides 22–39 (digit preparation, prediction, evaluation) | Videos 01 and 02 |
| [Additional reference](../docs/end-of-guide-information.md) | Glossary and review | Supplementary reference, not mapped slide-by-slide | Not selected as a separate video |

Resource copies: [Final Study Guide PDF](../guide/ALEKSANDRIA_Stage3_Study_Guide.pdf) · [Markdown](../guide/ALEKSANDRIA_Stage3_Study_Guide.md), [Final Test Bank PDF](../guide/ALEKSANDRIA_Stage3_Test_Bank.pdf) · [Markdown](../guide/ALEKSANDRIA_Stage3_Test_Bank.md), [Final PPTX](../slides/ALEKSANDRIA_PPT_Stage3.pptx), [video guide](../videos/Aleksandria_Stage2_VideoGuide.md). The optional [game](../interactive-learning/python-game/README.md) reinforces data preparation, prediction and training.

## Uploaded Stage 3 resource files

Branch snapshot [bea27fa](https://github.com/Voryalis/aleksandria/commit/bea27faba09c507ccec8e72ef4356c304a6b1aef) contains the final guide PDF (9,054,942 bytes), test bank PDF (491,084 bytes) and PPTX (11,552,041 bytes). File presence and sizes verified from the Git tree; this is not a new binary rendering or playback check. Superseded Stage 2 PDF/PPTX exports and the provisional slide outline are removed from the current learning tree; their original versions remain accessible in Git history. The Stage 3 guide Markdown is updated with the revised PDF content and Activity E. The Test Bank Markdown preserves all 46 verified questions and answers. The corrected Test Bank PDF has updated guide page references. The 36-page Study Guide PDF has corrected title, roadmap and footers; duplicate internal PDF objects were removed losslessly, and text and rendered pages were checked against the corrected full-size PDF.

## Repository cleanup

Removed the superseded Stage 2 Study Guide PDF and PPTX, the provisional Stage 1 slide outline and the unrelated Ancient Greece presentation from the current tree. The [pre-cleanup baseline](https://github.com/Voryalis/aleksandria/tree/118a2afb962a20283127e8624995535790e14f35) retains them for development evidence. The final PPTX, guide PDF, test bank in both formats, core chapters and required supporting assets remain.

## Development evidence

These actual commits document the revised Stage 2 baseline. They are not substitutes for Stage 3 content revision evidence.

- [7ed4f97](https://github.com/Voryalis/aleksandria/commit/7ed4f977ac515fee6fd7a72792f4b3cb45998648): guide/test bank revision and archived practice questions; [PR 84](https://github.com/Voryalis/aleksandria/pull/84).
- [5042d2d](https://github.com/Voryalis/aleksandria/commit/5042d2d307e9f5332c267fbd2c23762fd85189f5): visual-novel tutorial guide revision; [PR 83](https://github.com/Voryalis/aleksandria/pull/83).
- [cee7bad](https://github.com/Voryalis/aleksandria/commit/cee7bad476929090e315035be62c9a0750e684aa): README revision; [PR 85](https://github.com/Voryalis/aleksandria/pull/85).

The Stage 3 submission report needs selected light-theme screenshots or readable excerpts, dates, authors, substantive before/after changes and verified contribution summaries. Distinguish the contributor from the uploader.

## Verification status

| Check | Result |
| --- | --- |
| Existing repository and Git history retained | Confirmed |
| Root folders and core Markdown files present | Confirmed from recursive tree |
| Existing guide, test bank, slides, video documentation, game source and assets | Confirmed from tree; binary content and execution not re-tested |
| Chapter map matches major actual headings | Checked |
| Final Stage 3 content matches guide, test bank, slides and videos | Guide, test bank and PPTX uploaded; full comparison and video checks pending |
| Actual final video playback/audio and game learner trial | Not re-tested |
| Full local link/image and reference checks | Pending full snapshot inspection |
| Complete rendered Markdown PDF matches source | Pending |
| Public files free of private information and credentials | Full audit pending; do not add personal logs |
| Extracted ZIP works independently and matches final commit | Pending |
| Team sign-off and Lexue submission | Not verified |

## Final package

`ALEKSANDRIA_Stage3_FinalMarkdown_Repository.zip` must include the complete working Markdown snapshot with referenced assets, the full rendered module PDF and the final Word/PDF report. Include actual files required by Markdown activities. Separate PPT and MP4 collections need not be duplicated. Keep private personal logs outside the public repository. Extract to a different folder and test before submitting.

AI assistance: ChatGPT inspected repository metadata, chapter headings and documentation, drafted navigation and verification updates, and identified stale links. Team review and final artifact verification remain required.
