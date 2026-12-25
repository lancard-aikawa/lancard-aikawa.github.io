---
title: "RepoTether 0.23.0"
date: "2026-12-25T00:10:40Z"
project: "repotether"
projectName: "RepoTether"
tag: "v0.23.0"
releaseUrl: "https://github.com/lancard-aikawa/RepoTether/releases/tag/v0.23.0"
prerelease: false
generator: shipnote
---

- 新着タブで、Issue と PR の状態を出す。閉じたものには「✓ 閉じた」「⊘ 見送り」「⊘ 重複」、PR には「⇄ マージ済」「⊘ 取り下げ」の札を付ける
- GitHub で閉じた Issue と、マージ・取り下げで閉じた PR は、既定で新着から外し、切り替えの「閉じた」で見られるようにした。閉じた後の返信や言及も「閉じた」に入る。タブの数と状態タブの札にも数えない
- 状態は通知を取るたびに GitHub へまとめて問い合わせる。更新の無い通知は読み直さない。読めないものは、今までどおり新着に出す
