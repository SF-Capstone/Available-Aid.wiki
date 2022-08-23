# Regression

```mermaid
%%{init: { 'logLevel': 'debug', 'theme': 'base', 'gitGraph': {'showBranches': true,'showCommitLabel': false}} }%%
    gitGraph
      commit
      checkout main
      branch develop
      branch release/v1.0
      checkout release/v1.0
      commit
      checkout develop
      commit
      branch story/AAD-001
      checkout story/AAD-001
      commit
      commit
      commit
      checkout develop
      branch story/AAD-002
      checkout story/AAD-002
      commit
      checkout develop
      merge story/AAD-002
      checkout story/AAD-001
      commit
      checkout develop
      merge story/AAD-001
      checkout main
      merge develop
      checkout main
      branch release/v1.1
      checkout release/v1.1
      commit
      checkout develop
      merge main
      branch triage/BF-001
      checkout triage/BF-001
      commit
      commit
      checkout develop
      merge triage/BF-001
      checkout main
      merge develop
      branch release/v1.2
      checkout release/v1.2
      commit
      checkout develop
      merge main
```