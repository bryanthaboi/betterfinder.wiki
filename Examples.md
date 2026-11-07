# examples

## real world

five mods that shipped for real. each is a typescript package with a signed release in the mod index, so u can install them from settings → mods → browse.

- [weather-panel](https://github.com/bryanthaboi/betterfinder-mod-weather-panel): slide-out panel, current weather and a 3 day forecast. only talks to open-meteo
- [drop-stack](https://github.com/bryanthaboi/betterfinder-mod-drop-stack): stash files from anywhere, then copy or move the pile into the folder ur in
- [folder-notes](https://github.com/bryanthaboi/betterfinder-mod-folder-notes): sticky notes per folder, uses a panel text field and mod storage
- [size-heat](https://github.com/bryanthaboi/betterfinder-mod-size-heat): heat column with a little text bar showing each items size next to its siblings
- [trash-cat](https://github.com/bryanthaboi/betterfinder-mod-trash-cat): a cat in the status bar that eats what u trash and keeps score

## in the source tree

eight small packages in the [examples folder](https://github.com/bryanthaboi/betterfinder/tree/main/examples). nothing auto-enables. each has grants, a license and a manual visible-effect fixture. all eight pass `betterfinder-mod validate`, dry run included.

- [git-status-column](https://github.com/bryanthaboi/betterfinder/blob/main/examples/git-status-column/README.md)
- [image-dimensions](https://github.com/bryanthaboi/betterfinder/blob/main/examples/image-dimensions/README.md)
- [markdown-previewer](https://github.com/bryanthaboi/betterfinder/blob/main/examples/markdown-previewer/README.md)
- [recent-downloads](https://github.com/bryanthaboi/betterfinder/blob/main/examples/recent-downloads/README.md)
- [rename-guard](https://github.com/bryanthaboi/betterfinder/blob/main/examples/rename-guard/README.md) (has `tests/*.bftest.json`, see [bfscript guide](Writing-Mods-in-bfscript))
- [retro-purple](https://github.com/bryanthaboi/betterfinder/blob/main/examples/retro-purple/README.md)
- [terminal-panel](https://github.com/bryanthaboi/betterfinder/blob/main/examples/terminal-panel/README.md)
- [zip-selection](https://github.com/bryanthaboi/betterfinder/blob/main/examples/zip-selection/README.md)

the terminal panel runs a configured command and displays output. no interactive pty yet. recent downloads shows one bounded page. [getting started](Getting-Started) covers loading.
