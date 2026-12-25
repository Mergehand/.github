# Mergehand

Mergehand takes a task from your issue tracker to a merge request, with a person approving at two points:

1. **Plan approval before any code is written** – an AI coding agent analyzes the ticket and proposes an implementation plan with acceptance criteria.
2. **Execution on your own runner** – isolated containers run either in Docker on your own machine or VM, or with zero local installation inside a dedicated private CI pipeline repository on your code host.
3. **Final review before push** – inspect the test report, deterministic sensitive-file diff warnings, testing guide and full diff before the first push. Mergehand never merges.

Start a [30-day free trial](https://app.mergehand.com/signup) (no credit card required) or explore [mergehand.com](https://mergehand.com/).

## Runner Templates & Security Reference

- **[Mergehand/runner](https://github.com/Mergehand/runner)** – public Docker Compose template, `.env` / `runner.env` options (`MERGEHAND_RUNNER_UPDATE=0`), CI pipeline workflow definitions (GitHub Actions, GitLab CI, Bitbucket Pipelines, Forgejo Actions) and `SECURITY.md` with `docker inspect` verification commands
- **[Runner setup guide](https://mergehand.com/runner-setup)** – step-by-step setup for CI pipeline runners and Docker runners on Linux, macOS and Windows (WSL2)

## Product & Workflow

- [Overview](https://mergehand.com/) – AI coding agent from ticket to merge request (available in 7 languages)
- [How it works](https://mergehand.com/how-it-works) – the fixed eight-step human-in-the-loop workflow
- [End-to-end walkthrough](https://mergehand.com/example) – one real ticket from plan to merge request
- [Private AI code review](https://mergehand.com/code-review) – findings delivered as private draft comments you control
- [Security & isolation](https://mergehand.com/security) – container isolation, dedicated egress firewall container and EU data hosting in Germany
- [Per-seat pricing](https://mergehand.com/pricing) – bring your own AI subscription or API key with no token markup
- [Comparisons & alternatives](https://mergehand.com/alternatives) – factual side-by-side comparisons on where code runs, who approves and who pays for AI
- [Frequently asked questions](https://mergehand.com/faq) – runner setup, billing, models, languages and security
- [Contact](https://mergehand.com/contact) – support, Enterprise and security reporting

## Code Host & Issue Tracker Integrations

See [all 4 code hosts and 15 issue trackers](https://mergehand.com/integrations):

- **Code hosts (4):** [GitHub](https://mergehand.com/integrations/github) · [GitLab (GitLab.com & self-hosted)](https://mergehand.com/integrations/gitlab) · [Bitbucket Cloud](https://mergehand.com/integrations/bitbucket) · [Forgejo & Codeberg](https://mergehand.com/integrations/forgejo)
- **Issue trackers (15):** [GitHub Issues](https://mergehand.com/integrations/github) · [GitLab Issues](https://mergehand.com/integrations/gitlab) · [Linear](https://mergehand.com/integrations/linear) · [Azure DevOps Boards](https://mergehand.com/integrations/azure-devops) · [Jira (Cloud & Data Center)](https://mergehand.com/integrations/jira) · [YouTrack](https://mergehand.com/integrations/youtrack) · [Trello](https://mergehand.com/integrations/trello) · [Forgejo Issues](https://mergehand.com/integrations/forgejo) · [Gitea Issues](https://mergehand.com/integrations/gitea) · [Plane](https://mergehand.com/integrations/plane) · [Redmine & Easy Redmine](https://mergehand.com/integrations/redmine) · [Shortcut](https://mergehand.com/integrations/shortcut) · [ClickUp](https://mergehand.com/integrations/clickup) · [Asana](https://mergehand.com/integrations/asana) · [monday dev](https://mergehand.com/integrations/monday)

## Selected Articles from the Engineering Blog

Read all posts on the [Mergehand Blog](https://mergehand.com/blog) ([Atom feed](https://mergehand.com/blog/feed.xml)):

- [Prompt rules are not a security boundary](https://mergehand.com/blog/prompt-rules-are-not-a-security-boundary)
- [Approve the plan before the agent writes code](https://mergehand.com/blog/approve-the-plan-before-the-agent-writes-code)
- [Cloud sandboxes vs. a runner on your machine](https://mergehand.com/blog/cloud-sandboxes-vs-a-runner-on-your-machine)
- [AI coding agent for your own GitLab and Jira Data Center](https://mergehand.com/blog/ai-coding-agent-for-your-own-gitlab-and-jira-data-center)
- [AI coding agent and code review on Forgejo](https://mergehand.com/blog/ai-coding-agent-and-code-review-on-forgejo)
- [Unverified is not passed in AI test reports](https://mergehand.com/blog/unverified-is-not-passed-in-ai-test-reports)
- [Why AI code review belongs in private drafts](https://mergehand.com/blog/why-ai-code-review-belongs-in-private-drafts)
- [Code review is the new bottleneck in AI teams](https://mergehand.com/blog/code-review-is-the-new-bottleneck-in-ai-teams)
