# Paseo Ticket Engine Template

Reusable starter for a local, ticket-driven coding loop. GitHub Issues is the ticket form; a self-hosted Windows Actions runner starts Planner, Developer, and Tester sessions through Paseo. The Developer works on one issue branch, the Tester checks the pull request, and the script sends failures back to Developer for up to three repair passes. A passing PR is squash-merged and the issue is closed. If checks still fail or branch rules prevent merging, the issue stays open with `agent:needs-human`.

## Free local stack

- Paseo Desktop and its CLI
- Git for Windows
- OpenCode CLI
- Ollama with `qwen3:14b` (9.3 GB; Apache-2.0 model)
- GitHub Issues and a self-hosted GitHub Actions runner

GitHub-hosted compute is not used. Keep the PC on, signed in to the same Windows account as Paseo and Ollama, and connected to the internet while tickets run. Agent requests go to Ollama on `127.0.0.1`; there is no model API key or hosted inference charge.

## Set up the PC once

Install Git for Windows, OpenCode, and Ollama if they are not already installed:

```powershell
winget install --id Git.Git -e
winget install --id Anomaly.OpenCode -e
winget install --id Ollama.Ollama -e
ollama pull qwen3:14b
```

Paseo Desktop is also required. Restart Paseo after installing OpenCode so its daemon discovers the CLI (`paseo daemon restart`). This model is about 9.3 GB; the selected PC has a 16 GB RTX 4060 Ti.

## Use this template for a project

1. Publish this folder in a GitHub repository. To make it a one-click reusable template, enable **Settings → General → Template repository**; then use GitHub's **Use this template** action for each project and clone that project to the PC that runs Paseo.
2. In the repository's **Settings → Secrets and variables → Actions → Variables**, add `PASEO_ALLOWED_USERS` with the comma-separated GitHub logins allowed to open automated tickets. The workflow exits before starting any agent for other authors.
3. In **Settings → Actions → Runners → New self-hosted runner**, add a Windows x64 runner and assign the custom label `paseo-local`. GitHub adds the standard `self-hosted`, `windows`, and `x64` labels. Run it as the same Windows account that owns Paseo and Ollama. Follow [GitHub's runner setup guide](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners).
4. Confirm Paseo can see OpenCode and the local model. After installing OpenCode, restart Paseo, then check **Settings → Host → Providers → OpenCode**. The project config uses `ollama/qwen3:14b`.
5. Open an issue with the **Software development ticket** form. The runner starts the pipeline automatically.

If an agent stops with `agent:needs-human` because Paseo or the local model is unavailable, fix the local setup and re-run that workflow from the repository's **Actions** tab.

Do not add API tokens to the repo. GitHub Actions provides a short-lived repository token to the script. The script removes it from the process environment before launching agents, disables checkout credential persistence, and exposes a temporary Git authentication header only to individual Git network commands.

## Ticket flow

```text
GitHub Issue
   ↓
Planner → plan comment
   ↓
Developer → issue branch + pull request
   ↓
Tester ── pass → squash-merge PR → close issue (`agent:complete`)
   │
   └─ fail → Developer repair → Tester (up to 3 repair passes)
                            └─ still failing → `agent:needs-human`
```

GitHub Actions uses `GITHUB_TOKEN`, whose events do not start another Actions run. The whole loop therefore runs inside the original issue job; it does not depend on follow-up label webhooks.

## Important limits

- The GitHub runner only works while this PC is available. GitHub Issues still accepts tickets when the PC is off; those jobs wait for the runner.
- The model is local and free to run, but it is smaller than hosted coding models. Review plans, diffs, and test results.
- Automated tickets run code and test commands on the Windows account that runs Paseo. Use a dedicated Windows account with no unrelated secrets or personal files, and keep `PASEO_ALLOWED_USERS` restricted to trusted logins. Do not allow arbitrary public issue authors.
- Keep this runner on a private repository. Do not use it for workflows that execute code from untrusted pull requests; GitHub warns that public repositories can expose self-hosted runners to forked pull request code.
- The workflow auto-merges only after the local Tester reports pass. GitHub branch protection and required checks remain in force; if GitHub rejects the merge, the script leaves the ticket open for a human.

## Files

- `.github/ISSUE_TEMPLATE/software-ticket.yml` — issue intake form
- `.github/workflows/paseo-tickets.yml` — self-hosted runner dispatch
- `.paseo/prompts/` — separate Planner, Developer, and Tester instructions
- `scripts/Run-PaseoTicket.ps1` — GitHub API handoff, Paseo calls, repair loop, merge and completion
- `opencode.json` — local model selection and secret-file read protection

