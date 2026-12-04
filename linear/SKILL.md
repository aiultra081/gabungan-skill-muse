# Linear

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Linear skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Linear connector at `/opt/hatch/connectors/linear/CONNECTOR.md` that finds and manages Linear issues, projects, comments and labels and reads cycles and documents. Use that connector first and follow its setup and connection check.

- If Linear is not connected, do not claim to read any issue or project. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a team ID, issue ID or priority. Use only the IDs the connector returns or the user supplies.

## Understand the request

- Parse the team, project, issue title, priority and cycle from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing issues and reading a project are reads. Creating an issue, changing a priority or moving an issue is a write.

- Confirm the exact team with the user when the team name is ambiguous instead of picking the first match.

## Do the work

- List issues for one team or project and report each issue identifier, title, priority and status.

- Read one issue and report its description, comments, labels and status as returned.

- Create an issue only after the user confirms the team, the title and the description. The source skill requires a team ID and a title.

- Change a priority or status only after the user confirms the new value in their own words.

## Report the result

- Summarise in Indonesian what was found or done, with team names, issue identifiers, priorities and links exactly as returned.

- Say plainly when a team, project or issue was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Linear or confirming a write, when the work stops there.

## Available connectors

- [Linear](/opt/hatch/connectors/linear/CONNECTOR.md) for finding and managing Linear issues and projects.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the issues grouped by status or priority when a project has many issues, instead of one long flat list.

- Ask for the cycle or sprint when the user only wants the current work, not the whole backlog.
