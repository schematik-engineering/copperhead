# copperhead

[Schematik](https://www.schematik.io)'s fork of [copperheadhq/copperhead](https://github.com/copperheadhq/copperhead), a CLI agent that designs, edits, and verifies KiCad schematics and PCBs from natural language.

## Usage

Requires Node.js 20+, [KiCad](https://www.kicad.org/) 8+ with `kicad-cli` on `PATH`, and an LLM backend (Codex CLI, Claude Code, Cursor Agent CLI, or `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`).

```bash
npm install -g copperhead
copperhead doctor
```

Or run `./install.sh` from a local clone.

- `copperhead create`: generate a new KiCad project from a brief (spec, schematic, layout, Gerbers, firmware scaffold).
- `copperhead do "<change>"`: edit an existing KiCad repository and run `kicad-cli` ERC/DRC checks.
- `copperhead check`: run offline ERC/DRC validation with no LLM calls.

Full specification: [openspec/specs/SPEC.md](openspec/specs/SPEC.md). Upstream docs: [docs.copperhead.sh](https://docs.copperhead.sh).

## Links

- [Schematik](https://www.schematik.io)
- [YouTube (@schematik-workshop)](https://www.youtube.com/@schematik-workshop)
- Upstream: [copperheadhq/copperhead](https://github.com/copperheadhq/copperhead)
- License: [LICENSE](LICENSE)
