# helm-charts

Helm chart repository for LoanBud deployments, served at https://loanbud-hq.github.io/helm-charts.

Packages here are unmodified copies of upstream charts (see NOTICE and LICENSE).

Rules for this repository:
- Packaged charts, index.yaml, LICENSE and NOTICE only. Never add values files, environment
  config, credentials or anything LoanBud-specific: this repository is public.
- Changes go through a pull request with a code owner review.
- When adding a chart version, record its SHA-256 digest in index.yaml and check it against the source.
