# Local changes

Everything here is a copy of a public GitHub repo at the commit pinned in `sources.tsv`, except seven files that were edited before publishing.

GitHub refuses a push that contains strings shaped like live API keys, and these upstream files use real-looking example credentials in their documentation and tests. Only the credential-shaped literal was replaced, with a placeholder (`sk_live_EXAMPLE_REDACTED`, `AKIAEXAMPLEREDACT`, `ghp_EXAMPLE_REDACTED`, `github_pat_EXAMPLE_REDACTED`, `xoxb-EXAMPLE-REDACTED`). Nothing else in those files changed. Diff against upstream to confirm.

| File | What was replaced |
| --- | --- |
| `backend/nitinjain999-platform-skills/plugins/platform-skills/skills/kingfisher/SKILL.md` | AWS-shaped access key id |
| `backend/nitinjain999-platform-skills/plugins/platform-skills/references/kingfisher.md` | AWS-shaped access key id, GitHub-shaped token |
| `backend/nitinjain999-platform-skills/skills/kingfisher/SKILL.md` | AWS-shaped access key id |
| `backend/nitinjain999-platform-skills/references/kingfisher.md` | AWS-shaped access key id, GitHub-shaped token |
| `design/cathrynlavery-diagram-design/scripts/test-report-issue.py` | AWS-shaped access key id, GitHub fine-grained token, Slack-shaped bot token |
| `ios/ivan-magda-swift-security-skill/swift-security-expert/references/compliance-owasp-mapping.md` | Stripe-shaped example key |
| `ios/ivan-magda-swift-security-skill/swift-security-expert/references/credential-storage-patterns.md` | Stripe-shaped example key |

If you need the original text, fetch it from the upstream repo at the commit in `sources.tsv`.
