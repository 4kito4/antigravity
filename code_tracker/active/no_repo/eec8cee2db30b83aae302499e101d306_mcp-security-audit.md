�---
description: 定期的にMCP設定とスキルのセキュリティ状況をチェックし、情報漏洩や不正ツールのリスクを軽減するためのワークフロー
---

# MCP & Skills Security Audit Workflow

このワークフローは、システムの脆弱性や情報漏洩を防ぐため、定期的に設定ファイルや導入済みのMCPサーバーを監査（オーディット）し、セキュリティリスクを軽減するための手順です。

## Step 1: `mcp_config.json` の監査 (Audit Config)
// turbo
- `mcp_config.json` の内容を読み込みます。
- 現在インストールされているMCPサーバーを全てリストアップし、以下の点を確認・報告します：
  - 各MCPの起動元（`@modelcontextprotocol/` など）が信頼できるものか
  - 身に覚えのない、または最近追加された提供元不明の怪しいMCPがないか

## Step 2: 認証情報・環境変数の安全性チェック (Credential Check)
- 設定ファイル内の `env` (環境変数) にAPIキーや個人トークンが直接書き込まれている箇所を特定します。
- 万が一GitHub等に設定ファイルが漏れた場合のリスクを評価し、必要であれば環境変数ファイル(`.env`)への切り出しや管理方法の見直しを提案します。

## Step 3: Git除外設定のテスト (Ignore Check)
// turbo
- 設定ファイルがあるディレクトリの `.gitignore` を確認し、`mcp_config.json` や機密情報のファイルが確実に除外リストに入っており、GitHubへアップロードされない状態になっているかをテストします。

## Step 4: 対策の提案・レポート作成 (Report & Action)
- 監査結果をユーザーに報告します。
- 懸念されるMCPを発見した場合は直ちに削除することを提案します。
- さらにセキュリティを強固にしたい場合（Dockerコンテナによるサンドボックス化など）のオプションも提示します。
�*cascade082>file:///C:/Users/haseg/.agents/workflows/mcp-security-audit.md