# Canva

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Canva skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Canva connector at `/opt/hatch/connectors/canva/CONNECTOR.md` that creates and edits Canva designs such as social posts, presentations, posters and flyers, generates images and removes backgrounds, resizes and exports designs, and uses brand templates and assets. Use that connector first and follow its setup and connection check.

- If Canva is not connected, do not claim to read or edit any design. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a design ID, template name or export URL. Use only the IDs the connector returns or the user supplies.

## Understand the request

- Parse the design type, size, text, colours, brand template and export format from the request and ask when any of them is missing.

- Separate a read request from an edit request. Listing designs and reading one design are reads. Creating or editing a design is a write.

- Confirm the exact design with the user when the design name is ambiguous instead of picking the first match.

## Do the work

- List designs and report each design name, type and last modified time.

- Read one design and report its pages, text, images and size as returned.

- Create a design only after the user confirms the type, size and main text. Offer a brand template first when the user has one.

- Edit a design only after the user confirms the exact change in their own words, and export it only after the user confirms the format.

## Report the result

- Summarise in Indonesian what was found, created or edited, with design names, sizes and export links exactly as returned.

- Say plainly when a design or template was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Canva or confirming an edit, when the work stops there.

## Available connectors

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for creating, editing and exporting Canva designs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a Muse artifact or generated image instead when the user only needs one simple graphic and has no Canva account.

- Ask for the exact post size, such as 9:16 vertical, before creating a social design, since resizing after is wasteful.
