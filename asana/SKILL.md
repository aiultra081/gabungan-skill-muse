# Asana

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Asana skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has an Asana connector at `/opt/hatch/connectors/asana/CONNECTOR.md` that reads and manages Asana projects, tasks, owners, due dates, comments and project status updates. Use that connector first and follow its setup and connection check.

- If Asana is not connected, do not claim to read any project or task. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a project ID, task ID or assignee. Use only the IDs the connector returns or the user supplies.

## Understand the request

- Parse the project, task name, owner, due date and status from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing tasks and reading a project are reads. Creating a task, assigning an owner or changing a due date is a write.

- Confirm the exact project with the user when the project name is ambiguous instead of picking the first match.

## Do the work

- List tasks for one project and report each task name, assignee, due date and status.

- Read one task and report its notes, comments, owner and due date as returned.

- Create a task only after the user confirms the project, the task name, the notes and the due date. The source skill requires a project ID and a task name.

- Assign an owner or change a due date only after the user confirms the new value in their own words.

## Report the result

- Summarise in Indonesian what was found or done, with project names, task names, owners, due dates and links exactly as returned.

- Say plainly when a project or task was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Asana or confirming a write, when the work stops there.

## Available connectors

- [Asana](/opt/hatch/connectors/asana/CONNECTOR.md) for reading and managing Asana projects and tasks.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the tasks grouped by owner or due date when a project has many tasks, instead of one long flat list.

- Ask for a due date range when the user only wants what is due soon.
