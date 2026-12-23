# skill-hk-us-institutional-concentration

[简体中文](README.md)

Build, compare, and validate institutional ownership structure panels for Hong Kong and US equities with PandaAI investor concentration, ranking, and shareholder-report APIs. Use for ownership breadth, top-holder dominance, HHI, controlling-holder risk, evidence confidence, or within-market institutional ownership screening.

## Usage

Read the [SKILL.md](SKILL.md) for the input schema, parameter choices, commands and expected outputs. Follow the examples in the [project guide](README.md) with data you are authorized to use. Verify timestamps, coverage, units and missing values before interpreting a result.

## Limitations

This community project supports research and education. Its results depend on data availability, assumptions and sample selection. Historical results cannot establish future returns. This is not investment advice.

## Restore bundled data

Run `python restore_data.py` from the root before using the full sample. The offline tool verifies SHA-256 and size, preserves the parts and refuses to overwrite a different local file.

## Distribution and maintenance

This distribution uses [GPL-3.0-only](LICENSE). Third-party data and dependencies retain their own terms. The QuantSkills release is maintained by [abgyjaguo](https://github.com/abgyjaguo).

[Runtime instructions for Cursor, Claude Code, Codex, Hermes and OpenClaw](agents/portable-loader.md)
