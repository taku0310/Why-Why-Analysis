# 03. コンポーネント設計・状態管理

## 1. コンポーネント階層（分析ワークベンチ）

```
<AnalysisWorkbench analysisId>            // features/analysis/components
├── <WorkbenchProvider>                   // Zustand store + query hydration
├── <TopBar>
│   ├── <AnalysisTitle editable/>
│   ├── <StateBadge state/>
│   ├── <UndoRedoButtons/>
│   ├── <AutosaveIndicator/>
│   ├── <ExportButton/> → <ExportDialog/>
│   └── <ShareButton/>
├── <ResizablePanels>                     // react-resizable-panels
│   ├── <LeftPane>
│   │   ├── <BackgroundEditor/>
│   │   ├── <PhenomenonForm/>             // 5W1H 構造化
│   │   ├── <ProblemForm/>                // あるべき姿/現状/ギャップ
│   │   └── <LogicScorePanel/>            // features/logic-check
│   │       └── <ScoreGauge x4/>
│   ├── <CenterPane>
│   │   └── <WhyTreeCanvas/>              // features/why-tree
│   │       ├── <ReactFlow>
│   │       │   ├── nodeTypes: <WhyNodeCard/>, <RootProblemNode/>, <RootCauseNode/>
│   │       │   └── edgeTypes: <WhyEdge/>
│   │       ├── <TreeToolbar/>            // 追加/整列/MECE/真因マーク
│   │       └── <MiniMap/> <Controls/>
│   ├── <RightPane>
│   │   └── <AiChatPanel/>                // features/ai-chat
│   │       ├── <ChatMessageList/>
│   │       │   └── <ChatMessage/> + <AiActionChips/>
│   │       ├── <QuickPromptChips/>
│   │       └── <ChatComposer/>
│   └── <BottomPane>
│       └── <StoryPanel/>                 // features/story
│           ├── <StorySectionTabs/>       // 8節
│           └── <StorySectionEditor lockable/>
├── <AiReviewDrawer/>                     // features/ai-review 弱点一覧
└── <HistoryTimelineDrawer/>              // revision 復元
```

---

## 2. 主要コンポーネント責務

| コンポーネント | 責務 | 主要props / 依存 |
|----------------|------|------------------|
| `AnalysisWorkbench` | 画面統括・ストア初期化 | `analysisId` |
| `WhyTreeCanvas` | ツリー描画・編集・レイアウト | store: nodes/edges, onNodeSelect |
| `WhyNodeCard` | 1ノード表示（本文/証拠区分/フラグ/＋なぜ） | `node`, `selected`, callbacks |
| `AiChatPanel` | ファシリテーション対話・SSE受信 | `analysisId`, `focusedNodeId` |
| `AiActionChips` | AI提案をツリーへ反映 | `actions[]`（採用/証拠追記/他原因/真因確定） |
| `LogicScorePanel` | 4指標表示・改善ヒント | `score`, `onRecalc` |
| `AiReviewDrawer` | 弱点一覧・該当ノードへジャンプ | `reviews[]` |
| `StoryPanel` | 8節生成/編集/ロック | `story`, `onRegenerate` |
| `PhenomenonForm` | 5W1H入力・具体化不足指摘 | RHF + Zod |
| `ExportDialog` | 形式/内容選択・生成トリガ | `analysisId` |

### WhyNodeCard の状態表現

```
┌───────────────────────────────────┐
│ ● なぜ②                    ⚠ 飛躍  │  ← ヘッダ: 種別 + logicFlagアイコン
│ ─────────────────────────────────  │
│ 設定ファイルの検証が               │  ← 本文(クリックで inline 編集)
│ 行われていなかった                 │
│                                    │
│ [推測] 証拠なし                    │  ← evidenceType バッジ + 証拠有無
│ ─────────────────────────────────  │
│ [＋なぜ]  [証拠]  [真因にする]      │  ← アクション
└───────────────────────────────────┘
枠色: fact=緑 / inference=灰 / hypothesis=青。警告(blame/mindset)=赤枠。
```

---

## 3. 状態管理設計（Zustand + Immer）

サーバ状態(TanStack Query的な取得)とクライアント編集状態を分離。ここでは編集の中核を Zustand で持つ。

### ストア構成

```ts
// features/analysis/store/analysisStore.ts
interface AnalysisState {
  analysis: AnalysisMeta;              // タイトル/状態/テンプレ
  framing: { background: string; phenomenon: Phenomenon; problem: Problem };
  tree: { nodes: WhyNode[]; edges: WhyEdge[]; rootId: string };
  score: LogicScore | null;
  reviews: AiReview[];
  story: Story;                        // 8節
  countermeasures: Countermeasure[];
  ui: { focusedNodeId: string | null; dirty: boolean; };

  // actions (すべて Immer producer)
  addNode(parentId: string, draft: WhyNodeDraft): string;
  updateNode(id: string, patch: Partial<WhyNode>): void;
  setEvidenceType(id: string, t: EvidenceType): void;
  markRootCause(id: string, on: boolean): void;
  deleteNode(id: string): void;
  applyAiAction(action: AiAction): void;   // チップからの反映
  setScore(s: LogicScore): void;
  setStorySection(key: StoryKey, text: string, locked?: boolean): void;
}
```

### Undo/Redo（コマンドパターン + パッチ履歴）

- 編集アクションは **Immer patches**（`produceWithPatches`）で `{patches, inversePatches}` を生成。
- `historyStore` に `past: Patch[][]`, `future: Patch[][]` を積む。
- `undo()` は inversePatches を適用、`redo()` は patches を再適用。
- **永続化と兼用**：確定した patch セットを一定間隔でまとめて `Revision`（DB）に flush（04参照）。
  これにより「Undo/Redo」「オートセーブ」「監査履歴」を単一機構で実現。

```ts
// features/analysis/store/historyStore.ts
interface HistoryState {
  past: Change[]; future: Change[];
  record(change: Change): void;   // 各 mutating action から呼ぶ
  undo(): void; redo(): void;
  canUndo: boolean; canRedo: boolean;
}
type Change = { label: string; patches: Patch[]; inverse: Patch[]; ts: number };
```

> **ポリシー**：AIの自動反映(applyAiAction)も1コマンドとして履歴に積む。「AI提案 → やっぱり戻す」を安全にする。

---

## 4. オートセーブ設計

```
編集action → store更新(即時UI) → historyStore.record
                                → useAutosave: debounce 800ms
                                → Server Action saveRevision(analysisId, changes)
                                → 楽観ロック(version)で競合検出
```

- ネットワーク断時はローカルにキュー（IndexedDB）→復帰時に再送。
- 競合時は「サーバ版で上書き/自分の版を維持」をトースト提示。

---

## 5. AIチャットのデータフロー

```
ユーザ送信 or ノード選択
   ↓ AiChatPanel が POST /api/ai/facilitate (SSE)
   ↓ body: { analysisId, focusedNodeId, message, context摘要 }
サーバ: buildFacilitatorPrompt(analysisSnapshot) → OpenAI stream
   ↓ SSE: token... 最後に JSON メタ(actions[], detectedFlags[])
クライアント: 逐次描画 + 完了時に AiActionChips 生成
ユーザがチップ押下 → applyAiAction → tree更新 → historyStore
```

- **コンテキスト摘要**：全ツリーを毎回送ると高コスト。`buildContextDigest()` で
  「対象ノードの祖先パス＋兄弟＋直近チャット3件＋framing要約」に圧縮して送る（06参照）。

---

## 6. React Flow 実装ポイント

- `nodeTypes` / `edgeTypes` をカスタム。ノードは自前カードで証拠区分/フラグを表現。
- レイアウトは **dagre** で `rankdir=TB` 自動整列。手動微調整も許容（位置を保存）。
- 大規模ツリー対策：`onlyRenderVisibleElements`、ノード折りたたみ（子を集約）。
- 編集の真実源は Zustand。React Flow へは selector で `nodes/edges` を派生し、`onNodesChange` は位置のみストアに反映（本文編集はカード内から store action）。

---

## 7. フォーム＆バリデーション

- React Hook Form + Zod resolver。Zod スキーマは `packages/shared` から import（API と共有）。
- 5W1H / 問題定義は必須項目の充足度を可視化（プログレス）。未充足はAI指摘のトリガに。
