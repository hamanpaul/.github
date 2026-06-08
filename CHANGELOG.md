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
- **PR 模板新增 Issue Link / Docs / 語言確認區塊**：對齊 hamanpaul project policy 1.0.1 的 R-17（PR body issue 參照需 closing-keyword）、R-18（code 變動需評估 README/docs 同步）與語言規範（hamanpaul・paulc-arc → zh-tw；arcadyan GitLab → en_US）；Branch and Policy 的 exemption 白名單註記補 `policy-exempt:issue-link`、`policy-exempt:docs-sync`

### Fixed
- 調整 `.github/pull_request_template.md` 的 changelog 區塊，避免互斥 checkbox 造成符合 policy 的 PR 仍觸發 R-11 失敗
