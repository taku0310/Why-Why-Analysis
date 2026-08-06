# 07. ドメイン型定義・状態遷移

`packages/shared/src/types.ts`（front / back / AI で共有する単一情報源）。

## 1. 列挙・基本型

```ts
export type EvidenceType = 'FACT' | 'INFERENCE' | 'HEARSAY' | 'HYPOTHESIS';
export type NodeKind     = 'PROBLEM' | 'WHY' | 'ROOT_CAUSE';
export type LogicFlag =
  | 'blame' | 'mindset' | 'leap' | 'not-mece'
  | 'weak-evidence' | 'countermeasure-as-cause';
export type AnalysisState =
  | 'DRAFT' | 'FRAMING' | 'ANALYZING' | 'VALIDATING'
  | 'SOLVING' | 'REVIEWING' | 'DONE';
export type StoryKey =
  | 'background' | 'current' | 'problem' | 'cause'
  | 'rootCause' | 'solution' | 'effect' | 'verification';
export type TemplateKey =
  | 'manufacturing' | 'software' | 'quality'
  | 'incident' | 'human-error' | 'business';
```

## 2. 中核エンティティ

```ts
export interface Phenomenon {          // 5W1Hで現象を具体化
  when?: string; where?: string; who?: string;
  what?: string; how?: string; howMuch?: string;
}
export interface Problem {             // 問題=あるべき姿と現状のギャップ
  idealState: string; currentState: string; gap: string;
}

export interface WhyNode {
  id: string;
  parentId: string | null;            // null = ルート(問題)
  kind: NodeKind;
  text: string;
  evidenceType: EvidenceType;
  evidence?: string;                   // ログ/記録/測定値の記述
  isRootCause: boolean;
  logicFlags: LogicFlag[];
  position?: { x: number; y: number };
  order: number;
}

export interface Countermeasure {
  id: string;
  rootCauseId: string | null;          // 紐づく真因（null=未紐づけ→AIレビュー指摘）
  type: 'INTERIM' | 'PERMANENT';
  action: string;
  owner?: string;
  dueDate?: string;
  expectedEffect?: string;
  verification?: string;
  order: number;
}

export interface LogicScore {
  logic: number; objectivity: number;
  reproducibility: number; evidence: number; overall: number;
  breakdown: MetricBreakdown[];
}
export interface MetricBreakdown {
  metric: 'logic'|'objectivity'|'reproducibility'|'evidence';
  deductions: { nodeId: string|null; reason: string; points: number }[];
  hint: string;
}

export interface AiReview {
  id: string;
  category: 'weak-evidence'|'abstract-cause'|'unlinked-countermeasure'|'no-verification'|'blame'|'mindset'|'leap'|'not-mece'|'other';
  severity: 'low'|'medium'|'high';
  message: string;
  nodeId: string | null;
  resolved: boolean;
}

export interface Story {
  sections: Record<StoryKey, string>;
  locks: Partial<Record<StoryKey, boolean>>;
  mode: 'NARRATIVE' | 'BULLET';
}

export interface AnalysisSnapshot {    // AI/エクスポートに渡す集約ビュー
  id: string; title: string; state: AnalysisState; templateKey: TemplateKey | null;
  background: string; phenomenon: Phenomenon | null; problem: Problem | null;
  nodes: WhyNode[];
  countermeasures: Countermeasure[];
  score: LogicScore | null;
  reviews: AiReview[];
  story: Story | null;
}
```

## 3. AI 連携型

```ts
export type AiActionKind = 'add-child'|'add-evidence'|'mark-root-cause'|'split-cause'|'rephrase';
export interface AiAction {
  kind: AiActionKind;
  label: string;                       // チップ表示文言
  payload: {
    parentId?: string; nodeId?: string;
    text?: string; evidenceType?: EvidenceType; evidence?: string;
  };
}
export interface FacilitateMeta {
  detectedFlags: LogicFlag[];
  suggestedActions: AiAction[];
  reachedRootCause: boolean;
}
```

## 4. 分析の状態遷移

```
        新規作成                 framing完了            深掘り開始
DRAFT ─────────▶ FRAMING ───────────────▶ ANALYZING
                (背景/現象/問題入力)     (なぜツリー構築)
                                                │ ロジックチェック実行
                                                ▼
                                          VALIDATING ──修正──▶ ANALYZING
                                                │ 真因確定
                                                ▼
                                            SOLVING (対策/期待効果/検証)
                                                │
                                                ▼
                                           REVIEWING (AIレビュー → 弱点解消)
                                                │ ストーリー確定
                                                ▼
                                              DONE
```

- 状態はガードではなく**進捗ガイド**。ユーザーは自由に行き来できるが、TopBarのバッジで
  「次にやるべきこと」を提示（例: DONEにするには unlinked-countermeasure=0, no-verification=0 が条件）。
- **完了条件(Definition of Done)**：
  - すべての葉に真因マークがある / 各真因に対策が紐づく /
    各対策に期待効果と検証方法がある / AIレビューの high 重大度が0件。

## 5. 不変条件（サービス層で保証）

- ルートノードは1つ、`kind=PROBLEM`、`parentId=null`。
- `isRootCause=true` のノードは葉、または「以降を打ち切った」ノード。
- 循環禁止（parent 連鎖に自分が現れない）。
- `Countermeasure.rootCauseId` は `isRootCause=true` のノードのみ参照可。
