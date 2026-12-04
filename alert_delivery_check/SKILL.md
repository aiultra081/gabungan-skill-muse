# Verify Alert Delivery Before You Promise It

## Check the channel before you promise delivery

- Read `~/docs/calls-texts-notifications.md` before you describe a push notification, a text, or a scheduled alert.

- Read `~/docs/chat-connections/whatsapp.md` before you offer a WhatsApp connection or WhatsApp alerts.

- Check memory and the current conversation for the user country, the device in use, and whether the Muse app is installed or available in that country.

- Treat a deep link as an app flow when the guide says the app owns it, and never present it as a plain web page that works on its own.

## Check the app and connection status

- Call `chat.connection_status` with provider whatsapp before you offer the WhatsApp link, and use the returned status to decide what to offer.

- Treat link pending as unfinished, and tell the user to finish the flow in the app instead of saying WhatsApp is connected.

- Treat an attention reason as WhatsApp not working right now, and explain that without offering a link or calling the channel unsupported.

- Wait for a fresh status result when the status is checking, and do not offer a link while the result is unavailable.

## Offer only the delivery you verified

- Offer push only when the app is installed and notifications are enabled, and state that push cannot be verified and does not override silent mode or Do Not Disturb.

- Offer web delivery only as messages the user sees when the web chat is reopened, and state that there is no push after the browser tab is closed.

- Describe a scheduled check as a periodic check with its interval, and state that a change between checks can be missed.

- Offer the web scheduled check as the fallback when no app or linked channel is proven, and ask the user to open the web chat at the agreed times.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask which channel the user already opens reliably, and build the alert around that channel instead of a channel they cannot install.

- Offer once to file feedback about a missing app or channel in the user country, and file it only after the user agrees.

- Use [Messaging](/opt/muse/skills/messaging/SKILL.md) when the task is to message another person, and use [Scheduling](/opt/muse/skills/scheduling/SKILL.md) when the task is to agree a meeting time.
