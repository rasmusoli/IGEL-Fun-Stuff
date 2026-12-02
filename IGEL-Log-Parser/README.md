# IGEL Log Parser

[Download the standalone HTML](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/latest/download/IGEL_Log_Parser.html) and open it in a current desktop browser. Drop support bundles onto the page or choose them from your files to review findings, devices, settings, and evidence.

For UMS deployment, use the [UMS ZIP](https://github.com/rasmusoli/IGEL-Fun-Stuff/releases/latest/download/IGEL_Log_Parser_UMS.zip). Analysis runs locally in your browser; selected files are not uploaded.

## New in this version

- **USB decision history:** An earlier DENY no longer appears as the latest decision when a potentially later action at the same port has unresolved device identity. When the evidence supports a latest device-level decision, the report shows its action, rule, time and original log. Earlier decisions and interface actions stay separate. Current authorization and the owning UMS profile remain unknown.
- **Compare Devices PDFs:** Filtered standalone prints identify both devices, archive names and capture IDs, even when a value is missing on one side. An empty captured value stays distinct from a missing observation.

[Changelog](CHANGELOG.md)
