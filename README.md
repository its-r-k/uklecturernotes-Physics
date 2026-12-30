# UK Lecturer Physics Notes (Paper I & II)

Revision notes for the **Uttarakhand Lecturer (Physics)** exam, in a hand-written
notebook style. Every topic is tagged **11th**, **12th** or **UG–PG** level.

- **Paper I notes**: Kinematics, Laws of Motion, Work–Energy–Power, Classical Mechanics,
  Oscillations and Waves, Gravitation, Electrostatics, Electric Conduction, Magnetism,
  EM Induction and AC, Mathematical Methods.
- **Paper II notes**: EM Waves, Optics, Thermodynamics, Kinetic Theory, Dual Nature,
  Atoms and Nuclei, Atomic and Molecular Physics, Nuclear and Particle Physics,
  Electronic Devices, Communication Systems, Condensed Matter Physics.
- **Model MCQ papers** for both papers, sorted by unit, each with a *Show Answer* button.

## Open it

It is one file, `index.html`, with no build step. Open it in any browser, or publish it
with GitHub Pages: *Settings → Pages → Deploy from a branch → `main` / `(root)`*.
Printing (Ctrl+P) gives all sections on paper without the buttons.

## Edit it

- Notes are plain HTML inside the `p1-notes` and `p2-notes` blocks.
- MCQs are the `p1Questions` and `p2Questions` lists near the end of the file. Each one is
  `{ u: "unit", q: "question", opts: ["A", "B", "C", "D"], ans: 1 }`, where `ans` counts from 0
  (so `ans: 1` means option B).

The **Check page** workflow checks the HTML and JavaScript on every push.
