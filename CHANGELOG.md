# Changelog

本專案所有重大變更都會記錄在此檔案。

格式基於 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-TW/1.1.0/)，
本專案遵循 hamanpaul project policy v1.0.7。

## [Unreleased]

### Added
- 建立 `hamanpaul/.github` 作為帳號層級 community health defaults repository
- 新增預設 `CONTRIBUTING.md`、`SECURITY.md` 與 `.github/pull_request_template.md`
- 新增 `.paul-project.yml`、`VERSION` 與同步的 agent convention files 以通過 `policy_check`

### Changed
- **語言規範不再具名雇主**：帳號預設 PR 範本與 `CLAUDE.md` 的「雇主 GitLab」改為「其他 git 主機 → en_US」。PR 範本會自動帶進每個 repo 的新 PR，具名會讓公開 repo 持續寫入雇主名稱（hamanpaul/paulsha-conventions issue 96）
- **同步 policy 1.0.6 → 1.0.7（R-24 moc-alignment）**：`policy_version` 1.0.6 → 1.0.7；CLAUDE.md 補 v1.0.7 新增規則段（R-24：repo 宣告 `moc` 後盯靜態脈絡/動態連結地圖與本次變更同步）與新白名單 label `policy-exempt:moc-alignment`。
- **採用 policy 1.0.6 新模型（agent 慣例檔 symlink 單一真檔 + 引擎 pin attestation）**：`AGENTS.md` / `GEMINI.md` / `.github/copilot-instructions.md` 由 byte-identical 複本改為指向 canonical `CLAUDE.md` 的 symlink；`.paul-project.yml` 設 `agent_files.mode: symlink` 與 `conventions_engine.repo`；`policy_version` 1.0.2 → 1.0.6，CLAUDE.md 補 v1.0.3–v1.0.6（R-21 機密掃描 / R-22 doc-alignment / R-23 引擎 pin attestation）新增規則段與新白名單 label。修正 P0 傳播漂移（本 repo 先前停在 1.0.2）。
- **同步 policy 1.0.0 → 1.0.2（補齊跳過的 1.0.1）**：`.paul-project.yml` 與四份 agent convention files 升至 1.0.2（`managed-by@v1.0.2`），補追加 v1.0.1（R-17 issue 連結 / R-18 docs 對齊 / 語言規範）與 v1.0.2（R-19 CI 必須跑測試 / R-20 workflow policy_version 同步）規則說明段。本 repo 先前停在 1.0.0、未同步 1.0.1——傳播漂移的實例，未來 fan-out 自動化應將本 repo 納入名單
- **PR 模板新增 Issue Link / Docs / 語言確認區塊**：以確認式 checkbox 提醒作者連結 issue（`Closes #N`，merge 自動關閉並 cross-reference）、評估 README/docs 同步、確認撰寫語言（hamanpaul・paulc-arc → zh-tw；其他 git 主機 → en_US）；皆為通用提醒，不引用特定 exemption label，exemption 一律以各 repo 自身 policy 白名單為準，不影響既有 R-11

### Fixed
- 調整 `.github/pull_request_template.md` 的 changelog 區塊，避免互斥 checkbox 造成符合 policy 的 PR 仍觸發 R-11 失敗
