# betterfinder-mod CLI

```text
betterfinder-mod 1.0.0

usage: betterfinder-mod <command> [options]

commands:
  validate <path> [--json] [--strict] [--host-version x.y.z] [--api-version x.y.z]
      Run the shared preflight on a mod folder or .bfmod archive. Exits 1 when any error is reported;
      --strict also exits 1 when a required check did not run (for example the dry run).
  scaffold <id> [--language bfscript|ts|js] [--template column|sidebar|toolbar|panel|preview|command|theme] [--out dir]
      Create a mod that passes validate. Defaults: --language bfscript, --template command, --out ./<id>.
      sidebar and theme are data-only and ignore --language.
  package <path> --out <file.bfmod>
      Validate, then write a reproducible archive, its sha256 and <file>.receipt.json.
  docs --out <dir>
      Write the wiki pages (API, manifest, diagnostics, CLI, getting started) and betterfinder.d.ts.
  dts [--out betterfinder.d.ts]
      Write the editor declarations for the virtual betterfinder module (stdout without --out).
  index-entry <path> --repo <github url> --release-url <url> [--commit sha] [--tag tag] [--key-id id]
              [--signature base64] [--summary text] [--categories UI,THEME,...] [--tags a,b] [--out file]
      Generate the mod index meta.json for a release (stdout without --out).
  version [--json]
      Print tool, validator, API and toolchain versions.
  help
      Show this text.
```
