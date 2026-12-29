# Rattle on arm64 Linux and Mac

Anthropic's [Rattle](https://github.com/anthropics/rattle) builds programs for x86-64 Linux only. These are the
scripts we used to build it for arm64 Linux and Apple-silicon Macs from the public fork
[qubitpage/rattle-windows](https://github.com/qubitpage/rattle-windows), with our own upstream compiler and
none of the fork's binaries, plus a fix to its translator (`deploy/rattle/arm64-translator.patch`).

**Unofficial, and without a prover:** the arm64 kits compile and optimise but cannot check proofs; check proofs
with the x86-64 kit. Their incremental mode currently emits Linux programs; a fix is in progress.

- Built kits, validators, the Mac prebuilt standard library and checksums: [the public bucket](https://huggingface.co/buckets/miguelemosreverte/mr-pinpin-archive/tree/rattle/3237c1496bb7566637d2bacf51c67d8c984d4e56) (`SHA256SUMS`, `BUILD.md`, `mac-v1/`).
- `deploy/rattle/BUILD.md`: machines, toolchain versions, commands, time and cost.
- `deploy/rattle/mac-cache/`: one-command install of the Mac compiler with prebuilt libraries (`install.sh`), and `rattle-mac`, a build helper that reuses them.
- `check-kit.sh`, `check-validator.sh`: what each kit had to pass before it was published.

Apache-2.0, like Rattle.
