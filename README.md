# local-llm-hardware-planner

A standalone, browser-based tool for comparing local open-weight language models with cloud AI services and producing a preliminary hardware, software, security, and rollout plan.

## Use the planner

### On GitHub Pages

Open the repository's `index.html` page through GitHub Pages after Pages is enabled for the repository.

1. Open **Settings** in the GitHub repository.
2. Select **Pages** in the left sidebar.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` directory.
5. Save the settings and open the published Pages URL.

### Locally

Open `index.html` directly in a modern desktop browser. No build process, package installation, or server is required.

For development or testing, you can also serve the directory with a local static server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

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
