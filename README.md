Download and extract DIRAC-MAXWELL-P2-v1.0.0.zip before following the steps below. The outer SHA256SUMS checks the ZIP. The inner manifest checks its contents.

# When adaptive sensing changes minimax demand

Verification package v1.0.0 for [Atsuo Sadahiro, Hexagon 2612.04524v1](https://hexagonmath.org/2612.04524v1). [ORCID](https://orcid.org/0009-0007-0245-0426)

The paper compares minimax-regret purchase probabilities under fixed and adaptive sensor selection. This archive reproduces finite numerical checks, including bounds on the purchase gap. The asymptotic arguments require the mathematical proofs in the paper.

Archived release: [Zenodo 10.5281/zenodo.25460184](https://doi.org/10.5281/zenodo.25460184)

## Reproduce

Extract the ZIP. From the directory containing this file, use Python 3.9 or later with the standard library and assertions enabled. Tested with CPython 3.12.16.

```sh
sha256sum -c SHA256SUMS
cd src/anc
python3 -EB replay.py
python3 -EB check55.py
python3 -EB peak66.py
```

The first Python command runs nine checks. The other two run separately. Compare standard output with the corresponding text files at the archive root. The CSV files must remain beside the scripts. See the reproducibility section of src/main.tex for the mapping between calculations and claims.

## Provenance and reuse

The 17 files under src are unchanged from the submitted ZIP (SHA-256 52ac66a86d1e47e42c9a0cba98c83e7e10fea86bf605b409d461a1b938fdc1b8). The three output logs and checksum manifest were generated for this release. The paper discloses substantial use of ChatGPT and the extent of author review.

© 2026 Atsuo Sadahiro. Distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as for the submitted files. Credit the author, link the license and indicate changes.
