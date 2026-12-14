# Markdown Tabs

⌘-click a Markdown path in a Herdr terminal to open a rendered, editable tab in the same space.

![Markdown Tabs in Herdr Desktop](preview.png)

## What you see

The toolbar shows the file path and **Preview**, **Edit**, **Split**, **Reload** and **Save** controls. Split shows the editor and preview side by side.

## How it behaves

Click a path with a slash such as `./README.md`. A line suffix such as `:5` opens Split on that line. Click the toolbar path to copy it. Save writes to the original machine. Reload requires a second click when edits would be discarded. Save changes before closing the tab.

## Built from

Install `mods/markdown/`. Add `"markdown"` to the start of the root `link_handlers` array in a personal copy of your layout. Keep existing entries. The local editor uses Herdr's expected-content write check. For remote saves the Node helper uses `hc exec` and checks the original file hash.

## Watch out

The mod reads existing UTF-8 files up to 1 MiB. Remote saves require Node and `hc` on the Mac and Linux with GNU coreutils and `flock` on the destination. Remote symlinks are refused. Replacing a remote file preserves permission bits.

## Done when

Run `herdr-app check ~/.config/herdr-app/mods/markdown`. Open a disposable file from a terminal path, edit and save it. Edit it externally and verify that saving a stale draft reports the conflict. Repeat over SSH if using remote writes.
