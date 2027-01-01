Zenn の技術ブログ記事を管理しています。

## ディレクトリ構造

```
articles/           # 技術記事（Markdown）
books/              # 本（複数章で構成される長編コンテンツ）
```

## 開発コマンド

```bash
# プレビューサーバー起動（http://localhost:8000）
pnpm dev

# 新規記事作成
pnpm new

# Lint
pnpm lint:check    # チェックのみ
pnpm lint:fix      # 自動修正（単一ファイル）
pnpm lint:all      # 全ファイル自動修正

# フォーマット
pnpm format:check  # チェックのみ
pnpm format:fix    # 自動修正
```

## 変更

- commit前に `format:check` と `lint:check` を実行
- main にマージすると Zenn に公開される。記事の変更は PR で確認してからマージする

## 依存の更新

- 公開から 7 日たっていない版は入れない（`pnpm-workspace.yaml` の `minimumReleaseAge`）
- 脆弱性は `pnpm audit` で確認する。`overrides` は、依存元が修正版に追従したら外す
- 依存を変えたら、`pnpm dev` で記事が表示されることも確認する。cheerio まわりが壊れても `format:check` と `lint:check` は通る
- workflow の `uses` はフルバージョンのタグで書き、コミット SHA は `.github/workflows/actions.lock` だけで持つ。`uses` を変えたら `gh actions-lock` で lockfile を更新する

## ブログレビュー

ブログ記事のレビューは、`.claude/commands/blog-review.md` のドキュメントを参照してください
