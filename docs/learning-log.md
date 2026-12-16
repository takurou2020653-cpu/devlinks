# 学習・開発ログ
- Day 1: 作業領域の作成とMVP仕様書の確定
## Day 1（2026-12-16）：作業領域の確保とGit初期設定
- **やったこと:** `C:\dev\devlinks` の作成、MVP仕様書（`spec.md`）の作成、GitHubリポジトリ連携。
- **学んだ用語・仕組み:**
  - `.gitignore`：秘密情報（`.env*`）や重いフォルダ（`node_modules/`）をGitHubに上げないための除外リスト。
  - Gitの基本フロー：`git add`（対象選択）→ `git commit`（手元に保存）→ `git push`（GitHubへ送信）。
- **詰まった点と解決:** `git commit` 時に `Author identity unknown` で失敗。`git config --global` で名前とメールを登録して解決。初回プッシュ後はGitHubのSettingsからデフォルトブランチを `main` に変更した。