# Decision Radar

Decision Radar is a Forge app for Confluence and Jira. It finds the decisions your team already made in Confluence pages
and flags new Jira work that would reopen them, with the reason, the owner and the Teamwork Graph link.

- **Decisions found and confirmed, never invented:** Radar suggests decisions from your pages; a person confirms each one
  before it enters the register, with an owner and a review date.
- **Conflict flags with reasons:** when a Jira work item would undo a confirmed decision, its panel shows the decision,
  why it matched, and who owns it.
- **Permission-aware:** a decision shows only to people who can read the page it came from.
- **Reminders:** when a decision is due for review, Radar posts a reminder comment on its page.

Radar runs on Atlassian: Forge-hosted storage only, no external egress.

## This repository

It holds the app's public documents only, not its source code:

- [Privacy policy](PRIVACY.md)
- [Terms of use](TERMS.md)
- [Third-party notices](THIRD-PARTY-NOTICES.md): every open-source package the app ships, with its licence text.

## Support

Open an issue in this repository: https://github.com/pvthr33/decision-radar/issues
