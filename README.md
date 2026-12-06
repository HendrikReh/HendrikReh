### Apple Silicon Backgammon Suite

Building fast, native backgammon engines and study tools tailored for macOS on Apple Silicon (`arm64`).

| Project | Role | Stack | Links |
| --- | --- | --- | --- |
| **NeonDojo** | Native macOS desktop backgammon study & play app — match analysis, rollouts, position search, FSRS flashcards & Anki sync, and multi-engine play (`NeonGammon`, `GNUbg`, `TachiAI`, `PureTD`) | Rust · GPUI · SQLite | [Manual](https://hendrikreh.github.io/neondojo/) · *(private repo)* |
| [**NeonGammon**](https://github.com/HendrikReh/neongammon) | 24-NN cubeful backgammon engine (Open Sage fork) with multi-ply search, Monte Carlo rollouts, exact bearoff DB, and MLX GPU training | C++17 · Accelerate · Python · MLX | [Repo](https://github.com/HendrikReh/neongammon) · [Manual](https://hendrikreh.github.io/neongammon/) · [Releases](https://github.com/HendrikReh/neongammon/releases) |
| [**PureTD**](https://github.com/HendrikReh/puretd) | Backgammon AI trained via pure self-play RL (direct cube actions; fork of `alexstrehl/puretd`) with an embeddable Apple Silicon Rust engine (0–2 ply, match play, truncated cubeful VR rollouts) and NEON C-API backend | Rust · ARM NEON · Python · PyTorch | [Repo](https://github.com/HendrikReh/puretd) · [Paper (arXiv:2608.15146)](https://arxiv.org/abs/2608.15146) |
| [**gnubg-macos**](https://github.com/HendrikReh/gnubg-macos) | GNU Backgammon `1.08.003` fork with macOS build system improvements | C · macOS | [Repo](https://github.com/HendrikReh/gnubg-macos) |

### Other Public Projects

- [**BundleWalker**](https://github.com/HendrikReh/BundleWalker) — Local-first tool turning source bundles into cited, interlinked Markdown knowledge workspaces with immutable evidence.
- [**jam-converter**](https://github.com/HendrikReh/jam-converter) — Local FigJam converter for sourced Mermaid diagrams, Markdown, and draft ADRs.
