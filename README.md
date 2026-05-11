# e2e-gha-1778485483

End-to-end GHA path test

Generated from the Backstage `java-service` scaffolder template.

- **Group:** `commerce/orderas`
- **Markets:** `usa`, `tha`
- **Owner:** `user:guest`

## Local development

```bash
mvn spring-boot:run
curl http://localhost:8080/
```

## CI/CD

- `.github/workflows/ci.yml` — build + test on every push and PR.
- `.github/workflows/cd.yml` — deploy across the configured markets (usa, tha) on push to `main`.

## Backstage views

This service is registered in Backstage and surfaces:

- Pipeline Triage
- DORA Metrics
- Failure Intelligence
- Market Deployments

at both the unit (service) and group (`commerce/orderas`) level.
