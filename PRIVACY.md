# Decision Radar privacy policy

Last updated: December 15, 2026

Decision Radar is a Forge app for Confluence and Jira, published by Peter Villa ("we"). This policy says what the app
reads, what it keeps, where, and for how long.

## What the app reads

- Confluence pages, comments and spaces, and Jira work items and projects on the site where it is installed, through
  Atlassian's own APIs and the Teamwork Graph. It reads them only as the signed-in user, so it sees only what that person
  can already see.
- The Atlassian account ID and display name of a decision's owner, and of the person who confirms or reviews a decision.

## What the app keeps

- Decisions found in pages: the title, the statement, the rationale, a short excerpt of the page, the page's link and
  title, the review date, and the owner's account ID and display name.
- Suggestions waiting to be confirmed, flags raised on Jira work items, the dates reminders were posted, and the account
  ID of the person who confirmed or reviewed each one.

## Where it is kept

Everything is kept in Forge hosted storage, inside Atlassian's cloud, with the site's other data. The app sends no data
to any server outside Atlassian: it declares no external fetch permissions and qualifies for Runs on Atlassian. We, the
publisher, cannot read your site's data.

## Accounts that change or close

Once a week the app checks the account IDs it keeps with Atlassian's personal data reporting API. When Atlassian reports
an account as closed, the app erases that person's account ID and the name it kept with it: the owner and reviewer fields,
the "Owner:" line on flags, and that name in the page excerpts the app copied. When Atlassian reports an account as
changed, the app fetches the person's current name again.

## How long it is kept

Until a site admin deletes the decision, or until the app is uninstalled. Atlassian deletes an app's hosted storage after
the app is uninstalled, on Atlassian's own schedule.

## What we never do

We do not sell data, use it for advertising, or use it to train AI models. Rovo features in the app run on the site's
own Rovo, under the site's Atlassian terms.

## Contact

Questions or requests: https://github.com/pvthr33/decision-radar/issues.
