# コントリビューションガイド

ここには、このリポジトリだけの規約を書く。
Issue・ブランチ・コミット・コードの書き方・レビューとマージは、作者の共通規約（非公開）に従う。
食い違うときは、このファイルと Issue / PR テンプレートを優先する。
共通規約を読めないときは、Issue を立ててからブランチと PR を作り、各テンプレートのコメントに従えばよい。

共通規約との違いは次のとおり。

- PR の「概要」「対応内容」の書き方と字数の目安は、`.github/pull_request_template.md` に従う

## セットアップ

リポジトリ全体で共通の依存関係・パッケージマネージャは無い。ルートで `npm install` しない。
環境構築・実行方法は各プロダクトの README に従う。

### 検証

CI は無い。検証はプロダクトごとに手元で行う。

- テストのあるプロダクト（`20260924-skill-tree-puzzle`）は、README の「検証」にあるコマンドを実行する
- `package.json` のあるプロダクトは、そのフォルダで `npm run lint` / `npm run build` などのスクリプトを実行する
- どちらも無いプロダクトは、README に従って動かして確かめる

## プロダクトの追加

1 プロダクト = 1 フォルダ。実行環境も依存もそのフォルダで完結させる。

### フォルダ名

```
YYYYMMDD-kebab-case
```

例：`20251226-one-stroke-puzzle`

- 日付は **着手日**（完成日ではない）
- 区切りはすべてハイフン。アンダースコア・大文字は使わない
- 検証用正規表現：`^[0-9]{8}-[a-z0-9]+(-[a-z0-9]+)*$`
- **リポジトリ用のプレフィックス（`lab-` / `app-`）は付けない。**
  モノレポ内のフォルダはすべて実験であり、役割で区別する必要がないため
  （`20260630-lab-fast-api` のような名前は不可。`20260630-fast-api` とする）
- 機械的な検査は無い。フォルダを作るときに守る

### 各フォルダに置くもの

| ファイル | 必須 | 内容 |
|---|---|---|
| `README.md` | ○ | 何を作ったか、何を学んだか、状態（進行中／完了／独立移行済み） |
| `CLAUDE.md` | 任意 | その実験固有の前提。ルートのコンテキストは圧迫しない（サブディレクトリの CLAUDE.md は、そこのファイルを読んだ時に初めて読み込まれるため） |

### 依存を追加するとき（Python）

Python のプロダクトに `requirements.txt` を置いた、または更新したときは、
そのフォルダで `scripts/license-simple-check.py` を実行し、ライセンスを確認する。

```bash
cd <対象フォルダ>
pip install pip-licenses
python3 ../scripts/license-simple-check.py
```

- 依存と `pip-licenses` を先にインストールした環境で実行する。
  未インストールの依存は検査できないため、「未検査」として列挙して失敗する（exit code 1）
- 環境マーカー付きの行（`pkg; sys_platform == "win32"` など）と URL・VCS 指定の行は解釈しない。
  その環境に入らない依存や、行から取り出した誤った名前が「未検査」になって失敗する
- GPL / AGPL / LGPL / MPL を検出すると失敗する（exit code 1）
- 実行したフォルダに `THIRD-PARTY-NOTICES.md` が生成される。
  失敗したときは生成も更新もしないため、前回の実行で作ったファイルが古いまま残る
- npm の依存は対象外。検査されたと誤解しないこと

### Pages で公開する場合

GitHub Pages はリポジトリ単位で ON/OFF が決まり、フォルダ単位の公開審査は無い。
一度有効化すると、以後 `main` に push した全フォルダが自動的に公開対象になる。
特定の1フォルダだけを公開する目的で有効化する前に、他フォルダも公開してよいか
判断すること。有効化状況とビルド方式は `gh api repos/<owner>/<repo>/pages` で
確認できる。

### Vercel で公開する場合

Vercel のプロジェクトはフォルダごとに作り、Root Directory にそのフォルダを指定する。
どのプロジェクトもリポジトリ全体の push で起動するため、Ignored Build Step（Settings → Git）で、
自分のフォルダに変更が無いときはビルドを飛ばす。

```sh
git rev-parse -q --verify "${VERCEL_GIT_PREVIOUS_SHA:-HEAD^}^{commit}" >/dev/null && git diff --quiet "${VERCEL_GIT_PREVIOUS_SHA:-HEAD^}" "$VERCEL_GIT_COMMIT_SHA" -- .
```

- コマンドは Root Directory の中で実行される。対象パスはフォルダ名ではなく `.` にする
- 比較元は `HEAD^` ではなく、前回のデプロイのコミット（`VERCEL_GIT_PREVIOUS_SHA`）にする。
  1回の push に複数のコミットが乗ると、`HEAD^` との比較では変更を取りこぼす
- 比較元が clone に無いときは、判定を諦めてビルドする（先頭の `git rev-parse`）。
  force push で外れたコミットや、長くデプロイしていないプロジェクトの古いコミットは、
  Vercel の浅い clone に含まれない。そのまま `git diff` すると exit 128 でデプロイが失敗し、
  成功しないので比較元も更新されず、以後の push もすべて失敗する。
  `git cat-file -e "<SHA>^{commit}"` は、無いときに 1 ではなく 128 を返すのでこの確認には使えない
- スキップされたデプロイも、PR のチェック一覧では success と表示される。
  実際にデプロイされたかは `gh api repos/<owner>/<repo>/deployments` にそのコミットの記録があるかで確かめる

## 独立リポジトリへの昇格

モノレポ内に留めるか、独立させるかの判定。

**判定条件は1つ。独自の依存定義ファイル（`package.json` / `pyproject.toml` など）が必要になったら独立させる。**

理由：想定寿命・CI・公開形態・Issue 管理といった条件は互いに相関が強く、ほぼ同時に真になる。
複数項目を毎回チェックするより、**最も早く・客観的に観測できる1つ**で判定した方が運用が続く。

判断に迷った時の補助的な兆候（独立側に倒れる）：

- 継続的に育てる想定になっている
- 専用のテスト・デプロイパイプラインが要る
- デプロイ URL やパッケージ公開がある
- Issue で管理したくなっている

### 昇格の手順

**既定はテンプレートリポジトリ（`mikancode/template-web-app`）から作成する。**
個人開発では履歴を捨てる方が速く、事故らない。
履歴を残すのは例外扱いとし、残す理由を PR 本文か README に書く。

履歴を残す場合：

```bash
git subtree split --prefix=YYYYMMDD-project-name -b split-project
gh repo create app-project-name --public --clone
cd app-project-name
git pull ../daily-coding split-project
git push origin main
```

移行後はモノレポ側のディレクトリを削除し、
README に「→ `app-project-name` に移行」の1行を残して辿れるようにする。

移行の前後で、リポジトリ単位の設定ファイル（`.gitignore` / `LICENSE` / CI設定など）が
移行元・移行先のどちらか片方にしか無い状態になっていないか点検する（方向を問わず発生する）。
