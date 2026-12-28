# Changelog

## December 28, 2026

We closed the hosted demo and stopped releases. You can still install version 0.1.2 and [run the demo locally](README.md#run-the-demo-locally).

## 0.1.2

Changing a saved snapshot now runs the matching test. The command and preview
select every test if they can't match the snapshot to a test file.

## Demo update · December 27, 2026

The [demo](demo/index.html) keeps the test count in
view on phones. Switch between the [phone checklist](docs/phone.png) and the desktop
diagram without losing your selections. That demo update shipped with 0.1.1.

## 0.1.1

The command now selects every test when a file moves or disappears. Previously, a test
that still imported the missing file could be skipped, letting a broken build pass.
The preview uses the same rule. See the [command tests](test/cli.test.ts).

## 0.1.0

First release.

- `vitest-touched` runs every test that imports a changed file, every test that reads the disk or
  runs commands, and the whole suite when a shared file changes or it can't tell what changed.
- Finds what changed from `--base`, `GITHUB_BASE_REF`, origin's default branch or a pull request's
  merge commit.
- `--dry-run` prints what would run, grouped by reason.
- Extra rules through a `vitestTouched` key in package.json or flags.
- `plan()`, the pure planning function, is exported for your own tests.
