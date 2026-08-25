# Jenkins + Gradle CI Lab

A historical Jenkins/Gradle pipeline lab kept as a portfolio example of CI automation evolution.

## What this repository demonstrates

- Jenkins declarative/scripted pipeline concepts
- Gradle build automation
- Groovy helper code used by pipelines
- artifact build/test stages
- separation between legacy examples and a modernized CI flow

## Portfolio structure

- `Jenkinsfile` — original historical pipeline
- `Jenkinsfile.modern` — current portfolio-oriented pipeline example
- `build.gradle` — application build definition
- `pushpull.groovy` — Groovy automation example

## Modern CI flow

```text
Checkout -> Gradle test -> Build -> Quality gate -> Artifact -> Container/Security handoff
```

The modern example intentionally stops at the CI boundary. Kubernetes deployment should be handled by GitOps tooling (for example Argo CD) rather than by giving Jenkins permanent cluster-admin credentials.

## Historical note

Some original pipeline constructs are retained to show earlier Jenkins practices. They should not be treated as current production defaults without review of plugin versions, credential handling and agent isolation.
