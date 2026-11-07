# UI surfaces

Declare contributions in the manifest and the matching `ui.surfaces` grants. Local IDs belong to your mod; do not use reserved host namespaces. Disabling a mod disposes its registrations.

| Contribution | How it works |
| --- | --- |
| `toolbar` | Button references a declared command; `ui.setToolbarItemState` updates enabled state/title. |
| `sidebarSections` | Static known-folder or provided-location entries. Scripted lists use `locations` and `location.list`. |
| `contextMenu` | Items or background actions referencing commands. |
| `columns` | `column.values` returns one handle-keyed cell per item; batch, cache and honor revision. |
| `statusBar` | Declared item text updated with `ui.setStatusText`. |
| `panels` | Left, right or bottom; `docked` or `slideOut`; fill with `ui.setPanel`. |
| `previews` | Extension-matched `preview.render` produces a title and node tree. |
| `views` | Alternative list/grid/columns layouts using your declared columns. |
| `commands` | `command.run` executes an action and returns a message or operation ticket. |
| `keybindings` | Chords reference commands. Resolve collisions; bare-key bindings generate warnings. |
| `locations` | Read-only or capability-backed virtual listings; use provider identity, not fake file URLs. |
| `searchProviders` | `search.query` returns bounded result batches. |
| `settingsPanes` | Native controls rendered from the mod's settings schema; no script evaluation required to draw them. |
| `themes`, `iconSets`, `sounds` | Packaged data/assets; see [Retro Purple](https://github.com/bryanthaboi/betterfinder/blob/main/examples/retro-purple/README.md). |

## ModUINode

The generated scripting type is called `UINode`; native integrations use Mod UI node representations. This is a data tree, not HTML or an AppKit object. Node types are `vstack`, `hstack`, `text`, `markdown`, `button`, `list`, `progress`, `divider`. Fields include optional `id`, `text`, `label`, `command`, `value`, `children`, `items`. A list item has `id`, `title` and optional `subtitle`.

```ts
await ui.setPanel("notes", {
  type: "vstack",
  children: [
    { type: "text", text: "Ready", label: "Panel status" },
    { type: "button", text: "Refresh", label: "Refresh notes", command: "refresh" }
  ]
});
```

Give meaningful accessibility labels, concise button titles and readable text in both appearances. Button commands must be your declared commands. Do not embed web scripts, arbitrary native controls or filesystem paths that were not granted. The current node catalog has no text-input or PTY control; the terminal example is a bounded command-output panel.

Replacement declarations need `ui.override` in addition to ordinary surface access. Availability depends on the running app's adapters; a schema-valid surface does not prove the app has wired it. See [generated manifest](Manifest-Reference) for all required fields and [hooks](Hooks) for deadlines.
