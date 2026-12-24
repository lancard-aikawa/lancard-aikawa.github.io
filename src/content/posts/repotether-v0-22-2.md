---
title: "RepoTether 0.22.2"
date: "2026-12-24T04:41:35Z"
project: "repotether"
projectName: "RepoTether"
tag: "v0.22.2"
releaseUrl: "https://github.com/lancard-aikawa/RepoTether/releases/tag/v0.22.2"
prerelease: false
generator: shipnote
---

- 新着タブで、リポジトリの絞り込みを切り替えると、窓全体が「500 Internal Error」になって何も使えなくなることがあったのを直した。通知を取る途中で新しい通知が届くと、同じ通知が 2 件入り、一覧が描けなくなっていた。取り込みと表示の両方で 1 件にまとめる
- タブの中で表示のエラーが起きても、窓全体を止めず、そのタブにだけ「表示エラー」と「↻ 再表示」を出す。ほかのタブはそのまま使える
