# Contributing

感謝你協助維護 `hamanpaul` 帳號下的 repositories。

## Branch flow

1. 不要直接在 `main` 工作。
2. 先建立 `feature/<slug>` 分支。
3. 若 feature 要拆成多個子任務，請從 parent feature branch 再開 `wt/<feature>/<subtask>`。
4. 以 pull request 合回 `main`，或合回對應的 parent `feature/*` 分支。

## Required checks

- 讓 `README.md`、`CHANGELOG.md`、`VERSION`、`.paul-project.yml` 維持一致。
- 開 PR 前先跑 `python3 -m policy_check --repo .`。
- 若 repository 另外定義 test / lint / build 指令，也要一併通過。
- 只能使用 policy 白名單列出的 exemption labels。

## Scope of this repository

這個 repository 只負責帳號層級的社群健康預設，例如 PR template、`CONTRIBUTING.md`、`SECURITY.md`。
請不要在這裡新增 workflow templates、policy engine 邏輯或任何下游 repo bootstrap 機制；相關內容應維護在 `hamanpaul/paulsha-conventions` 或 `hamanpaul/new-project-template`。

## Changelog rule

若變更觸及 `code_paths` 涵蓋的檔案，請在同一個 PR 更新 `CHANGELOG.md [Unreleased]`，除非該變更明確屬於 docs-only / test-only / chore-only，或使用 `skip-changelog` 並附上書面理由。
