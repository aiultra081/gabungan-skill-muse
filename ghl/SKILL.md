# GoHighLevel

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub GoHighLevel skill, listed there as ghl (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a HighLevel connector at `/opt/hatch/connectors/ghl/CONNECTOR.md` that manages HighLevel CRM contacts, opportunities and pipelines, appointments, workflow automations and campaigns, invoices and payments, and reads, sends or schedules messages in customer conversations. Use that connector first and follow its setup and connection check.

- If HighLevel is not connected, do not claim to read any contact or pipeline. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a contact ID, phone number, email or location ID. Use only the values the connector returns or the user supplies, and never put a secret or token in chat.

## Understand the request

- Parse the contact name, phone, email, pipeline, appointment time and message from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing contacts and reading one contact are reads. Creating a contact, booking an appointment or sending a message is a write.

- Confirm the exact location or sub account with the user when more than one is connected, since contacts live under a location.

## Do the work

- List and search contacts and report each contact name, phone, email and tags as returned.

- Read one contact and report its details, opportunities and appointments as returned.

- Create a contact only after the user confirms the first name, last name, email, phone and location. The source skill lists those fields and requires none of them alone, so ask for the ones the user wants stored.

- Book an appointment or send a message only after the user confirms the contact, the time and the exact message text.

## Report the result

- Summarise in Indonesian what was found or done, with contact names, phones, emails, appointment times and links exactly as returned.

- Say plainly when a contact was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting HighLevel or confirming a write, when the work stops there.

## Available connectors

- [HighLevel](/opt/hatch/connectors/ghl/CONNECTOR.md) for managing HighLevel contacts, pipelines, appointments and messages.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer Google Contacts when the user only needs a simple contact saved and has no HighLevel account, instead of adding a new CRM account.

- Ask for the location first when a search returns contacts from several locations, since names repeat across locations.
