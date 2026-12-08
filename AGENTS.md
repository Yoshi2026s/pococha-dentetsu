# ポコチャ電鉄 作業ルール（Claude Code・Codex 共通）

このファイルがルールの正本。Claude Code は `CLAUDE.md` の `@AGENTS.md` でここを読み込む。ルールを変えるときはここだけを直す。
共通のルール（出力・トークン削減・承認・開発・スマホ検証）は Yoshi の共通カスタム指示に従う。マージ方式を含むリポジトリ固有の決まりはこのファイルを優先する。

## 言語
- コミット・PR・更新指示書・コマンドの説明文は日本語で書く。

## ファイルの扱い
- `index.html`・`online.js` は CRLF のまま保つ。編集後に `file index.html online.js` で確認する。
- `audio-test-results.json` と、テストで書き換わった `package-lock.json`・結果JSONはコミットしない（コミット前に `git status --short` で確認して戻す）。
- 依頼にないファイルは変更しない。

## テスト（push 前に全部合格を確認する）
- 初回だけ `npm install` を実行する。
- 必須：test-dom / test-regressions / test-pause / test-audio。ほかに、変更に関係するテストと、新しく追加したテストも実行する。
- リポジトリ直下で実行する Bash の例。4件すべてを実行し、1件でも不合格なら終了コード1を返す。失敗時はログの場所と末尾5行を表示する。
  ```bash
  (
    log_dir=$(mktemp -d) || exit 1
    failed=0
    for test_name in test-dom test-regressions test-pause test-audio; do
      log_file="$log_dir/$test_name.log"
      if node "$test_name.cjs" > "$log_file" 2>&1; then
        printf '%s: OK\n' "$test_name"
      else
        printf '%s: NG (%s)\n' "$test_name" "$log_file"
        tail -n 5 "$log_file"
        failed=1
      fi
    done
    exit "$failed"
  )
  ```
- 通信（部屋・手番の同期・`firestore.rules`・`online.js`）を変えたときだけ、`npm run test:online` と `npm run test:online-e2e` も実行する（Java が必要。本番のデータは使わない）。

## 更新の流れ
1. `main` の最新から作業ブランチを作る。
2. 変更 → テスト合格 → コミット → push → PR 作成 → **マージ**（ユーザーの確認を待たない。マージ方法は merge commit）。
   - マージ前の確認は手元で行う。`git diff --stat origin/main...HEAD` で依頼されたファイルだけか確認し、`file index.html online.js` で改行を確認する。`audio-test-results.json` が含まれないことも確かめる。GitHub から PR の差分全文は取らない。
   - CI はないので、手元のテスト合格と実装していない側のレビューをマージの条件にする。不合格時は原因を修正する。競合時は最新の `main` を merge で取り込み、他者の変更を保って解消する。修正後は再検証し、解決できない場合はマージを保留して報告する。
3. 公開版（https://yoshi2026s.github.io/pococha-dentetsu/）はマージコミットに対する Pages の配信成功を確認する。`curl` で取得した公開ファイルをそのコミットの同名ファイルと照合し、公開画面で主要操作を確かめる。
4. `docs/update-template.md` の `{…}` を埋めた記録と、変更ファイルの zip をユーザーへ渡す。ユーザーが別の更新を ChatGPT に依頼し、その環境で手元の必須テストを行えない場合は、テストを実行できる Claude Code または Codex に引き継ぐ。実装していない側のレビューとテスト合格をそろえてからマージする。
