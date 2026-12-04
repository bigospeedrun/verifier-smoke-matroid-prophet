# Notice

This repository is the maintainer smoke fixture of the matroid prophet route of
https://github.com/bigospeedrun/verifier (issue #249). It holds one package in the layout that the verifier
reads: `Submission.lean` and `Submission/`.

## Source

Max Petersen (GitHub account mvp593), with OpenAI Codex assistance:
https://github.com/mvp593/math, branch `matroid-prophet-verifier`, commit
`01e3b98c1278d04fc6d9bc0b2b9fa7c7c2633fcf`, the package root. The package formalizes the one-sample
matroid prophet inequality at an exact fraction (the earlier leaderboard fraction times 262142/262121), following
Qiuyu Chen's proof, which uses OpenAI's construction and Ryan Shea's refinements; darkhipo (MultiAgency swarm)
published the earlier exact fraction. The files under `Submission/OAI/` are the Lean development of the
bottlebrushes snapshot (https://github.com/bottlebrushes/math at `b20ff915be8962902ea0ce000f4cf284fd8743fa`) of
OpenAI's Lean library (https://github.com/openai/math at `4eaee87548250b2682affda7d05d947c05554bae`),
Apache-2.0, see `OAI-LICENSE`. The files under `Submission/TightCorner/` are Max Petersen's.

## License

Max Petersen's original contributions to the package are licensed under Apache-2.0: `LICENSE` and
`MAX-NOTICE.md` are the files `LICENSE` and `NOTICE.md` of the package, copied byte for byte from commit
`01e3b98c`. He also gave permission to copy the package for the public smoke test
(https://github.com/bigospeedrun/verifier/issues/249#issuecomment-7424902823). The copied OpenAI files keep their upstream license (`OAI-LICENSE`). The scalar certificate of
darkhipo keeps its license and notice (`DARKHIPO-LICENSE`, `DARKHIPO-NOTICE`, files of
`reference/matroid-prophet-tight-corner-352d725190832358c125dca80350d7baa899317d/` of the package). No file of
that directory is used by the Lean code of this fixture. The links of `MAX-NOTICE.md` point into the layout of the package.

## Changes (done by a script, text only; nothing was built or run when this commit was made)

Only the 200 Lean modules in the import closure of the package's `Submission.lean` were converted; 23 modules that
`Submission.lean` does not import were left out (among them `TightCorner/RecordAudit.lean`, which has a `run_cmd`).

1. Every file `X.lean` of the package moved to `Submission/X.lean` (`TightCorner/...` to `Submission/TightCorner/...`,
   `sources/bottlebrushes/lean/OAI/...` to `Submission/OAI/...`). The package's `Submission.lean` stays at the root.
2. In the moved files, the module of a moved file in an `import` line got the prefix `Submission.`.
   `TrustedStatement.lean` became `Submission/MatroidProphetStatement.lean`, byte for byte (no `private`; it is
   the same file as `challenges/other-matroid-prophet/Statement.lean` of the verifier). `SubmissionControls.lean`
   became `Submission/Controls.lean`.
3. `Submission/OAI/Probability/MatroidProphet/Model.lean` is the file of the package. Compared with OpenAI's
   `lean/OAI/Probability/MatroidProphet/Model.lean`, Max Petersen changed it: it imports the trusted statement
   (`import Submission.MatroidProphetStatement` here) and omits the first section of definitions (through
   `OneSampleChallenge`), which the statement now provides. It also has the definition `HiddenVectorChallengeSharp`
   (constant `2⁻³⁸`), which OpenAI's file lacks; that definition came with the bottlebrushes snapshot, not from Max
   Petersen. Apache-2.0 section 4(b): this is a modified file. We did not change it.
4. Not moved: `README.md`, `NOTICE.md`, `lakefile.toml`, `lake-manifest.json`, `lean-toolchain`, the audit scripts and
   logs, `reference/` and `improved_fraction.txt` of the package (the verifier does not read them).
