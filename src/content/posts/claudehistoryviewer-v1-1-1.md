---
title: "ClaudeHistoryViewer 1.1.1"
date: "2026-11-30T09:43:14Z"
project: "claudehistoryviewer"
projectName: "ClaudeHistoryViewer"
tag: "v1.1.1"
releaseUrl: "https://github.com/lancard-aikawa/ClaudeHistoryViewer/releases/tag/v1.1.1"
prerelease: false
generator: shipnote
---

- 動かしているあいだ、10 分ごとに CPU を 1 本ほぼ使い切っていたのを直した（同梱の SessionVault を更新）。
  バックアップのあとに作り直す memory の索引が、毎回すべてのセッション（保管庫の写しと元の両方。7 GB）を頭から読み直していた。
  セッションごとにどこまで読んだかを保管庫の `index/memory-scan.json` に覚え、伸びた分だけ読むようにした
  （1 回あたり CPU 49 秒 → 0.7 秒。7 時間動かして 1520 秒使っていた）。結果の索引は前と同じ
