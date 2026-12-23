# François Bernabe

**Local-first AI tooling in Rust.** Small tools that run on my machine, cost nothing, and keep the data where it belongs: with the user.

[ORCID 0009-0000-1482-3137](https://orcid.org/0009-0000-1482-3137)

---

## [ANIMA Studio](https://github.com/MrFelt0385/anima-studio) — a living, verbatim-first memory for AI assistants

A local, single-user memory engine for AI agents: **Rust core**, `anima` CLI, Tauri desktop app.
The journal is the truth; every index is disposable. No LLM in the core, no API key, no network — MIT.

A long-running project can be picked up again without being told its goal or state, because memory is
organised by topic (a Markdown vault), facts are born with a proof status, and the verbatim is what
gets remembered.

- Stage-0 bench (LongMemEval_S, 500 questions, no LLM, 2–7 s): recall **0.758 / 0.920 / 0.956 / 0.970 / 0.976**
  with words, and **0.832 / 0.932 / 0.962 / 0.972 / 0.986** with 4-grams (k = 1 / 3 / 6 / 9 / 18).
- Every experiment — including the ones that failed — is recorded in
  [`docs/RESEARCH.md`](https://github.com/MrFelt0385/anima-studio/blob/main/docs/RESEARCH.md).

Its Hermès plugin (`anima-memory`, the prototype, now archived) ships as a thin shell on the Hermès Plugin SDK.

## Other things I build

- **[ecran-live](https://github.com/MrFelt0385/ecran-live)** — fully local screen understanding in Rust: pixel analysis in 0.023 s, a quantized 3B VLM in 0.51 s within 2.3 GB RAM, cursor-intact AXPress clicks (macOS, 8 GB).
- **[Numeriscan](https://github.com/MrFelt0385/Numeriscan)** — native macOS document scanner in Rust (bundled SANE/genesys; tested on macOS 26.6.2 / Mac mini M1 with a Canon CanoScan LiDE 60).
- **[mlxcel](https://github.com/MrFelt0385/mlxcel)** — LLM/VLM inference runtime and server for Apple Silicon / NVIDIA CUDA devices.
