# dnd-forge pack template

A starter for a content pack for [dnd-forge](https://github.com/Solopass/dnd-forge). Click "Use this template" (or copy the folder), edit `pack.json`, replace the examples with your own content, push, and install it in the app.

## What a pack is

A Git repository with a `pack.json` at its root and content files beside it. dnd-forge reads the repo from GitHub, imports everything `pack.json` lists, and remembers which pack each entry came from, so a pack can be updated or removed cleanly.

## pack.json

| Field | Required | Meaning |
|---|---|---|
| `format` | yes | Always `"dnd-forge-pack@1"`. |
| `id` | yes | Lower-case letters, digits and hyphens (`my-pack`). Used to namespace ids. |
| `name` | yes | Display name. |
| `version` | yes | Your own version, e.g. `"1.0.0"`. |
| `author`, `license`, `description` | no | Shown in the Packs list. |
| `ruleset` | no | `"2014"`, `"2024"` or `"any"`. |
| `requires` | no | Ids of other packs this builds on (the app warns if one is missing). |
| `content` | at least one of these three | Paths or globs (`*`, `**`) of content files, e.g. `["monsters/*.json", "spells/**/*.md"]`. |
| `characters` | | Paths or globs of character files. |
| `campaign` | | A JSON file with campaign binder entries. |
| `subclasses` | no | Subclasses with grants and resource pools (`parentClass` names the class). |
| `classes` | no | Whole new classes: `name`, `hitDie` (6/8/10/12), optional `casterProgression`, saves, skills, grants by level, resource pools. They show up in Level-Up and New Character. |
| `spellLists` | no | Class spell lists: `{ "<class>": ["Spell name", ...] }`. |
| `rollTables` | no | Random tables for the Table Tools panel: `{ id, name, formula?, rows: [{ weight?, text }] }`. |
| `decks` | no | Card decks for the Table Tools panel: `{ id, name, cards: [ "text" or { name, text?, count? } ] }`. |

Full field details and examples: [PACK_GUIDE.md](https://github.com/Solopass/dnd-forge/blob/main/docs/PACK_GUIDE.md) in dnd-forge.

Entries only work when they use the values the app understands: formula tokens (`@mod`, `@prof`, `@spell`, `@spell_dc`, `@spell_atk`, `@cantripd10`, `@cantrip`, ...), modifier targets (`ac.bonus`, `initiative`, `attack.ranged`, ...), damage types (`damageType`, `damageTypeOptions`), weapon fields (`weapon.kind`, `ranged`, `properties`, `range`, `versatileDamage`), upcast fields (`upcastDicePerLevel`, `upcastStep`), combat fields (`hitSave`, `inflicts` incl. `turnDamage`/`permanentOnExpire`, `affects` incl. `advantage`/`disadvantage`, `multiattack`, `monsterMeta.creatureType`, `monsterMeta.conditionImmunities`), display fields (`imageUrl`, `artCredit`, `icon`), and pool ids. The full lists are in PACK_GUIDE's "Fields and allowed values" section. The validator fails on unknown values (see "Validate locally" below). Examples here: `items/thread-cutter.json` (weapon), `items/lamplighter-coat.json` (armor), `spells/spark-thread.json` (spell attack with upcast), `features/feat-steady-hands.json` (modifier), `features/storm-fury.json` (a `rider`: a sheet button that adds 1d6 to melee weapon damage while it is on; see "Riders (class buttons)" in PACK_GUIDE).

Paths are relative to the repo root; absolute paths and `..` are rejected.

In `pack.json` the ruleset may be `"any"`, but each content entry must say `"2014"` or `"2024"` (the validator repairs unknown values and reports them). Markdown statblocks are given their category from the folder they sit in, so keep them in `monsters/`.

## File formats

The importer looks at the content, not the extension:

- dnd-forge JSON: one object or an array per file (see the examples in each folder).
- 5e.tools JSON (spell, monster, item and feat bundles).
- Free5e / homebrew Markdown: statblocks (see `monsters/moss-wraith.md`), or `# Name` followed by `Type: weapon` style lines and text.
- CSV / TSV tables of gear, weapons, armor or spells.

Odd values (fractional CR, dice like `1d8 + 3`, 5e.tools tags) are repaired on import and listed as notes; entries that cannot be understood are rejected with a reason.

## Ids and namespacing

Give entries an `id` like `my-pack:lantern-moth` if you want stable ids (characters refer to items, features and spells by id). Entries without an id get `<pack id>:<slug of the name>` on install, so two packs never collide and uninstalling removes exactly this pack's entries.

## Images

Use `"imageUrl": "./images/x.png"` (resolved to the pinned commit of your repo), or an `https://` URL. Optional `"artCredit"`. Details in `images/README.md`. Avoid hotlinking other sites; they can break or block you.

## Licensing

A public repo must contain only content you have the right to publish (your own work, or material under an open licence such as the SRD under CC-BY-4.0, with credit). Material from purchased books belongs in a private repo. The template itself is CC-BY-4.0 (`LICENSE`); set `license` in `pack.json` to whatever applies to your content.

## Install in dnd-forge

- Anyone: open Packs, choose Add pack from GitHub, and enter `owner/repo` or `owner/repo@ref` (a tag, branch or commit).
- DM: link the pack under Campaign packs; players at the table receive the same pinned version.

## Validate locally

```
git clone https://github.com/Solopass/dnd-forge
cd dnd-forge
bun install
bun run content:validate --pack ../path-to-your-pack
```

The report lists accepted, repaired and rejected entries; the command exits 1 if anything is rejected, and also (since dnd-forge v1.59) when an entry uses a value the app does not know: an unknown modifier target or condition, formula token, damage type or rider `appliesTo` value, or an activity that spends a resource pool nothing defines. Each is printed as an `Error:` line with the entry's name. The included GitHub Action (`.github/workflows/validate.yml`) runs the same check on every push and pull request.

## Workflows

- `.github/workflows/validate.yml` runs on every push and pull request: it checks this pack with dnd-forge's `content:validate`, then builds the quality report (`content:report`), adds it to the job summary and uploads it as the `CONTENT_REPORT` artifact.
- `.github/workflows/autofix.yml` runs weekly (and on demand from the Actions tab): it applies the safe automatic repairs to the JSON files (`content:validate --fix`: challenge ratings as fractions, dice formatting, missing ids, formatting tags, BOM/CRLF), refreshes `CONTENT_REPORT.md` and opens or updates a pull request from the branch `bot/content-autofix`. Markdown and CSV files are never edited by it.

For the auto-fix pull request to be created, turn on the repository setting **Settings > Actions > General > Workflow permissions > Allow GitHub Actions to create and approve pull requests**.

`CONTENT_REPORT.md` is the latest quality report: a score per entry, the most common problems, and entries that clash with the SRD.
