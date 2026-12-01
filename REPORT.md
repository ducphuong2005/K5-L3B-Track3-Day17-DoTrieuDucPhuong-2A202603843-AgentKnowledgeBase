# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Đỗ Triệu Đức Phương · **MSSV:** 2A202603843 · **Provider / model:** `openai`, `gpt-4.1-mini-2025-04-14` (strong), `gpt-4o-mini` (fast)

## 0. Đọc repo (mục 0.1)

1. Sáu hệ thống cùng trả lời 25 câu, dùng cùng model strong để sinh câu trả lời và cùng quy tắc chấm. Nhờ vậy, tôi có thể so sánh các cách truy hồi trên cùng một bộ câu hỏi. Mỗi thread đếm token riêng. Khi dùng `imap` hoặc `pmap` để xử lý song song, bộ đếm của các worker được cộng vào bộ đếm của thread gọi. Trong benchmark, `run_one()` chốt số token của từng cặp hệ thống–câu hỏi trước khi gọi judge, nên lượt chấm được tách khỏi chi phí trả lời.
2. Đầu mỗi tệp trong `data/raw/` có `url`, `title`, `section`, `prev`, `next`, `links` và `symbols`. Khi đọc tệp, chương trình lấy `slug` từ tên tệp và tách phần nội dung thành `markdown`. Crawler dùng `prev` và `next` để tìm thêm trang. Agentic RAG dùng `links` và `next` khi gọi `follow_links`. Graph dùng `next` cho cạnh `NEXT`, `links` cho cạnh `LINKS_TO` và `symbols` cho cạnh `MENTIONS` nối trang với các tên API mà trang nhắc đến.
3. Bộ câu hỏi có 13 câu `single_hop`, 4 câu `multi_hop`, 3 câu `cross_component`, 2 câu `aggregation`, 2 câu `unanswerable` và 1 câu `conflict`. Nhìn vào cách flat RAG lấy một lượt top 6, tôi dự đoán nó dễ gặp khó ở nhóm `multi_hop` và `conflict`. Ví dụ, câu về PDFKit cần đặt hai nguồn cạnh nhau. Nếu đoạn lấy được chỉ nói PDFKit là bắt buộc, câu trả lời dễ bỏ sót nguồn nói bộ ghi PDF đã được tích hợp sẵn.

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

Lượt chạy dùng 6 hệ thống trên cùng 25 câu, đủ 150 kết quả và không có lỗi thực thi. Accuracy là điểm judge trung bình. Chi phí mỗi câu tính các lượt gọi của hệ thống, chưa tính lượt chấm. Bảng theo nhóm, chi phí index và điểm từng câu nằm trong [out/benchmark.md](out/benchmark.md).

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|
| closed_book | 44% | 0% | 15.26 | 1.0 | 52 / 45 | 0.0001 | 0 |
| flat | 96% | 93% | 6.13 | 1.0 | 1000 / 85 | 0.0009 | 0 |
| agentic | 98% | 92% | 32.46 | 2.2 | 1828 / 112 | 0.0009 | 0 |
| wiki | 82% | 96% | 10.09 | 1.0 | 1681 / 81 | 0.0013 | 0 |
| graph | 90% | 96% | 10.10 | 1.0 | 2649 / 81 | 0.0019 | 0 |
| hybrid | 98% | 98% | 11.37 | 1.0 | 2728 / 91 | 0.0020 | 0 |

**Kết quả theo loại câu.** Flat, agentic và hybrid cùng đạt 100% ở nhóm aggregation và multi-hop. Cả năm hệ thống có truy hồi đạt 100% ở cross-component và unanswerable. Agentic và hybrid dẫn nhóm single-hop với 100%. Ví dụ, ở `q19`, agentic nêu đúng thay đổi về khai báo kiểu và hai cách khắc phục, còn flat gọi sai tên namespace cũ. Wiki dẫn riêng nhóm conflict với 1/1 câu vì nhận ra hai nguồn nói khác nhau về PDFKit.

**Recall và chất lượng trả lời.** Ở `q11`, flat và graph đều tìm đủ 3/3 trang chuẩn nhưng chỉ đạt 0,5 vì chọn một vế của mâu thuẫn. Wiki tìm đủ nguồn nhưng đạt 0 ở `q01`, nơi câu trả lời thiếu lời gọi cụ thể `GraphNexus.webGLSupport()`. Hai trường hợp cho thấy tìm đúng trang mới chỉ là bước đầu. Model vẫn phải chọn và kết hợp đúng thông tin trong trang.

**Điểm hòa vốn so với flat.** Lấy chi phí xây index chia cho mức tiết kiệm mỗi câu. Flat tốn 0,0008584 USD/câu, wiki tốn 0,0012836 và graph tốn 0,0019028. Cả wiki và graph đều có chi phí mỗi câu cao hơn flat, nên với mức đo này không có số câu nào bù được chi phí index tương ứng là 0,1311 và 0,2512 USD.

**Đối chiếu thủ công 5 câu trả lời.** So với các ý trong đáp án tham chiếu, kết quả đối chiếu đồng ý với judge ở **3/5** trường hợp.

| Cặp | Judge | Đối chiếu | Lý do |
|---|---:|---:|---|
| flat · `q01` | 1 | 1 | Nêu đúng `GraphNexus.webGLSupport()`. |
| wiki · `q11` | 1 | 0,5 | Nêu hai vế mâu thuẫn nhưng bỏ chi tiết SVG-to-PDFKit là tùy chọn. |
| graph · `q11` | 0,5 | 0,5 | Chỉ trình bày vế cần PDFKit. |
| agentic · `q24` | 1 | 1 | Từ chối đúng khi tài liệu thiếu thông tin. Đây là điểm do quy tắc từ chối chuẩn. |
| hybrid · `q23` | 1 | 0,5 | Giải thích đúng việc chỉ xét mục cấp cao nhất, nhưng nói Lens là mặc định cho open combos mà thiếu điều kiện combo hình tròn. |

Cùng một model làm generator và judge có thể ưu ái cách diễn đạt quen thuộc hoặc đánh giá cao câu dài. Hai trường hợp lệch điểm trong mẫu này cho thấy judge có thể bỏ qua điều kiện cụ thể. Mẫu kiểm tra nhỏ chưa đủ để ước lượng mức thiên lệch.

**Bootstrap theo cặp.** Lấy mẫu 25 ID câu hỏi có hoàn lại 1.000 lần với seed 17. Mỗi mẫu giữ cùng ID cho hai hệ thống, lấy hiệu điểm trung bình rồi lấy phân vị 2,5% và 97,5%. Kết quả tính bằng điểm phần trăm.

| So với flat | Chênh lệch | Khoảng tin cậy 95% |
|---|---:|---:|
| agentic | +2 | [0, +6] |
| wiki | −14 | [−26, −2] |
| graph | −6 | [−14, 0] |
| hybrid | +2 | [0, +6] |

Khoảng của agentic, graph và hybrid đều chạm 0. Chênh lệch +2 điểm của agentic và hybrid vì vậy chưa đủ để kết luận chúng hơn flat. Wiki thấp hơn flat trên mẫu này, dù xử lý được câu mâu thuẫn duy nhất. Đây là một lượt chạy với 25 câu và một judge. Chi phí là ước tính từ đơn giá ShopAIKey đã cấu hình. Latency dùng thời gian LLM ghi trong cache nếu lớn hơn thời gian chạy đo lại.

## 8. Khuyến nghị

Với bộ tài liệu SDK của một công ty, tôi sẽ bắt đầu bằng flat RAG vì đa số câu hỏi thường chỉ cần tìm đúng hướng dẫn hoặc tên hàm. Trong benchmark này, flat đạt 96% với thời gian trả lời trung bình 6,13 giây và chỉ gọi model một lần cho mỗi câu. Agentic và hybrid cùng đạt 98%, nhưng với 25 câu thử, mức chênh lệch đó chưa đủ để tôi áp dụng chúng cho mọi câu hỏi. Tôi sẽ dùng thêm wiki cho những chủ đề có tài liệu dễ mâu thuẫn giữa các phiên bản, vì ở câu về PDFKit, wiki đã chỉ ra được cả hai vế và dẫn nguồn cho người đọc kiểm tra.
