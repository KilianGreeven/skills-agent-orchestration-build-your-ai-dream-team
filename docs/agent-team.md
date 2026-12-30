# Agent team

This project uses a team of four custom agents to build Mona's Project Pulse dashboard. I am using GitHub Copilot CLI in a Codespace to orchestrate the work: the Orchestrator coordinates the other agents, and I control all git operations through Copilot CLI prompts.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks requests into tasks, delegates to specialists, sets file scopes, runs phases in parallel or sequentially, and reports the final outcome. It does not implement work itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repository and documentation, identifies edge cases and dependencies, and produces an implementation plan. It does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Writes code, fixes bugs, and implements logic within its assigned files. For Project Pulse, it also creates `.vscode/launch.json` when assigned. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Creates the UI/UX direction and dashboard styling, such as project cards, status badges, and responsive layout. | `.github/agents/designer.agent.md` |

## How the team works together

1. **Plan:** The Orchestrator asks the Planner for a plan covering ordered steps, file assignments, dependencies, edge cases, and validation expectations.
1. **Phase:** The Orchestrator splits the plan into phases and gives each specialist an explicit file scope.
1. **Design and build:** The Designer owns the look of `app/styles.css` (project cards, status badges, priority treatment, responsive layout, `.dashboard` and `.project-card` hooks). The Coder owns `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`, which serves `app/` and opens `index.html`.
1. **Parallel or sequential:** Work runs in parallel only when file scopes do not overlap and there are no data dependencies. Otherwise it runs sequentially.
1. **Verify:** The Orchestrator checks that the integrated dashboard hangs together, summarizes progress after each phase, and reports blockers and the final outcome.

None of the agents stage, commit, or push changes.
