---
title: "RepoTether 0.19.0"
date: "2026-11-30T02:14:55Z"
project: "repotether"
projectName: "RepoTether"
tag: "v0.19.0"
releaseUrl: "https://github.com/lancard-aikawa/RepoTether/releases/tag/v0.19.0"
prerelease: false
generator: shipnote
---

- 関連ページを、詳細パネルの上 (タブの外) にもボタンで並べた。どのタブからでも開ける
- リポジトリの根の `repotether.toml` (コミットしないものは `repotether.local.toml`) に書いた本番・管理画面・開発サーバーの URL を、関連ページに並べるようにした。アプリで登録しなくてよい
- 関連ページの「雛形」で、package.json・vite.config・firebase.json・wrangler の設定とアプリで登録した関連ページから `repotether.toml` を作れるようにした。「ルール」で、書き方を Claude に伝える CLAUDE.md の文面を写せる
- `repotether.toml` の開発サーバー (`[[dev]]`) を、関連ページのボタンから端末で起動できるようにした。初めてのコマンドは中身を見せて確かめ、ポートが開いたらブラウザで開く。動いているかを ● / ○ で出す
