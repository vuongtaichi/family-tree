# Gia phả

Interactive family tree (Nội, Ngoại, Nuôi), served with GitHub Pages at
https://vuongtaichi.github.io/family-tree/

## How saving works

- The tree is stored in Firebase Cloud Firestore (project `family-tree-59456`), so
  every device sees the same tree. Anyone with the link can view it.
- The first time someone edits on a device, the page asks once **"Bạn là:"**
  - **Chí**: the owner's password. Edits are not tagged with a name.
  - **Người thân của Chí**: name, relation and the family password. Every save
    is logged with that name and relation.
- Every save also stores a full copy of that tab in `history` (a backup). The
  database rules allow adding backups but never deleting them.
- The owner's **Lịch sử chỉnh sửa** button lists relatives' edits and can put a
  tab back to the version just before one of them.
- The passwords are checked in the page against SHA-256 hashes; they are not a
  hard lock. The backups are what protect the data.

## Files

- `index.html`: the page (built from the parent project's `source/template.html`
  plus `source/github-firebase.html`; data from `data.json` is only used once, to
  fill an empty database).
- `data.json`: the snapshot of the tree that was copied into Firebase.
- `firestore.rules`: the database rules pasted into the Firebase console.

To rebuild: in the parent `family-tree` folder run `python source/build_github.py`,
then commit and push this folder.
