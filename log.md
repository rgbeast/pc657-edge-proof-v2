# PC-657 · Development and verification record

Times are UTC. The [research excerpts](trace/README.md) include the initial investigation, unsuccessful approaches and the development of the proofs.

## 16–17 December 2026

GigaChat 4 708B (cloud.ru) investigated candidate problems, selected PC-657, analyzed #563, began the Lean development and proposed the singleton lemma. OpenAI Codex GPT-6 continued the formalization and developed the two-generation coupling and the common mixture of local counts. The [first paper](https://github.com/rgbeast/pc657-edge-proof/blob/23f0580f189630b682d9464da7961266f0c11048/edge_proof.pdf) records the proof behind [#2926](https://github.com/OpenRSI-Foundation/physics-commons/issues/2926).

## 18 December 2026

The new proof addresses the finite inequalities inside Lean. After the reductions for one and two children and the first groups of triples, seven keys remained. Five families of proofs cover these keys. For the final degree profile, the proof combines bounds for decomposed weights with direct tests for the compatible original weights. See [the paper](edge_proof.pdf), Section 5. The staged modular build yielded the unconditional target and the extension to several defects.

The Physics Commons checker accepts a single Solution.lean up to 2,000,000 bytes. Running `python3 research/official_single.py` on the archived sources produces the [single-file adaptation](submission/Solution.lean). The script combines modules through EdgeFinal and groups kernel reductions into larger proofs. SHA-256 is `2ea9501d662fa93a007d10ac05911a2c33d537b456def1f4cef07a78fe2e84ac`. This adaptation has no completed compilation result. The [default run](check_output.txt) timed out after 1,800 seconds.

## 19 December 2026

The [extended run](check_output_12h.txt) on the same input timed out after 43,200 seconds with substantial swap use on a host with 3.8 GiB RAM. To reproduce either run set VERIFIER to the upstream PC-000657/tests/verifier directory in the Physics Commons environment.

~~~bash
env -u LEAN_CHECK_TIMEOUT python3 -I "$VERIFIER/check.py" "$PWD/submission"
LEAN_CHECK_TIMEOUT=43200 python3 -I "$VERIFIER/check.py" "$PWD/submission"
~~~

The separate [clean modular build](clean_build.txt) ran from 09:23:52 to 15:51:35. All 304 modules compiled using Lean 4.35.0 with prebuilt Mathlib. The two final reports matched the archived logs. The [statement check](statement_output.txt) used only the fresh project objects and accepted the theorem against definitions recreated from the registered statement. Lean rejected both altered statements. See the [reproduction instructions](README.md).
