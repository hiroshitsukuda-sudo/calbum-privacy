# calbum-privacy

Calbum（iOS / Android）のプライバシーポリシーを公開するためのページです。GitHub Pages で配信します。

- 公開URL（予定）：`https://<GitHubユーザー名>.github.io/calbum-privacy/`
- 本文：`index.html`（ポリシー本文のみ。アプリのコードは含みません）

## 公開手順

1. GitHub で **公開（Public）** のリポジトリ `calbum-privacy` を作成する（READMEなしで可）。
2. このフォルダを push する：
   ```bash
   cd calbum-privacy
   git init && git add . && git commit -m "Add privacy policy"
   git branch -M main
   git remote add origin https://github.com/<GitHubユーザー名>/calbum-privacy.git
   git push -u origin main
   ```
3. リポジトリの **Settings → Pages** で、Source を `Deploy from a branch`、Branch を `main` / `/ (root)` にして保存する。
4. 数分後、上記の公開URLを開いて表示を確認する。
5. 公開URLを App Store Connect（App情報 → プライバシーポリシーURL）と Google Play Console に登録する。

## 更新

`index.html` を直して push すると、同じURLに反映されます。URLは変えないでください。
