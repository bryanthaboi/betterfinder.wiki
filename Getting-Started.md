# Getting started

A package contains `manifest.json`, assets and optionally one entry script. Start in a scratch directory with the local CLI; no dependency download is needed.

```sh
swift run --package-path Packages/ModValidation betterfinder-mod scaffold alice.first-mod --language bfscript --template column --out /tmp/alice.first-mod
swift run --package-path Packages/ModValidation betterfinder-mod validate /tmp/alice.first-mod --json
```

Commands shown here run from the betterfinder checkout. With an installed CLI, replace the Swift prefix with `betterfinder-mod`.

Choose `bfscript`, `ts` or `js`. Templates are `column`, `sidebar`, `toolbar`, `panel`, `preview`, `command`, `theme`; sidebar and theme scaffolds are data-only regardless of language. For a scripted sidebar location, start from [Recent Downloads](https://github.com/bryanthaboi/betterfinder/blob/main/examples/recent-downloads/README.md).

## Validate before loading

Inspect every diagnostic, including warnings and `checks`. Static CLI validation currently uses a non-running dry-run adapter: exit 0 can coexist with `dryRun: notRun` and an unusable receipt. `--strict` also fails for incomplete required checks. Static success alone does not authorize enablement.

## Load unpacked

The host supports `ModHostController.install(from:developer:true)` with developer mode enabled. It stages an immutable snapshot, runs preflight, and requires native grant approval before enablement. Choose only scratch files or narrowly scoped roots. Do not copy files directly into the immutable Mods store.

The current Settings pane has Browse and Installed, not a Development tab or Load Unpacked button. This step needs the app's developer integration; the CLI has no `load` command. Until that integration is exposed, use the host API from a development harness and retain the native approval flow. See [ModHost](https://github.com/bryanthaboi/betterfinder/blob/main/Packages/ModHost/README.md).

## Hot reload

After an edit, validate again. The host's `reload(id:from:)` API stages and validates a replacement generation; failure retains the previous working generation. An automatic file watcher or reload UI is not established by this guide. Disable the test mod when finished; confirm its contributions disappear.

## Package

```sh
swift run --package-path Packages/ModValidation betterfinder-mod package /tmp/alice.first-mod --out /tmp/alice.first-mod.bfmod
```

The reproducible archive has a SHA-256 and adjacent receipt JSON. Packaging can succeed without a runtime dry run; inspect the receipt before distributing. Keep the archive outside the source directory. Continue with [publishing](Publishing-to-the-Mod-Index), [permissions](Permissions) and the [examples](https://github.com/bryanthaboi/betterfinder/blob/main/examples/README.md).
