# local-llm-hardware-planner

A standalone, browser-based tool for comparing local open-weight language models with cloud AI services and producing a preliminary hardware, software, security, and rollout plan.

### Run locally

Open `index.html` directly in a modern desktop browser. No build process or package installation is required.

For development or testing, you can also serve the directory with a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

### Host on GitHub Pages

The site deploys automatically from the `main` branch using GitHub Actions. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The first deployment starts after the workflow is pushed to GitHub; subsequent pushes to `main` publish automatically. The site URL appears on the same Pages settings screen when deployment completes.

## What it does

- Compares local open-weight models with cloud AI subscriptions.
- Starts from example scenarios for a small team, a health agency, or an organization-wide deployment.
- Guides users through questions about organization size, sensitive data, tasks, budget, IT skills, facilities, and reliability.
- Estimates likely hardware, memory, model choice, software stack, architecture, staffing, power, and costs.
- Presents a 3-year local-versus-cloud cost comparison.
- Generates security, governance, and phased rollout checklists.
- Saves questionnaire answers in browser local storage.
- Allows the completed plan to be copied as text.

## Using a recommendation

1. Choose a preset or begin with the saved answers.
2. Move through the five question sets and change answers as needed.
3. The recommendation updates while answers change.
4. Review the hardware, model, software, cost, security, and rollout sections.
5. Use **Copy this plan as text** to save a shareable summary.

Recommendations are planning estimates, not purchasing specifications. Before buying hardware, confirm model support, memory, throughput, power, cooling, warranties, and current prices with vendors.

## Privacy

The planner runs entirely in the browser. The questionnaire is stored locally in the browser with `localStorage`. It does not submit answers to an application server.
