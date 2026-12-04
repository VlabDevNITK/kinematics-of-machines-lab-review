# Kinematics of Machines Lab – Experiment Development and Review Website

This repository hosts the experiment development and review website for the Kinematics of Machines Virtual Lab.

It uses one GitHub repository for the entire lab and one folder for each experiment.

## Repository Structure

- `index.html`, `style.css`, `script.js` – reusable lab review website.
- `config.json` – lab information and experiment registry.
- `experiments/<experiment-id>/` – individual experiment content.
- `.github/workflows/deploy.yml` – automated validation and GitHub Pages deployment.
- `validate.py` – experiment structure and quiz JSON validation.
- `developer-template-reference/` – reference experiment template.

## Developer Contribution Workflow

1. Each developer receives an assigned experiment ID.
2. The developer creates a branch using the naming convention:

   `developer/<developer-id>/<experiment-id>`

3. The developer uploads the experiment following the structure in `developer-template-reference`.
4. The developer submits a Pull Request targeting `main`.
5. GitHub Actions automatically validates the submitted experiment.
6. The administrator reviews and merges the approved Pull Request.
7. The website is automatically updated after the merge.

## Local Preview

Run a local server from the repository folder:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

## Experiment Requirements

Every experiment must follow the approved experiment template and include all required content files and simulation assets.

Refer to `CONTRIBUTING.md` for detailed submission instructions.

## Publishing

The website is published through GitHub Pages using GitHub Actions. Only approved changes merged into `main` are published.

**Lab:** Kinematics of Machines  
**Organization:** VlabDevNITK
