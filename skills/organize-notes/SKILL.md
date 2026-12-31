---
name: organize-notes
description: Organize notes in Notetrix by making folders, moving notes, renaming folders, and restoring notes from the trash. Use when the user asks to tidy, sort, group or clean up their Notetrix notes, for example "sort my Notetrix notes into folders", "ノートリックスのノートをフォルダに整理して" or "노트릭스 노트 폴더별로 정리해 줘".
---

# Organize Notetrix notes

1. Look at what is there with `list_places` and `list_notes`.
2. Show a short plan of which notes go to which folder, and wait for the user's approval.
3. Make folders with `create_folder`, move notes with `move_notes`, and rename or move folders with `update_folder`.
4. Report the result for each group of notes, including any that failed.

Move something to the trash only when the user asks for it by name or approves the exact list. To bring it back, use `list_trash` and `restore`.

If a tool says a permission or a group isn't allowed, tell the user which one to turn on in Notetrix under Settings › Agents › Connect directly › Connections, then try again once they have.
