<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
    <img src="docs/logo.png" width="380" alt="MillHand">
  </picture>
</p>

<p align="center"><b>Engineering drawing + 3D model in. A checked machining plan and CNC G-code out.</b><br>
AI proposes the plan, you approve it, tested code writes and checks every move.</p>

<p align="center"><a href="https://millhand.up.railway.app"><b>Try it live</b></a>: click <i>Try an example part</i>, no files needed.</p>

<!-- Demo: record ~30 s (upload, review, approve, toolpaths, setup sheet), save as docs/demo.gif, then remove this comment's arrows to show it:
<p align="center"><img src="docs/demo.gif" width="900" alt="MillHand demo"></p>
-->

---

## What it does

Programming a simple machined part still means reading the drawing, finding every hole and pocket in the model,
choosing tools, writing the G-code and checking it, by hand. MillHand does that prep for 2.5D parts on a 3-axis mill:

1. **Load the part.** Upload the STEP model and the drawing PDF. MillHand measures every hole, pocket, step and
   outline in the model.
2. **Review the plan.** An AI agent reads the drawing, compares it with the model and proposes how to make each
   feature: drill, tap, ream, mill, flip the part. It lists every place the drawing and model disagree. You change
   anything you want, or ask it to revise.
3. **Get the programs.** Fixed, tested rules write the G-code for your machine's control (Haas, Fanuc, LinuxCNC,
   Grbl), in mm or inch, plus a printable setup sheet: stock, workholding, where to set zero, tools, cycle time.

## A real part, start to finish

An exhaust flange: a drawing and a STEP model in, a checked program out.

| The AI's plan, ready to review | Toolpaths, colored by what they do |
|---|---|
| ![Flange plan](docs/screenshots/flange-review.png) | ![Flange toolpaths](docs/screenshots/flange-toolpaths.png) |

What the AI did with the drawing:

- **Chose how to make each hole.** The Ø9.1 holes have no matching drill, so they're milled. The Ø42.86 bores are
  bigger than any end mill, so they're cleared as round pockets.
- **Caught the drawing and model disagreeing** on the overall width (117.38 vs 117.45 mm) and noted it's inside the
  ±0.1 tolerance.
- **Followed the notes:** a 0.5 mm edge break on every top edge and the part number engraved where the drawing says.
- **Said what it left out:** the bottom edges would need the part flipped just to deburr, so it suggests doing those
  by hand.
- **Asked about real judgment calls**, like whether a Ø9 drill would do for the Ø9.1 holes (it sits right on the
  tolerance limit).

Then the programs: about 7 minutes, 6 tool changes, no gouges and no rapids into material. The setup sheet tells the
operator how to hold the blank and where to set zero. The same G-code loaded in CutViewer, a separate G-code
simulator, shows the same toolpaths.

| Printable setup sheet | The program in CutViewer |
|---|---|
| ![Setup sheet](docs/screenshots/flange-setup-sheet.png) | ![CutViewer](docs/screenshots/flange-cutviewer.png) |

<sub>Flange model and drawing by Michael Klotz, used with permission.</sub>

## More of the app

| Review the plan | Toolpaths, colored by what they do |
|---|---|
| ![Review](docs/screenshots/review.png) | ![Toolpaths](docs/screenshots/toolpaths.png) |
| **The second side, part flipped** | **Printable setup sheet** |
| ![Side 2](docs/screenshots/side2.png) | ![Setup sheet](docs/screenshots/setup-sheet.png) |

## How it's built

```mermaid
flowchart LR
    PDF[Drawing PDF] --> AI
    STEP[STEP model] --> GEO
    subgraph GEO[Geometry code]
      H[find holes] --- C[find pockets / steps / outline] --- B[find bottom features]
    end
    subgraph AI[AI planner]
      R[reads the drawing] --> P[proposes a plan]
    end
    GEO -- read-only tools --> AI
    P -- strict plan schema --> REV[You review:<br/>edit or ask for changes]
    REV -- feedback --> AI
    REV -- approve --> CAM[Deterministic CAM:<br/>drill, tap, ream, pockets,<br/>outline, chamfer, engrave]
    CAM --> CHK1[Gouge check<br/>vs finished part]
    CAM --> CHK2[Stock simulation<br/>in program order]
    CHK1 & CHK2 --> POST[Post for your control<br/>mm or inch]
    POST --> OUT[Programs + setup sheet]
```

**The AI decides, the code computes.** Geometry and toolpaths have to be exact, so they're plain, testable code.
The AI does what code is bad at: reading drawings, spotting drawing/model disagreements and making process
decisions. It never writes coordinates or G-code; it can only hand in a plan, and nothing is programmed until a
person approves it.

### Engineering highlights

- **Feature recognition from the solid:** the part is sliced at every floor level, so it finds stepped pockets,
  pockets inside pockets, steps open to the edge, and features that need the part flipped.
- **Real arcs:** dense toolpaths are fitted back into G2/G3 arcs within 0.003 mm, which makes programs 5-8x shorter.
- **Two independent checks on every program:** a gouge check against the finished part, and a z-map stock
  simulation that replays the program in order and catches rapids into uncut material, straight plunges and cuts
  deeper than the flutes. It has caught real bugs in the generator itself.
- **Safe tool order with fewest tool changes:** a dependency-aware ordering (face first, an inner pocket only after
  the outer one, the outline last) that groups operations by tool.
- **Controller posts:** Haas, Fanuc (M29 rigid tapping), LinuxCNC (G33.1), Grbl (no tool changer, canned cycles
  expanded), ASCII-safe comments, metric or inch.
- **Agent design:** read-only inspection tools, a strict `submit_plan` schema, human-in-the-loop revisions returned
  as the tool result, prompt caching on the drawing, and rules that keep the plan to what the drawing calls for.
- **Plans can't promise what the shop can't make:** a hole with no matching drill, a tool too short or engraving
  off the part blocks approval with the reason, instead of quietly going missing from the program.
- **Evals + CI:** 68 scored checks on 6 parts with known answers (holes, pockets, threads, second side, gouges,
  stock simulation) run on every push. Every part that exposes a bug becomes a permanent test.
- **Private by default:** each visitor only sees their own jobs; the live example costs no API calls.

### Stack

Python · CadQuery / OpenCascade · Shapely · NumPy · FastAPI · three.js · Claude API (Anthropic)

## Status

Working prototype. Every program is **simulation only**: run it in a simulator and have a machinist check it before
it goes near a machine. Not yet covered: 3D surfaces, 4th/5th axis, fixture collision checks, and models that
aren't oriented with the top facing +Z.

## Source code

The source is private while I decide what MillHand becomes. If you're reviewing my work for a role, email me and
I'll give you read access.

## Contact

**Alessandro** · [Email](mailto:agliucci9@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aliucci/) · [GitHub](https://github.com/agliucci)

<sub>© 2026 Alessandro. All rights reserved. Plans are proposed by AI (Claude, by Anthropic) and approved by a person.</sub>
