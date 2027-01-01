---
name: quantum-error-correction-syntax
description: Use when changing, reviewing, or validating this repository’s manual QDK syntax-only consumer for the quantum-error-correction validator, or explaining what its checks do and do not prove.
---

# Quantum error-correction syntax consumer

This repository is a **manual QDK syntax-only consumer** of the `quantum-error-correction-syntax` validator. Its README identifies the upstream Q# file as `WINDOWS-AI-QUANTUM-AGENT/ALGORITHMS/error_correction/ErrorCorrection.qs`, fixed at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. The documented check is intended to load/compile the Q# file syntactically in an isolated project; it does not execute operations or establish quantum results, Azure Quantum compatibility, or QPU/hardware validity.

## When to use

- Editing or reviewing the consumer workflow, validator reference, or syntax-check setup.
- Determining whether a proposed change preserves the repository’s syntax-only validation role.
- Explaining validation evidence, limitations, or a request related to performance.

## Workflow

1. Read the repository README and the specific top-level workflow/configuration files involved before changing anything. Use their actual names, versions, paths, and commands; do not infer undocumented APIs or setup.
2. Keep changes confined to this consumer’s integration and its documented syntax-check purpose. Confirm any upstream reference or validator version against the repository’s current documentation/configuration rather than silently replacing the recorded commit. The README says the caller is restricted to `workflow_dispatch` and that `@main` is provisional until the owner publishes the version with 15 IDs; treat those as documented caveats and verify current files before describing them as current behavior.
3. For syntax-only requests, use only the existing documented/static validation path. If no runnable setup is documented or available, inspect the relevant configuration/source references and state that execution was not performed; do not invent a command.
4. Do not run Q# operations, quantum simulations, cloud jobs, or hardware/QPU workloads as proof of this syntax check. If asked for benchmarking or performance analysis, first clarify or verify a non-invasive, documented method; avoid expensive or hardware-affecting workloads unless explicitly requested.
5. Report the files changed, the exact checks performed and their outcomes, and limitations. Clearly separate syntax/static evidence from runtime, algorithmic, quantum-result, service, and hardware validation. Note unverified upstream publication or Actions status when relevant.

## Boundaries

Do not claim that syntax compilation proves an error-correction algorithm works, produces correct results, runs on Azure Quantum, or is valid on quantum hardware. Do not broaden the task into an algorithm rewrite, benchmark, or execution workflow unless explicitly requested. Distinguish documented intent from checks actually run and results actually observed.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
