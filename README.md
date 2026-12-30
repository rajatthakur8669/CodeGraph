# CodeGraph

**In development** · This repository contains the project design and roadmap. Application code will follow.

## Following a submission

A learner tries a programming problem in two languages. CodeGraph is designed to keep each submission and its evaluation separate so the learner can compare outcomes and revisit previous attempts.

## Proposed design

The API records a problem, a submission and its language. A separate evaluation service would return the outcome. The API keeps a history of results for each learner and problem.

**Planned stack** — Java, Spring Boot, REST APIs and MySQL.

## Roadmap

- [ ] Model problems, submissions, languages and evaluation results.
- [ ] Add endpoints to submit an attempt and check its status.
- [ ] Use a mock evaluator to test queued, completed and failed states before integrating a runner.

## Acceptance test

Submit two attempts for the same problem. Return evaluation results in reverse order and check that each result stays attached to the correct attempt.

[Rajat Thakur · Portfolio](https://rajatthakur8669.github.io/)
