# Why-Why-Analysis — AI支援型 なぜなぜ分析ツール

「AIが答えを出す」のではなく、**AIがファシリテーターとして問い返し、論理矛盾・飛躍・思い込み・事実と推測の混同を指摘しながら、ユーザー自身を真因まで導く**なぜなぜ分析プラットフォーム。

品質問題 / ソフトウェア開発 / 製造業 / 業務改善 のいずれの現場でも、
**背景 → 現象 → 問題 → 原因 → 真因 → 対策 → 期待効果 → 検証方法** を破綻なく完成させます。

## 主要機能
1. なぜなぜ分析（AIの問い返しで原因を深掘り→原因ツリー）
2. ロジックチェック（MECE/因果/人責/精神論を採点：論理性・客観性・再現性・証拠の強さ）
3. ストーリー生成（PowerPoint貼付品質の8節文章化）
4. なぜツリー（React Flow、クリック編集）
5. AIレビュー（弱点一覧）
6. テンプレート（製造業/ソフト/品質/障害解析/ヒューマンエラー/業務改善）
7. エクスポート（Word/Excel/PowerPoint/Markdown/PDF）
8. 保存・履歴・Undo/Redo
9. AIチャット（右パネルで自由相談）

## 技術スタック
Next.js 15 / TypeScript / Tailwind / React Flow / Zustand ・ Node.js(Route Handlers) ・ OpenAI API ・ PostgreSQL + Prisma ・ Auth.js

## 設計ドキュメント
実装に入れる詳細設計は [`docs/`](./docs/README.md) にあります。

| No. | ドキュメント | 内容 |
|-----|-------------|------|
| 00 | [docs/README.md](./docs/README.md) | コンセプト・設計思想・中核概念 |
| 01 | [docs/01-architecture.md](./docs/01-architecture.md) | アーキテクチャ・技術スタック・フォルダ構成 |
| 02 | [docs/02-screen-design.md](./docs/02-screen-design.md) | 画面設計（4ペイン・ワイヤーフレーム） |
| 03 | [docs/03-components.md](./docs/03-components.md) | コンポーネント設計・状態管理・Undo/Redo |
| 04 | [docs/04-database.md](./docs/04-database.md) | DB設計（Prismaスキーマ・ER） |
| 05 | [docs/05-api.md](./docs/05-api.md) | API設計（REST/SSE・Zod型） |
| 06 | [docs/06-ai-facilitator.md](./docs/06-ai-facilitator.md) | **★中核** AIファシリテーター設計 |
| 07 | [docs/07-domain-model.md](./docs/07-domain-model.md) | ドメイン型・状態遷移 |
| 08 | [docs/08-roadmap.md](./docs/08-roadmap.md) | 実装順序・マイルストーン |
