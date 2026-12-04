# Vercel

## Status in Muse, read this first

- This is a playbook only, adapted from the Skill Hub Vercel skill (AGPL-3.0, wahyunuriman999/Muse-Skill-Hub). No Skill Hub driver, MCP server or CLI from that repo was copied or installed here.

- Muse has a Vercel connector at `/opt/hatch/connectors/vercel/CONNECTOR.md` that deploys websites and web apps to Vercel, inspects projects, deployments and logs, changes settings, environment variables, domains and DNS, and buys domains or upgrades with approval. Use that connector first and follow its setup and connection check.

- If Vercel is not connected, do not claim to deploy anything or read any project. Tell the user in Indonesian what to connect and stop until the connection is verified.

- Never invent a project name, deployment ID, domain or environment variable. Use only the values the connector returns or the user supplies, and never put a secret value in chat.

## Understand the request

- Parse the project, deployment, domain and environment from the request and ask when any of them is missing.

- Separate a read request from a write request. Listing projects and deployments and reading logs are reads. Deploying, promoting to production or changing a setting is a write.

- Confirm the exact project with the user when the project name is ambiguous instead of picking the first match.

## Do the work

- List projects and deployments and report each project name, deployment status, URL and time.

- Read deployment logs when a deploy fails and report the actual error as returned, not a guess.

- Deploy or promote to production only after the user confirms the project and the deployment to promote.

- Change an environment variable, domain or setting only after the user confirms the exact name and value, and warn them when the change needs a redeploy.

## Report the result

- Summarise in Indonesian what was found or deployed, with project names, deployment URLs and statuses exactly as returned.

- Say plainly when a project or deployment was not found instead of substituting a similar one.

- Say what still needs the user, such as connecting Vercel, approving a purchase or confirming a deploy, when the work stops there.

## Available connectors

- [Vercel](/opt/hatch/connectors/vercel/CONNECTOR.md) for deploying to Vercel and inspecting projects, deployments and logs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a Muse artifact preview first when the user only wants to see a page before deploying it anywhere.

- Ask whether the deploy should go to preview or production before deploying, since production is public at once.
