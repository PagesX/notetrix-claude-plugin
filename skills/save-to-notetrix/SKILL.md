---
name: save-to-notetrix
description: Save this conversation, a summary, a plan or a checklist as a note in Notetrix and return its link. Use when the user asks to write something down or keep it in Notetrix, for example "save this as a shared note in Notetrix", "この会話をノートリックスの共有ノートにまとめて", "이 대화를 노트릭스 공유 노트로 정리해 줘" or "노트릭스에 대화 저장해 줘".
---

# Save to Notetrix

1. Write what the user asked for. For a conversation, keep the decisions, the reasons, open questions and next steps, and leave out the back-and-forth. Put next steps in a checklist. Write in the user's language.
2. For anything beyond plain lines, headings, lists and tasks, read `get_writing_guide` first.
3. Pick the place. If the user named a group or folder, find it with `list_places` and pass its `folderId`. If the folder doesn't exist, offer to make it with `create_folder`. If they didn't name a place, leave it out: the note goes to No folder.
4. Call `create_note` with a clear title and a new UUID as `requestId`. When retrying the same note, send the same `requestId`.
5. Give the user the note's link and say where it was saved.

If the user wants a ready-made structure, show what fits from `list_templates` and use `create_from_template`.

In Claude, save text only. If the note needs pictures or files from the chat, give the note's link and tell the user which ones to add there. Never write a link to a file on the user's computer or in a sandbox.
