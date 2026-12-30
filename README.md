# Notetrix for Claude

Turn conversations into notes you can use again. Save a summary, meeting notes or a checklist to Notetrix, then ask Claude to find it, add to it or sort it into folders.

## What you can ask

- "Save a summary of this conversation in Notetrix."
- "Find my Launch plan note and add these three items to its checklist."
- "What's due this week in Notetrix?"
- "Give 'Send the quote' in my meeting notes to Hana, due Friday."
- "Start this week's plan from a Notetrix template."
- "Sort the notes in No folder into folders by topic."

## 한국어 안내

노트릭스(Notetrix)는 팀과 AI가 함께 쓰는 협업 노트입니다. Claude와 나눈 대화, 회의록, 체크리스트를 노트로 저장하고, 나중에 찾아 고치고, 동료에게 할 일을 맡기거나 노트를 공유할 수 있습니다. 노트 공유는 노트릭스에서 직접 승인해야 이루어집니다.

- "이 대화를 노트릭스에 정리해 줘"
- "이 노트를 하나에게 공유해 줘"
- "이번 주 할 일 보여 줘"

## Skills

| Skill | What it does |
| --- | --- |
| `save-to-notetrix` | Saves conversations, summaries, plans and checklists as notes |
| `find-and-edit-notes` | Finds notes by title, reads them and edits them |
| `tasks-and-sharing` | Lists, assigns and finishes tasks, reads and leaves comments, and asks you to approve sharing |
| `organize-notes` | Makes folders, moves notes and restores them from the trash |

## Before you start

You need a Notetrix account. Claude opens the Notetrix approval page when you connect. There you choose what Claude can do and which groups it can use. Deleting is off by default. On the Free plan, AI apps and other connections can add, edit or delete notes 100 times a month in total. Finding and reading don't count.

## What it connects to

The plugin contains instructions and one remote connection, `https://notetrix.app/mcp`, run by PagesX. It has no hooks and runs no code of its own. When you ask Claude to save or edit a note, the note's text, title and folder are sent to Notetrix. Notes, tasks and comments you ask Claude to read are sent to Claude.

Assigning a task or leaving a comment for someone notifies that person in Notetrix. Sharing needs your approval: Claude gives you a link, and nothing is shared until you press Share there. Then Notetrix emails the person.

In Claude, the plugin works with text. Add pictures and files in Notetrix.

[Guide](https://notetrix.app/docs/ai-apps) · [Privacy](https://notetrix.app/privacy) · [Terms](https://notetrix.app/terms) · team@pagesx.com

The license in this repository covers the plugin's files, not the Notetrix service or its name and logo.
