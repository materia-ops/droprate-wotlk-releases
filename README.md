# DropRate for WoW 3.3.5a — releases

Code-free mirror: every release here is published automatically by the
private source repo's CI, signed with the realm release key.

**Players don't need this page.** Materia Core installs and updates
DropRate automatically, verifying every download against its pinned
realm release key before installing.

Manual verification of any release:

```
sha256sum -c SHA256SUMS
openssl dgst -sha256 -verify release-key.pub -signature SHA256SUMS.sig SHA256SUMS
```

(`release-key.pub` is the shared realm release key, committed in this repo,
as `tools/release-key.pub` in the source repos, and pinned inside Materia
Core. SHA-256 of the key file:
`486c1a237944ea9c7341eff0956dca5898b5502f48a8bc96126fc889af9b6b49`.)
