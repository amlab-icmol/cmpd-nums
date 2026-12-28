# cmpd-nums

Typst package for compound numbering and label management in chemistry
documents:
- Build **bold compound numbers** and **sub-labels** for your text
- Replace ##key## placeholders in SVG figures
- Use the same YAML dictionary file to store compound keys and values (to coordinate across documents like manuscript and its Supplementary Information).

The placeholder syntax and parameter names match reshikist's compound-dictionary label replacement, so one dictionary drives both packages.
**bold** compound numbers and **sub-labels** in text, and configurable `##key##`
placeholder replacement in SVG figures.

## Instructions
See [README.md](typst-universe/README.md)

## Repository layout

- `typst-universe/` — the public package: manifest (`typst.toml`), entrypoint
  (`lib.typ`), `README.md`, licenses, `CHANGELOG.md`, and `examples/`. This is
  the folder submitted to [typst/packages](https://github.com/typst/packages)
  for publication on Typst Universe (it lands at
  `packages/preview/cmpd-nums/<version>/`).
- Everything else at the repository root is development scaffolding.

## Development

Test the package locally before publication:

```bash
# deploy the public folder as a local package (macOS path; Linux uses
# ~/.local/share/typst/packages/local/)
ver=$(grep '^version' typst-universe/typst.toml | sed -E 's/.*"(.*)"/\1/')
dst="$HOME/Library/Application Support/typst/packages/local/cmpd-nums/$ver"
mkdir -p "$dst" && cp -R typst-universe/. "$dst/"

# then compile anything that imports "@local/cmpd-nums:$ver", e.g.:
cd typst-universe/examples
typst compile example.typ   # (swap the @preview import for @local locally)
```

Public API and usage: see `typst-universe/README.md`.

## License

MIT OR Apache-2.0 — see `typst-universe/LICENSE`.
