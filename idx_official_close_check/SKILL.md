# Verify Indonesian Stock Closing Prices

## Distinguish the official close from the last trade

- Treat the last traded price and the official closing price as different numbers when the exchange runs a closing auction.

- Treat any price taken before the market close as an intraday snapshot and label it with its time in WIB.

- Report a price as the close only after the source shows the market closed or shows an official close field.

## Verify each price before you report it

- Fetch a fresh quote for each ticker from the official exchange or a live market data source near reporting time.

- Compare the official close with any other quote you saw and use the official close when they differ.

- Recompute profit and loss and the distance to each target from the verified closes and do not reuse figures computed from an earlier price.

- Use a user supplied average exactly as the user stated it and mark any average you did not verify as unverified instead of rounding it into a reported figure.

## Present the result with its source

- State each closing price with its source and its time in WIB and say whether it is an official close or an intraday snapshot.

- State when a close is still provisional because the official close is not yet published and say when you will check again.

- Correct a reported close promptly when a later official figure differs and restate the affected profit and loss and target distances.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Delay a daily report until the official closes are published instead of reporting last traded prices as closes.

- Cross check a disputed close in the broker app and report the disagreement to the user instead of choosing silently.

- Ask the user for the official close when live sources disagree and no official figure is available.
