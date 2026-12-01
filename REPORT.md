# Báo cáo Lab Day 17 — Agent Knowledge Base

**Họ tên:** Phạm Quốc Huy · **MSSV:** 2A202603897 · **Provider / model:** `LLM_PROVIDER=anthropic`, `MODEL_STRONG=claude-sonnet-5-5`, `MODEL_FAST=claude-haiku-5-5`

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
- Vì các hệ thống đều gọi hàm `llm.chat()` với model và `max_tokens` nên chỉ khác nhau ở ngữ cảnh đưa vào. Kết quả được cache theo hash và cache hit vẫn cộng lại latency gốc nên khi chạy lại vẫn so sánh được. Token đếm bằng `threading.local`, khi chạy song song bằng `imap` mỗi worker đếm riêng rồi `_merge` vào bộ đếm của thread cha (thread đang chạy câu hỏi đó).
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
- Header gồm `url`, `title`, `section`, `prev`, `next`, `links`, `symbols`, sau đó là markdown.
- `prev/next` dùng làm cạnh `NEXT` trong graph.
- `links` dùng cho tool `follow_links` và cạnh `LINKS_TO`.
- `symbols` là mention API miễn phí, dùng cho cạnh `MENTIONS/MEMBER_OF` và thống kê ở Part 1.
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?
- `single_hop`, `multi_hop`, `cross_component`, `aggregation`, `unanswerable` và `conflict`
-  flat RAG sẽ thua ở  `multi_hop`, `cross_component` và `aggregation` vì phải ghép nhiều trang; `conflict` có thể lấy 1 phía; `unanswerable` dễ trả lời bịa vì có top-k

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| timeline-js | 24 |
| timeline-react | 21 |
| examples | 13 |
| features | 12 |
| installing | 10 |
| basics | 8 |
| best-practices | 7 |
| integrations | 6 |
| about | 5 |
| graph-nexus | 3 |
| site | 1 |

Trang dài nhất / ngắn nhất: `graph-nexus-timeline-js-api` (41246 ký tự) / `examples-teammessages` (105 ký tự) · Số cặp gần trùng: 16 nếu Jaccard ≥ 0.5, 4 nếu Jaccard ≥ 0.8 · Top symbol: `Chart.load` 12 trang, `Chart.layout` 10 trang, `Chart.foreground` 8 trang.

Nhận xét (2–4 câu): đặc điểm nào làm chunk-level retrieval khó?
- `timeline-js` và `timeline-react` chiếm 45/110 trang và là các cặp gần trùng cao nhất (handling-time: 0.98) nên top-k dễ bị 2 chunk giống nhau chiếm chỗ. Độ dài trang bị lệch lớn (105 - 41246 ký tự) nên cách cắt chunk ảnh hướng lớn đến kết quả.

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| q01 (single_hop) | integrations-webgl | Có | Có |
| q06 (multi_hop) | features-self-links, features-graph-centrality | Có | Có |
| q09 (cross_component) | basics-map-mode, basics-combos | Không | Không |
| q10 (cross_component) | features-3d-view, basics-map-mode | Không | Không |
| q11 (conflict) | features-pdf-export, about-security, integrations-third-party-libraries | Không | Có |
| q18 (multi_hop) | about-deprecation-process, installing-upgrading | Không | Không |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?
- Breadcrumb (Title > H2 > H3) được gắn vào đầu text của mỗi chunk, nên từ khoá của title và heading cũng được lập chỉ mục, kể cả khi phần thân chunk không nhắc lại chủ đề. Tokenizer tách `camelCase` và tên có dấu chấm nên câu hỏi viết bằng từ thường như "map mode" vẫn khớp được tên API trong tài liệu và khi gõ đúng tên API thì vẫn khớp chính xác.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| q10 (dừng ngay bước 1) | 1 | `answer()` | Judge thấy đủ bằng chứng ngay bước 1 |
| q09 (không câu nào dùng `follow_links`, đây là câu dài nhất) | 3 | `search` → `open_page(graph-nexus-basics-map-mode)` → `answer()` | Judge thấy đủ ở bước 3 |
| q24 | 2 | `search` → `search` | Bị kẹt: lần search thứ hai không thêm bằng chứng mới, `sufficient=False`, trả lời "The documentation does not cover this." |

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?
- Trên 7 câu tự đo (q10, q06, q09, q17, q18, q24, q25) thì agentic trung bình 2,6 lời gọi/câu, flat 1 lời gọi/câu => agentic tốn thêm 1,6 lời gọi LLM / token so với flat.

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: `CONFLICT: "Nexus exports charts to PDF in vector quality using chart.export(). PDF export requires no extra installation, import, or script tag because the PDF writer is built into Nexus" [graph-nexus-features-pdf-export] vs "Graph Nexus includes extra dependencies for map mode and PDF export that are not installed by default" [graph-nexus-installing-using-graph-nexus-with-plain-javascript]`. Kiểm tra trang gốc: mâu thuẫn rõ nhất là `features-pdf-export.md` dòng 20 ("None. The PDF writer is built into Nexus...") với `about-security.md` dòng 27 ("Using PDF chart export requires importing PDFKit...") và `integrations-third-party-libraries.md` dòng 25 ("PDF export uses PDFKit..."). Câu ở trang `installing-using-graph-nexus-with-plain-javascript.md` dòng 35 ("includes extra dependencies") thì mơ hồ hơn nên chỉ là mâu thuẫn mềm.
- Chi phí index wiki (`out/index_costs.json`): 132 lời gọi, 295030 token vào / 52445 token ra.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| Node Symbol | 266 | deterministic |
| Node Page | 110 | deterministic |
| Node Section | 11 | deterministic |
| Node Object | 11 | deterministic |
| Node thực thể (Feature 153, Option 121, Value 113, Mode 92, Component 86, Method 77, Library 46, Event 33) | 721 | llm |
| Cạnh MENTIONS | 434 | deterministic |
| Cạnh LINKS_TO | 347 | deterministic |
| Cạnh MEMBER_OF | 256 | deterministic |
| Cạnh IN_SECTION | 110 | deterministic |
| Cạnh NEXT | 95 | deterministic |
| Cạnh PART_OF | 246 | llm |
| Cạnh REQUIRES | 207 | llm |
| Cạnh CONFIGURED_BY | 188 | llm |
| Cạnh DEFAULT_IS | 97 | llm |
| Cạnh ALTERNATIVE_TO | 76 | llm |
| Cạnh INCOMPATIBLE_WITH | 40 | llm |
| Cạnh IGNORES | 33 | llm |
| Cạnh REPLACED_BY | 20 | llm |
| Cạnh MENTIONED_IN | 1145 | derived |
| Cạnh RELATED | 616 | derived |
| **Tổng** | **1119 node, 3910 cạnh** (deterministic 1242 cạnh, llm 907, derived 1761) | |

- Tỉ lệ triple bị loại: sai ontology 0%, sai evidence 1.1%.
- 3 triple hữu ích nhất: `graph-nexus-features-3d-view`, `graph-nexus-features-self-links`, `graph-nexus-about-alpha-beta-features`
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: `graph-nexus-features-pdf-export`

## 6. GraphRAG

- q11: trang nào lọt vào subgraph? So với top-6 của flat: Top-6 của flat chứa đủ 3 trang gold (`features-pdf-export`, `about-security`, `integrations-third-party-libraries`). Subgraph của graph (281 node, 615 cạnh) đưa 6 trang vào ngữ cảnh nhưng chỉ có 2/3 trang gold (`pdf-export`, `about-security`), thiếu `integrations-third-party-libraries` và lẫn 2 trang nhiễu (`cross-origin-images-cors`, `installing-graph-nexus-and-typescript`) => q11 recall của graph thấp hơn flat.
- Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời): Số node tăng từ 281 lên 470 (gấp khoảng 1,7 lần) và số cạnh từ 615 lên 1217 (gấp khoảng 2 lần) nhưng 6 trang đưa vào ngữ cảnh và câu trả lời giữ nguyên do là ngữ cảnh bị giới hạn bởi `MAX_FACTS` và `MAX_PAGES` nên phần mở rộng thêm qua hub chỉ làm đồ thị con to hơn mà không đổi chất lượng ở q11.

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
| closed_book | 26% | 0% | 2.08 | 1.0 | 1291 / 134 | 0.0039 | 0 |
| flat | 94% | 93% | 2.08 | 1.0 | 2538 / 88 | 0.0060 | 0 |
| agentic | 90% | 92% | 4.11 | 2.3 | 4722 / 111 | 0.0056 | 0 |
| wiki | 80% | 91% | 2.73 | 1.0 | 3234 / 78 | 0.0072 | 0 |
| graph | 74% | 72% | 2.36 | 1.0 | 3563 / 70 | 0.0078 | 0 |
| hybrid | 90% | 98% | 2.25 | 1.0 | 4213 / 82 | 0.0092 | 0 |

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): `single_hop` (n=13): flat 100%. `multi_hop` (n=4): agentic 100%. `cross_component` (n=3): flat, agentic, hybrid cùng 100%. `aggregation` (n=2): agentic và wiki 100%. `conflict` (n=1): wiki 100%, các hệ thống còn lại 50%. `unanswerable` (n=2): mọi hệ thống có retrieval đạt 100%. Dẫn chứng: ở q11 (PDF) chỉ wiki được điểm 1 vì wiki gom sẵn các facts mâu thuẫn thành dòng `CONFLICT`: nên câu trả lời nêu được hai phía, còn flat, agentic, graph, hybrid chỉ trả lời "Yes, cần PDFKit" nên bị 0,5. Ở q23, graph trả lời "circular" trong khi đáp án là `lens` nên bị 0. Tổng thể flat có accuracy cao nhất (94%). Nhóm `multi_hop + cross_component + conflict` (n=8): flat 88%, graph 56%, nên graph không đạt điều kiện bonus +5. Chênh lệch có ý nghĩa thống kê chỉ với graph so với flat (−20 điểm %, CI 95% [−34, −8]); agentic, wiki, hybrid so với flat đều có khoảng chứa 0 (hybrid là [−10, 0]), nên chưa đủ bằng chứng nói flat hơn chúng. Các loại có n=1 đến 3 chỉ mang tính minh hoạ.
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai:  Có một phần. Graph có recall thấp nhất (72%) và accuracy thấp nhất trong các hệ thống có retrieval (74%). Nhưng hybrid recall cao nhất (98%) mà accuracy (90%) thấp hơn flat (94%, recall 93%), nên recall là điều kiện cần chứ chưa đủ. Có 17 cặp (hệ thống, câu) recall đầy đủ mà điểm dưới 1, trong đó wiki nhiều nhất (7 câu: q01, q09, q12, q15, q17, q19, q22; q09 và q17 bị 0). Ví dụ rõ nhất là q11: flat và hybrid đều có đủ 3 trang gold trong ngữ cảnh nhưng vẫn chỉ được 0,5 vì chọn một phía thay vì nêu mâu thuẫn. Ngoài ra agentic cũng bị 0 ở q04 và q22 dù recall đủ.
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): Công thức: N = chi phí index ÷ (chi phí/câu của flat − chi phí/câu của hệ thống đó). Wiki tốn 0,0072 USD/câu và graph 0,0078 USD/câu, đều cao hơn flat (0,0060) vì ngữ cảnh dài hơn (3234 và 3563 token vào so với 2538). Mẫu số âm nên wiki và graph không bao giờ hoà vốn: chi phí index 0,4332 USD (wiki) và 1,1198 USD (graph) không được bù lại. Ngay cả so với agentic (0,0056 USD/câu) cũng vậy. Giới hạn: giá token là placeholder và chi phí judge không được tính.
4. Kiểm tra tay 5 câu: đồng ý với judge 5/5. Thiên lệch có thể có khi judge cùng model với generator:  judge có thể ưu ái câu trả lời có phong cách giống chính nó (self-preference), thiên về câu dài và trôi chảy, và dễ cho điểm cao khi câu trả lời nghe hợp lý dù thiếu một ý nhỏ. Việc đưa đáp án tham chiếu (`expected`) vào prompt giúp giảm thiên lệch này, nhưng mẫu kiểm tay chỉ có 5 câu nên không đo được mức độ lệch.

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): Chỉ có 25 câu, mỗi loại từ 1 đến 13 câu (conflict chỉ 1 câu, aggregation và unanswerable 2 câu), nên khoảng tin cậy rộng và chỉ graph so với flat là có chênh lệch rõ (CI không chứa 0). Mỗi hệ thống chỉ chạy một lần, và vì Claude 5.x không cho đặt temperature nên chạy lại không đảm bảo giống nhau (đồ thị và wiki dựng lại cho số node/dòng conflict lệch nhẹ: 1115 - 1119 node, 32 - 30 dòng `CONFLICT`). Judge cùng model với generator và chi phí judge không được tính vào cột cost. Giá token trong config.py là giá placeholder nên cột USD và điểm hoà vốn chỉ mang tính tương đối. Corpus là một site tài liệu hư cấu, và kiểm tay chỉ dựa trên 5 câu.

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn flat RAG (BM25 + chunk theo heading) làm mặc định vì nó đạt accuracy cao nhất (94%, recall 93%) với chi phí thấp nhất trong nhóm có retrieval (0,0060 USD/câu, 1 lời gọi, 2,08 giây) và không cần chi phí index."*
