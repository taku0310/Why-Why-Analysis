# 04. DB設計（PostgreSQL + Prisma）

## 1. ER 概観

```
User ─┬─< Membership >─ Organization ─< Project ─< Analysis
      │                                              │
      └──────────< ChatMessage >────────────────────┤
                                                     ├─< WhyNode (self-ref tree)
                                                     ├─< Countermeasure
                                                     ├─ LogicScore (1:1 latest) / < LogicScoreHistory
                                                     ├─< AiReview
                                                     ├─ Story (1:1) / StorySection
                                                     └─< Revision (Undo/監査)
Template ──(参照)── Analysis
```

- 組織（Organization）配下に Project、Project 配下に Analysis。個人利用でも既定の personal org を1つ持つ。
- なぜツリーは `WhyNode` の自己参照（`parentId`）で表現。ルートは problem に対応する仮想ノード（`kind=PROBLEM`）。

---

## 2. Prisma スキーマ（`prisma/schema.prisma`）

```prisma
generator client {
  provider = "prisma-client-js"
}
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ---------- 認証・組織 ----------
model User {
  id            String       @id @default(cuid())
  email         String       @unique
  name          String?
  image         String?
  createdAt     DateTime     @default(now())
  memberships   Membership[]
  chatMessages  ChatMessage[]
  // Auth.js relations
  accounts      Account[]
  sessions      Session[]
}

model Organization {
  id          String       @id @default(cuid())
  name        String
  createdAt   DateTime     @default(now())
  memberships Membership[]
  projects    Project[]
}

model Membership {
  id     String @id @default(cuid())
  role   Role   @default(MEMBER)
  userId String
  orgId  String
  user   User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  org    Organization @relation(fields: [orgId], references: [id], onDelete: Cascade)
  @@unique([userId, orgId])
}
enum Role { OWNER ADMIN MEMBER VIEWER }

// ---------- プロジェクト / 分析 ----------
model Project {
  id        String     @id @default(cuid())
  orgId     String
  name      String
  createdAt DateTime   @default(now())
  org       Organization @relation(fields: [orgId], references: [id], onDelete: Cascade)
  analyses  Analysis[]
  @@index([orgId])
}

model Analysis {
  id          String         @id @default(cuid())
  projectId   String
  title       String
  state       AnalysisState  @default(DRAFT)
  templateKey String?        // 参照テンプレート
  // Framing（軽量なので JSON でも可。ここは正規化＋要約JSON併用）
  background  String         @default("")
  phenomenon  Json?          // { when, where, who, what, how, howMuch } 5W1H
  problem     Json?          // { idealState, currentState, gap }
  version     Int            @default(0)   // 楽観ロック
  createdAt   DateTime       @default(now())
  updatedAt   DateTime       @updatedAt

  project        Project          @relation(fields: [projectId], references: [id], onDelete: Cascade)
  nodes          WhyNode[]
  countermeasures Countermeasure[]
  scoreHistory   LogicScore[]
  reviews        AiReview[]
  story          Story?
  chatMessages   ChatMessage[]
  revisions      Revision[]
  @@index([projectId])
}
enum AnalysisState { DRAFT FRAMING ANALYZING VALIDATING SOLVING REVIEWING DONE }

// ---------- なぜツリー ----------
model WhyNode {
  id           String       @id @default(cuid())
  analysisId   String
  parentId     String?      // null = ルート(問題)
  kind         NodeKind     @default(WHY)
  text         String
  evidenceType EvidenceType @default(INFERENCE)
  evidence     String?      // 証拠の記述(ログ/記録/測定値)
  isRootCause  Boolean      @default(false)
  logicFlags   String[]     @default([]) // blame|mindset|leap|not-mece|weak-evidence|countermeasure-as-cause
  position     Json?        // { x, y } 手動レイアウト保持
  order        Int          @default(0)  // 兄弟内の並び
  createdAt    DateTime     @default(now())

  analysis Analysis  @relation(fields: [analysisId], references: [id], onDelete: Cascade)
  parent   WhyNode?  @relation("NodeChildren", fields: [parentId], references: [id], onDelete: Cascade)
  children WhyNode[] @relation("NodeChildren")
  causeOf  Countermeasure[] @relation("RootCauseCountermeasure")
  @@index([analysisId])
  @@index([parentId])
}
enum NodeKind { PROBLEM WHY ROOT_CAUSE }
enum EvidenceType { FACT INFERENCE HEARSAY HYPOTHESIS }

// ---------- 対策 ----------
model Countermeasure {
  id             String   @id @default(cuid())
  analysisId     String
  rootCauseId    String?  // 紐づく真因ノード。null は「未紐づけ」= AIレビュー指摘対象
  type           CmType   @default(PERMANENT)
  action         String
  owner          String?
  dueDate        DateTime?
  expectedEffect String?  // 期待効果(定量/定性)
  verification   String?  // 検証方法
  order          Int      @default(0)

  analysis  Analysis @relation(fields: [analysisId], references: [id], onDelete: Cascade)
  rootCause WhyNode? @relation("RootCauseCountermeasure", fields: [rootCauseId], references: [id], onDelete: SetNull)
  @@index([analysisId])
}
enum CmType { INTERIM PERMANENT }

// ---------- ロジックスコア（履歴保持） ----------
model LogicScore {
  id          String   @id @default(cuid())
  analysisId  String
  logic       Int      // 論理性
  objectivity Int      // 客観性
  reproducibility Int  // 再現性
  evidence    Int      // 証拠の強さ
  overall     Int      // 加重総合
  breakdown   Json     // 指標別の根拠・減点理由
  createdAt   DateTime @default(now())
  analysis    Analysis @relation(fields: [analysisId], references: [id], onDelete: Cascade)
  @@index([analysisId, createdAt])
}

// ---------- AIレビュー（弱点一覧） ----------
model AiReview {
  id         String       @id @default(cuid())
  analysisId String
  category   ReviewCategory
  severity   Severity     @default(MEDIUM)
  message    String       // 「対策が真因に紐づいていない」等
  nodeId     String?      // 該当ノードへジャンプ
  resolved   Boolean      @default(false)
  createdAt  DateTime     @default(now())
  analysis   Analysis @relation(fields: [analysisId], references: [id], onDelete: Cascade)
  @@index([analysisId])
}
enum ReviewCategory { WEAK_EVIDENCE ABSTRACT_CAUSE UNLINKED_COUNTERMEASURE NO_VERIFICATION BLAME MINDSET LEAP NOT_MECE OTHER }
enum Severity { LOW MEDIUM HIGH }

// ---------- ストーリー（8節） ----------
model Story {
  id         String   @id @default(cuid())
  analysisId String   @unique
  sections   Json     // { background, current, problem, cause, rootCause, solution, effect, verification }
  locks      Json     @default("{}") // 節ごとのロック状態
  mode       StoryMode @default(NARRATIVE)
  updatedAt  DateTime @updatedAt
  analysis   Analysis @relation(fields: [analysisId], references: [id], onDelete: Cascade)
}
enum StoryMode { NARRATIVE BULLET }  // 散文 / PowerPoint箇条書き

// ---------- AIチャット ----------
model ChatMessage {
  id         String   @id @default(cuid())
  analysisId String
  userId     String?
  role       ChatRole
  content    String
  nodeId     String?  // どのノード文脈での発話か
  meta       Json?    // detectedFlags, suggestedActions 等
  createdAt  DateTime @default(now())
  analysis   Analysis @relation(fields: [analysisId], references: [id], onDelete: Cascade)
  user       User?    @relation(fields: [userId], references: [id], onDelete: SetNull)
  @@index([analysisId, createdAt])
}
enum ChatRole { USER ASSISTANT SYSTEM }

// ---------- リビジョン（Undo/Redo + 監査） ----------
model Revision {
  id         String   @id @default(cuid())
  analysisId String
  seq        Int      // 分析内の連番
  label      String   // 「なぜ②を追加」等
  patches    Json     // 適用パッチ(Immer)
  inverse    Json     // 取り消しパッチ
  authorId   String?
  createdAt  DateTime @default(now())
  analysis   Analysis @relation(fields: [analysisId], references: [id], onDelete: Cascade)
  @@unique([analysisId, seq])
  @@index([analysisId])
}

// ---------- テンプレート ----------
model Template {
  id          String @id @default(cuid())
  key         String @unique   // manufacturing|software|quality|incident|human-error|business
  name        String
  description String
  config      Json   // 初期問い口調/重視フラグ/例示/章立て（06参照）
  builtin     Boolean @default(true)
}

// ---------- Auth.js 標準テーブル（Account/Session/VerificationToken）は省略表記 ----------
```

---

## 3. 履歴 / Undo-Redo / オートセーブ戦略

3つを **1つの機構**でまかなう：

1. クライアントの各編集 = Immer patch セット（`Change`）。
2. デバウンスで `POST /api/analyses/:id/revisions` に **確定Change** を送信。
3. サーバは `Revision` に追記し、`Analysis` の正規化フィールド/子テーブルへ反映（materialize）。
4. Undo/Redo はクライアント内で即応。過去リビジョンからの復元はサーバの `inverse` を遡って再構築。

> **正規化 vs スナップショット**：MVPでは「子テーブルを都度更新 + Revisionにパッチ」。
> 大量リビジョンで復元が重くなる場合、`Analysis` に定期スナップショット(JSON)を打ち、`Revision`は差分…という戦略へ拡張可能。

---

## 4. アクセス制御

- すべてのクエリは `orgId` スコープで絞る（サービス層で必須）。
- `Membership.role` により edit/view を制御。共有リンクは read-only トークン方式（将来）。
- AIへ送るペイロードは `piiMask` オプションで固有名詞をプレースホルダ化可能。

---

## 5. シード（テンプレート初期投入）

`prisma/seed.ts` で 6テンプレートを投入（config 内容は 06-ai-facilitator.md のテンプレート定義に対応）。
