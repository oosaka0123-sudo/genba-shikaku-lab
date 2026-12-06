# 現場資格ラボ

現場系資格に特化した比較・診断メディア。

- 本番URL: https://genba.rss7.net/
- 連絡先: genba@rss7.net
- 静的HTML/CSS/JS（主要8資格・30秒資格診断・講座比較）
- A8.netのオンスク.JP成果リンクを第二種電気工事士・危険物乙4・衛生管理者の3資格および講座比較ページに設定済み。案件差し替えは `app.js` の `data-affiliate-key` 対応を維持する。提携・成果条件の最新状態はASP管理画面で確認する。

## 開発・公開

- 共通ルール: [ai-master](https://github.com/oosaka0123-sudo/ai-master)
- CI: `.github/workflows/ci.yml`（必須ファイル、JS構文、文字化け、資格テンプレート等）
- `build.mjs` は旧生成処理による巻き戻り防止のため実行禁止。
- 本番公開は `HANDOFF.md` に記載の既存ブリッジ経由。旧ローカルデプロイworkflowを重複実行しない。
- 公開後は https://genba.rss7.net/deploy.json のSHAとGitHub mainのSHAを照合し、公開ページと診断の動作を確認する。
- 本番は `/genba` 専用。リモート一括削除を行わず、内部Markdown・ビルド用mjsは公開しない。

詳細な運用・引き継ぎは [HANDOFF.md](HANDOFF.md) を参照。
