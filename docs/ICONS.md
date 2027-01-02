# The icons

The icon set is Hugeicons, the **free** set (Stroke Rounded), under the MIT License. Source:
<https://github.com/hugeicons/hugeicons> — 6,143 icons, 24×24, 1.5 stroke.

249 of the 286 files in `crates/rf-ui/assets/icons` are byte-identical to files in that set (checked 2027-01-02 by
comparing the path data of every file). The rest are the app's own drawings or come from another set; they are replaced
case by case, not in one sweep.

## The rule: the free set only

Only the free MIT set may enter this repository. **Hugeicons Pro may not.** Pro is 66,000+ icons in 11 styles at
$99 per seat per year, and its licence forbids handing the icons out as files:

> The icons must remain part of the End Product and must not be provided to users as separate, downloadable, or
> reusable icon files.

This repository is public, so a Pro icon committed here *is* a separately downloadable file, and every person who uses
the files in code needs a paid seat. Licence: <https://hugeicons.com/license-agreement>

The MIT notice for the free set travels with the files: `crates/rf-ui/assets/icons/LICENSE-HUGEICONS.txt`.

## Adding one

1. Take the SVG from the free set.
2. Replace `stroke="#141B34"` with `currentColor` — the app tints icons with the theme colour.
3. Put it in `crates/rf-ui/assets/icons/`.
4. Add `Name => "stem",` to the `icons!` list in `crates/rf-ui/src/icons.rs`, in path order: the list is binary-searched.
5. `cargo test -p rf-ui icons` — the tests load every name and check that none is missing.
