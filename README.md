# Fource CUC Core

Fource CUC Core is a zero-runtime-dependency Python package for experimenting with Fource/CUC algebra, coherence and distortion measures, contradiction-based branching, a small CUC virtual machine, a text assembly compiler, and phase-layer neural-network prototypes.

**Project status:** research software / prototype. The implementation and tests document current behavior; they do not establish mathematical proof, scientific validation, safety for untrusted programs, or production readiness.

## Requirements

- Python 3.10 or newer
- No third-party runtime dependencies

## Install

From the repository root:

```bash
python -m pip install -e .
```

The package exposes the fource-cuc command-line program.

## Run a CUC assembly example

```bash
fource-cuc run examples/sensory_fusion.cuc
```

The command compiles and executes the source file, then prints the virtual-machine execution trace and the computed basin distortion spectrum.

The current assembly implementation recognizes these opcodes:

- LOAD — load one or more phasor pairs.
- COMPOSE — couple loaded carriers with a phasor.
- PROJECT — project amplitudes into configured bounds.
- BRANCH — partition carriers into contradiction basins.
- STABILIZE — iterate phase stabilization and calculate basin scores.
- SELECT — select the minimum-distortion basin.
- HALT — stop execution.

The parser and VM are a prototype. Do not treat the assembly language as a stable external format until its grammar, validation rules, compatibility policy, and resource limits are formally specified.

## Python API

The package exports the following main interfaces from fource_cuc:

### Algebra

- Phasor — amplitude/phase carrier with a running phase-memory representation.
- UnifiedCoherenceScore — combines the current implementation's knowledge, temporal, phase-group, and contradiction components.
- wrap_phase
- distortion_energy
- coherence_from_distortion
- kuramoto_order
- fuse_group
- branch_contradictions
- coa_star
- select_min_distortion_branch

### Virtual machine and compiler

- CUCInstruction
- CUCVirtualMachine
- compile_cuc_source
- execute_cuc_source

### Neural prototypes

- CUCPhaseLayer
- CUCDeepNetwork

Example:

```python
from fource_cuc import Phasor, fuse_group

carriers = [
    Phasor(0.95, 0.10),
    Phasor(0.90, 0.15),
    Phasor(0.92, 0.12),
]

fused, phase_coherence = fuse_group(carriers, beta=2.0)
print(fused)
print(phase_coherence)
```

## Run tests

```bash
python -m unittest discover -s tests -v
```

The repository CI currently runs this test suite on Python 3.10, 3.11, and 3.12, then executes the example assembly program.

## Repository layout

```text
fource_cuc/
  algebra.py    Algebraic primitives and coherence/distortion calculations
  compiler.py   Text assembly parser and compiler
  vm.py         CUC instruction set and virtual machine
  neural.py     Phase-layer and deep-network prototypes
  cli.py        Command-line interface
examples/
  sensory_fusion.cuc
tests/
  test_fource_cuc.py
docs/
  Browser-based documentation and interactive demonstrations
```

## Important limitations and review areas

- The numerical API currently needs a systematic finite-value and boundary-condition audit. Do not assume all entry points reject NaN or infinities.
- The assembly parser is intentionally small and is not yet a formally versioned language specification.
- The VM does not currently advertise a sandbox or resource quota for untrusted programs.
- The neural components are experimental implementations; their names and test behavior do not establish biological equivalence or general learning capability.
- The coherence and distortion functions implement specific formulas in algebra.py; their mathematical interpretation and parameter choices require independent review.
- This repository has overlapping concepts with fource-md-kernel. Canonical ownership and cross-repository conformance must be established explicitly rather than inferred from similar names.

## License

Apache-2.0. See LICENSE.
