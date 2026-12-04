# Box

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Box skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Box connector at `/opt/hatch/connectors/box/CONNECTOR.md` that finds, reads, uploads, downloads, moves, shares and restores Box files and folders and manages comments and metadata. Use that connector first and follow its setup and connection check.

- If Box is not connected, do not claim to read any Box file. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a file ID, folder ID or share link. Use only the IDs the connector returns or the user supplies.

## Understand the request

- Parse the file or folder name, the folder path and the action wanted from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing a folder, reading file info and downloading are reads. Uploading, moving, renaming, deleting or sharing is a write.

- Confirm the exact folder with the user when the folder name is ambiguous instead of picking the first match.

## Do the work

- List a folder and report each item name, type, size and modified time. The source skill uses folder ID 0 for the root.

- Read file info for one file and report its name, size, owner and modified time as returned.

- Upload, move or rename a file only after the user confirms the file, the source and the destination folder.

- Share a file only after the user confirms who may open the link, and report the exact link as returned.

- Delete or restore a file only after the user confirms which file, by name or ID, and what should happen to it.

## Report the result

- Summarise in Indonesian what was found or done, with file and folder names, sizes and links exactly as returned.

- Say plainly when a file or folder was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Box or confirming a write, when the work stops there.

## Available connectors

- [Box](/opt/hatch/connectors/box/CONNECTOR.md) for finding, reading, uploading, downloading and sharing Box files.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer Google Drive when the user only needs a file stored and shared and already has Google Drive connected, instead of adding a new Box account.

- Ask for the destination folder before uploading, since files uploaded to the root are hard to find later.
