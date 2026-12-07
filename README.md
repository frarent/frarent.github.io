# frarent.github.io

Personal academic website, served by GitHub Pages at <https://frarent.github.io>.
Built with Jekyll from the `master` branch: a single layout, one stylesheet, a dark theme,
system fonts and no JavaScript.

## Where content lives

| What | File |
|------|------|
| Bio text | `_pages/about.md` |
| Current and previous positions, education | `_data/positions.yml` (move ended roles to `previous` rather than deleting them) |
| Selected publications | `_data/publications.yml` (edited by hand) |
| Working papers and current work | `_data/current_work.json` (generated from the CV's Current work section) |
| Bibliographic snapshot used to flag new papers | `_data/openalex.json` (generated) |
| CV shown on `/cv/` | PDF in `files/` (name set by `cv.target` in the config), with its date in `_data/cv.json` (generated) |
| Site title, sidebar, profile links, e-mail | `_config.yml` (`author`, `links`) |
| Navigation | `_data/navigation.yml` |
| Colours and layout | `assets/css/site.css`, `_layouts/default.html` |

Files marked *generated* are written by `scripts/update_site.py`; edit their sources, not the files.

## Workflow

```bash
python3 scripts/update_site.py   # refresh generated data and the CV; writes UPDATE_REPORT.md (not committed)
scripts/preview.sh               # local preview at http://127.0.0.1:4000
scripts/publish.sh               # shows the changes, asks for confirmation, commits and pushes
```

Without a terminal (for example from a chat bot), `scripts/site_action.py` does the same steps
non-interactively: `status`, `add <OpenAlex id>` (adds an article to Selected publications;
working papers are left to the CV), `preview` (builds the site into a local folder
set in the config, which can be served as a private preview link), `publish` and `discard`.

`update_site.py` does three things:

1. **Publications check.** Queries the [OpenAlex](https://openalex.org/) API by author ID and reports
   new journal articles, and working papers that appear to have been published.
2. **CV sync.** Copies the latest compiled CV into `files/`.
3. **Working papers and current work.** Reads the CV source's Current work list, the single source:
   papers marked "in preparation" go under Current work, all others under Working papers. Paper
   drafts in the selected project folders are only checked for titles the CV does not list yet.

With `--weekly` it also sends a notification when there is something to approve or decide: a new
CV, changed current work, a new article, a working paper that looks published, or a new draft.
The notification goes to a Telegram bot if one is configured (a summary, the preview link,
`UPDATE_REPORT.md` and the new CV when it changed), otherwise to the macOS notification centre.

All personal settings (author IDs, CV location, project folders and which projects to include) live
in a local config file outside the repository: `~/.config/site-update/config.json`, or the path in
`$SITE_UPDATE_CONFIG`. `scripts/config.example.json` documents its structure. The script can be
scheduled (cron, launchd or similar). It only updates the working copy and never commits or pushes,
so every change is approved before it goes online.

## Requirements

- Ruby 3.x with Bundler, for the local preview (`bundle install` installs the GitHub Pages gem set)
- Python 3, standard library only, for `update_site.py`
- Optional: an OpenAlex API key in the `OPENALEX_API_KEY` environment variable
