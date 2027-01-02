# CLAUDE.md

思いついたものを、動くところまで小さく作って積み上げる実験場。**1 フォルダ = 1 プロダクト**のモノレポ。

このリポジトリで作業するエージェントが、即座に実行・参照すべき事実だけを書く。
このリポジトリだけの開発規約（検証・フォルダ名・公開のしかた・独立リポジトリへの昇格基準）は `.github/CONTRIBUTING.md` にある。
コミット形式やレビューなどの規約は、作者の共通規約に従う。
作業時はエージェントも両方を読み、食い違うときは `.github/CONTRIBUTING.md` を優先する。

## テストの実行方法

CI は無い。リポジトリ全体で共通の依存関係・パッケージマネージャも無く、
**ルートで `npm install` しない。**

検証の方法はプロダクトごとに違う。ビルド・実行方法は各プロダクトの README を読む。

- `20260924-skill-tree-puzzle`: リポジトリのルートで次のテストを実行する。型検査などは README の「検証」にある

  ```bash
  node --test '20260924-skill-tree-puzzle/tests/*.test.js'
  ```

- `20260104-that-instrument-innocencer`、`20251226-one-stroke-puzzle/app`:
  テストは無い。そのフォルダの `package.json` にあるスクリプト（`npm run lint` / `npm run build`）を使う
- それ以外: テストも `package.json` も無い。README に従って動かして確かめる

## 触ってはいけないディレクトリ

- `*/node_modules/` — 各プロダクトの依存の実体。変更はそのフォルダの `package.json` 経由で行う
- `*/dist/` — ビルド成果物。ソースを直す

## Vercel の不具合調査

Vercel にデプロイしたプロダクトは、claude.ai の Vercel コネクタ（`mcp__claude_ai_Vercel__*`）で調べる。
次の手順は、読み取りのツールだけで済む。
呼び出しが拒否されたときは、別のツールで代えず、ユーザーに確認する。

1. `list_teams` でチーム ID を得る
2. `list_projects` に `teamId` を付けて、対象のプロジェクト ID を得る。
   `teamId` を付けないと、コネクタからアクセスできないプロジェクトも一覧に出る
3. `list_deployments` でデプロイを探す。
   Ignored Build Step でビルドを省いたデプロイも `CANCELED` になる
   （`.github/CONTRIBUTING.md`「Vercel で公開する場合」）
4. ビルドの失敗は `list_deployment_events`（ビルドログ）で見る
5. 実行時の不具合は `get_runtime_errors` で傾向を掴み、`get_runtime_logs` で個別に追う。
   Hobby プランのランタイムログは1時間しか残らないため、`since` は `1h` 以内にする

403 が返るときは、コネクタのアクセス範囲にそのプロジェクトが入っていない。
Claude アプリからは範囲を広げられないため、コネクタを切断して再接続し、そのときにプロジェクトを選び直す。

## UI の確認

1. 確認方法を提案する前に、`gh pr checks` か Vercel コネクタの `list_projects` で、PR にプレビューが付くかを確かめる。
   README の公開先が Pages でも、Vercel のプロジェクトがあれば PR ごとにプレビューが出る
2. ローカルで `python3 -m http.server` を立てる前に、`ss -ltnp | grep :<ポート>` でポートの空きを確かめ、使用中なら別のポートにする。
   別の worktree のサーバーが残っていると、新しいサーバーは bind に失敗して黙って落ち、古いコードが配信される。
   既存サーバーの配信元は `/proc/<PID>/cwd` で確かめ、別セッションのサーバーは止めない

## PR 起票前

- `/code-review` を実行し、指摘を処理してから PR を作成する
- 実装中の試行錯誤や起票前レビュー対応の経緯（どの指摘にどう対応したか）は PR 本文に書かない
