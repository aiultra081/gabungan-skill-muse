# GitHub

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub GitHub skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server, CLI or token from that repo was copied or installed here.

- Muse has a GitHub connector at `/opt/hatch/connectors/github/CONNECTOR.md` that searches and works with repositories, files, issues and pull requests through GitHub's official MCP server. Use that connector first and follow its setup and connection check.

- If the GitHub account is not connected, do not claim access to private repositories or issues. Tell the user in Indonesian what to connect and stop at the read step until the connection is verified.

- For public repositories only, `browser.search` and `browser.open` can read public pages as a fallback. Never invent repository, issue or pull request data.

## Understand the request

- Parse the owner, repository name, search keywords, issue number or pull request number from the request and ask when any of them is missing.

- Separate a read request from a write request. Searching repositories, reading a repository, listing issues and reading a pull request are reads. Creating an issue, commenting or changing anything is a write.

- Confirm the exact repository with the user when the name is ambiguous instead of guessing a similarly named repository.

## Do the work

- Search public repositories by keyword and report the full repository name, its description, its star count and its URL.

- Read one repository and report its description, its default branch, its topics and its README summary when asked.

- List issues for a repository and report each issue number, title, state and author, with a link when the connector returns one.

- Create an issue only after the user confirms the owner, repository, title and body in their own words. Never create an issue silently.

## Report the result

- Summarise in Indonesian what was found or done, with repository names, issue numbers, URLs and timestamps exactly as returned.

- Say plainly when a repository, issue or pull request was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting GitHub or confirming a write, when the work stops there.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for searching repositories and working with files, issues and pull requests.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for the exact repository URL when the user only gives a project name, since names repeat across owners.

- Offer a web search of the public repository when GitHub is not connected and the repository is public.
