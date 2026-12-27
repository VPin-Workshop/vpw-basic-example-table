# VPW Basic Example Table

A starting point for new VPin Workshop tables: VPW physics, Fleep sounds, and a playfield image showing a standard Stern lower-third layout. This repo is the pilot for developing VPW tables entirely on GitHub.

## What's in the repo

| Path | What it is |
| --- | --- |
| `table/` | The table as a VPX **pack folder**. Open this folder directly in VPX. |
| `tools/vpx-version.txt` | The VPX build the pack was last saved with. |
| `tools/validate_pack.py` | Sanity checks that run on every pull request. |
| `.github/workflows/` | `validate` (every PR) and `release` (on a version tag). |
| `CHANGELOG.md` | What changed in each version. |
| `CREDITS.md` | Who made what, and which license covers it. |
| `LICENSE`, `LICENSE-ASSETS.txt` | The full license texts. |

Keep the pack in `table/`. When VPX saves a pack folder it keeps hidden files such as `.git`, but it removes any other file at the pack's root, so repo files like this README must stay outside it.

## Requirements

- A recent **VPX 10.8.1 beta** that can open and save pack folders (see `tools/vpx-version.txt`). The pack format is still marked preliminary by the VPX team, so everyone should use the same build.
- Git (on Windows, [Git for Windows](https://git-scm.com/download/win) or GitHub Desktop).

## Working on the table

1. Clone the repo, or pull `main` if you already have it.
2. Create a branch for your task: `feature/<short-name>` or `fix/<short-name>`.
3. Open `table/` in VPX, make your changes, and **save back into the same folder**.
4. Check `git status` and the diff. Deleted parts should show up as deleted files.
5. Commit, push, and open a pull request. At least one other team member reviews it before it is merged.

Tips:
- Close VPX (or let the Live Editor reload) before switching branches or pulling.
- `table/table.json` and `table/script.vbs` are shared by everyone, so they are where merge conflicts happen. Keep pull requests small and merge `main` into your branch often.
- Two people should not edit the same image or sound at the same time. Git cannot merge binary files.

## Releases

1. In a pull request, bump the table version in VPX (Table Info), and add an entry to `CHANGELOG.md`.
2. After it is merged, tag `main` with the version, e.g. `v1.8`, and push the tag.
3. The `release` workflow builds `VPW Basic Example Table v1.8.vpz` and publishes a GitHub release.
4. The release manager builds the `.vpx` locally and attaches it to the release:
   `VPinballX -Convert "table" "VPW Basic Example Table v1.8.vpx"`

## Not in this repo

ROMs, `.ini` settings files and built `.vpx`/`.vpz` files are never committed (see `.gitignore`).

## License

The scripts are under the [MIT license](LICENSE). The sounds, images, models and other table content are under [CC BY-NC 4.0](LICENSE-ASSETS.txt): use them with credit, but not commercially. See [CREDITS.md](CREDITS.md) for the authors and any exceptions.
