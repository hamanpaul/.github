## Summary
- [ ] 說明本 PR 做了什麼
- [ ] 說明為什麼需要這個變更
- [ ] PR 標題、內文與後續 comment 語言符合 repo 規範（hamanpaul・paulc-arc → zh-tw；arcadyan GitLab → en_US）

## Issue Link
- [ ] 若有對應 issue，已用 `Closes #N`（或 Fixes/Resolves）連結，merge 時自動關閉並於 issue 留 cross-reference；無對應 issue 則免（勾此確認已評估）

## Changelog
- [ ] 已依 policy 完成 changelog 要求（更新 `CHANGELOG.md [Unreleased]`，或本 PR 屬於 docs-only / test-only / chore，或已加上 `skip-changelog` 並在 Notes 說明原因）

## Docs
- [ ] code 變動已評估文件同步：已更新 `README.md`/`docs/**` ／ 無需更新 ／ 已加 `policy-exempt:docs-sync`（擇一）

## Validation
- [ ] `python3 -m policy_check --repo .` 已通過
- [ ] 本 repo 額外的 test / lint / build 已通過，或本 PR 無相關指令

## Branch and Policy
- [ ] 來源分支符合 policy（`feature/*` 或 `wt/<feature>/*`）
- [ ] 未直接 push 到 `main`
- [ ] 未新增未列入白名單的 exemption label（白名單含 `policy-exempt:issue-link`、`policy-exempt:docs-sync`）

## Notes
- Changelog 處理方式：已更新 / docs-only(test-only/chore) / skip-changelog（擇一填寫）
- 無 / 補充如下
