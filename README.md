# Contacts and Directed Bandwidth for Quantum LDPC Decoding at a Fixed Deadline

Download the two evidence archives for [release v1.0.0](https://github.com/jk6k/qldpc-seam/releases/tag/v1.0.0) below. GitHub's automatically generated *Source code* archives contain only this README.

- Choose [finite_certificates.zip](https://github.com/jk6k/qldpc-seam/releases/download/v1.0.0/finite_certificates.zip) to check the BB36 and HGP50 certificates with Python 3.10+ and `z3-solver`. This three-file companion runs without synthesis tools.
- Choose [replay.zip](https://github.com/jk6k/qldpc-seam/releases/download/v1.0.0/replay.zip) for the larger package (finite records, selected proof fixtures, and RTL files).
- Download [SHA256SUMS](https://github.com/jk6k/qldpc-seam/releases/download/v1.0.0/SHA256SUMS) for SHA-256 checksums.

The checks cover finite instances. The manuscript and supplement give the asymptotic proofs. Keep Python assertions enabled (no `-O`). Both default commands were tested with Python 3.15 and Z3 5.4.1.

## Verification

In the download directory, verify checksums, unpack into separate new writable directories (both contain `verify.py`), and run default checks in subshells.

```sh
shasum -a 256 -c SHA256SUMS
unzip finite_certificates.zip -d finite_certificates
unzip replay.zip -d replay
(cd finite_certificates && python3 -B verify.py)
(cd replay && python3 -B verify.py)
```

Inside `replay`, the default runs finite checks and proof fixtures. Append `--inventory` for consistency and bound arithmetic only, or `--rtl` to also repeat simulation and synthesis. The RTL checks require the recorded tool versions and look for `iverilog` and `vvp` (Icarus Verilog 13.0) and `yosys` (Yosys 0.65) on `PATH`.
