# Figma

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Figma skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Figma connector at `/opt/hatch/connectors/figma/CONNECTOR.md` that inspects Figma designs and FigJam boards with components, variables, libraries and assets, turns designs into code, edits designs and generates diagrams. Use that connector first and follow its setup and connection check.

- If Figma is not connected, do not claim to read any private file. Tell the user in Indonesian what to connect and stop until the connection is verified.

- For a public Figma link only, `browser.open` can read the public page as a fallback. Never invent file contents, component names or export URLs.

## Understand the request

- Parse the Figma file URL or file key, the page, frame or node to inspect and the export format from the request and ask when any of them is missing.

- Take the file key from the file URL the user supplies, and confirm it when the URL is unclear instead of guessing a key.

- Separate a read request from an edit request. Reading a file and exporting an image are reads. Editing a design is a write.

## Do the work

- Read a Figma file and report its pages, frames, components and structure as returned.

- Export a node as an image only after the user confirms the file, the node and the format and scale. The source skill requires a file key and node IDs.

- Turn a design into code only when the user asks for it, and report which frame the code came from.

- Edit a design only after the user confirms the exact change in their own words.

## Report the result

- Summarise in Indonesian what was found or exported, with file names, frame names, export URLs and links exactly as returned.

- Say plainly when a file, page or node was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Figma or confirming an edit, when the work stops there.

## Available connectors

- [Figma](/opt/hatch/connectors/figma/CONNECTOR.md) for inspecting Figma designs, exporting assets and turning designs into code.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for a screenshot or a link to the exact frame when the user only describes a design, since a name alone may match several frames.

- Offer an image export at a higher scale when the user needs the asset for print or a large screen.
