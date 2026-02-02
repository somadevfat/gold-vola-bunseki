# 技術スタック選定 (Tech Stack)

本プロジェクトでは、開発速度と実行速度を最大限に高めるため、以下の技術を採用する。

## 1. 共通基盤
- **Runtime & Package Manager**: [Bun](https://bun.sh/)
  - すべてのコマンド実行（`bun`, `bunx`）およびパッケージ管理に Bun を使用する。

## 2. フロントエンド
- **Framework**: [Next.js](https://nextjs.org/) (App Router)
- **Design Philosophy**: **Future Base**
  - 未来派でプレミアム、かつ機能的なデザインを追求する。
- **Styling**: Vanilla CSS (または指定があれば Tailwind CSS)
- **Language**: TypeScript

## 3. バックエンド
- **Framework**: [Motia](https://motia.dev/)
  - API、バックグラウンドジョブ、ワークフローを統合する最新のフレームワーク。
- **Execution Environments (Multi-language Steps)**:
  - **API & Orchestration**: TypeScript (via Bun)
  - **Heavy Computation & Data Analysis**: Python
    - ZigZag データの統計、ボラティリティの相関分析など、計算負荷が高い処理は Python ステップで実行する。

## 4. 開発ツール
- **Test Framework**: Vitest (TS), pytest (Python)
- **Process**: DDD + TDD (AI-driven implementation)
