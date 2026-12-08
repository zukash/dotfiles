---
name: wt
description: Herdr の worktree を作成してフォーカスする、または指定された worktree を削除する。
---

# Herdr worktree

`HERDR_ENV=1` を確認する。Herdr 内でなければ理由を伝えて停止する。

## 作成

1. 現在の Git チェックアウトと `HEAD` を確認し、`git worktree list --porcelain` から親チェックアウトを特定する。コミットや親チェックアウトがない場合は理由を伝えて停止する。
2. 依頼内容から短い `feature/...` などのブランチ名を決める。既存ブランチと重複する場合は別の名前を選ぶ。
3. リモートがあれば、現在のブランチの upstream のリモート（なければ `origin`、それもなければ唯一のリモート）を `git fetch` する。リモートを特定できない場合や fetch に失敗した場合は理由を伝えて停止する。
4. 起点を決める。worktree 内または親の非デフォルトブランチでは、呼び出し元の `HEAD` のコミットを使う。親のデフォルトブランチでは、fetch 済みのリモート追跡ブランチを使う。リモートがない場合は `HEAD` を使う。リモートのデフォルトブランチは `<remote>/HEAD` で確認し、特定できない場合は推測せず停止する。未コミットの変更は起点に含まれない。
5. `herdr worktree create --cwd <親チェックアウト> --branch <新ブランチ> --base <起点のコミット> --label <親 workspace と同じ名前> --focus` を実行する。ghq 管理下では label を `owner/repo` にする。親チェックアウトのブランチは更新しない。
6. 結果のパス、新ブランチ、起点の参照とコミットを報告する。依頼に明示がない限り、コードの変更やエージェントの起動は行わない。

## 削除

`$wt delete` は呼び出し元の Herdr workspace の worktree を対象にする。対象が親チェックアウトなら削除せず、理由を伝える。

対象の workspace ID、パス、ブランチを確認し、`git status --porcelain` に変更があれば削除せず、ユーザーに内容を伝える。変更がなければ `herdr worktree remove --workspace <workspace ID>` で削除する。`--force` は使わない。ブランチは削除しない。

削除は対象 workspace を閉じ、その中のエージェントも終了させる。呼び出し元自身が対象 workspace にいる場合は、終了前に対象と結果が返せない可能性を伝える。
