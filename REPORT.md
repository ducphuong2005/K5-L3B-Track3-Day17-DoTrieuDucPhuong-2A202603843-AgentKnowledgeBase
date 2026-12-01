# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Đỗ Triệu Đức Phương · **MSSV:** 2A202603843 · **Provider / model:** `openai`, `gpt-4.1-mini-2025-04-14` (strong), `gpt-4o-mini` (fast)

## 0. Đọc repo (mục 0.1)

1. Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?
2. Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?
3. Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?

## 1. Khám phá corpus

| Section | Số trang | Section | Số trang |
|---|---:|---|---:|
| `about` | 5 | `installing` | 10 |
| `basics` | 8 | `integrations` | 6 |
| `best-practices` | 7 | `site` | 1 |
| `examples` | 13 | `timeline-js` | 24 |
| `features` | 12 | `timeline-react` | 21 |
| `graph-nexus` | 3 | **Tổng** | **110** |

- Dài nhất là `graph-nexus-timeline-js-api` (41.246 ký tự Markdown). Ngắn nhất là `examples-teammessages` (105 ký tự).
- Có 17 cặp gần trùng, gồm 16 cặp khác section. Phép đo dùng Jaccard trên tập cụm 5 từ liên tiếp, ngưỡng ≥ 0,5. Hai trang `handling-time` của Timeline JS và React đạt 0,978.
- Ba symbol xuất hiện trên nhiều trang nhất là `Chart.load` (12), `Chart.layout` (10) và `Chart.foreground` (8). Mỗi symbol được tính một lần trên mỗi trang.

Hai trang *Handling Time* của Timeline JS và Timeline React có cùng tiêu đề và độ tương đồng 0,978. Với một câu hỏi chỉ rõ phiên bản React, hai đoạn gần giống nhau vẫn có thể cùng được xếp cao vì chúng khớp nhiều từ khóa giống nhau. Thông tin về PDF export còn rải trên nhiều trang với các mô tả trái nhau về PDFKit, nên một đoạn có vẻ liên quan vẫn có thể chỉ cho thấy một vế của câu trả lời.

## 2. Chunking, BM25, flat RAG

| Câu | Gold pages | `fixed` top-6 | `heading` top-6 |
|---|---|---:|---:|
| `q01` | `graph-nexus-integrations-webgl` | 1/1 | 1/1 |
| `q04` | `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | 2/2 | 2/2 |
| `q09` | `graph-nexus-basics-map-mode`, `graph-nexus-basics-combos` | 1/2 | 1/2 |
| `q11` | `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries` | 2/3 | 3/3 |
| `q23` | `graph-nexus-about-performance`, `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | 3/3 | 3/3 |

Trên cả 23 câu có gold page, BM25 không dùng embedding tìm được ít nhất một trang chuẩn cho 23/23 câu ở cả hai chiến lược. Tổng lượt trang chuẩn xuất hiện trong top 6 là **30/34 với `fixed`** và **31/34 với `heading`**. Ở `q11`, `heading` tìm thêm trang `graph-nexus-features-pdf-export`.

Breadcrumb giữ tên trang và tên mục trong từng chunk, giúp BM25 khớp các từ khóa mô tả đoạn ngay cả khi chúng ít xuất hiện trong phần thân. Chẳng hạn, ở `q11`, chunk mang breadcrumb `PDF Export > Introduction` đứng thứ 6 với `heading`. Tokenizer cũng giúp câu hỏi viết bằng ngôn ngữ tự nhiên khớp tên API. Cả `WebGL support` và `GraphNexus.webGLSupport()` đều cho ra các token `web`, `gl`, `support`, nên BM25 có thể dùng chúng để tính điểm. Kết quả của `q11` phản ánh cả cách cắt theo mục lẫn phần chữ bổ sung từ breadcrumb.

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động và lý do dừng | Lượt gọi agentic / flat |
|---|---:|---|---:|
| `q01` | 1 | `answer`. Judge thấy đủ bằng chứng ngay bước đầu. | 2 / 1 |
| Câu bổ sung về trang kế tiếp của PDF Export | 2 | `follow_links(graph-nexus-features-pdf-export)` → `answer`. Danh sách liên kết xác định trang kế tiếp là *Right-to-Left Text*. | 3 / 1 |
| `q24` | 3 | `search` → `search` → `search`. Lượt cuối không thêm bằng chứng. Câu trả lời nói tài liệu không đề cập giá giấy phép. | 4 / 1 |

Câu bổ sung ngoài bộ benchmark là *“Which page does the PDF export guide link to next, and what feature does that page document?”* Agentic chọn đúng *Right-to-Left Text* theo metadata `next` của trang PDF Export. Flat chọn *Chart Export*.

Trên ba câu thử với model thật, agentic dùng **9 lượt gọi và 7.928 token vào / 262 token ra**. Flat dùng **3 lượt gọi và 2.508 token vào / 112 token ra**. Chênh lệch là 6 lượt gọi, 5.420 token vào và 150 token ra.

## 4. Compiled wiki

Trích nguyên văn từ `data/wiki/export.md`.

> CONFLICT: PDF export has no dependency and is supported natively [graph-nexus-features-pdf-export, graph-nexus-installing-using-graph-nexus-with-plain-javascript] vs PDF export uses PDFKit and SVG-to-PDFKit libraries [graph-nexus-integrations-third-party-libraries].

Đối chiếu trang gốc, `graph-nexus-features-pdf-export` nói bộ ghi PDF được tích hợp sẵn. `graph-nexus-integrations-third-party-libraries` nói PDF export dùng PDFKit và có thể dùng thêm SVG-to-PDFKit.

Index wiki cuối có **22 chủ đề từ 110 trang**, với **16 trang gần trùng** và **3 dòng được đánh dấu mâu thuẫn**. Chi phí ước tính trong `out/index_costs.json` là **0,1311 USD** cho 132 lượt gọi, 185.693 token vào và 43.111 token ra.

## 5. Knowledge graph

Đồ thị từ 110 trang có **1.443 node và 4.198 cạnh**. Khi tên thực thể trùng với một symbol API, lớp LLM dùng lại node symbol đã có.

| Lớp | Node được tạo theo loại | Cạnh theo quan hệ |
|---|---|---|
| Metadata | Page 110, Section 11, Symbol 266, Object 11 | **1.242** gồm IN_SECTION 110, NEXT 95, LINKS_TO 347, MENTIONS 434, MEMBER_OF 256 |
| LLM | Feature 278, Option 262, Value 205, Method 89, Component 75, Library 53, Event 50, Mode 33 | **1.031** gồm CONFIGURED_BY 382, REQUIRES 215, DEFAULT_IS 148, PART_OF 145, IGNORES 57, ALTERNATIVE_TO 49, INCOMPATIBLE_WITH 20, REPLACED_BY 15 |
| Suy ra | Dùng lại các node hiện có | **1.925** gồm MENTIONED_IN 1.429 và RELATED 496. Hai trang có cạnh RELATED theo cả hai chiều khi cùng nhắc đến ít nhất hai thực thể hoặc symbol. |

Trong **1.040 triple đề xuất**, 3 triple (0,29%) bị loại vì quan hệ ngoài ontology và 6 (0,58%) vì bằng chứng không đạt điều kiện đối chiếu với trang gốc. Bộ lọc giữ 1.031 triple, trong đó 8 triple có kiểu thực thể lạ được chuẩn hóa về `Feature`. Chi phí index ước tính là **0,2512 USD** cho 110 lượt gọi, 109.737 token vào và 70.700 token ra.

Ba triple sau trả lời trực tiếp các câu hỏi về phụ thuộc hoặc cấu hình:

- `map mode → REQUIRES → Leaflet.js` cho biết cần nạp thư viện nào trước khi hiển thị bản đồ. Nguồn `graph-nexus-basics-map-mode`.
- `aggregateLinks → CONFIGURED_BY → aggregateByDirection` chỉ ra tùy chọn để tách các liên kết theo hướng khi gộp. Nguồn `examples-aggregatedlinks`.
- `PDF Export → DEFAULT_IS → fitTo: 'view'` cho biết phạm vi xuất mặc định là vùng đang hiển thị. Nguồn `graph-nexus-features-pdf-export`.

Một triple sai đã lọt qua là `PDF export → REQUIRES → SVG-to-PDFKit`. Trang `graph-nexus-integrations-third-party-libraries` viết “can also use SVG-to-PDFKit”. Trích dẫn khớp trang và `REQUIRES` thuộc ontology, nhưng câu gốc mô tả một tùy chọn. Phép kiểm tra từ ngữ chưa phân biệt được hai ý này.

## 6. GraphRAG

Với `q11` về phụ thuộc của PDF export, GraphRAG bắt đầu từ ba thực thể PDF export, export, Nexus và ba trang BM25 xếp đầu là Third-party Libraries, Security và Architecture. Cả hai cấu hình đều mở rộng hai bước theo cạnh vào và cạnh ra.

| Cấu hình | Node tới được | Cạnh đã duyệt | Trang tới được | Trang chuẩn tới được |
|---|---:|---:|---:|---:|
| Dừng mở rộng ở hub có bậc > 40, trừ seed | 255 | 481 | 53 | 3/3 |
| Bỏ ngưỡng hub | 453 | 1.013 | 99 | 3/3 |

Flat top-6 trả về sáu trang theo thứ tự Third-party Libraries, Security, Architecture, Nexus Documentation, Chart Export và PDF Export. GraphRAG cũng đưa đoạn văn của cả ba trang chuẩn vào ngữ cảnh. Sáu trang cung cấp đoạn văn cho cả hai cấu hình graph là PDF Export, Security, Architecture, Timeline JS Export, Third-party Libraries và Upgrading. Danh sách đầy đủ các trang đã duyệt và hai câu trả lời được lưu trong kết quả chạy cục bộ `out/q11_graph_comparison.json`.

Khi bỏ ngưỡng hub, số cạnh đã duyệt tăng từ 481 lên 1.013. Cả hai câu trả lời đều nói cần PDFKit và SVG-to-PDFKit là tùy chọn. Cả hai đều bỏ sót vế “PDF writer được tích hợp sẵn” của trang PDF Export, dù trang này xuất hiện trong ngữ cảnh. Trên riêng `q11`, mở rộng thêm 46 trang vẫn chưa giúp model nêu được mâu thuẫn giữa các nguồn.

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)
