# Zoom

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Zoom skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Zoom connector at `/opt/hatch/connectors/zoom/CONNECTOR.md` that schedules, updates and cancels Zoom meetings, reads recordings, transcripts and summaries, and uses Team Chat and Tasks through Zoom's official servers. Use that connector first and follow its setup and connection check.

- If Zoom is not connected, do not claim to schedule or read any meeting. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a meeting ID, join link or start time. Use only the values the connector returns or the user supplies.

## Understand the request

- Parse the meeting topic, date, start time, duration and participants from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing meetings and reading a recording are reads. Scheduling, updating or cancelling a meeting is a write.

- Confirm the timezone with the user when the meeting time is ambiguous, and state the timezone in every reply about a meeting time.

## Do the work

- List meetings and report each meeting topic, start time, duration and join link as returned.

- Schedule a meeting only after the user confirms the topic, start time and duration. The source skill requires a topic.

- Read a recording or transcript only for a meeting the user owns or is invited to, and report the summary and the recording link as returned.

- Update or cancel a meeting only after the user confirms which meeting, by topic and time, and what should change.

## Report the result

- Summarise in Indonesian what was found or done, with meeting topics, times, timezones and join links exactly as returned.

- Say plainly when a meeting was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Zoom or confirming a schedule, when the work stops there.

## Available connectors

- [Zoom](/opt/hatch/connectors/zoom/CONNECTOR.md) for scheduling Zoom meetings and reading recordings and transcripts.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a Google Calendar event alongside the Zoom meeting when the user wants the meeting on their calendar too, and use the scheduling skill for that part.

- Ask whether the meeting needs a recording before scheduling it, since recording settings are set at creation.
