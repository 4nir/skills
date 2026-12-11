# Local changes

Everything here is a copy of a public GitHub repo at the commit pinned in `sources.tsv`, except 110 files that were edited before publishing.

GitHub refuses a push that contains strings shaped like live API keys, and these upstream files use real-looking example credentials in their documentation, tests and secret-scanning fixtures. Only the credential-shaped literal was replaced, with a placeholder (`sk_live_EXAMPLE_REDACTED`, `AKIAEXAMPLEREDACT`, `ghp_EXAMPLE_REDACTED`, `github_pat_EXAMPLE_REDACTED`, `xoxb-EXAMPLE-REDACTED`, `dt0c01.EXAMPLE_REDACTED.EXAMPLE`, and a similar placeholder for each provider). Nothing else in those files changed. Diff against upstream to confirm.

Most of them sit in the security, backend and MCP packs, which is expected: a secret scanner, or a skill about secret handling, has to contain fake secrets to illustrate the rule.

| File | What was replaced |
| --- | --- |
| `backend/nitinjain999-platform-skills/plugins/platform-skills/references/kingfisher.md` | AWS-shaped access key id, GitHub-shaped token |
| `backend/nitinjain999-platform-skills/plugins/platform-skills/skills/kingfisher/SKILL.md` | AWS-shaped access key id |
| `backend/nitinjain999-platform-skills/references/kingfisher.md` | AWS-shaped access key id, GitHub-shaped token |
| `backend/nitinjain999-platform-skills/skills/kingfisher/SKILL.md` | AWS-shaped access key id |
| `design/cathrynlavery-diagram-design/scripts/test-report-issue.py` | Anthropic-shaped key |
| `devops/anmolnagpal-devops-skills/skills/gitlab-ci/evals/cases/bad-ci-shared-job-static-keys/.gitlab-ci.yml` | AWS-shaped access key id |
| `devops/anmolnagpal-devops-skills/skills/kubernetes/evals/cases/bad-values-secret-latest-noprobes/values.yaml` | AWS-shaped access key id |
| `devops/awslabs-agent-plugins/tools/evals/databases-on-aws/dsql/scripts/test_run_functional_evals.py` | AWS-shaped access key id, Anthropic-shaped key, GitHub fine-grained token |
| `devops/bagelhole-devops-security-agent-skills/infrastructure/it/startup-it-troubleshooting/SKILL.md` | Slack-shaped bot token |
| `devops/docker-skills/scripts/test_content_risk.py` | AWS-shaped access key id, GitHub-shaped token |
| `devops/dynatrace-dynatrace-for-ai/skills/dt-alerting/references/anomaly-detectors.md` | OpenAI-shaped key |
| `devops/dynatrace-dynatrace-for-ai/skills/dt-sec-insights/references/detections.md` | OpenAI-shaped key |
| `devops/dynatrace-dynatrace-for-ai/skills/dt-upgrade/references/shared/metric-transpiler/.dtmigration.example` | Dynatrace API token |
| `devops/getsentry-skills/skills/security-review/references/supply-chain.md` | AWS-shaped access key id |
| `devops/kyunghwankim-devs-kubegap/tests/test_collect_tools.py` | AWS-shaped access key id |
| `devops/modulestf-modulestf/.agents/skills/terraform-module-pr-review/references/plan-runner/smoke.sh` | AWS-shaped access key id |
| `devops/modulestf-modulestf/tests/render-comment-test.sh` | AWS-shaped access key id |
| `devops/terramate-io-agent-skills/skills/terraform-best-practices/AGENTS.md` | AWS-shaped access key id |
| `devops/terramate-io-agent-skills/skills/terraform-best-practices/rules/security-credentials.md` | AWS-shaped access key id |
| `devops/terramate-io-agent-skills/skills/terraform-best-practices/rules/security-no-hardcoded-secrets.md` | AWS-shaped access key id |
| `gamedev/kanaworksai-hue-effekseer-vfx-skill/tests/test_privacy.py` | GitHub-shaped token |
| `general/alirezarezvani-claude-skills/engineering/coding-agent-rollout/skills/coding-agent-rollout/scripts/mcp_plugin_inventory.py` | GitHub-shaped token |
| `general/alirezarezvani-claude-skills/engineering/skills/coding-agent-rollout/scripts/mcp_plugin_inventory.py` | GitHub-shaped token |
| `general/alirezarezvani-claude-skills/engineering/terraform-patterns/skills/terraform-patterns/scripts/tf_security_scanner.py` | AWS-shaped access key id |
| `general/alirezarezvani-claude-skills/productivity/handoff/skills/session-handoff/references/redaction_checklist.md` | AWS-shaped access key id |
| `general/alirezarezvani-claude-skills/productivity/handoff/skills/session-handoff/scripts/redaction_linter.py` | AWS-shaped access key id, GitHub-shaped token |
| `general/bayramannakov-claude-reflect/mod/hooks/reflect.test.tsx` | AWS-shaped access key id, GitHub-shaped token |
| `general/codejunkie99-agentic-stack/.agent/tools/_cli.py` | AWS-shaped access key id, GitHub-shaped token |
| `general/codejunkie99-agentic-stack/tests/test_claude_code_hook.py` | Stripe-shaped example key |
| `general/codejunkie99-agentic-stack/tests/test_orchestration_evolution_memory.py` | AWS-shaped access key id |
| `general/microsoft-skill-recorder/electron/sensitive/frame-heuristics.test.ts` | AWS-shaped access key id, GitHub-shaped token |
| `general/microsoft-skill-recorder/electron/sensitive/frame-redact.test.ts` | GitHub-shaped token |
| `general/microsoft-skill-recorder/evals/sensitive/fixtures/templates.ts` | AWS-shaped access key id, GitHub-shaped token |
| `general/microsoft-skill-recorder/evals/sensitive/frames.ts` | GitHub-shaped token |
| `general/microsoft-skill-recorder/evals/sensitive/ocr-images.ts` | GitHub-shaped token |
| `general/sangrokjung-claude-forge/.github/workflows/validate.yml` | AWS-shaped access key id, GitHub-shaped token |
| `general/sangrokjung-claude-forge/scripts/install-precommit.sh` | AWS-shaped access key id |
| `general/sangrokjung-claude-forge/skills/security-compliance/reference/security-architecture.md` | AWS-shaped access key id |
| `general/tw93-waza/tests/python/test_health_conversations.py` | GitHub fine-grained token |
| `general/tw93-waza/tests/python/test_health_skill_security_scan.py` | GitHub fine-grained token |
| `general/wanshuiyin-auto-claude-code-research-in-sleep/tests/test_threat_scan.py` | AWS-shaped access key id |
| `general/yaojingang-yao-meta-skill/tests/verify_trust_check.py` | GitHub-shaped token |
| `integrations/bitwize-music-studio-claude-ai-music-skills/config/config.example.yaml` | AWS-shaped access key id |
| `integrations/bitwize-music-studio-claude-ai-music-skills/reference/cloud/setup-guide.md` | AWS-shaped access key id |
| `integrations/kajisho5-transcription-skill/tests/test_vocab.py` | AWS-shaped access key id |
| `ios/ivan-magda-swift-security-skill/swift-security-expert/references/compliance-owasp-mapping.md` | Stripe-shaped example key |
| `ios/ivan-magda-swift-security-skill/swift-security-expert/references/credential-storage-patterns.md` | Stripe-shaped example key |
| `languages/anyorgname-php-skills/knowledge/atoms/audit/security/security.example-owasp-findings.yaml` | Stripe-shaped example key |
| `languages/anyorgname-php-skills/skills/audit/security/references/examples.md` | Stripe-shaped example key |
| `languages/asyrafhussin-agent-skills/skills/api-design-patterns/AGENTS.md` | Stripe-shaped example key |
| `languages/asyrafhussin-agent-skills/skills/api-design-patterns/rules/sec-sensitive-data.md` | Stripe-shaped example key |
| `languages/asyrafhussin-agent-skills/skills/react-vite-best-practices/AGENTS.md` | Stripe-shaped example key |
| `languages/asyrafhussin-agent-skills/skills/react-vite-best-practices/rules/env-sensitive-data.md` | Stripe-shaped example key |
| `languages/asyrafhussin-agent-skills/skills/technical-debt/AGENTS.md` | AWS-shaped access key id, Stripe-shaped example key |
| `languages/asyrafhussin-agent-skills/skills/technical-debt/rules/security-secrets-in-code.md` | AWS-shaped access key id, Stripe-shaped example key |
| `languages/matdev83-golang-curated-agent-skills/skills/golang-security/references/secrets.md` | AWS-shaped access key id |
| `languages/rubyroidlabs-rails-audit-skill/agents/gitleaks_agent.md` | AWS-shaped access key id |
| `languages/samber-cc-skills-golang/skills/golang-security/references/secrets.md` | AWS-shaped access key id |
| `languages/zakariaf-reactnative-skills/skills/app-variants-and-environment/tests/fixtures/check-variant-bundle/CASES.json` | OpenAI-shaped key |
| `mcp/microsoft-skills/.github/plugins/microsoft-365-agents-toolkit/skills/teams-app-developer/experts/bridge/rest-only-integration-ts.md` | Slack-shaped bot token |
| `mcp/microsoft-skills/.github/plugins/microsoft-365-agents-toolkit/skills/teams-app-developer/experts/deploy/aws-bot-deploy-ts.md` | Slack-shaped bot token |
| `mcp/microsoft-skills/.github/plugins/microsoft-365-agents-toolkit/skills/teams-app-developer/experts/deploy/azure-bot-deploy-ts.md` | Slack-shaped bot token |
| `mcp/microsoft-skills/.github/plugins/microsoft-365-agents-toolkit/skills/teams-app-developer/toolkit/environments.md` | Slack-shaped bot token |
| `release-ci/mikehasa-golive-skill/test/checks.test.ts` | Stripe-shaped example key |
| `release-ci/sudais-khalid-vibe-ship/tests/fixtures/bad/Dockerfile` | AWS-shaped access key id |
| `security/elementalsouls-claude-bughunter/docs/verification/phase2j-cloud-localstack.md` | AWS-shaped access key id, Stripe-shaped example key |
| `security/elementalsouls-claude-bughunter/engine/test_verifier.py` | AWS-shaped access key id |
| `security/elementalsouls-claude-bughunter/engine/test_verifier_redaction.py` | AWS-shaped access key id |
| `security/elementalsouls-claude-bughunter/scripts/lint_skills.py` | AWS-shaped access key id |
| `security/elementalsouls-claude-bughunter/skills/offensive-osint/references/helpers-and-automation.md` | AWS-shaped access key id |
| `security/elementalsouls-claude-bughunter/skills/offensive-osint/scripts/secret_scan.py` | AWS-shaped access key id |
| `security/elementalsouls-claude-bughunter/tests/test_secret_scan_skip_dirs.py` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/.claude/skills/run-claude-osint/SKILL.md` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/.claude/skills/run-claude-osint/smoke.sh` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/.github/workflows/lint.yml` | AWS-shaped access key id, GitHub-shaped token |
| `security/elementalsouls-claude-osint/docs/usage.md` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/examples/04-secret-hunting.md` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/skills/offensive-osint/SKILL.md` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/skills/offensive-osint/scripts/secret_scan.py` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/tests/fixtures/engagements/vuln.example/ev/js/js-secrets.txt` | AWS-shaped access key id |
| `security/elementalsouls-claude-osint/tests/smoke-test-prompts.md` | AWS-shaped access key id |
| `security/goldenwing-360-claude-security-skills/object-storage-security/SKILL.md` | AWS-shaped access key id |
| `security/goldenwing-360-claude-security-skills/secret-hygiene/SKILL.md` | AWS-shaped access key id |
| `security/ljagiello-ctf-skills/tests/test_skill_security_auditor.py` | AWS-shaped access key id, GitHub-shaped token |
| `security/mukul975-anthropic-cybersecurity-skills/skills/deploying-active-directory-honeytokens/SKILL.md` | OpenAI-shaped key |
| `security/mukul975-anthropic-cybersecurity-skills/skills/deploying-ransomware-canary-files/scripts/agent.py` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/detecting-aws-credential-exposure-with-trufflehog/SKILL.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/detecting-aws-credential-exposure-with-trufflehog/references/api-reference.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/detecting-compromised-cloud-credentials/references/api-reference.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/detecting-cryptomining-in-cloud/SKILL.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/implementing-api-key-security-controls/SKILL.md` | Stripe-shaped example key |
| `security/mukul975-anthropic-cybersecurity-skills/skills/implementing-canary-tokens-for-network-intrusion/SKILL.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/implementing-honeypot-for-ransomware-detection/scripts/process.py` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/implementing-llm-guardrails-for-security/references/api-reference.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/implementing-secret-scanning-with-gitleaks/assets/template.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/implementing-secret-scanning-with-gitleaks/references/api-reference.md` | AWS-shaped access key id |
| `security/mukul975-anthropic-cybersecurity-skills/skills/testing-for-sensitive-data-exposure/references/api-reference.md` | AWS-shaped access key id |
| `testing/fishzjp-qa-skills/tests/test_memory_validator.py` | AWS-shaped access key id |
| `testing/spruikco-fat-agent-skill/plugins/fat-agent/tests/test_security_depth.py` | AWS-shaped access key id, Stripe-shaped example key |
| `testing/testland-qa/dist/anthropic-evals/qa-defect-management/bug-tracker-workflow/ci-filer-duplicate-storm/files/ci/file-bug.js` | GitHub-shaped token |
| `testing/testland-qa/dist/anthropic-evals/qa-payment/stripe-test-cards-and-webhooks/stripe-raw-body/files/.env.local` | Stripe-shaped test key |
| `testing/testland-qa/plugins/qa-defect-management/skills/bug-tracker-workflow/evals/ci-filer-duplicate-storm/task.md` | GitHub-shaped token |
| `testing/testland-qa/plugins/qa-payment/skills/stripe-test-cards-and-webhooks/evals/stripe-raw-body/task.md` | Stripe-shaped test key |
| `testing/uipath-coder_eval/.github/workflows/pr-checks.yml` | Anthropic-shaped key |
| `testing/uiverify-uiverify/packages/cli/src/history.test.ts` | GitHub fine-grained token |
| `testing/willcoliveira-qualiow-exploratory-testing-skills/tests/unit/hooks.test.ts` | AWS-shaped access key id, GitHub-shaped token, Slack-shaped bot token |
| `testing/willcoliveira-qualiow-exploratory-testing-skills/tests/unit/redact-hardening.test.ts` | AWS-shaped access key id, Slack-shaped bot token |
| `testing/willcoliveira-qualiow-exploratory-testing-skills/tests/unit/redact.test.ts` | AWS-shaped access key id, GitHub-shaped token, Slack-shaped bot token |
| `testing/willcoliveira-qualiow-exploratory-testing-skills/tests/unit/triage-scrub.test.ts` | GitHub-shaped token |
| `web/ethanplusai-astro-conversion-kit/test/convert/media.test.mjs` | AWS-shaped access key id |

If you need the original text, fetch it from the upstream repo at the commit in `sources.tsv`.
