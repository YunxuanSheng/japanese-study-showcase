# Design note: separate learning content from learner progress

## The problem

A learning application updates its question catalog and application code while users accumulate answers and review history. Treating all of those files as one deployable bundle risks losing progress or copying personal data into release artifacts.

## The implementation boundary

Japanese Study keeps its runtime catalog and learner records outside the application source and container image. The private service repository's Docker exclusions cover content, user storage, and SQLite files. The service reads an externally managed catalog, while learner records use separate persistent storage.

```mermaid
flowchart LR
    A[Application release] --> B[Learning service]
    C[External content catalog] --> B
    B --> D[Persistent learner records]
```

The deployment should update the service while preserving both data stores. Separating them also means a clean checkout needs prepared content before it can demonstrate the full learning experience.

## My contribution

I build and maintain the interface, Python learning service, and release workflow. This boundary is part of keeping a personal learning tool maintainable as it evolves into a hosted product.

## Evidence and verification scope

This note is based on the private repository's README, release requirements, Docker exclusions, and isolated-flow tests. Those tests use synthetic fixtures and do not validate the accuracy of real exam answers. They were inspected, not rerun, for this case study.

A release verification should compare learner history before and after an update and exercise rollback with isolated data. Current account and gateway services still share the Admitigo application; this note does not claim complete infrastructure independence.

[View the actual interface](DEMO.md)
