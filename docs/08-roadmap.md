# 08. 実装順序・マイルストーン

「動く最小」から始め、各フェーズ末で必ず**触れる状態**にする。中核（AIファシリテーション）を早期に検証する順序にしている。

---

## フェーズ0：基盤 (1週目)
**ゴール**：ログインして空の分析画面が開く。

1. monorepo 初期化（pnpm + turborepo）、`apps/web`（Next.js 15）、`packages/shared`。
2. Tailwind v4 + shadcn/ui 導入、レイアウトシェル（サイドバー・TopBar）。
3. PostgreSQL(docker-compose) + Prisma スキーマ（04）migrate、seed（テンプレ6件）。
4. Auth.js（Magic Link + Google）、`(app)` 認証ガード。
5. ドメイン型（07）を `packages/shared` に配置、Zodスキーマ（05）。

✅ 完了判定：ログイン→ダッシュボード→空の分析ワークベンチが表示。

---

## フェーズ1：なぜツリーMVP (2週目)
**ゴール**：AIなしで、なぜツリーを作って保存できる。

1. `WhyTreeCanvas`（React Flow）＋ `WhyNodeCard`（証拠区分バッジ/＋なぜ）。
2. Zustand `analysisStore` + Immer、ノードCRUD。
3. dagre 自動整列、ルート=問題。
4. Framing 入力（背景/5W1H現象/問題フォーム）。
5. オートセーブ（Revision追記）＋ Undo/Redo（historyStore）。

✅ 完了判定：問題→なぜ→なぜ…をツリーで作り、リロードしても残る。Undo/Redoが効く。

---

## フェーズ2：★AIファシリテーター (3–4週目) — 最重要
**ゴール**：AIが問い返し、フラグを指摘し、ツリー反映まで導く。

1. `lib/ai/provider.ts`（OpenAI抽象化）、`buildContextDigest`。
2. `lib/ai/guards.ts`（ルールベースのフラグ検出）。
3. `POST /api/ai/facilitate`（SSE）＋ システムプロンプト（06）。
4. `AiChatPanel`：ストリーミング表示、focusedNode連動、QuickPromptチップ。
5. `AiActionChips` → `applyAiAction` でツリー反映。
6. WhyNodeCard にフラグ警告表示（blame/mindset/leap…）。

✅ 完了判定：推測ノードにAIが証拠を求め、人責を仕組みに転換させ、真因到達を促し、
チップからノードが追加/確定できる。**ここでプロダクトの核が検証できる。**

---

## フェーズ3：ロジックチェック & AIレビュー (5週目)
1. `lib/ai/logic-checker.ts`（ルール採点＋AI補正）、`POST /api/ai/logic-check`。
2. `LogicScorePanel`（4ゲージ＋改善ヒント）、`LogicScore`履歴保存。
3. `lib/ai/reviewer.ts`、`POST /api/ai/review`、`AiReviewDrawer`（弱点一覧→ノードジャンプ）。
4. 対策(`Countermeasure`)入力UI（真因紐づけ/期待効果/検証方法）。

✅ 完了判定：スコアが出て弱点が一覧化され、対策が真因に紐づく。

---

## フェーズ4：ストーリー生成 & エクスポート (6週目)
1. `POST /api/ai/story`（SSE）、`StoryPanel`（8節/NARRATIVE・BULLET/節ロック）。
2. エクスポート：md → docx → pptx → xlsx → pdf の順で実装（`lib/export/*`）。
3. `ExportDialog`（形式/内容/レイアウト）。

✅ 完了判定：ワンクリックでPowerPoint貼付可能な文章＋各形式出力。

---

## フェーズ5：仕上げ (7週目)
1. テンプレート別ファシリテーション調整（`Template.config` 反映）。
2. 履歴タイムラインドロワー（リビジョン復元）。
3. 共有/権限（read-onlyリンク）、プロジェクト管理。
4. レスポンシブ（タブレット/モバイルのタブUI）、アクセシビリティ、ダークモード。
5. テスト（Vitest：採点/フラグ検出/ツリー不変条件、Playwright：主要フロー）。

✅ 完了判定：他者に共有でき、モバイルでも閲覧・軽編集できる。

---

## 優先度マトリクス（MoSCoW）

| Must | Should | Could | Won't(初期) |
|------|--------|-------|-------------|
| なぜツリー編集 / AIファシリテート / 事実推測分離 / フラグ検出 / ロジックスコア / 保存・Undo | AIレビュー / ストーリー生成 / エクスポート(pptx,docx,md) / テンプレート | 履歴復元UI / 共有リンク / PII マスキング / xlsx・pdf | リアルタイム共同編集 / オンプレLLM / 多言語 |

---

## 技術的リスクと対策

| リスク | 対策 |
|--------|------|
| AIが"代筆"してしまい価値が薄れる | プロンプトで断定禁止＋structuredで「問い返しか否か」を検査。候補提示は明示intent時のみ |
| ロジックスコアが毎回ブレる | ルール基盤を主、AI補正は±10に制限。入力ハッシュキャッシュ |
| フラグ誤検出でうるさい | ルールは"疑い"止まり。最終はAI文脈判定＋ユーザー承認。dismiss可能に |
| AIコスト増大 | contextDigestで圧縮、無変更キャッシュ、モデルをタスク別に分離 |
| ツリー肥大でUIが重い | 可視要素のみ描画、折りたたみ、位置の遅延保存 |
| 長時間AI処理でタイムアウト | Node runtime + SSE、失敗時はAI縮退（ローカル編集継続） |

---

## 最初の1コミットで作るもの（Suggested first PR）
- monorepo + Next.js + Tailwind の起動
- Prisma スキーマ & migrate & seed
- `packages/shared` の型/Zod
- 空の分析ワークベンチ（4ペインの箱）とルーティング

これで「フェーズ0完了」を可視化し、以降フェーズ1→2と積む。
