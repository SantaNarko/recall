# Code signing policy

Windows downloads of this project (the installer and the portable program) are built by GitHub Actions from the public source in this repository ([`.github/workflows/release.yml`](.github/workflows/release.yml)). Nothing is built or signed by hand.

When signing is set up, the release files are signed with: free code signing provided by [SignPath.io](https://about.signpath.io), certificate by [SignPath Foundation](https://signpath.org).

## Team

| Role | Who |
|---|---|
| Author, reviewer and approver | [Vakaris Jonas Jankauskas (@Vakajank-cy)](https://github.com/Vakajank-cy) |

Every signing request is approved by hand by the approver. All team members use two-factor authentication on GitHub and SignPath.

## Privacy

This program does not send any information to other networked systems unless the user asks for it. One exception is the automatic check for new versions, which asks GitHub for the latest release.
