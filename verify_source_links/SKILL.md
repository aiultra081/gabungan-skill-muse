# Verify Source Links Before Presenting Them

## Collect only links the source contains

- Read the source thread or page and note each item with the exact link the source shows for it.

- Keep an item without a link as a name and description only and do not build a link from its name.

- Treat a search result or a remembered address as a lead to check and not as a verified link.

## Verify each link against its item

- Open each candidate link with `browser.open` when page text can settle the match.

- Use `browser.browse` for a live page when the source needs a login or JavaScript to show the link.

- Compare the opened page title and content with the item name and description before you pair them.

- Drop a link that does not match its item and keep the item unlinked until a matching link is found.

## Present only verified links

- Present a link only when you saw it in the source or opened it and confirmed the match.

- State how many items had a verified link when the source left some items without one.

- Keep the verified link with its item in the order the source presents them and do not pair links by order alone.

## Correct an unverified list promptly

- Reopen the source and check each presented link when you find a guessed or generic link in a list you sent.

- Send a correction that names the verified links and removes the unverified ones and say the removed links were not in the source.

- Do not present a corrected list until every link in it passes the check above.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to paste the source thread or page when a summary needs links and the source text is not available to you.

- Present the item names without links and offer to verify links later when the source cannot be opened.
