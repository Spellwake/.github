# Spellwake

An unofficial digital tabletop for Magic: The Gathering. Play any card in Open Play, or collect, trade, and compete with zero pay-to-win.

- **Website:** [spellwake.com](https://spellwake.com)
- **Web App:** [app.spellwake.com](https://app.spellwake.com)
- **Source:** [Spellwake/spellwake](https://github.com/Spellwake/spellwake)

## Architecture

- **Deterministic Rust Rules Engine:** Full Oracle text parser and rules engine compiled to native Rust and shared across web and desktop.
- **Postgres 17 / Supabase API:** Row-level security, transactional matchmaking, sealed economy, trades, leagues, and replays.
- **Three.js WebGL2 Tabletop Client:** Shared React + TypeScript + Tauri application for browser and desktop.

---

*Spellwake is an independent project and is not affiliated with, endorsed, or sponsored by Wizards of the Coast.*