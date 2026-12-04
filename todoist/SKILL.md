# Todoist

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Todoist skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Todoist connector at `/opt/hatch/connectors/todoist/CONNECTOR.md` that finds and manages Todoist tasks, projects, sections, comments, labels, filters and reminders. Use that connector first and follow its setup and connection check.

- If Todoist is not connected, do not claim to read any task list. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a task ID, project ID or due date. Use only the IDs the connector returns or the user supplies.

## Understand the request

- Parse the task text, project, label, filter and due date from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing tasks is a read. Creating, completing or deleting a task is a write.

- Confirm the exact project with the user when the project name is ambiguous instead of picking the first match.

## Do the work

- List tasks and report each task text, project, label and due date.

- Read one task and report its comments, labels and reminders as returned.

- Create a task only after the user confirms the task text and, when known, the project and due date. The source skill requires the task content.

- Complete or delete a task only after the user confirms which task, by name or ID, and what should happen to it.

## Report the result

- Summarise in Indonesian what was found or done, with task names, projects and due dates exactly as returned.

- Say plainly when a task or project was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Todoist or confirming a write, when the work stops there.

## Available connectors

- [Todoist](/opt/hatch/connectors/todoist/CONNECTOR.md) for finding and managing Todoist tasks and projects.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the tasks grouped by project or due date when the list is long, instead of one flat list.

- Ask for a filter or label when the user only wants one kind of task.
