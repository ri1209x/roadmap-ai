# Roadmap AI

目標を入力すると、達成までのマイルストーンと日次タスクを生成し、実行と見直しまで支援する Cloudflare 前提のアプリです。

## 技術方針

- フロントエンド: React + Vite + Cloudflare Pages
- API / BFF: Hono on Cloudflare Workers
- データベース: Cloudflare D1
- 非同期処理: Cloudflare Queues
- スケジュール実行: Cloudflare Cron Triggers
- キャッシュ: Cloudflare KV

## ディレクトリ構成

- `apps/web`: Pages へデプロイするフロントエンド
- `apps/api`: Workers へデプロイする API
- `packages/shared`: フロントと API で共有する型とモックデータ
- `database`: D1 向けのスキーマと初期データ
- `docs`: 要件、設計、API 仕様、実装ロードマップ

## まず見るファイル

- [要件定義](/Users/inoueryuga/FullstackProject/roadmap-ai/docs/requirements-definition.md)
- [アーキテクチャ設計](/Users/inoueryuga/FullstackProject/roadmap-ai/docs/architecture.md)
- [API 仕様](/Users/inoueryuga/FullstackProject/roadmap-ai/docs/api-spec.md)
- [実装ロードマップ](/Users/inoueryuga/FullstackProject/roadmap-ai/docs/implementation-roadmap.md)
- [D1 スキーマ](/Users/inoueryuga/FullstackProject/roadmap-ai/database/migrations/0001_initial.sql)

## セットアップ想定

依存関係のインストールはまだ行っていません。初回セットアップ時は以下を想定しています。

```bash
npm install
npm run build
```

## 現時点の前提

- 認証は未実装で、API 内では `demo-user` を仮のユーザー ID として扱います
- 計画生成は Queue Consumer によるルールベース実装を先に入れており、今後 AI ベースへ差し替える前提です
- D1 / KV / Queue のバインディング値は `wrangler.toml` のプレースホルダーを実環境に置き換える前提です
# roadmap-ai
