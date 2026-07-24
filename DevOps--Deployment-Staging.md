### Deployment – Staging

The staging environment is a close replica of production for final validation. It should be isolated from production (separate databases, credentials, etc.) to prevent cross-environment interference. Deployments to staging should be automated via the CI/CD pipeline whenever new code is merged (e.g., into the `develop` branch). On staging, run full integration tests, performance tests, and allow QA testers to perform manual acceptance testing.

Best practices for staging:

- **Environment Parity:** Ensure staging configurations and infrastructure match production’s as closely as possible.
- **Automated Tests:** Execute unit, integration, and regression tests on each deployment.
- **Access Control:** Restrict access to development and QA teams only.
- **Realistic Data:** Use a recent copy or anonymized snapshot of production data for realistic testing.
- **Regular Refresh:** Periodically re-create or refresh staging to avoid configuration drift.

Maintaining a reliable staging process ensures that by the time code reaches production, most issues have been caught. Any fixes found in staging should be merged back through the pipeline and retested.
