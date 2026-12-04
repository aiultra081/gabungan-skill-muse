# Dropbox

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Dropbox skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Dropbox connector at `/opt/hatch/connectors/dropbox/CONNECTOR.md` that finds, reads, uploads, downloads, organizes and shares Dropbox files and folders and collects files with file requests. Use that connector first and follow its setup and connection check.

- If Dropbox is not connected, do not claim to read any Dropbox file. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a file path or share link. Use only the paths the connector returns or the user supplies.

## Understand the request

- Parse the file or folder path and the action wanted from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing a folder and reading metadata are reads. Uploading, moving, deleting or sharing is a write.

- Confirm the exact folder with the user when the folder name is ambiguous instead of picking the first match.

## Do the work

- List a folder and report each item name, type, size and modified time. The source skill uses an empty path for the root.

- Read metadata for one file or folder path and report its name, size and modified time as returned.

- Upload, move or rename a file only after the user confirms the file, the source and the destination path.

- Share a file only after the user confirms who may open the link, and report the exact link as returned.

- Delete a file only after the user confirms which file, by path, and what should happen to it.

## Report the result

- Summarise in Indonesian what was found or done, with file and folder paths, sizes and links exactly as returned.

- Say plainly when a file or folder was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Dropbox or confirming a write, when the work stops there.

## Available connectors

- [Dropbox](/opt/hatch/connectors/dropbox/CONNECTOR.md) for finding, reading, uploading, downloading and sharing Dropbox files.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer Google Drive when the user only needs a file stored and shared and already has Google Drive connected, instead of adding a new Dropbox account.

- Ask for the destination folder before uploading, since files uploaded to the root are hard to find later.
