# ALEKSANDRIA — Big Data & Connectionist AI

An educational project by **Team ALEKSANDRIA** for the university course *Foundations of Computer Science & AI*. We build connected, beginner-friendly teaching resources about Big Data, artificial neurons, neural networks, and learning from data.

**Stage 3 — final repository documentation | 2 December 2026**

Stage 1 established the project scope and shared content; Stage 2 developed the learning resources; Stage 3 focuses on revisions, peer review, the live mini-lecture and final delivery. The repository retains the earlier versions in Git history. The links below point to the final Stage 3 repository resources; the assessed snapshot commit must be recorded in the submission report.

## Start here

This module is for university beginners with basic high-school mathematics and general computer literacy. No prior programming or machine-learning experience is required.

Start with the [module introduction](docs/00-introduction.md), follow the [chapter map](docs/chapters.md), then use the Study Guide activities, tutorials and Test Bank below. Use the slides for classroom review and the optional game for additional practice.

## Learning goals

Our recurring example is **handwritten-digit recognition**: turn an image into pixel values, prepare labelled data, interpret a model prediction, understand training updates, and evaluate mistakes responsibly.

Learners should be able to:

1. Explain Big Data using the five Vs and why data quality and representativeness matter.
2. Describe how raw images become numeric inputs and labelled examples.
3. Identify inputs, weights, biases, activation functions, and network layers.
4. Explain prediction, loss, backpropagation, and optimizer updates at a beginner level.
5. Distinguish training improvement from performance on held-out data.

## Final learning resources — Stage 3

| Resource | Location | Contents |
| --- | --- | --- |
| Shared Markdown content (repository copy) | [Module map](docs/chapters.md) | Introduction, four chapters, and additional learning material |
| Final Study Guide — Stage 3 | [PDF](guide/ALEKSANDRIA_Stage3_Study_Guide.pdf) · [Markdown](guide/ALEKSANDRIA_Stage3_Study_Guide.md) | 36 pages, expanded Big Data coverage, Activities A–E and review material |
| Final Test Bank — Stage 3 package | [PDF](guide/ALEKSANDRIA_Stage3_Test_Bank.pdf) · [Markdown](guide/ALEKSANDRIA_Stage3_Test_Bank.md) | 46 questions: 20 true/false, 20 multiple-choice and 6 open-ended; retained from Stage 2 |
| Final PPT Slides — Stage 3 | [PowerPoint](slides/ALEKSANDRIA_PPT_Stage3.pptx) · [Slide index](slides/README.md) | Revised 43-slide teaching deck |
| Video Tutorials | [Video Guide](videos/Aleksandria_Stage2_VideoGuide.md) · [Storyboards and video plan](videos/) | Two visual novel tutorials on preparing digit images and training a neural network. MP4s are stored in the [team video folder](https://drive.google.com/drive/folders/1HiRhWs-aYyQZ593uUMG1T8ILDS31R6ww) for separate submission through Lexue. |
| Operation World Line learning game | [Game and installation guide](interactive-learning/python-game/README.md) | Steins;Gate visual novel supplement with bundled art and a local Python launcher |
| QA and project records | [Task tracker](project-management/task-list.md) · [QA log](project-management/qa-log.md) | Course deliverables, review findings, and submission checks |
| References | [`references.md`](references.md) | Source list |

Use Activity C for digit prediction and Activity D for network comparison; consult the final Study Guide PDF for the current activity sequence. The Stage 3 Study Guide and Test Bank are available in PDF and Markdown; the guide Markdown includes the expanded content and Activity E. Superseded slide and guide exports are available through [Git history](https://github.com/Voryalis/aleksandria/tree/118a2afb962a20283127e8624995535790e14f35), not the current learner route.

## Shared Markdown teaching sequence

1. [Introduction](docs/00-introduction.md)
2. [Chapter 1 — Big Data](docs/01-big-data.md): five Vs, data quality, and preprocessing.
3. [Chapter 2 — Connectionist AI](docs/02-connectionist-ai.md): neurons, weights, bias, and connected networks.
4. [Chapter 3 — Neural-network learning](docs/03-neural-networks-learning.md): prediction, error, gradients, and parameter updates.
5. [Chapter 4 — Handwritten-digit case study](docs/04-case-study.md): one example connecting data, learning, and evaluation.
6. [Module map](docs/chapters.md) and [additional learning material](docs/end-of-guide-information.md).

The Markdown content is the shared source for the Study Guide, slides, and tutorials. Corrections should be carried through to all affected resources.

## Interactive supplement — Operation World Line

[**Open the game and installation guide**](interactive-learning/python-game/).

**Operation World Line** is a Steins;Gate visual novel set in the Future Gadget Lab. Read a D-Mail on Okabe’s phone, check handwriting data with Daru, interpret predictions with Kurisu, train a sigmoid neuron at the PhoneWave workbench, and evaluate unseen handwriting with Mayuri. Seven questions and a neuron challenge provide feedback and a score out of 10.

### Download and run

Install **Python 3.9 or newer** and use a current web browser. Download and extract the [repository ZIP](https://github.com/Voryalis/aleksandria/archive/refs/heads/main.zip), or clone the repository with Git. The art, fonts, and interface are bundled. The game uses Python’s standard library and works offline after download.

From the extracted or cloned repository, open `interactive-learning/python-game/` and use the launcher for your system.

| System | Launch |
| --- | --- |
| Windows | Double-click `Start-Windows.bat`, or run `py -3 game.py` in that folder |
| macOS | Double-click `Start-Mac.command`, or run `python3 game.py` in that folder |
| Linux | Run `python3 game.py` in that folder |

For a terminal launch from the repository root on macOS or Linux, run the following commands.

```bash
cd interactive-learning/python-game
python3 game.py
```

Keep the entire `python-game/` folder together, including `web/`. Python opens a local server on `127.0.0.1` and launches the browser. Keep the terminal open during play and press Ctrl+C to stop. If the browser stays closed, copy the address printed in the terminal. See the [installation and troubleshooting guide](interactive-learning/python-game/README.md#installation) for Python setup and launcher help.

### Verification

Run the supplied Python checks from the game folder.

```bash
cd interactive-learning/python-game
python3 -m unittest -v test_game.py
```

The earlier game verification record reports that three Python tests passed locally. That record also reports that automated Chromium playthroughs covered the prologue, phone, backlog, all four missions, scoring, reset, replay, and summary downloads at desktop and phone widths. An independent learner trial remains pending.

The neuron exercise calculates updates for one synthetic example. Evaluation on unseen data is required to measure model accuracy. The [game README](interactive-learning/python-game/README.md) documents the mathematics, artwork sources, font licenses, and AI assistance.

## Team

| Member | Responsibility | GitHub |
| --- | --- | --- |
| Aleksandr | CEO / Team coordination | [@destra825](https://github.com/destra825) |
| Kamran | CIO / Repository and technical workflow | [@Voryalis](https://github.com/Voryalis) |
| Grigory | Content lead | [@loauyhf](https://github.com/loauyhf) |
| Mirad | Video lead | [@MiradKapiz](https://github.com/MiradKapiz) |
| Tamerlan | Quality lead | [@Tamer088](https://github.com/Tamer088) |
| Arseniy | Visual design lead | [@17sen](https://github.com/17sen) |

## Repository structure

| Path | Contents |
| --- | --- |
| [`docs/`](docs/) | Shared instructional Markdown content |
| [`guide/`](guide/) | Study Guide, Test Bank, and figures |
| [`slides/`](slides/) | Module teaching slides and related files |
| [`videos/`](videos/) | Video guide, scripts/storyboards, and plans |
| [`interactive-learning/python-game/`](interactive-learning/python-game/) | Operation World Line source, launchers, tests, and bundled interface assets |
| [`assets/`](assets/) | Diagrams and visual guidance |
| [`project-management/`](project-management/) | Plans, logs, task tracking, and QA |
| [`references.md`](references.md) | Research references |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Contribution instructions |

## Licensing

- **Original software** uses the [MIT License](LICENSE), including the game
  code, tests, launchers, and web interface code.
- **Original teaching materials** use [CC BY 4.0](LICENSE-CONTENT.md), including
  the chapters, Study Guide, Test Bank, slide content, tutorial guides, and
  original diagrams.
- **Third-party material** follows its source terms. See the
  [asset credits and license notices](LICENSE-CONTENT.md#third-party-material)
  for the Steins;Gate artwork and music, fonts, and Wikimedia Commons images.

## Stage 3 and final submission

The team coordinates work through issues, branches, and pull requests. [GitHub Issues](https://github.com/Voryalis/aleksandria/issues) · [Team Google Drive](https://drive.google.com/drive/folders/1Itr4fr4STo3VSAMMnOjuk-1wPruCGBS3)

The approved Stage 3 mini-lecture topic is **“How Does a Neural Network Learn to Recognize Voices?”** — a separate application of connectionist learning using labelled audio examples. Handwritten-digit recognition remains the recurring example in the full module. [Stage 3 coordination](https://github.com/Voryalis/aleksandria/issues/49).

The final Markdown assignment package is `ALEKSANDRIA_Stage3_FinalMarkdown_Repository.zip`. It requires the complete source snapshot and assets, a readable full-content PDF, and a Word/PDF submission report identifying the snapshot date and actual commit, revisions, resource mapping, collaboration evidence, contributions and verification results. The separate guide/test bank, PPT and video assignments retain their own required files.

See the [Stage 3 repository verification and resource map](project-management/stage3-repository-verification.md) for the current technical checks and remaining evidence.

### Known limitations

- The final Stage 3 Study Guide and Test Bank (PDF and Markdown) and corrected 43-slide PPTX are present. Their PDF and slide text has been checked for legacy Stage 2 labels; the final binary versions match the corrected files by Git blob hash. Full instructional consistency and classroom playback still require final team review.
- The video guide records the revision before voice recordings; final audio and export metadata require confirmation against the actual files.
- An independent learner trial of the optional game has not been documented in the repository.
- The submission ZIP, rendered module PDF and final report must be checked together against the frozen commit. GitHub does not establish Lexue submission status.
- Personal logs and private assessment evidence are kept outside the public learning repository.

