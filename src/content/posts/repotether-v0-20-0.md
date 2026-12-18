---
title: "RepoTether 0.20.0"
date: "2026-12-18T09:18:39Z"
project: "repotether"
projectName: "RepoTether"
tag: "v0.20.0"
releaseUrl: "https://github.com/lancard-aikawa/RepoTether/releases/tag/v0.20.0"
prerelease: false
generator: shipnote
---

- 状態の一覧で、Claude のセッションを使ったがフォルダがもう無いもの (消した worktree など) を隠すようにした。絞り込みの「フォルダの無いものを隠す」で切り替えられ、見せたときは行に「フォルダなし」の札が付く
- 関連ページの「ルール」の文面とマニュアルに、`repotether.toml` の Windows のパスは単引用符で書くことを足した (二重引用符の中では `\r` などが改行になる)
- 脆弱性の知らせが出た依存 (dompurify・SvelteKit・serde_json・url など) を直った版へ上げた
