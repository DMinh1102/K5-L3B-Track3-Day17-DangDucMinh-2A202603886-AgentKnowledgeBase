# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Đặng Đức Minh · **MSSV:** 2A202603886 · **Provider / model:** `LLM_PROVIDER=openai` (Gemini), `MODEL_STRONG=gemini-flash-lite-latest` (118 lượt đầu) / `gemini-3.1-flash-lite-preview` (32 lượt cuối), `MODEL_FAST=gemini-flash-lite-latest`

## 0. Đọc repo (mục 0.1)

1. **Tính công bằng & cộng token đa luồng (`kb/llm.py`)**: Mọi hệ thống đều gọi cùng `generate()` và `ANSWER_SYSTEM` (`kb/flat_rag.py`) qua `llm.chat()`, nên cùng model, cùng prompt sinh câu trả lời và cùng `max_tokens` — chỉ khác phần `context`. Trong `imap()`, mỗi thread dùng `threading.local()` (`reset_usage()`), và khi kết thúc trong `finally`, token/calls/latency được `_merge()` vào `Usage` của thread cha dưới `_lock`.
2. **Metadata trong `kb/crawl.py`**: Mỗi trang có `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, `slug`, `markdown`. `links`/`next` được dùng trong `agentic` (`tool_follow_links`) và lớp deterministic của `graph_build` (`LINKS_TO`, `NEXT`); `symbols` tạo cạnh `MENTIONS` và `MEMBER_OF` trong Part 5.
3. **Loại câu hỏi trong `data/questions.json` (25 câu)**: `single_hop` (13), `multi_hop` (4), `cross_component` (3), `aggregation` (2), `unanswerable` (2), `conflict` (1). Dự đoán ban đầu: `flat` dễ gặp khó ở `multi_hop`, `aggregation`, `cross_component` và `conflict` vì top-6 chunk khó gom đủ nhiều trang hoặc phát hiện mâu thuẫn rải rác.

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---|---|---|
| `timeline-js` | 24 | `basics` | 8 |
| `timeline-react` | 21 | `best-practices` | 7 |
| `examples` | 13 | `integrations` | 6 |
| `features` | 12 | `about` | 5 |
| `installing` | 10 | `graph-nexus` | 3 |
| `site` | 1 | **Tổng** | **110** |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41.246 chars) / `examples-teammessages` (105 chars) · Số cặp gần trùng (khác section, Jaccard ≥ 0,5): **16** · Top symbol: `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8).

**Nhận xét:** Corpus có 16 cặp trang gần trùng giữa `timeline-js` và `timeline-react` (ví dụ `handling-time` có Jaccard 0,978), dễ chiếm nhiều slot trong top-k chunk của `flat`. Ngoài ra, cùng một symbol như `Chart.load` hay `Chart.layout` xuất hiện rải rác trên 10–12 trang và có mâu thuẫn tài liệu (ví dụ PDF export), khiến retrieval theo từng chunk đơn lẻ dễ bỏ sót vế còn lại.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| `q01` | `graph-nexus-integrations-webgl` | Có | Có |
| `q02` | `graph-nexus-integrations-webgl` | Có | Có |
| `q03` | `graph-nexus-basics-layout-basics` | Có | Có |
| `q04` | `graph-nexus-basics-combos`, `...-layout-basics` | Có | Có |
| `q05` | `graph-nexus-features-self-links` | Có | Có |
| `q06` | `graph-nexus-features-graph-centrality`, `...-self-links` | Có | Có |

Trên 6 câu đầu cả hai đều đưa được trang gold vào top-6, nhưng `heading_chunks` giữ nguyên khối code/bảng và gắn breadcrumb (`Title > H2 > H3`) vào đầu mỗi chunk nên BM25 khớp được ngữ cảnh trang/mục con thay vì chỉ nội dung đoạn cắt ngang. Tokenizer tách `camelCase` và `dotted.names` (`GraphNexus.webGLSupport` → `graph`, `nexus`, `web`, `gl`, `support`) giúp câu hỏi ngôn ngữ tự nhiên vẫn khớp chính xác tên hàm/tuỳ chọn JS.

## 3. Agentic loop

| Câu | Số bước | Calls / Tokens (in / out) | Điểm & Dừng vì |
|---|---|---|---|
| `q01` (1 bước) | 1 | 2 calls · 952 / 59 | `1.0` — judge báo `sufficient=true` ngay sau `tool_search` ban đầu |
| `q07` (nhiều bước) | 4 | 5 calls · 7.514 / 334 | `1.0` — dùng hết 4 bước tìm đủ thông tin 3 thuật toán centrality (`flat` chỉ đạt 0.5) |
| `q24` / `q25` (unanswerable) | 2 / 1 | 3 / 2 calls · 3.106/89 và 1.289/43 | `1.0` / `1.0` — vẫn từ chối đúng *"The documentation does not cover this."* |

Trung bình mỗi câu, `agentic` tốn **2,2 calls** (tăng +1,2 call fast judge) và **2.026 / 98** tokens so với `flat` (**1,0 call**, **1.051 / 71** tokens) — tức gần gấp đôi token đầu vào.

## 4. Compiled wiki

- **Dòng `CONFLICT:` trong `data/wiki/_lint.md` (14 dòng):**
  > `CONFLICT: PDF export in Graph Nexus requires no external dependencies [graph-nexus-features-pdf-export] vs Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security]`
- **Đối chiếu trang gốc:** `data/raw/graph-nexus-features-pdf-export.md` mục `## Dependencies` ghi rõ *"None. The PDF writer is built into Nexus..."*, trong khi `data/raw/graph-nexus-about-security.md` dòng 27 ghi *"Using PDF chart export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins."* — mâu thuẫn hoàn toàn chính xác.
- **Chi phí index wiki (`out/index_costs.json`):** bước compile tốn **22** lời gọi strong, **44.213** token vào / **22.253** token ra (112,7s); cộng thêm **110** lời gọi fast ở bước `page_notes`.

## 5. Knowledge graph

Tổng cộng: **663** nodes, **2.603** edges (`out/index_costs.json`, **110** calls, **123.485 / 28.381** tokens, 391,5s).

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Node: `Page` / `Section` / `Symbol` / `Object` | 110 / 11 / 266 / 11 | deterministic |
| Node: `Option` / `Feature` / `Method` / `Value` / `Library` / `Component` / `Event` / `Mode` | 85 / 62 / 35 / 26 / 21 / 20 / 11 / 5 | llm |
| Edge: `MENTIONS` / `MEMBER_OF` / `LINKS_TO` / `IN_SECTION` / `NEXT` | 434 / 415 / 347 / 110 / 95 | deterministic |
| Edge: `CONFIGURED_BY` / `PART_OF` / `REQUIRES` / `DEFAULT_IS` / `INCOMPATIBLE_WITH` / `ALTERNATIVE_TO` / `REPLACED_BY` / `IGNORES` | 134 / 87 / 75 / 36 / 11 / 9 / 5 / 3 | llm |
| Edge: `MENTIONED_IN` / `RELATED` | 498 / 344 | derived |

- **360** triple LLM hợp lệ được giữ lại trong `out/triples.jsonl` (trung bình 3,27 triple/trang).
- **3 triple hữu ích (`out/triples.jsonl`):**
  1. `aggregateLinks -[CONFIGURED_BY]-> aggregateBy` (`examples-aggregatedlinks`)
  2. `aggregateLinks -[CONFIGURED_BY]-> aggregateByDirection` (`examples-aggregatedlinks`)
  3. `Betweenness -[PART_OF]-> Centrality` (`examples-centrality`)
- **1 triple sai lọt qua bộ lọc:** `Organic Hierarchy Sequential Radial Lens Structural Tweak -[PART_OF]-> Layout` (`examples-suppliernetwork`). Lý do lọt: cả cụm chuỗi menu UI xuất hiện nguyên văn trong trang nên vượt qua `evidence_ok()`, và `PART_OF` hợp lệ trong ontology.

## 6. GraphRAG

- **`q11` (`PDF export` conflict):**
  - Gold: `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries`.
  - `graph` (126 nodes, 302 edges): lấy được `pdf-export` và `third-party-libraries` (thiếu `about-security`, thêm `rollup`, `chart-export`, `graph-nexus`, `upgrading`) → **0,5 điểm**.
  - `flat` top-6: lấy đủ cả 3 trang gold (`recall=1,0`), nhưng cũng chỉ đạt **0,5** vì model chọn một phía thay vì nêu rõ mâu thuẫn.
- **Bỏ hub cut-off (`HUB_DEGREE=40` → không giới hạn):** trên `q11`, subgraph phình từ **126 nodes / 302 edges** lên **217 nodes / 524 edges** (+72% node), kéo theo nhiều trang không liên quan qua các hub chung như `obj:Chart`.

## 7. Benchmark

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 32% | 0% | 5.26 | 1.0 | 41 / 74 | 0.0000 | 0 |
| flat | 96% | 93% | 2.71 | 1.0 | 1051 / 71 | 0.0000 | 0 |
| agentic | 94% | 92% | 1037.37 | 2.2 | 2026 / 98 | 0.0000 | 0 |
| wiki | 80% | 98% | 2.28 | 1.0 | 1998 / 51 | 0.0000 | 0 |
| graph | 66% | 74% | 7.50 | 1.0 | 2718 / 36 | 0.0000 | 0 |
| hybrid | 90% | 98% | 55.05 | 1.0 | 2902 / 64 | 0.0000 | 0 |

*(Ghi chú: 95% bootstrap CI 1.000 lần cho chênh lệch `flat - system`: `flat - agentic` **[-6,0; +12,0]%**, `flat - hybrid` **[0,0; +16,0]%**, `flat - wiki` **[0,0; +32,0]%**, `flat - graph` **[+14,0; +48,0]%** — `flat` hơn `graph` có ý nghĩa thống kê, còn chênh với `agentic` chưa đủ kết luận trên 25 câu.)*

1. **Hệ thống thắng theo loại câu:** `flat` và `agentic` dẫn đầu hầu hết nhóm (`single_hop` 100%/92%, `multi_hop` 100%, `cross_component` 100%); `agentic` và `wiki` thắng ở `aggregation` (100%, nhờ `agentic` lặp 4 bước trên `q07` còn `wiki` gom sẵn); `wiki` thắng tuyệt đối ở `conflict` (**100%** trên `q11` nhờ mục `CONFLICT:` biên dịch sẵn).
2. **Recall vs accuracy:** Recall cao không đảm bảo đúng. Ví dụ `q11`, `flat` đạt `recall=1,0` nhưng chỉ **0,5** điểm vì không tự đối chiếu hai trang để nêu mâu thuẫn; `wiki` có `recall=98%` nhưng chỉ `80%` accuracy (`69%` ở `single_hop`) do chi tiết API nhỏ bị tóm lược mất khi biên dịch topic.
3. **Điểm hoà vốn:** `wiki` và `graph` dùng **nhiều token đầu vào hơn** `flat` ngay lúc hỏi (1.998 và 2.718 so với 1.051 token/câu), nên về chi phí token/câu **không bao giờ hoà vốn** so với `flat` trên corpus 110 trang này.
4. **Kiểm tra tay 5 câu của judge:** Xem `q01` (`flat`: 1.0), `q07` (`flat`: 0.5), `q11` (`flat`: 0.5), `q13` (`flat`: 1.0), `q17` (`flat`: 1.0) trong `out/bench_results.jsonl` — đồng ý **5/5** với judge. Dùng cùng model cho generator và judge có thể gây thiên lệch tự ưu tiên văn phong của chính mình (self-preference / verbosity bias).

**Giới hạn:** Cỡ mẫu nhỏ (25 câu, `conflict` chỉ có 1 câu), chạy 1 lần, giá token đặt `0/0` (free tier), và 118 lượt đầu chạy `gemini-flash-lite-latest` còn 32 lượt cuối chuyển sang `gemini-3.1-flash-lite-preview` do chạm giới hạn RPD.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật cỡ ~100–200 trang của công ty, tôi sẽ chọn **`flat` RAG (heading-aware BM25) kết hợp bước kiểm tra `CONFLICT` kiểu `wiki`** vì `flat` đạt **96%** accuracy với chi phí token thấp nhất (1.051 in / 71 out) và độ trễ 2,7s, trong khi chỉ cần thêm một lượt lint mâu thuẫn là giải quyết được điểm yếu duy nhất ở câu `conflict` mà không tốn 110+ lời gọi dựng knowledge graph."*
