# Version history

`index.html` is the app — it is the file Vercel serves, and the only file that
should change when the app changes.

Every earlier version is reachable as a git tag. This project used to keep ten
near-identical copies of the file (`index_v1.html` … `taskflow_cosmic_redesign
v8.html`); those copies are archived in `_archive/originals/` and no longer
needed for day-to-day work.

## Tags

| Tag | Version | Where it lives |
| --- | --- | --- |
| `index-v1` | earliest prototype, different math | synthetic checkpoint * |
| `index-v2` | first complete calculator, 8h + 1h break | real commit `db137a5` |
| `cosmic-original` | first cosmic redesign | real commit `9ae2698` |
| `cosmic-v2` | | real commit `e5c63ee` |
| `cosmic-v3` | | synthetic checkpoint * |
| `cosmic-v4` | added the Rate calculator view | real commit `ac875a3` |
| `cosmic-v5` | last version with unlimited meeting/training entries | real commit `20d6f45` |
| `cosmic-v6` | introduced the one-row-per-activity regression | synthetic checkpoint * |
| `cosmic-v7` | v8 without the per-row "Target rate" line | real commit `11f33f0` |
| `cosmic-v8` | current app | real commit `ef359dd` |

\* These three versions were saved locally but never pushed to GitHub, so no
pinpoint commit existed for them. Each tag points at a checkpoint commit that
holds that exact file as `index.html`. They behave the same as the others; the
only difference is that they hang off `main` rather than sitting inside it.

## Rolling back

Preview without changing anything:

```powershell
git show cosmic-v5:index.html > "$env:TEMP\v5.html"
```

Roll back for real, then decide:

```powershell
git restore --source=cosmic-v5 index.html
git diff                      # confirm what changed
git restore index.html        # undo, back to the latest commit
```

If the rollback is what you want, commit and push it — Vercel redeploys from
`main` automatically.

## Everyday workflow

```powershell
git add -A
git commit -m "what changed"
git push
```

No more `v9.html` copies. To bookmark a good state permanently:

```powershell
git tag release-1
git push origin release-1
```

## Archive

`_archive/originals/` holds the ten original files under their old names. It is
git-ignored and safe to delete — every version in it is already a tag.
