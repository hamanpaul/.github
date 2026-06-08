# Changelog

本專案所有重大變更都會記錄在此檔案。

格式基於 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-TW/1.1.0/)，
本專案遵循 hamanpaul project policy v1.0.0。

## [Unreleased]

### Added
- 建立 `hamanpaul/.github` 作為帳號層級 community health defaults repository
- 新增預設 `CONTRIBUTING.md`、`SECURITY.md` 與 `.github/pull_request_template.md`
- 新增 `.paul-project.yml`、`VERSION` 與同步的 agent convention files 以通過 `policy_check`

### Changed
- **PR 模板新增 Issue Link / Docs / 語言確認區塊**：以確認式 checkbox 提醒作者連結 issue（`Closes #N`，merge 自動關閉並 cross-reference）、評估 README/docs 同步、確認撰寫語言（hamanpaul・paulc-arc → zh-tw；arcadyan GitLab → en_US）；皆為通用提醒，不引用特定 exemption label，exemption 一律以各 repo 自身 policy 白名單為準，不影響既有 R-11

### Fixed
- 調整 `.github/pull_request_template.md` 的 changelog 區塊，避免互斥 checkbox 造成符合 policy 的 PR 仍觸發 R-11 失敗
