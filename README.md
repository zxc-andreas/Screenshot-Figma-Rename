# Screenshot Figma Rename

Codex skill for renaming Figma screenshot cover frames by size and visual order.

## What it does

Before renaming, the skill asks for a base prefix. It then renames top-level Figma frames by size:

- `430 x 932` -> `${basePrefix}_6.7_01`, `${basePrefix}_6.7_02`, ...
- `428 x 926` -> `${basePrefix}_6.5_01`, `${basePrefix}_6.5_02`, ...
- `1024 x 1366` -> `${basePrefix}_ipad_01`, `${basePrefix}_ipad_02`, ...

Frames are sorted left to right by `x`, then `y`.

## Usage

Install or reference this skill in Codex, then invoke:

```text
$screenshot-figma-rename
```

The user running it needs access to the target Figma file and the Figma MCP tools.
