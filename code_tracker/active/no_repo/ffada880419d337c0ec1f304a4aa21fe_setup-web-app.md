�---
description: HTML/CSS/JS (Vite) のモダンなWeb制作環境を一瞬で構築する
---

モダンなWeb制作環境（Vite + Vanilla JS + Vanilla CSS）を自動構築します。
以下の手順に沿って、ユーザーが指定したディレクトリ名でプロジェクトをセットアップしてください。

1. Viteを使用して新しいバニラJSプロジェクトを作成します。
// turbo
2. `npx create-vite@latest ./ --template vanilla` を実行します（ただしユーザーが特定のディレクトリ名を指定した場合はそこに作ります）。
3. 作成したディレクトリに移動し、`npm install` を実行して依存関係をインストールします。
4. `src/style.css` などの初期デザインをモダンなスタイル（リセットCSS、基本的な変数設定など）に書き換えます。
5. `npm run dev` でローカルサーバーを起動し、表示を確認します。
�*cascade0829file:///C:/Users/haseg/.agents/workflows/setup-web-app.md