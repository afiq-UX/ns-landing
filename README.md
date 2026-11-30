# ns-ui-compiled

All five Negeri Sembilan concept sites, one folder each.

| Folder | Goes to |
|---|---|
| `ns-ui-1` | ns-ui-1.pocketpixel.com |
| `ns-ui-2` | ns-ui-2.pocketpixel.com |
| `ns-ui-3` | ns-ui-3.pocketpixel.com |
| `ns-ui-4` | ns-ui-4.pocketpixel.com |
| `ns-ui-5` | ns-ui-5.pocketpixel.com |

Folder name = subdomain prefix, with no exceptions.

Each folder is a complete, self-contained upload. Nothing in one folder
references anything in another, and the five sites share no code — so a
folder can be copied to its docroot as-is.

## Two things worth knowing

**`ns-ui-1/.htaccess` and `ns-ui-5/.htaccess` are hidden files, and both
sites need theirs.** They carry the no-cache rules for HTML/CSS/JS that
fixed a stale-CSS bug. Any copy step using `folder/*` will silently skip
them — `folder/.` picks them up. In cPanel File Manager, turn on "Show
Hidden Files" first.

**`ns-ui-5`'s homepage must stay `index.html`.** It used to be
`index-v2.html`, served only because a `DirectoryIndex` was set in
cPanel. If it gets renamed back, the site silently serves the old v1
homepage instead — identical to ns-ui-1, with nothing to explain why.

## What was left out

`.git` from each original repo, and local `.claude/` editor configs.
Everything else is byte-identical to what each site's own repo holds.
