<div align="center">
  <a href="https://spellwake.com">
    <img src="https://app.spellwake.com/logo.svg" alt="Spellwake" width="80" />
  </a>
  <h1>Spellwake</h1>
  <p>
    An unofficial digital tabletop for Magic: The Gathering.<br />
    Play any card in Open Play, or collect, trade, and compete with zero pay-to-win.
  </p>
  <p>
    <a href="https://spellwake.com"><strong>Website</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://app.spellwake.com"><strong>Play Now</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="https://github.com/Spellwake/spellwake"><strong>Source Code</strong></a>
  </p>
  <p>
    <img src="https://raw.githubusercontent.com/Spellwake/spellwake/badges/card-support-ast.svg" alt="Parser Strict Parse" />
    <img src="https://raw.githubusercontent.com/Spellwake/spellwake/badges/card-support-engine.svg" alt="Rules Engine" />
    <img src="https://raw.githubusercontent.com/Spellwake/spellwake/badges/rules-engine-benchmarks.svg" alt="Rules Benchmarks" />
  </p>
</div>

## Architecture

- **Deterministic Rust Rules Engine:** Full Oracle text parser and rules engine compiled to native Rust and shared across web and desktop.
- **Postgres 17 / Supabase API:** Row-level security, transactional matchmaking, sealed economy, trades, leagues, and replays.
- **Three.js WebGL2 Tabletop Client:** Shared React + TypeScript + Tauri application for browser and desktop.

---

<p align="center">
  <sub>Spellwake is an independent project and is not affiliated with, endorsed, or sponsored by Wizards of the Coast.</sub>
</p>
