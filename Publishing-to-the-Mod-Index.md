# Publishing to the mod index

Keep source, assets and license in your own repository. The [index repository](https://github.com/bryanthaboi/betterfinder-mod-index) contains metadata only. Nothing in this guide publishes automatically.

1. Validate your source and run visible-effect tests in a scratch window with the actual host. Review permissions, asset provenance and private data. Keep editor files and build output out of the archive.
2. Package with `betterfinder-mod package ./my-mod --out /tmp/my-mod.bfmod`. Save the archive SHA-256, byte count and receipt. Do not treat a skipped dry run as a passing runtime check.
3. Create an immutable release tag pointing to the reviewed source commit in your repository. Upload the exact `.bfmod` bytes, license and test evidence. Record the full commit and artifact URL.
4. Sign ModKit's canonical `{id,version,sha256,api,app}` payload using your author Ed25519 key. Keep private keys outside the mod. Record the author public-key ID and detached base64 signature. The CLI does not supply a signing command.
5. Run `index-entry` against the exact release archive, supplying repo, artifact URL, tag, commit, key ID and signature. Inspect its output rather than trusting defaults. Save it as `mods/<author>.<name>/listing.json` in your index contribution. CLI help's `meta.json` wording is older than the index's `listing.json` layout.
6. Submit a PR containing only your listing and optional review icon/screenshots. Explain every permission, license/source provenance, exact release/hash/key, test results and visible behavior. Do not submit generated feed/signature edits.

```sh
betterfinder-mod index-entry /tmp/my-mod.bfmod   --repo https://github.com/OWNER/REPO   --release-url https://github.com/OWNER/REPO/releases/download/v1.0.0/my-mod.bfmod   --tag v1.0.0 --commit FULL_40_CHARACTER_COMMIT   --key-id AUTHOR_KEY_ID --signature BASE64_SIGNATURE   --categories WORKFLOW --out /tmp/listing.json
```

Replace every uppercase placeholder. A first author key requires maintainer review; key changes need old-key endorsement or another review. Index signing and author signing establish provenance, not safety. Maintainers verify artifact bytes, author identity, manifest/listing compatibility and full preflight before promotion.

The sibling index CONTRIBUTING currently asks for `validate archive --listing listing.json`; the inspected CLI does not accept `--listing`. That integration needs the validator owner before submission CI can complete; do not claim a listing has passed that unavailable check. Placeholder index examples are not installable releases.

See [permissions](Permissions), [CLI reference](CLI-Reference) and the index's [contribution instructions](https://github.com/bryanthaboi/betterfinder-mod-index/blob/main/CONTRIBUTING.md).
