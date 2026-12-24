# corpora

> pinned snapshot of real-code corpora for the fuz ecosystem's language tools.

A data repo, not a package. It vendors the source of real-world projects — one
collection per upstream repo, every collection pinned at one roll-up commit — so that
a tool's benchmarks, conformance gates and PGO training all name one SHA and anyone
can reproduce their numbers with one clone. First consumer: [tsv](https://github.com/fuzdev/tsv).

Conventions and standing rules: the [fuz-stack skill](https://docs.fuz.dev/skills/fuz-stack).

## Where to look

- **Layout, what belongs in a collection, and how to refresh the snapshot**: ./README.md.
- **A field of `manifest.json`**: `Manifest` and `Collection` in `src/lib/manifest.ts`.
  `lock.json` is generated.
- **What a run writes, checks or removes**: the module comment of `src/lib/materialize.ts`.
- **Where a pinned commit is read from** (a sibling checkout, or a gitignored clone
  fetched at that commit): `src/lib/source.ts`.

Consumers point at `collections/<name>`, never at the repo root — the tree they walk
holds only corpus files.

## Commands

```bash
npm run materialize                 # rewrite collections/ + lock.json from manifest.json
npm run materialize -- --only kit   # one collection (repeatable); the others keep their lock entries
npm run materialize:check           # re-materialize in memory, compare byte for byte + lock; exit 1 on drift or a bad --only
npm run check                       # gro check: typecheck + vitest + gen + format; never reaches collections/
```

The `--` before a flag matters: without it npm takes the flag itself. `gro format` covers
`src/` and the root config files, so it never reaches `collections/`; never run `tsv format .`,
which would walk it.

`npm run materialize:check` is what CI runs (`.github/workflows/check.yml`), after `gro check`. It is also the
license gate: a collection whose license file or declaration does not read as its
manifest SPDX id fails inside it.

## Rules

- **Verbatim bytes.** `.gitattributes` declares `* -text`; no collection is ever
  formatted, and no ignore files live under `collections/` (a consumer's discovery reads
  the root's too, so the root `.gitignore` ends by re-including everything under `collections/`),
  so every tool's discovery sees every file. Never format a collection in place; copy
  it, or `git checkout --` it afterwards.
- **Materialized from git objects** — `git ls-tree -r <commit> -- <subpath>` lists, `git
  cat-file --batch` copies — filtered by the manifest's extension allowlist and excludes.
  Never from a directory walk of a live checkout, never from a consumer's own discovery.
  Symlinks are skipped (a snapshot holds bytes, not links); a subpath that matches no
  file fails, and so does a kept path that isn't UTF-8. A collection's `files` names upstream files kept whatever their extension
  — a module-type or config file a runtime reads to load the source as written, like the
  `package.json` whose `"type": "module"` makes Node read `.ts` as ESM, or an upstream
  attribution notice a license requires to accompany the code, like the `NOTICE.txt`
  crediting Apache-2.0 code a library ported; each must exist at the commit.
- **Code as people write it.** Upstream test fixtures are excluded by the upstream's
  own meaning, and so is a third-party bundle an upstream vendors into its tree (both
  spelled per collection in the manifest's `exclude`); conformance suites (test262, the TypeScript compiler's cases, wpt,
  Svelte's and prettier's test suites) do not belong here — consumers read those
  checkouts directly.
- **Redistributable only.** Every collection carries its upstream's LICENSE (or a
  generated note naming the upstream's `package.json` declaration) and must be
  permissive; the materializer refuses anything else.
- **No oracle verdicts.** What a formatter or parser says about these files stays in
  the consumer, keyed on the `collections/` tree id.
- **Refreshes are deliberate.** Nothing refreshes on a schedule. A changed byte under
  `collections/` moves the tree id consumers pin (`git rev-parse HEAD:collections`, or
  one collection's own), and each consumer whose id moved has to re-pin. A commit that
  leaves `collections/` alone moves nothing. The steps are in ./README.md § Refreshing.
