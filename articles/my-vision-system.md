---
title: 'MyVision を支えるシステム構成と AI Agents'
emoji: '🚀'
type: 'tech'
topics: ['rails', 'nextjs', 'fastapi', 'temporal', 'hono']
published: true
publication_name: 'my_vision'
---

## はじめに

MyVision では転職支援サービスをしており、毎日たくさんの方の転職を支援させてもらっています。

> テクノロジーと仕組みを駆使して、日本一の転職支援企業になる

https://corporate.my-vision.co.jp/

とあるように、**テクノロジーと仕組みを駆使して、支援の質を最大化すること** を目指しています。

そのために、取引企業・求人・候補者の選考状況など、転職支援に関わるすべてを管理する社内アプリケーション「**InVision**」を開発しています。
2026 年からは、採用企業と求職者が直接やりとりできる転職プラットフォームも提供しています。

![InVision と転職プラットフォームの 2 系統のプロダクト](https://static.zenn.studio/user-upload/665bf7bde571-20261227.png)
_[Engineering Pitch Deck 2026](https://decks.my-vision.co.jp/engineering-pitch-deck)から_

今回は InVision で使っているシステム構成と活用している技術、開発の流れを紹介します！

## インフラアーキテクチャ

まずはインフラと各アプリケーションの全体像です！

![MyVision のシステム構成の全体図](https://static.zenn.studio/user-upload/02869a5e242a-20261227.png)

ざっくりすると、このような構成になっています。

<!-- textlint-disable prh -->

- バックエンド: Ruby on Rails
- フロントエンド: Next.js/Astro
- モバイルアプリ: React Native/Expo
- AI バックエンド: FastAPI/Temporal
- AI チャット: Hono
- LLM ゲートウェイ: LiteLLM Proxy
- インフラ: AWS ECS/Aurora、一部 Google Cloud・Azure

<!-- textlint-enabled -->

ファーストコミットが 2023 年 3 月と新しめのアプリケーションになっています。

全体的にシンプルな構成を保ちつつ、フロントエンドでは一部 Astro を使ったり、AI Agents のワークフロー管理で Temporal を導入したりなど、新しい技術も取り入れています。

## バックエンド

![バックエンドの構成図](https://static.zenn.studio/user-upload/ee6da5c74826-20261227.png)

Ruby on Rails を使っており、メインのアプリケーションバックエンドです。

フロントエンドとは GraphQL を使って通信しています。
一画面でさまざまなリソースの情報を表示しているため、リソースを追加・変更する際にバックエンド・フロントエンドの変更が少なく済む点を気に入っています。
また、候補者の情報や選考の進捗など、複数人が同一の情報を見ていることが多いため、GraphQL Subscription を使って更新をリアルタイムで同期するようにしています。

https://zenn.dev/my_vision/articles/758a51b6e8a2aa

### 主な技術

- FW: Ruby on Rails
- DB: Aurora/PostgreSQL
- 非同期ジョブ: Sidekiq
  - スケジュールジョブも利用
- サーバ: ECS/Fargate
- 検索: OpenSearch
- KVS: ElastiCache/Redis
  - キャッシュ・メッセージキュー・GraphQL Subscription (Action Cable) のコネクション管理
- 認証: Firebase Authentication
- Storage: Cloud Storage for Firebase
  - 認証と含めて、ストレージの操作がラクなため

### 開発環境

- 実行環境: Docker
- 言語・CLI 管理: mise
  - mise は言語や CLI のバージョン管理として便利

開発環境で気に入っているのは、個人情報をマスクした本番同等のデータをローカルで扱える点です。
本番環境の中でマスクしてから dump し S3 にアップしており、任意のタイミングでそのデータに入れ替えることができます。

staging/local どちらも、そのデータを元に開発を進めることができるため、UX の確認やデバッグが非常にラクです。

また、Ruby・Rails・Gem などほぼ最新になっており、アップデート作業も進んでいます。

## フロントエンド

![フロントエンドの構成図](https://static.zenn.studio/user-upload/7daf5dc8428f-20261227.png)

主に Next.js を使っています。InVision のほかに、各ブランドのメディアサイトや採用企業向けの管理画面、求職者向けのプラットフォームも開発しています。

CSR とメディアの一部で ISR を使っています。
ユーザー体験・表示速度が重要な応募フォームには Astro を使い、バンドルサイズなども最適化しています。

https://zenn.dev/my_vision/articles/f3dcb3e5f04b21

### 主な技術

- FW: Next.js/Astro
- インフラ: Vercel
- CSS: Tailwind CSS
- GraphQL Client: Apollo/graphql-codegen
- ユニットテスト: Vitest
- E2E: Playwright

### 開発環境

InVision と各ブランドメディアの Next.js/Astro がモノレポ構成になっています。
モノレポ管理として Turborepo を入れています。

全フロントの立ち上げや GraphQL のスキーマ型生成の codegen 実行だったり lint などを並列かつ、キャッシュも使いながら実行できるため、高速でとても快適です。

https://turborepo.com/

また、応募フォームなど重要な導線には E2E テストを用意しています。
エンジニアは、操作の手順と確認したいことを自然言語で Markdown に書きます。
それをもとに Claude Code が Playwright のテストコードを書き、動作確認や失敗したときの修正まで進めます。
エンジニアはテストケースの設計とレビューに集中できます。

https://zenn.dev/my_vision/articles/8713fc4fde965c

共有の UI コンポーネントには VRT も導入しています。

https://zenn.dev/my_vision/articles/6f9b30cec157f3

## モバイルアプリ

![モバイルアプリの構成図](https://static.zenn.studio/user-upload/4774554a9817-20261227.png)

転職したい方向けのモバイルアプリを、2026 年 7 月にリリースしました。

React Native と Expo/EAS を使い、クロスプラットフォームで開発しています。

https://zenn.dev/my_vision/articles/2bbf47bb0db842

### 主な技術

- FW: React Native/Expo
- CSS: Tailwind CSS
- GraphQL Client: Apollo/graphql-codegen
- プッシュ通知: Firebase Cloud Messaging
- ユニットテスト: Vitest
- E2E: Maestro

## AI API

![AI API の構成図](https://static.zenn.studio/user-upload/fc79dc42334b-20261227.png)

書類不備のチェックや求人のマッチング精度を上げるための構造化など、さまざまな AI Agents が動いています。

API として InVision から呼び出したり、ロングタイムになりがちなエージェントワークフローや定期実行を管理するために Temporal を導入しています。

また、LLM の呼び出しは LiteLLM Proxy に集約を進めています。
AI の機能ごとに、予算や利用額をまとめて管理できます。
LLM の入出力のトレースには Langfuse を使い始めています。

### 主な技術

- FW: FastAPI
- Workflow: Temporal
- LLM ゲートウェイ: LiteLLM Proxy
- LLM のトレース: Langfuse
- AI: Azure AI Foundry
  - GPT などのモデルを利用
- サーバ: ECS/Fargate
- DB: Aurora・RDS/PostgreSQL

## AI Chat API

![AI Chat API の構成図](https://static.zenn.studio/user-upload/4aa37b4d8f8a-20261227.png)

AI チャットアシスタントとして、担当候補者や求人のデータを AI が参照しながら、相談や文書生成ができる機能を作っています。

チャット特有のストリーミング処理などは Vercel AI SDK を使い、Hono のバックエンド側では Tool Calling や添付ファイルの読み取りなどを行っています。

必要な情報は Tool Calling を通して Rails のバックエンドから取得する形になっており、チャットマイクロサービスとして運用しています。

https://zenn.dev/my_vision/articles/0423d3c09410ab

### 主な技術

- FW: Hono
- Chat: Vercel AI SDK
- LLM ゲートウェイ: LiteLLM Proxy
- AI: Azure AI Foundry
  - GPT などのモデルを利用
- サーバ: ECS/Fargate
- DB: Aurora/PostgreSQL

https://ai-sdk.dev/

## データ分析基盤

![データ分析基盤の構成図](https://static.zenn.studio/user-upload/9ccd3a7a929a-20261227.png)

- Aurora → S3(Parquet) → Storage Transfer Service → GCS(Parquet) → BigQuery(外部テーブル) → dbt → BigQuery(分析用テーブル)
- Fluentd (ログ) → BigQuery

のような流れで BigQuery にデータを集約しています。KPI モニタリングやマーケ分析として活用しています。
Rails をはじめとした各アプリケーションのログも BigQuery に送っているので、過去のログも含めて常に検索可能になっています。

## 開発・運用環境

![開発・運用で使っている外部サービス](https://static.zenn.studio/user-upload/eacdcdf2891c-20261227.png)

### CI/CD

- CI/CD: GitHub Actions

1 日に 5 回前後デプロイしています。

- feature/\* → develop(staging)→ release → main(production)

develop にマージすると staging へのデプロイと E2E テストが走り、どちらも通ったコミットだけがリリース PR に入ります。

CI/CD の改善については、こちらの記事で紹介しています。

https://zenn.dev/my_vision/articles/2026-ci-improvement

### 監視・運用

- エラートラッキング: Bugsnag
- ログ・メトリクス監視: Datadog/CloudWatch

### 外部サービス

- メール配信: SendGrid
- 通知: Slack

### 開発ツール

![開発ツール](https://static.zenn.studio/user-upload/2aa4007c74f7-20261227.png)

- デザイン: Figma
- Coding Agent: Claude Code
- ドキュメント: Notion

全エンジニアが Claude Code をゴリゴリ使って開発しています。
Notion 上で PRD/DesignDocs を管理しているため、Notion/Figma の MCP を使って連携し、要件定義から実装まで Claude Code を有効活用して開発を進めています。

また、現在はバックエンド・フロントエンドすべてがモノレポになっており、Claude Code での開発が捗っています！

https://zenn.dev/my_vision/articles/d8f7258ebd9eb4

https://zenn.dev/my_vision/articles/f49b33b4036078

## まとめ

新しめなアプリケーションなのもあって、シンプルな構成を保っているのではないでしょうか？

2026 年はモバイルアプリのリリースに加えて、Temporal や LiteLLM Proxy など AI Agents を支える基盤づくりが進んだ年でした。

<!-- textlint-disable ja-technical-writing/ja-no-mixed-period -->

これからも爆速で開発を進めるための環境を整備していけるようにしたいと思います💪

<!-- textlint-enable ja-technical-writing/ja-no-mixed-period -->

聞いてみたい内容があったり気になった方は、ぜひカジュアル面談にお越しください！

https://corporate.my-vision.co.jp/engineering-careers
