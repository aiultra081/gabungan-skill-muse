# Evernote

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Evernote skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has an Evernote connector at `/opt/hatch/connectors/evernote/CONNECTOR.md` that searches and manages notes, notebooks, Spaces, tags, tasks and attachments through Evernote's official MCP server. Use that connector first and follow its setup and connection check.

- If Evernote is not connected, do not claim to read any note. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a notebook name, note ID or note content. Use only the values the connector returns or the user supplies.

## Understand the request

- Parse the search keywords, notebook name and note title from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing notebooks and searching notes are reads. Creating or editing a note is a write.

- Confirm the exact notebook with the user when the notebook name is ambiguous instead of picking the first match.

## Do the work

- List notebooks and report each notebook name so the user can pick the right one.

- Search notes by keyword, optionally inside one notebook, and report each note title, notebook and modified time.

- Read one note and report its content as returned, without adding facts the note does not contain.

- Create a note only after the user confirms the notebook, the title and the full text to save.

## Report the result

- Summarise in Indonesian what was found or saved, with notebook names, note titles and links exactly as returned.

- Say plainly when a notebook or note was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Evernote or confirming a write, when the work stops there.

## Available connectors

- [Evernote](/opt/hatch/connectors/evernote/CONNECTOR.md) for searching and managing Evernote notes and notebooks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a Google Doc or a Muse document when the user only needs one new note written and already uses Google Docs, instead of adding a new Evernote account.

- Ask for a keyword and a date range when a search returns too many notes to read usefully.
