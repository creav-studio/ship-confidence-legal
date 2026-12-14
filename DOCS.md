# Ship Confidence for Jira — User guide

Ship Confidence tells you whether a Jira release is ready to ship, and exactly why. It runs on Atlassian Forge, reads issues and versions in Jira Cloud, and stores nothing outside Atlassian.

## Install and open
1. Install the app on your Jira Cloud site from Atlassian Marketplace.
2. Open any Jira project, then choose **Project pages > Ship Confidence**.
3. Pick a version (release) from the list.

No setup, credentials or extra accounts are needed beyond Jira access.

## Try it with sample data
If the project has no versions, click **Create a sample release**. It creates a demo version with sample issues so you can see every feature. The demo version "Demo 2.0" starts at 28 out of 100.

## Readiness score
The page shows a 0-100 score and a verdict: **GO**, **CAUTION** or **NO-GO**. The score comes from five rules:
- time left against open scope
- blocked work (issues blocked by unfinished issues)
- high-priority issues still open
- issues with no assignee
- overdue issues

Every point lost names its rule and links to the issues behind it.

## Rehearsal
Mark issues as resolved, deferred or assigned and watch the score move. Rehearsal happens in the page only. Nothing is written to Jira.

## Find the fastest path to GO
One click picks the shortest list of moves that reaches GO, with the score after each step.

## Release notes
Turns the issues already done in a version into Markdown release notes you can paste into Confluence or a changelog. Open work is left out and counted, so the notes never promise what has not shipped.

## Release Captain (Rovo agent)
In Rovo, chat with the agent **Release Captain** and ask, for example, "Are we ready to ship?" or "What is blocking this release?". It answers from the same data as the page.

## Permissions and data
The app reads Jira issues, versions and project data. It also creates the sample release when you ask for it. It stores nothing outside Atlassian. See [PRIVACY.md](PRIVACY.md) and [TERMS.md](TERMS.md).

## Support
Open an issue at https://github.com/creav-studio/ship-confidence-legal/issues
