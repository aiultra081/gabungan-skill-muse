# Zapier

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Zapier skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Zapier connector at `/opt/hatch/connectors/zapier/CONNECTOR.md` that runs Zapier actions to automate work across the apps the user connected to Zapier, including apps with no connector of their own, and manages which actions are enabled. Use that connector first and follow its setup and connection check.

- If Zapier is not connected, do not claim to trigger any Zap or run any cross app action. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a webhook URL, Zap name or payload field. Use only the values the connector returns or the user supplies, and never put a secret or token in chat.

## Understand the request

- Parse the target app, the action to run and the data to send from the request and ask when any of them is missing.

- Separate a read request from a trigger request. Listing enabled actions is a read. Triggering a Zap sends data to another app and is a write.

- Confirm the exact Zap or action with the user when the name is ambiguous instead of picking the first match.

## Do the work

- List the enabled Zapier actions and report what each one does, so the user can pick the right one.

- Trigger a Zap only after the user confirms the action and the exact payload to send. The source skill triggers a Zapier Catch Hook with a JSON payload.

- Check the connector result after a trigger and report whether the action ran, failed or is waiting on the other app.

- Build a new workflow only when the user asks for one, and describe each step before creating it.

## Report the result

- Summarise in Indonesian what was triggered or listed, with action names and the payload fields exactly as sent.

- Say plainly when an action was not found or a trigger failed, with the error as returned, instead of claiming it worked.

- Say what still needs the user, such as connecting Zapier or confirming a trigger, when the work stops there.

## Available connectors

- [Zapier](/opt/hatch/connectors/zapier/CONNECTOR.md) for running Zapier actions across connected apps.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer the direct connector for an app when Muse already has one for it, instead of routing through Zapier.

- Ask the user to test a Zap with one small payload first, before sending a large batch through it.
