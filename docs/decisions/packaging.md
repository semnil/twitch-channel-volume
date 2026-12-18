# Packaging decisions

> 日本語版は [packaging.ja.md](packaging.ja.md) を参照してください.

The current rules about the scratch directories and about what goes into the store package. The details are in `docs/design.md`, "Reserved names" and "Packaging selects by reference graph".

## `work/` and `.claude/` are ignored at the root only

- `.gitignore` names the two scratch directories as `/work/` and `/.claude/`, at the root only, and `node test.js` fails where the `/work/` line or the `/.claude/` line is missing, and where `work/` or `.claude/` is written without the leading slash.

## The package is selected by reference graph

- `pack.py` puts into the zip what the manifest reaches (`docs/design.md`, "Packaging selects by reference graph").
