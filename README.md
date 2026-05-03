# Storyboard YAML Pages

This repository contains a simple storyboard format in `storyboard.yaml`.

## Structure

- `storyboard.title`: Human-readable storyboard name.
- `storyboard.format_version`: Schema/version marker for future updates.
- `storyboard.canvas`: Page dimensions and safe-area margins.
- `storyboard.panel_layouts`: Reusable panel layout templates.
- `storyboard.pages`: Ordered storyboard pages that choose a layout and fill its panels.

## Panel layouts

Each layout defines named panels with absolute canvas coordinates:

```yaml
panel_layouts:
  two_column:
    description: "Two equal-width panels with a gutter."
    panels:
      - id: left
        x: 96
        y: 120
        width: 840
        height: 840
      - id: right
        x: 984
        y: 120
        width: 840
        height: 840
```

## Pages

Pages reference a layout by name and provide content for each panel id in that
layout:

```yaml
pages:
  - id: page_002
    title: "Conversation"
    layout: two_column
    panels:
      left:
        shot: "Medium shot"
        action: "Character A starts the conversation."
      right:
        shot: "Reverse medium shot"
        action: "Character B reacts."
```

Add new page layouts under `storyboard.panel_layouts`, then use them from
`storyboard.pages`.
