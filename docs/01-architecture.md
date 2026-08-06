# 01. 全体アーキテクチャ・技術スタック・フォルダ構成

## 1. 技術スタック

| レイヤ | 採用技術 | 補足 |
|--------|---------|------|
| フロント | **Next.js 15 (App Router) + React 19** | RSC + Server Actions を活用 |
| 言語 | **TypeScript 5.x** (strict) | 全レイヤ共通 |
| スタイル | **Tailwind CSS v4** + shadcn/ui | デザインシステムの土台 |
| ツリー可視化 | **React Flow (@xyflow/react v12)** | なぜツリーの描画・編集 |
| 状態管理 | **Zustand** + Immer | クライアント編集状態・Undo/Redo |
| フォーム | **React Hook Form + Zod** | 入力バリデーション |
| サーバ | **Next.js Route Handlers / Server Actions**（Node.js runtime） | 別建てExpressは不要。必要になれば分離 |
| AI | **OpenAI API**（Responses API / Chat Completions, streaming） | プロバイダ抽象化層で差し替え可能に |
| DB | **PostgreSQL 16** | |
| ORM | **Prisma 5** | マイグレーション・型生成 |
| 認証 | **Auth.js (NextAuth v5)** | Email(Magic Link) + OAuth(Google) |
| エクスポート | docx / exceljs / pptxgenjs / md / (PDF は Playwright or react-pdf) | サーバ側生成 |
| バリデーション | **Zod** | API入出力の単一情報源(SSOT) |
| テスト | Vitest(unit) / Playwright(E2E) | |
| Lint/Format | ESLint + Prettier | |
| デプロイ | Vercel（フロント/API） + Neon or Supabase（Postgres） | AI長時間処理はEdgeでなくNode runtime |

> **判断メモ**：仕様には「バックエンド: Node.js」とあるが、Next.js の Route Handlers 自体が Node.js サーバである。初期は **Next.js モノリス**で構築し、AIワーカーやエクスポートのCPU負荷が問題化した時点で `apps/worker` を分離するのが最短かつ低リスク。よって monorepo 構成（turborepo）で将来分割に備える。

---

## 2. システム構成図

```
┌──────────────────────────────────────────────────────────────┐
│                        Browser (React 19)                    │
│  左:入力フォーム   中央:なぜツリー(React Flow)   右:AIチャット │
│  下:ストーリー                    Zustand store (+Undo/Redo)  │
└───────────────┬───────────────────────────┬──────────────────┘
                │ Server Actions / fetch      │ SSE (stream)
                ▼                             ▼
┌──────────────────────────────────────────────────────────────┐
│                 Next.js (App Router, Node runtime)           │
│  ┌────────────┐  ┌────────────┐  ┌────────────────────────┐  │
│  │ Route       │  │ Server      │  │  AI Facilitator Layer  │  │
│  │ Handlers    │  │ Actions     │  │  (prompt builder /     │  │
│  │ /api/*      │  │             │  │   logic checker /      │  │
│  └─────┬──────┘  └─────┬──────┘  │   score / review)      │  │
│        │               │          └───────────┬────────────┘  │
│        ▼               ▼                      ▼                │
│  ┌─────────────────────────┐        ┌──────────────────────┐  │
│  │  Domain / Service layer  │        │  AI Provider (OpenAI) │  │
│  │  (analysis, tree, export)│        │  provider abstraction │  │
│  └─────────────┬───────────┘        └──────────────────────┘  │
│                ▼                                                │
│           Prisma Client                                        │
└────────────────┬─────────────────────────────────────────────┘
                 ▼
          ┌──────────────┐
          │ PostgreSQL 16 │
          └──────────────┘
```

---

## 3. アーキテクチャ方針

- **Layered + Feature-based**。UI層 → hooks → services(ドメインロジック) → repository(Prisma) の一方向依存。
- **AIロジックは `lib/ai/` に隔離**。UIやAPIから直接OpenAI SDKを呼ばない。差し替え・テスト・プロンプト管理を一元化。
- **Zod スキーマを SSOT**にし、API入出力・フォーム・DB整合を1つの型定義から派生させる。
- **楽観的UI + サーバ確定**。ツリー編集は即座にローカル反映→デバウンスで永続化。
- **AI応答はストリーミング(SSE)**。ファシリテーションの体感速度を確保。

---

## 4. フォルダ構成（monorepo / turborepo）

```
why-why-analysis/
├── apps/
│   └── web/                        # Next.js アプリ本体
│       ├── src/
│       │   ├── app/                # App Router
│       │   │   ├── (marketing)/           # LP・料金など公開ページ
│       │   │   ├── (auth)/                 # ログイン/サインアップ
│       │   │   │   └── login/page.tsx
│       │   │   ├── (app)/                  # 認証必須エリア
│       │   │   │   ├── layout.tsx          # サイドバー付きシェル
│       │   │   │   ├── dashboard/page.tsx  # プロジェクト一覧
│       │   │   │   ├── projects/[projectId]/
│       │   │   │   │   └── page.tsx
│       │   │   │   └── analyses/[analysisId]/
│       │   │   │       └── page.tsx        # ★分析ワークベンチ(4ペイン)
│       │   │   ├── api/                    # Route Handlers
│       │   │   │   ├── ai/
│       │   │   │   │   ├── facilitate/route.ts   # SSE: 問い返し
│       │   │   │   │   ├── logic-check/route.ts   # ロジック採点
│       │   │   │   │   ├── review/route.ts        # AIレビュー
│       │   │   │   │   ├── story/route.ts         # ストーリー生成(SSE)
│       │   │   │   │   └── chat/route.ts          # 右パネルチャット(SSE)
│       │   │   │   ├── analyses/[id]/route.ts
│       │   │   │   ├── analyses/[id]/nodes/route.ts
│       │   │   │   └── export/[id]/route.ts        # docx/xlsx/pptx/md/pdf
│       │   │   ├── layout.tsx
│       │   │   └── globals.css
│       │   │
│       │   ├── features/            # 機能単位（画面横断の凝集）
│       │   │   ├── analysis/        # 分析ワークベンチ
│       │   │   │   ├── components/   # AnalysisWorkbench, panes...
│       │   │   │   ├── hooks/        # useAnalysis, useAutosave
│       │   │   │   ├── store/        # zustand(analysisStore, historyStore)
│       │   │   │   └── types.ts
│       │   │   ├── why-tree/         # なぜツリー(React Flow)
│       │   │   │   ├── components/   # WhyTreeCanvas, WhyNodeCard, edges
│       │   │   │   ├── layout/       # 自動レイアウト(dagre)
│       │   │   │   └── hooks/
│       │   │   ├── ai-chat/          # 右パネルチャット
│       │   │   ├── logic-check/      # スコアパネル
│       │   │   ├── ai-review/        # 弱点一覧
│       │   │   ├── story/            # 下部ストーリー
│       │   │   ├── templates/        # テンプレート選択
│       │   │   └── export/           # エクスポートダイアログ
│       │   │
│       │   ├── components/          # 汎用UI(shadcn/ui ラッパ)
│       │   │   └── ui/
│       │   ├── lib/
│       │   │   ├── ai/              # ★AIファシリテーター中核
│       │   │   │   ├── provider.ts          # OpenAI 抽象化
│       │   │   │   ├── prompts/             # システム/タスク別プロンプト
│       │   │   │   │   ├── facilitator.ts
│       │   │   │   │   ├── logic-check.ts
│       │   │   │   │   ├── review.ts
│       │   │   │   │   └── story.ts
│       │   │   │   ├── facilitator.ts       # 問い返し生成
│       │   │   │   ├── logic-checker.ts     # 採点ロジック
│       │   │   │   ├── reviewer.ts
│       │   │   │   ├── schemas.ts           # AI structured-output Zod
│       │   │   │   └── guards.ts            # blame/mindset検出ヒューリスティック
│       │   │   ├── export/         # docx/xlsx/pptx/pdf/md ジェネレータ
│       │   │   ├── db.ts           # Prisma client singleton
│       │   │   ├── auth.ts         # Auth.js 設定
│       │   │   └── validation/     # 共有Zodスキーマ
│       │   ├── server/
│       │   │   ├── services/       # ドメインサービス
│       │   │   │   ├── analysis.service.ts
│       │   │   │   ├── tree.service.ts
│       │   │   │   ├── revision.service.ts   # 履歴/Undo
│       │   │   │   └── export.service.ts
│       │   │   └── repositories/   # Prisma アクセス
│       │   └── styles/
│       ├── prisma/
│       │   ├── schema.prisma
│       │   ├── migrations/
│       │   └── seed.ts             # テンプレート初期データ
│       ├── public/
│       ├── tests/                  # Playwright E2E
│       ├── package.json
│       └── next.config.ts
│
├── packages/
│   ├── shared/                     # 型・Zodスキーマ・定数（front/back共有）
│   │   └── src/{types,schemas,constants}.ts
│   ├── ui/                         # （任意）共通デザインシステム
│   └── config/                     # eslint/tsconfig/tailwind プリセット
│
├── turbo.json
├── package.json                    # workspace root
├── pnpm-workspace.yaml
├── docker-compose.yml              # ローカル Postgres
├── .env.example
└── docs/                           # 本設計ドキュメント
```

> 初期MVPでは `apps/web` 単体でも成立する。`packages/shared` だけは最初から切り出して、
> ドメイン型を front/back/AI で共有するのが後の負債を防ぐ。

---

## 5. 環境変数 (.env.example)

```env
# App
NEXTAUTH_URL=http://localhost:3000
AUTH_SECRET=change-me

# DB
DATABASE_URL=postgresql://app:app@localhost:5432/whywhy?schema=public

# OAuth (任意)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Mail (Magic Link)
EMAIL_SERVER=smtp://user:pass@smtp:587
EMAIL_FROM=noreply@example.com

# AI
OPENAI_API_KEY=sk-...
OPENAI_MODEL_FACILITATE=gpt-4.1        # 問い返し(速度重視)
OPENAI_MODEL_REASON=gpt-4.1            # ロジック採点/レビュー(精度重視)
AI_MAX_OUTPUT_TOKENS=2000
AI_TEMPERATURE_FACILITATE=0.4
```

---

## 6. 非機能要件（抜粋）

| 項目 | 方針 |
|------|------|
| パフォーマンス | AI初回トークンまで <1.5s（ストリーミング）。ツリー操作は60fps。 |
| セキュリティ | 分析データは organization/user スコープでRLS相当のアクセス制御。AIへ送るPIIはマスキングオプション。 |
| 監査 | すべての確定編集を `Revision` に記録（Undo/Redoと監査を兼ねる）。 |
| コスト | AI呼び出しは per-node キャッシュ＋差分プロンプトでトークン節約。 |
| 可用性 | AI障害時はローカル編集継続可（AI機能のみ縮退）。 |
| i18n | 日本語ファースト。文言は `messages/ja.json` で管理し将来英語追加。 |
