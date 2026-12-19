# IGEL Log Parser changelog

## [1.0.6](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.6) (2026-12-19)

### New in this version

- Standalone Replay adds Network, App install, Display, and Touchscreen views for one capture or two captures from the same device.
- Recorded source timestamps retain fractional seconds and offsets. Snapshot times remain separate from logged events; absent times stay unknown. A/B display order does not imply chronology, and past exchanges do not prove current UMS reachability.
- Evidence links open the retained source for the selected capture. The version-matched UMS package keeps its existing interface.

Offline Chrome smoke checks used synthetic support archives. Automated tests passed: 1,061 Node tests and 6 Python tests. Real support archives and live UMS deployment were not tested.

## [1.0.5](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.5) (2026-12-11)

- Search optional RM Agent logs without losing ordinary search records. Search shows how many optional records were left out.
- Open the exact source file and line. The parser skips optional logs with ambiguous device paths to avoid assigning evidence to the wrong device.

Events and findings matched 1.0.4 on one OS 12.11.0 archive and one OS 12.10.1 archive. Optional debug logs were tested with synthetic data. Live UMS was not tested.

## [1.0.4](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.4) (2026-12-02)

### New in this version

- **Report search** finds findings, timeline entries and retained records across the report. Narrow by device or archive, and use quoted phrases or unordered terms.
- **Exact evidence links** show the archive, nested file path and recorded line or record position.
- **Ignore noisy types** with undo and restore. Full JSON and CSV keep their report data.
- **Editable symptom filters** show counts for the current search scope. Preferences stay in the browser.

Thanks to BB (TeamBarryBrowne) for contributing these features.

## [1.0.3](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.3) (2026-12-02)

### New in this version

- **USB decision history:** An earlier DENY no longer appears as the latest decision when a potentially later action at the same port has unresolved device identity. When the evidence supports a latest device-level decision, the report shows its action, rule, time and original log. Earlier decisions and interface actions stay separate. Current authorization and the owning UMS profile remain unknown.
- **Compare Devices PDFs:** Filtered standalone prints identify both devices, archive names and capture IDs, even when a value is missing on one side. An empty captured value stays distinct from a missing observation.

## [1.0.2](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.2) (2026-11-26)

- **Compare devices now groups settings in UMS, too.** Select two devices from one combined support ZIP and expand setting paths such as **CWA → Module → VirtualDriver** or **Devices → Hotplug**. Search covers all retained observations, and large groups page independently.
- Device-specific values and evidence stay side by side. Empty captured strings remain distinct from settings that were not observed.

## [1.0.1](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.1) (2026-11-26)

- **Compare two devices from one support ZIP.** Open **Compare devices** after loading a combined UMS support bundle with two devices. There’s no need to split the ZIP. **Compare captures** still compares logs from the same device over time.
- **Find settings without paging through one long list.** Settings are grouped by their key paths, so you can expand branches such as **CWA → Module → VirtualDriver** or **Devices → Hotplug**. Search opens the matching groups. Each side keeps its own source link, and an empty captured value is shown separately from a setting that wasn’t observed.

## [1.0.0](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v1.0.0) (2026-11-26)

- Reset the public version numbering from 3.50.x to 1.0.0. This release keeps the parser behavior, report schema and rule set from 3.50.696, including its Full JSON export fix.
- Future releases will track meaningful user-facing changes in this changelog rather than internal iteration counts.

## [3.50.696](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v3.50.696) (2026-11-25)

- Fixed standalone Full JSON export after a reported analysis worker failure. The parser now asks you to rerun the analysis instead of silently downloading an incomplete report. Normal full export and the complete main-thread fallback are unchanged.

## [3.50.695](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/tag/igel-log-parser-v3.50.695) (2026-11-25)

- Batched eligible arrays during full JSON export while preserving the existing output and fallback behavior.
