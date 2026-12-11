# Scripts

Enable **Scripts** in Aside settings, then select **🛠️ Scripts** beside the sidebar pin. **Run once** executes a script on demand; **Events** runs scripts when matching notes are created, modified, or renamed; **Scheduled** manages shared Pigeon automations when that service is available. Opening a tab never runs a script.

In a note sidebar, **Run once** uses the current file. Use **Choose files** from any sidebar to search and select individual vault files, then **Run on N files**. **Use this file** returns to the current note; the Index requires an explicit file selection. Each script processes the selected files one at a time through the local runner. Manual runs use those files, regardless of the catalog target. Each file has a queued, running, succeeded, or failed result; a failure does not stop the remaining files. **Retry** reruns only that failed file. Selection and results last for the current plugin session; scheduled runs continue to use their catalog targets. Scripts still validate their supported input types; choosing a file does not infer another source or expand a folder.

**Output folder** is optional. Type a vault-relative existing folder or use **Browse**; `.` selects the vault root. Leave it empty for the script’s default. The same folder is passed to every selected input, while the script keeps responsibility for filenames and collisions. Retry retains that attempt’s output folder even if you change the controls. Scripts that do not support a chosen destination report an error before running.

Run output and errors can be selected and copied. Use the **Copy output** or **Copy error** icon to copy the displayed diagnostic or result, including line breaks. These controls are available in Run once, Scheduled and expanded History entries.

## Sharing scripts across local vaults

On desktop, enable **Sync scripts across vaults** in Aside's Scripts settings. This is one setting for the device. New and updated scripts from any registered local vault with Aside installed propagate to the others after their contents remain unchanged for three seconds. Closed vaults participate too, while at least one Aside instance is running; missed changes are checked after Obsidian restarts. No account or VPS sync connection is needed. This local sharing feature is independent of Obsidian Sync and remains available.

Sharing includes executable `.mjs`, `.js`, and `.cjs` files directly in `🛠️ scripts/`, matching tests in `tests/`, and the name, description, entrypoint and return type from the primary automation record. Each vault keeps its own record IDs, targets, filters, schedules, event rules, history, notes and Base layout. Receiving a script does not turn on its event rules or schedules. Credential files, caches and other files are excluded.

With an active Pigeon library, a successfully applied and validated `/update-script` immediately shares its final script and paired tests across participating local vaults. Each later applied update becomes the shared version again, even if it started from an older copy. Earlier shared versions and displaced local edits are retained in the private library store. A command holds its source files while editing, so the background scanner cannot publish intermediate changes and another completion cannot overwrite an active writer. If two commands overlap, each completion publishes to the other available vaults; the later completion becomes the shared version everywhere after the writers finish. Failed local changes remain available for repair or explicit conflict review and are not shared automatically. Questions, unapplied suggestions and failed validation do not trigger this publication. If immediate sharing fails, the reply reports that the update was applied locally but could not be shared. Pigeon must be running to confirm immediate propagation.

For ordinary file edits discovered in the background, if existing copies differ, or two vaults edit the same shared version independently, Aside preserves both and pauses sharing for that script. Choose **Resolve conflicts** in settings, select the script, then select the vault version to use everywhere. The choice is rejected if those versions change while the picker is open. Replaced files are retained as hidden backups beside the originals, with recovery records in the device-local sharing store. Deletions are not propagated; renaming a script shares its new path and leaves old copies in other vaults. Disabling sharing keeps all existing files.

Interrupted writes are recovered before the next scan. If Obsidian exited while holding the sharing lock, sharing pauses with recovery instructions in settings; close Obsidian before removing that stale lock. Existing scripts and the recovery journal remain intact.

## Event rules

Open **Events**, choose a script and **File created**, **File modified**, or **File renamed**, then optionally enter `source_type`, category, and folder filters. **Save rule** persists the rule; an enabled rule begins watching future events. **Pause** stops a rule, and **Edit** changes it. Event rules apply across the vault, regardless of which note is open in the sidebar. The script receives the event file as its target.

For YouTube transcript cleanup, select `clean-youtube-transcript`, choose **File created**, set `source_type` to `youtube`, leave **Enabled** checked, and save. Source type and category values are case-sensitive exact matches; a list property matches if any item equals the filter. Empty filters match all notes. Folder paths are vault-relative without a trailing slash and include subfolders.

Event detection runs while this vault is open in Obsidian and Scripts is enabled. Only Markdown notes are watched; script/catalog files, `Scripts.md`, and the derived Aside index are excluded. Existing notes are not replayed on startup. Creation rules allow 30 seconds for an importer to add matching properties, running each matching rule once for that creation. Rapid changes are debounced, runs are processed sequentially, and the script's writes to its target are suppressed to prevent loops. Avoid scripts that create or modify other notes matching the same rule: those notes produce their own events. Missed events are not replayed after reopening Obsidian. Each open device detects events independently, so enable automation on only one device when duplicate processing would matter.

The first event shares the script's primary catalog record; additional events have their own records. Event filters are independent of manual and scheduled filters, so adding a trigger does not change those settings. The latest result for each rule and file, including successful void runs and errors, appears in Events for the current session (up to 100 rule/file pairs). **Last run** remains stored in the catalog. A failure does not prevent processing later files. Newly generated `Scripts.base` files include an Events view; existing customized Bases are preserved, and all rules can be edited from the Events sidebar.

Local source filters resolve the note's domain from its `source` URL, falling back to `url`. Aside uses the first valid HTTP(S) URL, lowercases its hostname and removes a leading `www.` and trailing dot while preserving other subdomains. For example, `https://www.youtube.com/watch?...` matches `youtube.com` without a `source_type` property. Notes without a valid source URL keep matching existing `source_type` labels. The Events picker uses the same resolution and updates when the source domain changes. No Source types Base is created or required.

## Catalog and timezone

**Open catalog** opens `🛠️ scripts/Scripts.base` directly. Run once, Events, Scheduled and All scripts are native Base views of the same records. Configure the shared scheduling timezone in Aside settings.

The initial timezone comes from the device when the catalog is first created. It is then fixed until you edit it; travelling or opening the vault on another device does not change scheduling. A daily `09:00` means 09:00 in this timezone. Interval schedules use elapsed minutes. Daily times skipped by daylight saving do not run that day; repeated times run once.

The Base edits Markdown configuration records in `🛠️ scripts/automation/` (for example, `automation/clean.md`). Executable scripts stay directly in `🛠️ scripts/` (`clean.mjs`), and tests stay in `tests/`. `Scripts.base` remains at the top level. Only records with `script_id` appear; ordinary notes and test folders are excluded. `/create-script` and `/update-script` share this layout: find the existing record by script path, preserve its ID, event rules, schedules and notes, and create an automation record only when no record exists. Legacy records are updated in place until Aside safely migrates them.

Each script normally has one readable record such as `compact-images.md`, shared across the views. Additional event conditions use readable rule records. Registered local scripts receive a record with `return_type: data`, `run_once: true`, and no enabled schedule. The retired custom VPS service is no longer queried or used to apply schedules. Existing agent-backed scripts retain their separate prompt-preparation contract.

| Property | Meaning |
| --- | --- |
| `script_id` | Stable identity; do not duplicate it. |
| `name`, `description` | Script identity and purpose. |
| `script` | Registered executable path under `🛠️ scripts/`. |
| `return_type` | `void` or `data`. |
| `entrypoint` | `cli` for existing command-line scripts; `run` for exported functions. Editable in the record properties. |
| `run_once` | Whether the script appears in Run once. |
| `source_type`, `category` | Manual visibility and schedule filters. Empty means all notes. They do not change execution targets. |
| `event` | `none` (default), `file-created`, `file-modified`, or `file-renamed`. |
| `event_enabled` | Whether this event rule is active; missing defaults to false. |
| `event_source_type`, `event_category` | Event-only conditions. Blank means all notes; old records without these fields fall back to `source_type` and `category`. |
| `catalog_kind` | Internal record role: `script` or additional `rule`. |
| `event_folder` | Optional folder filter for event rules, including descendants. |
| `target` | Vault-relative note/folder path for scheduled runs; `.` means the whole vault. Run once uses the current file or explicitly selected files instead. |
| `schedule` | `manual`, `interval`, or `daily`. |
| `interval_minutes` | Whole minutes between interval runs, from 1 to 525600. |
| `at` | Daily time, quoted as `"09:00"`. |
| `schedule_enabled` | Whether the configured schedule is active. Paused schedules stay visible. |
| `last_run` | Automatically recorded UTC start datetime, including attempts that fail. |
| `last_run_display` | Automatically formatted **Last run** table value in the shared timezone. |

Existing generated record names are migrated automatically when safe. Compatible first-event records are folded into their primary, and identical enabled rules are consolidated. Customized record bodies/properties and incompatible contracts stay separate. Old paths/IDs are retained as internal aliases, latest run times are preserved, and retired records go to Obsidian trash; durable History is untouched. Customized Base layouts are retained while Events filter references are updated.

Configuration records in the parent folder or former `scripts/` and `catalog/` subfolders migrate into `automation/`. Executables, tests and ordinary Markdown documentation stay in place. The Base preserves customized views and hidden columns, including Source type. Existing filenames are retained when available; collisions get a numeric suffix. Old references are kept as aliases and only empty legacy folders are removed.

Vaults with an old VPS connection identity defer automatic catalog migration until the remote service and its schedules are verified retired. Keeping that private identity prevents changes to paths that an old server might still reference. The installed plugin no longer connects to that server. Local catalog files and history are preserved.

The display property is maintained separately because native Base date formatting follows the viewing device. Neither Last run field should be edited manually. Before the first run both are blank. Changing the shared timezone updates the display without changing the stored instant.

Use the **All scripts** Base view to configure a currently hidden script. Shared schedules use Pigeon Automation controls. The former **Apply schedules** action for the custom VPS service is no longer available. Use Obsidian Sync for vault synchronization; Aside does not replace or modify its configuration.

## Return contract

For new local scripts, set `entrypoint: run` in the catalog record and export `run` or a default function:

```js
export async function run({ vaultPath, targetPath }) {
  if (!targetPath) throw new Error("A target is required.");
  return { targetPath, vaultPath, message: "Ready" };
}
```

Declare `return_type: data` for text, finite numbers, objects, arrays, or null. Returned data remains in a run card. Declare `return_type: void` for a function returning nothing; its card disappears after successful completion except in index batches, which retain a per-file success status. The catalog row, schedule controls, and Last run remain. A declared/actual return-type mismatch is an error.

Throw an `Error` when a script fails. A top-level `true` or `false` return is rejected; booleans inside structured data are allowed. Failed run cards remain available for inspection/retry. Local processes retain their existing time and output limits.

To support a chosen destination, export `const supportsOutputFolder = true` and accept `outputFolder` in `run({ vaultPath, targetPath, outputFolder })`. It is an optional absolute path to an existing folder inside the vault. Honor it for all generated documents and resolve relative asset links from the resulting document location. Keep your existing output behavior when it is absent. Legacy CLI and agent scripts cannot accept this option. Local exported-function execution validates the destination and the script’s declared capability.

Existing records default to `entrypoint: cli`, which launches legacy command-line scripts directly. This preserves their main-entry guards and prevents double execution: the target is still `process.argv[2]`, and the working directory is the vault root. For `data`, stdout supplies the result; for `void`, successful completion has no retained output. A nonzero process exit reports failure. Bare boolean stdout is rejected as a success/failure signal.

## History

Open **Automation → History** to see script and automation runs, newest first. The tab remains available even if a catalog record is invalid. Each row shows the script, target, time and date, with a status icon on the left; expand it for the result, error and duration. A note sidebar shows only that file’s runs. The Index shows vault-wide history.

Manual and event runs are stored locally, including successful runs with no output. History retains the latest 500 completed local automation runs plus active runs; long output is truncated. Comment-script history uses existing saved run records, and shared automation history comes from Pigeon when available. Local automation that ran before history was introduced cannot be reconstructed. Unavailable shared history does not hide local records.
