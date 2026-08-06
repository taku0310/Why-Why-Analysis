# 05. API設計

## 1. 方針

- **CRUD/取得系**は Server Actions もしくは Route Handler（REST）。
- **AIストリーミング系**は SSE を返す Route Handler（`text/event-stream`）。
- 入出力は **Zod スキーマ**（`packages/shared/schemas`）で検証。型はそこから `z.infer`。
- 認証は Auth.js セッション必須（`api/ai/*`, `api/analyses/*`）。
- エラーは `{ error: { code, message, details? } }` 形式で統一。

---

## 2. エンドポイント一覧

### 分析リソース（REST）

| Method | Path | 説明 |
|--------|------|------|
| GET | `/api/analyses/:id` | 分析全体（framing/tree/score/story/cm）取得 |
| PATCH | `/api/analyses/:id` | メタ/framing更新（楽観ロック `version`） |
| POST | `/api/analyses` | 新規作成（templateKey指定） |
| DELETE | `/api/analyses/:id` | 削除 |
| POST | `/api/analyses/:id/nodes` | ノード追加 |
| PATCH | `/api/analyses/:id/nodes/:nodeId` | ノード更新（本文/証拠区分/フラグ/真因） |
| DELETE | `/api/analyses/:id/nodes/:nodeId` | ノード削除（子孫も） |
| POST | `/api/analyses/:id/countermeasures` | 対策追加/更新 |
| POST | `/api/analyses/:id/revisions` | Change(patches) 追記＝オートセーブ |
| GET | `/api/analyses/:id/revisions` | 履歴一覧 |
| POST | `/api/analyses/:id/revisions/:seq/restore` | 復元 |

### AI（SSE / JSON）

| Method | Path | 種別 | 説明 |
|--------|------|------|------|
| POST | `/api/ai/facilitate` | SSE | ファシリテーター問い返し（中核） |
| POST | `/api/ai/chat` | SSE | 右パネル自由チャット |
| POST | `/api/ai/logic-check` | JSON(structured) | 4指標採点＋根拠 |
| POST | `/api/ai/review` | JSON(structured) | 弱点一覧生成 |
| POST | `/api/ai/story` | SSE | ストーリー8節生成 |
| POST | `/api/ai/suggest-causes` | JSON | （明示要求時のみ）原因候補提示 |

### エクスポート

| Method | Path | 説明 |
|--------|------|------|
| POST | `/api/export/:id` | `{format, include, layout}` → ファイル(Blob)返却 |

### テンプレート / プロジェクト

| Method | Path | 説明 |
|--------|------|------|
| GET | `/api/templates` | テンプレート一覧 |
| GET | `/api/projects` `/api/projects/:id` | プロジェクト |

---

## 3. 代表的な型（Zod）

```ts
// packages/shared/schemas/ai.ts
export const FacilitateRequest = z.object({
  analysisId: z.string(),
  focusedNodeId: z.string().nullable(),
  message: z.string().optional(),        // ユーザー発話（無ければ「このノードを問い返して」）
  intent: z.enum(['deepen','other-causes','defend','validate-root','free']).default('free'),
});

// SSE 完了時に付与されるメタ（data: {type:'meta', ...}）
export const FacilitateMeta = z.object({
  detectedFlags: z.array(z.enum(['blame','mindset','leap','not-mece','weak-evidence','countermeasure-as-cause'])),
  suggestedActions: z.array(z.object({
    kind: z.enum(['add-child','add-evidence','mark-root-cause','split-cause','rephrase']),
    label: z.string(),
    payload: z.record(z.any()),          // 例: {parentId, text, evidenceType}
  })),
  reachedRootCause: z.boolean(),         // 真因到達の見立て
});

// packages/shared/schemas/logic.ts
export const LogicCheckResponse = z.object({
  logic: z.number().min(0).max(100),
  objectivity: z.number().min(0).max(100),
  reproducibility: z.number().min(0).max(100),
  evidence: z.number().min(0).max(100),
  overall: z.number().min(0).max(100),
  breakdown: z.array(z.object({
    metric: z.enum(['logic','objectivity','reproducibility','evidence']),
    deductions: z.array(z.object({ nodeId: z.string().nullable(), reason: z.string(), points: z.number() })),
    hint: z.string(),
  })),
});

// packages/shared/schemas/review.ts
export const ReviewResponse = z.object({
  items: z.array(z.object({
    category: z.enum(['weak-evidence','abstract-cause','unlinked-countermeasure','no-verification','blame','mindset','leap','not-mece','other']),
    severity: z.enum(['low','medium','high']),
    message: z.string(),
    nodeId: z.string().nullable(),
  })),
});
```

---

## 4. SSE プロトコル

`/api/ai/facilitate` は下記のイベント列を送る：

```
event: token   data: {"delta":"それは"}
event: token   data: {"delta":"事実ですか"}
...
event: meta    data: {"detectedFlags":["weak-evidence"],"suggestedActions":[...],"reachedRootCause":false}
event: done    data: {"messageId":"cuid..."}
```

- クライアントは token を逐次描画、meta で ActionChips を生成、done で確定保存。
- サーバ実装：OpenAI stream をパイプしつつ、末尾で structured メタを別呼び出し（または function calling）で取得。
  トークン節約のため **2段**：本文はstream、metaは軽量モデルで最終スナップショットから抽出。

---

## 5. Route Handler 実装スケルチ（facilitate）

```ts
// app/api/ai/facilitate/route.ts
import { auth } from '@/lib/auth';
import { FacilitateRequest } from '@shared/schemas/ai';
import { loadAnalysisSnapshot } from '@/server/services/analysis.service';
import { buildContextDigest } from '@/lib/ai/context';
import { streamFacilitation } from '@/lib/ai/facilitator';

export const runtime = 'nodejs';

export async function POST(req: Request) {
  const session = await auth();
  if (!session) return new Response('unauthorized', { status: 401 });

  const body = FacilitateRequest.parse(await req.json());
  const snapshot = await loadAnalysisSnapshot(body.analysisId, session);   // orgスコープ検証込
  const digest = buildContextDigest(snapshot, body.focusedNodeId);

  const stream = await streamFacilitation({ digest, intent: body.intent, message: body.message });
  return new Response(stream, {
    headers: { 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive' },
  });
}
```

---

## 6. 冪等性・レート制御・コスト

- AI エンドポイントは user 単位のレートリミット（例: 60 req/min）＋月間トークン上限。
- `logic-check`/`review` は入力ハッシュでキャッシュ（ツリー無変更なら再計算しない）。
- `facilitate` は focusedNode の祖先パスハッシュで軽いキャッシュ。
- タイムアウト/AI障害時は 503 + クライアントは編集継続（AI縮退）。

---

## 7. エクスポート API

```ts
// app/api/export/:id/route.ts
POST body: { format: 'docx'|'xlsx'|'pptx'|'md'|'pdf', include: {...}, layout: 'standard'|'onepager'|'report' }
→ 200, Content-Disposition: attachment; filename="analysis-<title>.<ext>"
```
生成器は `lib/export/*`（docx=docx, xlsx=exceljs, pptx=pptxgenjs, md=自前, pdf=Playwright print or react-pdf）。
