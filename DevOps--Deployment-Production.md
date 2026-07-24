### Deployment – Production

Production deployment should be automated and carefully managed. Use CI/CD pipelines to deploy only fully tested artifacts. For mission-critical releases, employ **blue-green** or **canary** deployment strategies. In a blue-green deployment, two identical environments (blue and green) run different versions, and traffic is switched to the new version after it is verified. In a canary deployment, the new version is first released to a small subset of users (e.g., 2%, 25%, 75%) and gradually ramped up. These approaches provide immediate rollback paths and minimize user impact. Automated rollback triggers (based on error or performance thresholds) further increase safety.

Key steps for production deployment:

- Build and test code in CI; create a versioned release artifact.
- Update infrastructure as needed (use IaC scripts for database migrations, configuration changes).
- Deploy the artifact to the production environment using orchestration (e.g., Kubernetes, load balancer routing).
- Perform smoke tests and health checks; monitor logs and performance after deployment.
- Immediately roll back if critical errors occur, reverting to the last stable version.
- Communicate deployment status to stakeholders.

In summary, production releases should maintain high availability and reliability by using robust automation, thorough testing, real-time monitoring, and well-defined rollback plans.
