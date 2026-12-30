# Project Pulse implementation plan

## Goal

Build Mona's **Project Pulse** dashboard: a small static app that shows contributors which projects
are active, who owns them, their current status, recent activity, and priority/risk, using a polished
card-based layout with status badges and readable spacing. It must run from the VS Code
**Run Project Pulse Dashboard** launch configuration, which serves `app/` and opens `index.html`
(the dashboard UI, never a directory listing).

Sources: `.github/project-pulse-brief.md`, `docs/agent-team.md`, `.github/steps/2-step.md`,
`.github/steps/3-step.md`, `.github/agents/*.agent.md`.

## File assignments

| File | Owner | Purpose |
| --- | --- | --- |
| `app/index.html` | Coder | Page shell, exact title "Project Pulse", links `styles.css`, fetches `project-data.json`, renders one `.project-card` per project inside `.dashboard`. |
| `app/project-data.json` | Coder | Strict JSON, top-level `projects` array; each project has `name`, `owner`, `status`, `recentActivity`, `priority` (optional `summary`). |
| `.vscode/launch.json` | Coder | Strict JSON (no comments) with the "Run Project Pulse Dashboard" configuration serving `app/` and opening `index.html`. |
| `app/styles.css` | Designer | All visual design: `.dashboard`, `.project-card`, status badges, priority treatment, responsive grid, `border-radius`, `box-shadow`, accessible contrast and focus styles. |
| `docs/project-pulse-plan.md` | Planner (this file) | Plan only; read-only for other agents. |

No file has more than one owner. The Designer does not edit HTML/JSON; the Coder does not edit CSS.

## Shared contract (agreed before parallel work starts)

### Data schema (`app/project-data.json`)

    {
      "projects": [
        {
          "name": "string",
          "owner": "string",
          "status": "On Track | At Risk | Blocked | Completed",
          "recentActivity": "string (short sentence, may include a date)",
          "priority": "High | Medium | Low",
          "summary": "string (optional, contributor-friendly one-liner)"
        }
      ]
    }

- 4–6 sample projects, covering every status value and every priority value at least once.
- Status/priority values are display text; the Coder converts them to lowercase kebab-case modifiers
  (`On Track` -> `on-track`).

### CSS class hooks (Coder emits, Designer styles)

| Class | Element |
| --- | --- |
| `.dashboard` | `<main>` wrapper for the whole UI |
| `.dashboard-header` | Header with `<h1>Project Pulse</h1>` and short intro |
| `.project-grid` | List container of cards (`<ul>` or `<section>`) |
| `.project-card` | One `<article>` per project |
| `.project-card__name` | Project name heading (`<h2>`) |
| `.project-card__owner` | Owner line |
| `.project-card__summary` | Optional summary text |
| `.project-card__activity` | Recent activity text (labelled "Recent activity") |
| `.status-badge` + `.status-badge--on-track / --at-risk / --blocked / --completed / --unknown` | Status pill |
| `.priority` + `.priority--high / --medium / --low / --unknown` | Priority/risk indicator |
| `.dashboard-message` + `.dashboard-message--error / --empty` | Loading, empty, and error states |

Badges always include visible text (status is never conveyed by color alone).

## Designer responsibilities (`app/styles.css` only)

- Polished dashboard look, not a plain page: clear header, card grid, readable typography and spacing.
- Required selectors/properties: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- Responsive grid (e.g. `grid-template-columns: repeat(auto-fill, minmax(280px, 1fr))`), single
  column on narrow screens.
- Status badge colors per modifier and a neutral `--unknown` fallback; priority treatment
  (e.g. colored left border or pill) that is distinct from status.
- WCAG AA contrast (4.5:1 for body text), visible `:focus-visible` styles, `prefers-reduced-motion`
  respected for any hover transitions, long words wrap (`overflow-wrap: anywhere`).
- Styles for `.dashboard-message` states.
- Report design decisions and validation recommendations to the Orchestrator.

## Coder responsibilities

- `app/project-data.json`: valid JSON matching the schema above.
- `app/index.html`:
  - `<title>Project Pulse</title>` and visible `<h1>Project Pulse</h1>`; `lang="en"`, viewport meta.
  - `<link rel="stylesheet" href="styles.css">` (relative path).
  - Inline `<script>` that runs `fetch("project-data.json")`, validates `data.projects` is an array,
    and renders `.project-card` elements reading `project.name`, `project.owner`,
    `project.status`, `project.recentActivity`, `project.priority` (literal property names).
  - Build DOM with `textContent`/`createElement` (no `innerHTML` with data) to avoid injection.
  - Loading, empty (`projects` is `[]`), and error (fetch/parse failure, e.g. opened via `file://`)
    messages using `.dashboard-message` with `role="status"`/`role="alert"`.
  - Missing fields display a fallback such as "Not set"; unknown status/priority get `--unknown`.
- `.vscode/launch.json` (strict JSON, no comments), recommended content:

      {
        "version": "0.2.0",
        "configurations": [
          {
            "name": "Run Project Pulse Dashboard",
            "type": "node-terminal",
            "request": "launch",
            "command": "python3 -m http.server 5500",
            "cwd": "${workspaceFolder}/app",
            "serverReadyAction": {
              "pattern": "Serving HTTP on .* port ([0-9]+)",
              "uriFormat": "http://localhost:%s/index.html",
              "action": "openExternally"
            }
          }
        ]
      }

  `cwd` = `${workspaceFolder}/app` makes the server root `app/`; `uriFormat` targets `index.html`
  so the dashboard opens, not a listing.

## Phases, dependencies, and parallel work decisions

| Phase | Work | Agent | Files | Depends on | Mode |
| --- | --- | --- | --- | --- | --- |
| 0 | Approve this plan and shared contract | Orchestrator | — | — | Sequential (gate) |
| 1a | Stylesheet | Designer | `app/styles.css` | Phase 0 (class hooks) | **Parallel** with 1b, 1c |
| 1b | Data + launch config | Coder | `app/project-data.json`, `.vscode/launch.json` | Phase 0 (schema) | **Parallel** with 1a, 1c |
| 1c | Page markup + render script | Coder | `app/index.html` | Phase 0 (schema + class hooks) | **Parallel** with 1a, 1b |
| 2 | Integration review and fixes | Orchestrator -> owner of the file that needs a fix | any app file, owner only | 1a, 1b, 1c | Sequential |
| 3 | Validation and run check | Orchestrator, learner | — | Phase 2 | Sequential |

Dependencies:
- `app/index.html` depends on the data schema (field names) and on the CSS class hooks.
- `app/styles.css` depends on the class hooks only (not on the data file).
- `.vscode/launch.json` depends only on `app/index.html` existing at `app/` root (path, not content).
- Because the shared contract fixes these interfaces in advance, Phase 1 can run in parallel: file
  scopes do not overlap. If one Coder instance is used, it does 1b then 1c in sequence, still in
  parallel with the Designer.
- Any contract change (new class, renamed field) during Phase 1 pauses the parallel work; the
  Orchestrator updates the contract and notifies both agents (switch to sequential).

## Edge cases

- Opening `index.html` via `file://` blocks `fetch` -> show a clear error that points to the
  launch configuration.
- `projects` missing, not an array, or empty -> error or empty-state message, not a blank page.
- Individual project missing fields -> fallback text; unknown status/priority -> neutral styling.
- Long names/activity text -> wrap without breaking card layout.
- Data containing HTML characters -> rendered as text (no `innerHTML`).
- Port 5500 already in use -> server fails to start; the learner stops the old server (open question
  on fallback port).
- Stale cache after editing JSON -> hard refresh; optionally `fetch(..., { cache: "no-store" })`.
- Invalid JSON (trailing commas, comments) in either JSON file breaks the app/launch -> validate with
  `python3 -m json.tool`.
- Color-only meaning -> badges always include text labels.

## Validation expectations

Automated (mirrors Step 2/3 workflow checks; run before committing):
- `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json` succeed.
- `app/index.html` contains: `Project Pulse`, `styles.css`, `project-data.json`, `project-card`,
  `status`, `recentActivity`, `priority`.
- `app/styles.css` contains: `.dashboard`, `.project-card`, `border-radius`, `box-shadow`.
- `app/project-data.json` contains `projects`, `name`, `owner`, `status`, `recentActivity`, `priority`
  and every project has all five required fields (e.g. small `python3 -c` check).
- `.vscode/launch.json` contains `Run Project Pulse Dashboard` and `index.html`; `cwd` ends in `/app`.
- This plan contains: Project Pulse, Designer, Coder, all four file paths, dependencies, parallel,
  validation.

Manual:
- Run and Debug -> **Run Project Pulse Dashboard** -> browser opens `.../index.html` showing the
  header and one card per project (no directory listing); stop the server afterwards.
- Resize to mobile width: single-column, no horizontal scroll.
- Keyboard tab-through shows focus; badges readable; contrast checked.
- Temporarily break the JSON or empty `projects` to confirm error/empty states (then restore).

No agent stages, commits, or pushes; the learner does git through Copilot CLI prompts.

## Open questions

1. Launch `type`: `node-terminal` (built-in JS debugger, recommended) vs `debugpy` (needs the Python
   extension, not listed in `.devcontainer/devcontainer.json`). Untested in this Codespace.
2. Should `recentActivity` stay a single string, or become a dated object/array? Plan assumes string.
3. Include the optional `summary` field (the brief asks for a contributor-friendly summary)? Plan
   recommends yes.
4. Is "priority or risk" one field, or should a separate `risk` field be added? Plan uses `priority`.
5. Should the server use a fallback port if 5500 is busy? Plan keeps 5500 fixed, as Step 3 specifies.
6. Use one Coder instance for 1b+1c or two in parallel? Either works; the scopes don't overlap.
