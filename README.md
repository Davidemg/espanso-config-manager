# Espanso Configuration Manager

Your Espanso snippets, finally readable.

One HTML file. Open it, load your `base.yml`, and every snippet you own is on one screen: search it, read it in full, copy it, edit it. Keep your eight favourites one keypress away.

No install. No account. Your YAML never leaves your machine.

![Toolbelt view: eight ranked favourites, each one keypress away](docs/toolbelt.jpg)

## Why

Espanso is brilliant at expanding text and terrible at showing you what you have. After a year your `base.yml` is 800 lines of prompts, templates and one-liners you forgot you wrote. This puts them back in front of you.

## What you get

- **Toolbelt.** Star up to 8 snippets and they sit in one row of slots, like a skill bar. Click a slot or press `1` to `8` (outside a text field) to copy it. Drag to rank, or use Shift with the arrow keys. The panel under the bar shows the full text.
- **Three views.** Cards show the full text. Grid shows every trigger at a glance. List gives you one line per snippet.
- **Search everything.** Triggers, alternative triggers, regex patterns and the text itself.
- **Read in full.** Long prompts fold to a few lines, and Show all opens them.
- **Copy in one click.** Every snippet has a copy button.
- **Edit safely.** Change a trigger or its text, or delete the snippet from the same dialog, in any view. Settings like `word`, `right_word`, `vars` and `regex` are kept, and so are leading blank lines.
- **Real Espanso files.** It reads `trigger`, `triggers` and `regex` matches, plus `form` and `image_path` ones. Files with only `imports` or `global_vars` load too. It warns about duplicate triggers instead of refusing the file.

![List view: one line per snippet, starred favourites on top](docs/list.jpg)

## Try it in 30 seconds

1. Download or clone this repository.
2. Open `index.html` in your browser.
3. Click **Load YAML file** and pick `examples/demo.yml` to look around, or your own file.

Your own matches usually live here:

| OS | Path |
| --- | --- |
| Windows | `%APPDATA%\espanso\match\base.yml` |
| macOS | `~/Library/Application Support/espanso/match/base.yml` |
| Linux | `~/.config/espanso/match/base.yml` |

Tip: paste the path into the file dialog's address bar and press Enter. On Windows the page has a copy button for it, and the dialog remembers the folder next time. Run `espanso path` if yours is somewhere else.

![Cards view: full text, star, copy, edit, duplicate and delete](docs/cards.jpg)

## Saving changes

Edits, new snippets and deletes stay in the page until you click **Save to file**. That downloads a rewritten copy of your YAML. Replace your `base.yml` with it, and Espanso picks up the change.

Two things to know:

- The saved file is rewritten from the parsed YAML, so comments in the original are not kept. Keep a backup if your comments matter.
- The toolbelt and your chosen view are stored in your browser, not in the YAML. They stay on the machine and browser where you set them.

## Privacy

Everything runs in your browser. The file you load is read locally and never uploaded. The page fetches Bootstrap, js-yaml and the JetBrains Mono font from public CDNs, so it needs an internet connection the first time.

## Credits

Built independently, with thanks to the Espanso community. After building this I found [`espanso-gui`](https://github.com/unobserved-io/espanso-gui) by Ricky Kresslein, which is worth a look too.

## License

MIT. Free to use and modify.
