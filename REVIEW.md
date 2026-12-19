<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/big_vision

## What matters

- Review RESMP-DEV/big_vision as the source of truth for the official codebase used to develop Vision Transformer, SigLIP, MLP-Mixer, LiT and more.
- The codebase exists to reproduce published research results, not to accept non-trivial contributions.
- Core code under `big_vision/` stays fully functional; project-specific code lives in the `.../proj/...` namespace and may lag core.
- Models, evaluators and preprocessing operations live in their corresponding subdirectories and should keep compatible APIs for reuse.
- Every configuration file carries a top-of-file `COMMAND` comment with expected runtime and results.
- Training jobs resume from the last saved checkpoint when the correct `--workdir` is provided.

## Blocking

- A change to a configuration file that drops its top-of-file `COMMAND` comment.
- A change to a trainer that stops resuming from the last saved checkpoint with the provided `--workdir`.
- A change under `.../proj/...` that edits core `big_vision/` without a note in the PR body naming the project commit it was validated against.
- A change to a model, evaluator or preprocessing module that breaks the compatible API another project reuses.

## Accepted

- Do not flag project-specific code under `.../proj/...` for lagging core; the README states timely updates of project-specific code cannot be guaranteed and provides last known commits.

## Severity calibration

- **critical:** Data loss, a credential or private data leaking, a guard bypassed.
- **high:** A contract the repository depends on is broken.
- **medium:** A real gap that does not break the contract: a missing test, a missing co-change.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- The README names no test command; the PR body records the exact command run and its exit code.
