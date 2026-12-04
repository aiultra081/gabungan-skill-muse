# Klaviyo

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Klaviyo skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Klaviyo connector at `/opt/hatch/connectors/klaviyo/CONNECTOR.md` that reads and manages Klaviyo email and SMS marketing campaigns, flows, lists, segments, subscriptions and reports, and sends approved campaigns. Use that connector first and follow its setup and connection check.

- If Klaviyo is not connected, do not claim to read any list or campaign. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a list ID, campaign ID, segment or subscriber count. Use only the values the connector returns or the user supplies.

## Understand the request

- Parse the list, segment, campaign, flow and date range from the request and ask when any of them is missing.

- Separate a read request from a send request. Listing lists and campaigns and reading a report are reads. Sending a campaign or changing a flow is a write that reaches subscribers.

- Confirm the exact list or segment with the user when the name is ambiguous instead of picking the first match.

## Do the work

- List lists and report each list name and subscriber count as returned.

- List campaigns and report each campaign name, status and send time as returned.

- Read a campaign report and report opens, clicks and sends exactly as returned, without adding a benchmark the report does not contain.

- Send a campaign only after the user confirms the campaign, the list and the send time in their own words, and report the confirmation back before sending.

## Report the result

- Summarise in Indonesian what was found or sent, with list names, campaign names, counts and links exactly as returned.

- Say plainly when a list or campaign was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Klaviyo or confirming a send, when the work stops there.

## Available connectors

- [Klaviyo](/opt/hatch/connectors/klaviyo/CONNECTOR.md) for reading and managing Klaviyo campaigns, flows, lists and segments.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a draft of the email or SMS text first when the user only wants help writing, instead of opening Klaviyo at all.

- Ask for the reporting period before reading a report, since lifetime totals and one month totals answer different questions.
