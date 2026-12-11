# Gia phả

Interactive family tree (Nội, Ngoại, Nuôi), served with GitHub Pages.

- `index.html`: the page, with the family data built in.
- `data.json`: the same data on its own (a snapshot of the live tree on claude.ai).

This copy is for viewing. Edits made here are kept only in the browser that made
them; the shared, editable tree lives on claude.ai.

To update: in the parent `family-tree` folder, refresh `Github/data.json` from the
live data, run `python source/build_github.py`, then commit and push this folder.
