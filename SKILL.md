---
name: screenshot-figma-rename
description: Rename Figma cover frames by frame size and visual order. Use when the user asks for Screenshot Figma Rename to batch rename cover frames on a page named Rename, with 430x932, 428x926, or 1024x1366 frames using a user-confirmed prefix and sequential 01-based suffixes.
---

# Screenshot Figma Rename

Use this skill to rename cover frames in Figma by top-level frame size and visual order.

Before calling `use_figma`, load the `figma-use` skill and pass `skillNames: "figma-use"`.

## Required Prefix Confirmation

Before every rename operation, ask the user for the base prefix to apply. Do this even if the page has existing names that look reusable, because not every project is `OOG126`.

Ask in this form:

> 这次重命名使用什么基础前缀？例如：`OOG126 Test cover_C-original_en-US`

Use the user's answer as `basePrefix`. Do not add a trailing underscore to `basePrefix`; the script appends the size suffixes below.

Example: if `basePrefix` is `OOG126 Test cover_C-original_en-US`, the resulting prefixes are:

- `OOG126 Test cover_C-original_en-US_6.7_`
- `OOG126 Test cover_C-original_en-US_6.5_`
- `OOG126 Test cover_C-original_en-US_ipad_`

## Naming Rules

Only rename top-level `FRAME` nodes on the target page. Match dimensions with `Math.round(width)` and `Math.round(height)`.

Sort matching frames by `x` ascending, then `y` ascending. This preserves the visual left-to-right order even when some frames have a small vertical offset.

Apply these size-to-suffix mappings:

| Size | New name pattern |
|---|---|
| `430 x 932` | `${basePrefix}_6.7_$nn` |
| `428 x 926` | `${basePrefix}_6.5_$nn` |
| `1024 x 1366` | `${basePrefix}_ipad_$nn` |

`$nn` is a 2-digit, 01-based sequence: `01`, `02`, `03`, etc.

Do not rename `1024 x 1366` frames with the `6.5` suffix. Use the `ipad` suffix.

## Workflow

1. Identify the Figma file key and target page. If the user provides a Figma URL with a page node, use that file key and page node. Otherwise default the target page name to `Rename` if present.
2. Ask the user for the base prefix before renaming. Wait for the answer.
3. Run a read/write `use_figma` script that:
   - finds the page by id or name,
   - switches to it with `await figma.setCurrentPageAsync(page)`,
   - filters only top-level frames of the requested size,
   - sorts by `x`, then `y`,
   - renames with the user-confirmed `basePrefix`, matching size suffix, and padded sequence,
   - returns `count`, `mutatedNodeIds`, and an old-to-new rename list.
4. In the final response, report the size processed, frame count, base prefix, and resulting name range.

If the user asks for the full rename flow, process all three size groups in one script and return grouped results.

## Script Template

Use this template for one size group. Replace `PAGE_ID_OR_NULL`, `PAGE_NAME`, `WIDTH`, `HEIGHT`, `BASE_PREFIX`, and `SIZE_SUFFIX`.

```js
const targetPageId = PAGE_ID_OR_NULL;
const targetPageName = PAGE_NAME;
const page = figma.root.children.find(p =>
  (targetPageId && p.id === targetPageId) || p.name === targetPageName
);
if (!page) throw new Error(`Page not found: ${targetPageName}`);
await figma.setCurrentPageAsync(page);

const width = WIDTH;
const height = HEIGHT;
const basePrefix = BASE_PREFIX;
const sizeSuffix = SIZE_SUFFIX;
const prefix = `${basePrefix}_${sizeSuffix}_`;

const frames = page.children
  .filter(n =>
    n.type === 'FRAME' &&
    Math.round(n.width) === width &&
    Math.round(n.height) === height
  )
  .sort((a, b) => a.x - b.x || a.y - b.y);

const renamed = frames.map((frame, index) => {
  const oldName = frame.name;
  const newName = `${prefix}${String(index + 1).padStart(2, '0')}`;
  frame.name = newName;
  return {
    id: frame.id,
    oldName,
    newName,
    x: Math.round(frame.x),
    y: Math.round(frame.y),
    width: Math.round(frame.width),
    height: Math.round(frame.height)
  };
});

return {
  page: page.name,
  size: `${width}x${height}`,
  count: renamed.length,
  mutatedNodeIds: renamed.map(r => r.id),
  renamed
};
```

## Full Flow Script

Use this when the user asks to run the whole rename flow in one pass.

```js
const targetPageId = PAGE_ID_OR_NULL;
const targetPageName = PAGE_NAME;
const page = figma.root.children.find(p =>
  (targetPageId && p.id === targetPageId) || p.name === targetPageName
);
if (!page) throw new Error(`Page not found: ${targetPageName}`);
await figma.setCurrentPageAsync(page);

const basePrefix = BASE_PREFIX;
const groups = [
  { width: 430, height: 932, suffix: '6.7' },
  { width: 428, height: 926, suffix: '6.5' },
  { width: 1024, height: 1366, suffix: 'ipad' }
];

const results = groups.map(group => {
  const frames = page.children
    .filter(n =>
      n.type === 'FRAME' &&
      Math.round(n.width) === group.width &&
      Math.round(n.height) === group.height
    )
    .sort((a, b) => a.x - b.x || a.y - b.y);

  const renamed = frames.map((frame, index) => {
    const oldName = frame.name;
    const newName = `${basePrefix}_${group.suffix}_${String(index + 1).padStart(2, '0')}`;
    frame.name = newName;
    return {
      id: frame.id,
      oldName,
      newName,
      x: Math.round(frame.x),
      y: Math.round(frame.y),
      width: Math.round(frame.width),
      height: Math.round(frame.height)
    };
  });

  return {
    size: `${group.width}x${group.height}`,
    count: renamed.length,
    mutatedNodeIds: renamed.map(r => r.id),
    renamed
  };
});

return {
  page: page.name,
  basePrefix,
  totalMutated: results.reduce((sum, group) => sum + group.count, 0),
  results
};
```
