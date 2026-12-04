# Contributing to OpenACME-PFM

Thanks for your interest! This project is open hardware + open software under **strong copyleft** licences — see [README.md](README.md#license).

## Before you start

- Read [docs/user-guide/safety.md](docs/user-guide/safety.md). This project works with **mains voltage**.
- Open an issue first for anything non-trivial, so we can agree on direction before you invest time.

## How to contribute

1. Fork the repository.
2. Create a branch: `git checkout -b feat/your-thing`.
3. Make your changes.
4. If you change behaviour, update the docs in `docs/`.
5. Run the relevant CI (see `.github/workflows/`).
6. Open a pull request and describe **what** and **why**.

## Conventions

- Public-facing content (docs, code comments, commit messages) is in **English**.
- Firmware: C/C++ built with **ESP-IDF** (`idf.py` / CMake) for `ESP32-S3` and `ESP32-S31`.
- Hardware: KiCad 10. Keep one KiCad project per board under `hardware/` (use Design Variants for optional population and `lib/` / PCB Design Blocks for shared circuitry).
- Document architectural decisions as ADRs in `docs/architecture/adr/`.

## Licence

By contributing, you agree that your contribution is released under the same licence as the component you touch (see `LICENSE`, `hardware/LICENSE`, `docs/LICENSE`).
