# CICD.Sample.Process

Cross-platform UiPath process used to demonstrate the Dev-to-Production CI/CD pipelines.

- Target framework: cross-platform (builds on serverless and Windows robots)
- Entry point: `Main.xaml`, input `in_CustomerName`, output `out_Summary`
- Pipeline: every commit to `main` builds the project, publishes it to the CICD-DEV folder and creates or updates the
  process there; an Action Center approval then promotes the same package to CICD-UAT.

Bump `projectVersion` in `project.json` for each release. The pipeline appends the build number to it.
