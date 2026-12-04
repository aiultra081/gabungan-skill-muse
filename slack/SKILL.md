# Slack

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Slack skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Slack connector at `/opt/hatch/connectors/slack/CONNECTOR.md` that searches and reads Slack messages, channels, threads and canvases and sends, schedules or drafts messages as the user. Use that connector first and follow its setup and connection check.

- If Slack is not connected, do not claim to read any channel or send any message. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never use a channel name alone when two channels share it. Use the channel ID the connector returns and confirm with the user when the name is ambiguous.

## Understand the request

- Parse the channel, person, thread, date range or search keywords from the request and ask when any of them is missing.

- Separate a read request from a send request. Listing channels, reading messages and searching history are reads. Sending, replying or reacting is a write that changes what other people see.

- Ask which workspace to use when the user has more than one Slack workspace connected.

## Do the work

- List channels and report each channel name and ID so the user can pick the right one.

- Read recent messages from one channel and report the sender, time and text in order, without adding words the sender did not write.

- Search message history by keyword and report the matching messages with their channel, sender and time.

- Read a thread in full before summarising it, so a reply is not mistaken for the original question.

- Send a message only after the user confirms the exact channel, the exact text and whether it is a new message or a thread reply.

## Report the result

- Summarise in Indonesian what was read or sent, with channel names, message links and timestamps exactly as returned.

- Say plainly when a channel or message was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Slack or confirming a send, when the work stops there.

## Available connectors

- [Slack](/opt/hatch/connectors/slack/CONNECTOR.md) for reading and searching Slack messages and sending messages as the user.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a short summary with the original message links instead of copying a long channel history into chat.

- Ask for a date range when a search returns too many messages to read usefully.
