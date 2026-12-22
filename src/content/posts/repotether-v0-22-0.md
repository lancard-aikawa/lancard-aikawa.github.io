---
title: "RepoTether 0.22.0"
date: "2026-12-22T00:59:01Z"
project: "repotether"
projectName: "RepoTether"
tag: "v0.22.0"
releaseUrl: "https://github.com/lancard-aikawa/RepoTether/releases/tag/v0.22.0"
prerelease: false
generator: shipnote
---

- 状態タブで、GitHub の既定ブランチに、まだ fetch していないコミットがあれば「取り込み待ち」の札を出すようにした (fetch 済みの数があれば「取り込み待ち N+」)。「リモートも更新」で GitHub の GraphQL から既定ブランチの先頭のコミットをまとめて取り、手元にそのコミットがあるかを見る (fetch はしない)。詳細の「取り込み (pull)」にも先頭のコミットを出す。Gogs・Gitea は対象外
- 道具タブで、ToolKeeper が「winget では上げられない」と判断した版 (`noupgrade`、ToolKeeper 0.5.2 から) に更新のボタンを付けず、「winget では上げられない (手で上げる)」と出すようにした
