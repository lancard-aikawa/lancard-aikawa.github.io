---
title: "RepoTether 0.22.1"
date: "2026-12-22T04:44:35Z"
project: "repotether"
projectName: "RepoTether"
tag: "v0.22.1"
releaseUrl: "https://github.com/lancard-aikawa/RepoTether/releases/tag/v0.22.1"
prerelease: false
generator: shipnote
---

- リポジトリの設定に `log.showSignature=true` と `gpg.program` があると、署名付きのコミットを `git log` で読むだけで そのコマンドが動いていたのを直した (0.22.0 より前から)。RepoTether と Offstage の git では `log.showSignature=false` を付ける
- 部分クローン (promisor remote) のリポジトリで、手元に無い object を読むと git がリモートへ取りに行き、そのリポジトリの設定 (`core.sshCommand`・remote helper の別名など) のコマンドを動かすことがあったのを直した。0.22.0 の「取り込み待ち」の確かめ (手元に無いコミットを問う) で起きやすかった。RepoTether と Offstage の、読むだけの git では通信させない (`GIT_NO_LAZY_FETCH=1` と `GIT_ALLOW_PROTOCOL=_`)
