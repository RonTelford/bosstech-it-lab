# Boss Tech IT Lab

Live site deployed to **Azure Static Web Apps** (Free tier) with **two CI/CD pipelines**:

- **GitHub Actions** — workflow in [`.github/workflows/`](.github/workflows/) publishes on every push to `main`; deployment token stored only as a GitHub Actions secret.
- **Azure DevOps** — the same site deployed through a YAML pipeline (`azure-pipelines.yml`) with a secret variable, from an Azure DevOps organization + project created for this lab.

Built by LaRon Telford as hands-on Azure practice: push to main, site updates automatically — through either pipeline.

Full write-ups with proof screenshots live in the [IT Support Home Lab portfolio](https://github.com/RonTelford/IT-Support-Home-Lab): [Static Web App + GitHub Actions](https://github.com/RonTelford/IT-Support-Home-Lab/tree/main/azure-static-web-app-cicd) · [Azure DevOps Pipeline](https://github.com/RonTelford/IT-Support-Home-Lab/tree/main/azure-devops-pipeline).
