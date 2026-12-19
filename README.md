# PC-657 · Strong spatial mixing for five-colorings of the square lattice in Lean

Grigory I. Rubtsov · Institute for Nuclear Research of the Russian Academy of Sciences · [ORCID](https://orcid.org/0000-0002-6106-2673)

[Paper (PDF)](edge_proof.pdf) · [LaTeX](edge_proof.tex) · [Markdown](edge_proof.md) · [Main theorem](lean/EdgeFinal.lean) · [Stronger bounds](lean/EdgeWalkFinal.lean)

This repository contains the complete modular Lean proof of [PC-657](https://openrsi.foundation/openrsi-physics/#commons/p/PC-657). The [first paper](https://github.com/rgbeast/pc657-edge-proof/blob/23f0580f189630b682d9464da7961266f0c11048/edge_proof.pdf) introduced the two-step coupling. Here we prove the local contraction by combining case analysis, convex decompositions of the child weights and finite inequalities checked in the Lean kernel.

## Result

On any finite region of the square lattice, let two exterior colorings admitting proper extensions differ at a single vertex $y$. For every nonempty observation set $U$ at minimum Manhattan distance $d$ from $y$, the **joint** marginal laws satisfy

$$
d_{\rm TV}(\mu^U_\tau,\mu^U_{\tau'})
\le \frac{125}{31}\exp\left(-\frac{\log(125/124)}{2}d\right).
$$

The estimate is uniform in the observation size, width and shape of the region. [EdgeWalkFinal](lean/EdgeWalkFinal.lean) also handles several defects and distances measured along walks within the region.

## Verify the proof

Use Linux, Bash, GNU coreutils, Lean 4.35.0 and a built Mathlib v4.35.0 with its dependencies. See [environment setup](lean/README.md). From the root of a fresh checkout run

~~~bash
sha256sum --quiet -c SHA256SUMS
bash lean/build.sh
~~~

The script creates a fresh output directory, checks the [module list](lean/modules.txt) in dependency order and compares the final axiom reports. The first 295 modules prove `fiveColorStrongSpatialMixing`. Nine more establish the additional estimates. The [clean rebuild](clean_build.txt) took 6 h 27 min 43 s on the test machine. The [archived sources](PC657-kernel.zip) unpack to the exact contents of `lean/`.

The [axiom reports](kernel_final_output.txt) list only `propext`, `Classical.choice` and `Quot.sound`. No proof uses `sorry`, `native_decide` or additional axioms. The modular build passed locally. A separate attempt to run the Physics Commons checker on a single-file adaptation timed out. There is no passing verdict from that checker. The [run log](log.md) documents the single-file input in `submission/` and both timeouts.

## Compare the registered statement

After the build, with Python 3 installed, run

~~~bash
bash research/check_statement.sh "$PWD"/lean/build.*/
~~~

If there are multiple build directories, pass the exact directory printed by the build. The script checks the pinned [problem reference](research/Challenge.lean.txt), which is kept as text and never imported. [StatementCheck.lean](StatementCheck.lean) defines the objects again in a fresh namespace and uses the final theorem directly. Lean also rejects two deliberate changes to the statement. See [the recorded results](statement_output.txt).

## Reading the proof

* [EdgeBudget](lean/EdgeBudget.lean) reduces joint mixing to a bound on the propagation of a changed boundary edge.
* [EdgeRefined](lean/EdgeRefined.lean) organizes the local cases. [EdgeWingLayers](lean/EdgeWingLayers.lean) decomposes each outer weight into three simpler vectors.
* [EdgeHybridBound](lean/EdgeHybridBound.lean) handles the last degree profile. [EdgeHybridTarget](lean/EdgeHybridTarget.lean) assembles the implication from five finite tests.
* [EdgeFinal](lean/EdgeFinal.lean) supplies the five proofs and concludes the registered theorem.

Run `bash paper.sh` with Pandoc and pdfLaTeX to rebuild the paper.

## Credits

Grigory I. Rubtsov | Institute for Nuclear Research of the Russian Academy of Sciences | https://orcid.org/0000-0002-6106-2673 | rgbeast | solver

GigaChat 4 708B (cloud.ru) conducted the initial investigation, selected PC-657, analyzed solution #563, started the Lean formalization and proposed the singleton auxiliary theorem. OpenAI Codex GPT-6 developed the subsequent proof, formalization, finite reductions, verification tools and manuscript. [Redacted research excerpts](trace/README.md) document the shared history.
