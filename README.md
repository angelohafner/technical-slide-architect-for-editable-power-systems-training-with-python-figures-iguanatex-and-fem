# Technical Slide Architect 2.1

Technical Slide Architect is a set of instructions for an AI assistant that creates and revises engineering presentations. It connects a physical question to a diagram, a calculation and, where useful, a simulation that students can interpret.

## Choose one starting point

- **For a project**, review [AGENTS.md](AGENTS.md) and merge it into the instructions at the root of the working directory. It covers editable PowerPoint decks and standalone offline HTML lessons. Preserve any stricter local confidentiality requirements.
- **For a conversation**, attach [the complete portable prompt](TECHNICAL%20SLIDE%20ARCHITECT%202.1.txt) as instructions. Identify the source, the intended audience, the approved visual reference and what may change.

Both files contain the same instructions. Version 2.1 brings back three operating modes, guidance on covers and illustrated lists, layout tests and a final check for missing content. See [how the four earlier versions were combined](CONSOLIDATION.md).

The public edition uses generic instructions for choosing a template. Supply your own authorized files. No course presentations, corporate templates, software or add-ins are bundled.

## Try a focused revision

> Revise only the two slides on a four-leg transformer. Compare balanced and unbalanced fundamental excitation with the same linear model and scales. Show the signed mean flux density in tesla for each leg. Synchronize the cursor with the core animation, explain the return direction and check flux balance using the actual cross-sectional areas. Save a new revision and retain the data and generator.

For a full redesign, specify the learning outcome and ask for a review of the entire source, including speaker notes. For a review only, ask for recommendations and leave the deck unchanged.

## What to verify

- Open a test copy and edit representative text, equations, drawings and chart values. Check that the source survives saving and reopening.
- Use Python Figures for reproducible technical artwork, Schemdraw for circuits, IguanaTex for mathematical notation and embedded Excel data for charts where supported.
- Choose analytical calculations, electromagnetic transients or finite elements according to the question. Record assumptions, inputs, numerical checks and actual solver output. Compare the animation with its data at several time points.
- Record any unavailable applications, untested playback or editing steps, and differences between generated and measured data.

The instructions do not install tools or run a simulation on their own. Review source code before running it and confirm authorization before providing restricted material to any service.

## Version history

| Snapshot | Language | Distinguishing features |
| --- | --- | --- |
| [Early prompt](history/early/TECHNICAL%20SLIDE%20ARCHITECT.txt) | Portuguese | Engineering presentation design, slide masters, mathematical notation and circuit drawing |
| [Expanded prompt](history/legacy/TECHNICAL%20SLIDE%20ARCHITECT.txt) | Portuguese | SI prefixes, American circuit symbols, Inductor2, meaningful colors, chart selection and illustrations for equations |
| [Project guide before 2.0](history/pre-2.0/AGENTS.before-2.0.md) | English | Project instructions for editable PowerPoint, offline HTML, engineering checks and source preservation |
| [2.0 project guide](history/2.0/AGENTS.2.0.md) and [PowerPoint prompt](history/2.0/TECHNICAL%20SLIDE%20ARCHITECT%202.0.txt) | English | Focused revisions, editable figures, reproducible studies and synchronized animation checks |
| [2.1 project guide](AGENTS.md) and [portable prompt](TECHNICAL%20SLIDE%20ARCHITECT%202.1.txt) | English | Consolidated design, teaching, production, simulation and verification guidance |

The historical documents are preserved byte for byte. Duplicate copies were consolidated. The snapshot labels describe the recovered documents and do not assign retrospective release numbers. Historical project guides use distinct filenames so they cannot override the current instructions.
