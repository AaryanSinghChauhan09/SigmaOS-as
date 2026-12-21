# SigmaOS-as

Models the AppStream component database: software components (desktop apps, runtimes, addons, fonts) with ids, names, summaries, categories, icons, launch commands, versions, licenses. Supports search, category browsing, and cache export — the metadata layer a software center / launcher queries. JSON persistence.

## Overview

`SigmaOS-as` — Models the AppStream component database: software components (desktop apps, runtimes, addons, fonts) with ids, names, summaries, categories, icons, launch commands, versions, licenses. Supports search, category browsing, and cache export — the metadata layer a software center / launcher queries. JSON persistence. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
