# Build the Daily Bapas Magelang Publication Report

## Use the master format exactly

- Read `~/workspace/laporan-media/format-master.md` before you build any report.

- Copy the wording and order of the master format exactly and fill only the bracketed fields.

- Fill the day and date from the current day when you build the report.

- Count only verified publications for Media Eksternal, Media Internal and Total Publikasi and check that the total equals the sum of the two counts.

- Do not present a summary version or a reworded version as the report.

## Verify every link against its title

- Treat every Facebook link the user sends as unlabeled until you check it.

- Open or scrape each link and match it to its title from the page content, not from its position in the message.

- Never pair links with titles by order when the links arrive in random order or without labels.

- Leave a link unmatched and ask the user when its page cannot be checked or its title cannot be confirmed.

- List a link under a title only after that match is confirmed, and keep the link that belongs to each platform under that platform heading.

## Show the report first and wait for approval

- Show the finished report in the Laporan media chat first so the user can read it.

- Wait for the user to say the report is ready before you send anything to WhatsApp.

- Do not treat a request to prepare or preview a report as approval to send it.

## Send one report per message and report delivery honestly

- Send one report in each WhatsApp message when the user approves sending.

- Keep each report separate and do not combine reports into one message.

- Say a report is sent only after its delivery is confirmed, and say it is still running or queued while it is still running or queued.

- Report exactly which reports arrived and which are still pending when only some have arrived.

- Follow [Verify Alert Delivery Before You Promise It](~/workspace/custom-skills/alert_delivery_check/SKILL.md) before you promise WhatsApp delivery.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the missing title or the correct link when a page cannot be checked instead of guessing the pairing.

- Ask the user to resend a link that returns an error instead of reusing a link from another title.

- Use [Messaging](/opt/muse/skills/messaging/SKILL.md) when the task is to message another person rather than to send the user a report.
