# Bảng thuật ngữ (Glossary)

Trang này giải thích ngắn gọn các thuật ngữ dùng trong wiki. Mỗi dòng có một định nghĩa đủ để bạn hiểu khi đọc lướt, và một link tới mục giải thích chi tiết. Thuật ngữ được nhóm theo chủ đề và xếp theo A–Z trong từng nhóm; muốn tìm nhanh, bạn dùng Ctrl+F.

Định nghĩa bám theo nội dung các trang wiki, vốn đã được đối chiếu với tài liệu chính thức tại platform.claude.com và code.claude.com (truy cập 2026-12-04). Khi trang chi tiết và bảng này khác nhau, hãy tin trang chi tiết.

**Các nhóm:** [1. Nền tảng LLM](#1-nền-tảng-llm) · [2. Model, thinking và effort](#2-model-thinking-và-effort) · [3. Messages API](#3-messages-api) · [4. Prompting và output](#4-prompting-và-output) · [5. Context và chi phí](#5-context-và-chi-phí) · [6. Tool và MCP](#6-tool-và-mcp) · [7. Agent](#7-agent) · [8. Claude Code](#8-claude-code) · [9. Eval và chẩn đoán lỗi](#9-eval-và-chẩn-đoán-lỗi) · [10. Bảo mật](#10-bảo-mật)

## 1. Nền tảng LLM

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Context window** | Tổng số token model xử lý được trong một request, tính cả input lẫn output. Giống một ngân sách cố định: thêm thứ này vào thì còn ít chỗ cho thứ khác. | [1.2 §3](1.2-How-LLMs-Behave#3-context-window-một-ngân-sách-cố-định), [D5.1 §2](D5.1-Generation-Mechanics-and-Model-Options#2-context-window-một-ngân-sách-chung) |
| **Hallucination** | Model "bịa": trả lời tự tin một thông tin không có thật hoặc không có trong tài liệu được cung cấp. Giảm bằng grounding và cho phép model nói "không biết". | [D6.4 §1](D6.4-Grounding-and-Source-Citation#1-grounding-bằng-prompt-các-kỹ-thuật-chính-thức) |
| **LLM** (Large Language Model) | Model được huấn luyện trên lượng văn bản rất lớn để dự đoán token tiếp theo. Mọi câu trả lời đều được sinh ra từng token một. | [1.2 §1](1.2-How-LLMs-Behave#1-llm-sinh-văn-bản-thế-nào) |
| **Non-determinism** | Cùng một input không bảo đảm cho cùng một output. Vì vậy test nên kiểm tra theo tính chất (property) thay vì so nguyên văn. | [1.2 §5](1.2-How-LLMs-Behave#5-non-determinism-hệ-quả-cho-testing-và-eval), [D5.1 §5](D5.1-Generation-Mechanics-and-Model-Options#5-non-determinism-vì-sao-cùng-input-cho-output-khác) |
| **Sampling** | Cách model chọn token tiếp theo từ phân phối xác suất. Các tham số `temperature`, `top_p`, `top_k` điều chỉnh việc này, nhưng model mới hạn chế hoặc bỏ một số tham số. | [1.2 §4](1.2-How-LLMs-Behave#4-sampling-vì-sao-cùng-prompt-cho-câu-trả-lời-khác), [D5.1 §4](D5.1-Generation-Mechanics-and-Model-Options#4-sampling-temperature-top_p-top_k-hiện-còn-dùng-được-không) |
| **Stateless** | Model không nhớ gì giữa các request. Ứng dụng phải gửi lại toàn bộ lịch sử hội thoại ở mỗi lần gọi. | [1.2](1.2-How-LLMs-Behave#model-không-có-trí-nhớ-giữa-các-request) |
| **Temperature** | Tham số sampling: thấp thì output ổn định hơn, cao thì đa dạng hơn. Temperature thấp không làm model đúng hơn, chỉ làm nó nhất quán hơn. | [1.2](1.2-How-LLMs-Behave#sampling-parameter-phụ-thuộc-model) |
| **Token** | Đơn vị model đọc và viết: có thể là một từ, một phần từ, dấu câu hoặc khoảng trắng. Chi phí, giới hạn và tốc độ đều tính theo token. Tiếng Việt thường tốn nhiều token hơn tiếng Anh. | [1.2 §2](1.2-How-LLMs-Behave#2-tokens-đơn-vị-của-input-output-và-chi-phí), [D5.1 §1](D5.1-Generation-Mechanics-and-Model-Options#1-token-đơn-vị-đo-mọi-thứ) |

## 2. Model, thinking và effort

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Adaptive thinking** | Chế độ thinking trong đó model tự quyết định theo từng request có suy luận hay không và suy luận bao nhiêu. Bạn điều khiển độ sâu bằng effort. | [D5.1 §6](D5.1-Generation-Mechanics-and-Model-Options#6-thinking-adaptive-extended-legacy-và-cách-tắt), [2.3 §1](2.3-Extended-Thinking#1-bật-thinking) |
| **Alias / Snapshot** | Alias là tên ngắn trỏ tới phiên bản mới nhất của một model; snapshot là ID cố định một phiên bản. Production nên pin ID cố định để hành vi không tự đổi. | [D5.2 §6](D5.2-Model-Tier-Selection-and-Release-Planning#6-model-id-alias-và-snapshot), [D2.3 §5](D2.3-Configuration-and-SDLC-Integration#5-pin-version-model) |
| **Deprecation / Retirement** | Deprecation là thông báo một model sắp ngừng; retirement là ngày model ngừng hẳn, sau đó request tới ID đó bị lỗi. Cần kế hoạch chuyển model trước ngày retire. | [D5.2 §7](D5.2-Model-Tier-Selection-and-Release-Planning#7-vòng-đời-model-deprecation-và-retirement) |
| **Effort** | Núm điều chỉnh mức model "cố gắng": độ sâu suy luận, độ dài câu trả lời, số lần gọi tool. Mức cao cho chất lượng tốt hơn ở việc khó nhưng tốn token và chậm hơn. | [D5.1 §7](D5.1-Generation-Mechanics-and-Model-Options#7-effort-núm-điều-chỉnh-chính), [2.3 §2](2.3-Extended-Thinking#2-hiệu-chỉnh-effort) |
| **Extended thinking** | Cách bật thinking kiểu cũ (legacy) với ngân sách token suy luận đặt thủ công. Model mới dùng adaptive thinking thay thế. | [2.3](2.3-Extended-Thinking#1-bật-thinking), [D5.1 §6](D5.1-Generation-Mechanics-and-Model-Options#6-thinking-adaptive-extended-legacy-và-cách-tắt) |
| **Model tier** | Bốn bậc trong họ Claude: Haiku (nhanh, rẻ), Sonnet (cân bằng), Opus (việc dài và khó), Fable (mạnh nhất). Chọn tier dựa trên eval, không dựa trên cảm giác. | [1.3 §1](1.3-Models-and-Reasoning#1-claude-model-family), [D5.2 §1](D5.2-Model-Tier-Selection-and-Release-Planning#1-bốn-tier-hiện-tại) |
| **Thinking block** | Phần suy luận model trả về trước câu trả lời, trong block `thinking`. Khi dùng tool, phải gửi lại nguyên các block này ở lượt sau. | [2.3 §3](2.3-Extended-Thinking#3-đọc-kết-quả-trả-về), [2.3 §4](2.3-Extended-Thinking#4-carry-back-rule-trong-tool-use) |

## 3. Messages API

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Content block** | Mỗi message gồm nhiều block có kiểu riêng: `text`, `image`, `document`, `tool_use`, `tool_result`, `thinking`... | [D2.1 §2](D2.1-Messages-API-Mechanics#2-message-role-content-block-và-quy-tắc-luân-phiên), [2.4 §2](2.4-Tool-use-and-Schema-Design#2-message-blocks) |
| **Error class** (lỗi 429, 529...) | Nhóm lỗi HTTP của API. Mỗi loại cần cách phản ứng riêng: có loại nên retry với backoff, có loại phải sửa request, có loại nên chuyển model khác. | [D2.4 §2](D2.4-Integration-Resilience#2-bảng-lỗi-http-và-cách-phản-ứng), [D2.4 §8](D2.4-Integration-Resilience#8-retry-hay-fallback-theo-error-class) |
| **Files API** | API để tải file lên một lần rồi tham chiếu bằng ID trong nhiều request, thay vì gửi lại nội dung file mỗi lần. | [D2.4 §9](D2.4-Integration-Resilience#9-ingest-nhiều-định-dạng-qua-files-api) |
| **max_tokens** | Giới hạn cứng số token output của một response. Chạm giới hạn thì câu trả lời bị cắt với `stop_reason: "max_tokens"`. | [D5.1 §3](D5.1-Generation-Mechanics-and-Model-Options#3-max_tokens-giới-hạn-cứng-của-một-response) |
| **Message Batches API** | Gửi nhiều request xử lý bất đồng bộ, giảm 50% giá mọi token; đổi lại kết quả về trong vòng 24 giờ. Hợp với việc không cần trả lời ngay. | [D5.3 §5](D5.3-Cost-Diagnosis-and-Optimization#5-message-batches), [D2.1 §10](D2.1-Messages-API-Mechanics#10-realtime-hay-message-batches-api) |
| **Messages API** | API chính để gọi Claude: bạn gửi `model`, `messages`, `max_tokens` (cùng system prompt, tools nếu cần) và nhận về một message của `assistant`. | [D2.1 §1](D2.1-Messages-API-Mechanics#1-giải-phẫu-một-request-và-một-response) |
| **Role** (`user` / `assistant`) | Vai của mỗi message. Lượt `user` và `assistant` phải luân phiên; system prompt nằm ở tham số riêng, không phải một role. | [D2.1 §2](D2.1-Messages-API-Mechanics#2-message-role-content-block-và-quy-tắc-luân-phiên) |
| **Retry / Backoff** | Thử lại request lỗi tạm thời, chờ lâu dần giữa các lần. SDK chính thức đã tự retry một số lỗi. | [D2.4 §4](D2.4-Integration-Resilience#4-retry-có-sẵn-trong-sdk) |
| **SDK (Client SDK)** | Thư viện chính thức (Python, TypeScript...) bọc Messages API: lo xác thực, retry, kiểu dữ liệu và helper cho streaming. | [1.5 §1](1.5-Technical-Substrate#1-sdk-và-raw-rest) |
| **Stop reason** (`stop_reason`) | Lý do model dừng sinh: `end_turn` (xong tự nhiên), `max_tokens` (bị cắt), `tool_use` (muốn gọi tool), `pause_turn`, `refusal`, `model_context_window_exceeded`... Luôn kiểm tra trước khi dùng kết quả. | [D2.1 §9](D2.1-Messages-API-Mechanics#9-mọi-giá-trị-stop_reason-và-cách-xử-lý), [D6.3 §8](D6.3-Structured-Output-and-Defensive-Parsing#8-xử-lý-stop-reason-trước-khi-parse) |
| **Streaming / SSE** | Nhận response từng phần ngay khi model sinh ra, qua server-sent events (SSE), thay vì chờ cả câu trả lời. Phải ráp các phần lại và không dùng block còn dở. | [2.5 §1](2.5-Streaming-Responses#1-streaming-thay-đổi-gì-ở-response), [D2.1 §4](D2.1-Messages-API-Mechanics#4-streaming) |
| **System prompt** | Chỉ dẫn áp dụng cho cả session, như "hợp đồng hành vi" của model: vai trò, quy tắc, định dạng. Đặt ở tham số `system`, không nằm trong lượt `user`. | [2.2](2.2-Prompting-Craft#system-prompt-hợp-đồng-hành-vi-cho-cả-session), [D2.2 §3](D2.2-Application-Boundary-and-Surface-Behavior#3-system-prompt-user-turn-và-nội-dung-không-tin-cậy) |
| **Usage** | Phần `usage` trong response cho biết số token input, output, ghi cache và đọc cache. Đây là dữ liệu gốc để tính và giảm chi phí. | [D5.3 §1](D5.3-Cost-Diagnosis-and-Optimization#1-đọc-usage-của-một-response) |
| **Vision** | Gửi ảnh (`image` block) hoặc PDF (`document` block) cho model đọc cùng văn bản. | [D2.1 §5](D2.1-Messages-API-Mechanics#5-vision-image-block-và-document-block) |

## 4. Prompting và output

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Citations** | Tính năng để model trích dẫn đúng đoạn trong tài liệu bạn gửi, giúp người đọc kiểm chứng câu trả lời. | [D6.4 §3](D6.4-Grounding-and-Source-Citation#3-tính-năng-citations-document-block) |
| **Defensive parsing** | Parse output của model một cách phòng thủ: kiểm tra stop reason, validate theo schema, xử lý khi output sai thay vì để chương trình lỗi. | [D6.3 §6](D6.3-Structured-Output-and-Defensive-Parsing#6-vì-sao-vẫn-phải-validate), [D6.3 §7](D6.3-Structured-Output-and-Defensive-Parsing#7-parse-phòng-thủ-khi-model-trả-văn-bản-tự-do) |
| **Few-shot / Multi-shot** | Đưa vài ví dụ input và output mẫu vào prompt để model bắt chước. Ví dụ phải đúng tuyệt đối vì model chép cả lỗi. | [1.4 §1](1.4-Prompting-Modes#1-ba-mode), [D6.2 §4](D6.2-Prompt-Revision#4-zero-shot-one-shot-multi-shot) |
| **Grounding** | Buộc câu trả lời dựa vào tài liệu được cung cấp, không dựa vào trí nhớ của model. Thường đi kèm trích dẫn và cho phép trả lời "không tìm thấy". | [D6.4 §1](D6.4-Grounding-and-Source-Citation#1-grounding-bằng-prompt-các-kỹ-thuật-chính-thức), [D6.4 §5](D6.4-Grounding-and-Source-Citation#5-trả-not-found-khi-tài-liệu-không-có-câu-trả-lời) |
| **JSON outputs** | Tính năng structured outputs ép câu trả lời khớp một JSON schema, đặt qua `output_config.format`. | [D6.3 §2](D6.3-Structured-Output-and-Defensive-Parsing#2-json-outputs-với-output_configformat) |
| **Output constraints** | Ràng buộc về hình dạng output ghi trong prompt (độ dài, định dạng, các giá trị được phép). Là lớp phòng thủ cuối trước parser khi không dùng structured outputs. | [2.2](2.2-Prompting-Craft#output-constraints-lớp-phòng-thủ-cuối-trước-parser), [D6.2 §5](D6.2-Prompt-Revision#5-xml-tags-và-output-constraints) |
| **Prefill** | Viết sẵn phần đầu câu trả lời của `assistant` để định hướng output. Từ Claude 4.6 trở đi không còn hỗ trợ (API trả lỗi 400), nên hãy dùng structured outputs. | [D6.3 §9](D6.3-Structured-Output-and-Defensive-Parsing#9-so-sánh-với-prefill-và-json-chỉ-bằng-prompt) |
| **Prompt chaining** | Chia task thành các bước LLM nối tiếp, output của bước trước là input của bước sau. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#1-prompt-chaining) |
| **Strict tool use** | Đặt `strict: true` cho tool để input Claude gửi luôn khớp đúng `input_schema`. | [D6.3 §3](D6.3-Structured-Output-and-Defensive-Parsing#3-strict-tool-use-với-strict-true) |
| **Structured outputs** | Nhóm tính năng để API bảo đảm output khớp schema (JSON outputs và strict tool use), thay vì chỉ "nhờ" bằng prompt. | [2.2 §4](2.2-Prompting-Craft#4-structured-outputs-chuyển-kiểm-soát-output-vào-api), [D6.3 §1](D6.3-Structured-Output-and-Defensive-Parsing#1-bốn-cấp-độ-kiểm-soát-output) |
| **XML tags** | Dùng thẻ như `<document>`, `<examples>` để tách chỉ dẫn khỏi dữ liệu trong prompt, giúp model không nhầm dữ liệu là lệnh. | [2.2](2.2-Prompting-Craft#xml-tags-tách-instruction-khỏi-dữ-liệu), [D6.2 §5](D6.2-Prompt-Revision#5-xml-tags-và-output-constraints) |
| **Zero-shot** | Prompt chỉ có chỉ dẫn, không kèm ví dụ. Rẻ nhất, đủ cho task đơn giản. | [1.4 §1](1.4-Prompting-Modes#1-ba-mode) |

## 5. Context và chi phí

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Compaction** | Nén lịch sử hội thoại dài thành bản tóm tắt để phiên làm việc chạy tiếp. Có ở Claude Code (`/compact`) và ở API (server-side compaction). Chất lượng phụ thuộc vào prompt tóm tắt. | [2.6 §6](2.6-Context-Engineering#6-compaction-chất-lượng-phụ-thuộc-vào-summarizer-prompt), [D6.1 §3](D6.1-Context-Management-for-Long-Running-Sessions#3-compaction-trên-claude-api-ba-cách-và-khi-nào-chọn-cách-nào) |
| **Context bloat** | Context bị phình vì chứa thứ hết giá trị (kết quả tool cũ, file đã đọc xong), làm request đắt hơn và model kém tập trung. | [D6.1 §1](D6.1-Context-Management-for-Long-Running-Sessions#1-bloat-và-drift-vì-sao-context-dài-làm-model-kém-đi) |
| **Context drift** | Trong phiên dài, ràng buộc quan trọng ở đầu phiên dần bị chìm hoặc mất (nhất là sau compaction), khiến model làm lệch yêu cầu. | [D6.1 §1](D6.1-Context-Management-for-Long-Running-Sessions#1-bloat-và-drift-vì-sao-context-dài-làm-model-kém-đi), [D6.1 §10](D6.1-Context-Management-for-Long-Running-Sessions#10-chống-drift-trong-phiên-dài) |
| **Context editing** | Tính năng của API tự xoá những phần context đã hết giá trị, ví dụ kết quả tool cũ, khi context lớn dần. | [D6.1 §4](D6.1-Context-Management-for-Long-Running-Sessions#4-context-editing-xoá-đúng-thứ-đã-hết-giá-trị) |
| **Context engineering** | Chủ động quyết định thứ gì nằm trong context ở mỗi request: chọn, cắt, tóm tắt, cache, để giữ chất lượng và chi phí trong tầm kiểm soát. | [2.6 §3](2.6-Context-Engineering#3-bốn-chiến-lược-giữ-ngân-sách) |
| **Context pollution** | Thông tin không liên quan làm loãng context và làm suy luận kém đi. Một lý do chính để dùng subagent. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#ba-tình-huống-subagent-đáng-giá) |
| **Memory tool** | Tool của Claude API cho phép Claude đọc, ghi file trong thư mục `/memories` để giữ thông tin qua nhiều phiên. Ứng dụng của bạn thực thi các thao tác đó. | [D6.1 §7](D6.1-Context-Management-for-Long-Running-Sessions#7-memory-tool-trạng-thái-sống-sót-qua-nén-và-qua-phiên), [D1.3 §4](D1.3-Agent-Pattern-Diagnosis#4-nhóm-3-memory) |
| **Prompt caching** | Lưu phần đầu (prefix) không đổi của prompt để các request sau đọc lại với giá rẻ hơn nhiều và nhanh hơn. Prefix phải giống hệt từng byte; cache mặc định sống 5 phút. | [2.6 §4](2.6-Context-Engineering#prompt-caching), [D5.3 §4](D5.3-Cost-Diagnosis-and-Optimization#4-prompt-caching-chi-tiết) |
| **RAG** (Retrieval-Augmented Generation) | Tìm các đoạn tài liệu liên quan (bằng embeddings, keyword hoặc kết hợp) rồi đưa vào prompt, thay vì nhồi cả kho tài liệu. | [2.6 §5](2.6-Context-Engineering#5-ghi-chú-về-rag-ba-chỗ-có-thể-hỏng), [D6.4 §7](D6.4-Grounding-and-Source-Citation#7-rag-embeddings-hybrid-search-contextual-retrieval) |
| **Token counting** | Endpoint đếm số token của một request trước khi gửi, để kiểm tra giới hạn và ước lượng chi phí. | [2.6](2.6-Context-Engineering#token-counting) |

## 6. Tool và MCP

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Client tool / Server tool** | Client tool do ứng dụng của bạn thực thi; server tool (như web search) do Anthropic thực thi ngay trong request. | [D8.1 §6](D8.1-Tool-Design-and-Response-Shaping#6-chọn-phía-thực-thi-client-tool-hay-server-tool) |
| **input_schema** | JSON Schema mô tả tham số của một tool. Cùng với `description`, nó quyết định Claude có gọi đúng tool và đúng tham số hay không. | [2.4 §3](2.4-Tool-use-and-Schema-Design#3-schema-anatomy), [D8.1 §2](D8.1-Tool-Design-and-Response-Shaping#2-schema-và-description-khiến-claude-gọi-đúng) |
| **is_error** | Cờ trong `tool_result` báo cho Claude biết tool chạy lỗi, để Claude tự sửa hoặc đổi hướng thay vì coi lỗi là dữ liệu. | [D8.1 §5](D8.1-Tool-Design-and-Response-Shaping#5-xử-lý-lỗi-với-is_error) |
| **MCP** (Model Context Protocol) | Giao thức mở để kết nối Claude với dịch vụ bên ngoài theo một chuẩn chung, thay vì tự viết tích hợp cho từng ứng dụng. | [D8.2 §1](D8.2-MCP-Server-Development-and-Integration#1-mcp-giải-quyết-vấn-đề-gì), [2.4 §6](2.4-Tool-use-and-Schema-Design#6-mcp-khi-người-khác-đã-viết-schema) |
| **MCP host / client / server** | Host là ứng dụng (như Claude Code); client là phần trong host giữ kết nối; server là chương trình cung cấp tool, resource, prompt. | [D8.2 §2](D8.2-MCP-Server-Development-and-Integration#2-kiến-trúc-host-client-server) |
| **MCP primitives** | Ba thứ một MCP server cung cấp: tools (model gọi), resources (dữ liệu ứng dụng đọc), prompts (template người dùng chọn). | [D8.2 §3](D8.2-MCP-Server-Development-and-Integration#3-ba-primitive-tools-resources-prompts) |
| **Response shaping** | Thiết kế kết quả tool trả về ít mà đủ để Claude hành động, tránh trả nguyên khối dữ liệu lớn làm tốn context. | [D8.1 §4](D8.1-Tool-Design-and-Response-Shaping#4-response-shaping-trả-về-ít-mà-đủ-để-hành-động) |
| **stdio / Streamable HTTP** | Hai transport của MCP: stdio cho server chạy như tiến trình cục bộ; Streamable HTTP cho server chạy từ xa qua mạng. | [D8.2 §5](D8.2-MCP-Server-Development-and-Integration#5-transport-stdio-hay-streamable-http) |
| **tool_choice** | Tham số quy định Claude được tự chọn có gọi tool hay không, bắt buộc gọi một tool bất kỳ, gọi đúng một tool, hay không được gọi tool. | [D8.1 §3](D8.1-Tool-Design-and-Response-Shaping#3-tool_choice-và-khi-nào-claude-gọi-tool) |
| **Tool use loop** | Vòng lặp: Claude yêu cầu tool (`tool_use`), ứng dụng chạy tool và gửi `tool_result`, Claude đọc kết quả rồi tiếp tục, tới khi xong. Claude không tự chạy tool. | [2.4 §1](2.4-Tool-use-and-Schema-Design#1-tool-use-loop-claude-không-chạy-tool), [D2.1 §3](D2.1-Messages-API-Mechanics#3-tool-use-loop) |

## 7. Agent

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Agent** | Hệ thống trong đó model tự quyết định bước tiếp theo dựa trên những gì đã thấy. Chỉ nên dùng khi các bước không biết trước được. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#agent) |
| **Agent loop** | Vòng lặp chạy agent: gửi prompt, nhận yêu cầu tool, chạy tool, gửi kết quả, lặp tới khi có câu trả lời cuối. | [D1.2 §6](D1.2-Agent-SDK-Construction-and-Hooks#6-agent-loop-của-sdk) |
| **Agent SDK** | Thư viện Python/TypeScript cho bạn agent loop, built-in tools, permission, hook và subagent giống Claude Code, chạy trong hạ tầng của bạn. | [D1.2 §1](D1.2-Agent-SDK-Construction-and-Hooks#1-agent-sdk-nằm-ở-đâu-trong-bức-tranh) |
| **Agent definition** | Cấu hình một agent trong Agent SDK (options object): model, system prompt, tool được phép, permission mode, giới hạn lượt và ngân sách. | [D1.2 §2](D1.2-Agent-SDK-Construction-and-Hooks#2-agent-definition-options-object) |
| **Claude Managed Agents** | Dịch vụ Anthropic host sẵn harness, sandbox và lưu session cho agent chạy dài. Bạn cấu hình qua API. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#claude-managed-agents-bốn-khối-xây-dựng) |
| **Error tolerance** | Mức sai sót mà một nghiệp vụ chấp nhận được. Mức chịu lỗi thấp thường nghiêng về workflow cố định hơn là agent. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#error-tolerance-biến-số-hay-bị-quên) |
| **Evaluator-optimizer** | Pattern một LLM tạo kết quả, một LLM khác đánh giá theo tiêu chí rõ ràng, lặp tới khi đạt. Cần giới hạn số vòng. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#6-evaluator-optimizer) |
| **Fork** | Kiểu subagent sao chép hội thoại hiện tại của agent cha thay vì bắt đầu với context mới. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#iii-khi-nào-cần-orchestrator-và-subagent) |
| **Harness** | Phần code chạy agent loop quanh model. Các cách xây agent khác nhau chủ yếu ở chỗ ai viết và chạy harness: bạn, một thư viện, hay Anthropic. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#agent-harness-ai-chạy-vòng-lặp), [D1.2 §7](D1.2-Agent-SDK-Construction-and-Hooks#7-custom-loop-và-harness-khi-nào-tự-viết) |
| **Orchestrator-workers** | Pattern một LLM điều phối tự chia việc thành các subtask không biết trước, giao cho worker rồi tổng hợp. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#5-orchestrator-workers) |
| **Parallelization** (sectioning, voting) | Chạy nhiều lần gọi LLM song song. Sectioning chia task thành phần độc lập biết trước; voting chạy cùng một task nhiều lần để lấy kết quả đáng tin hơn. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#3-parallelization--sectioning), [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#4-parallelization--voting) |
| **ResultMessage / subtype** | Message cuối của một lần chạy Agent SDK. `subtype` cho biết kết thúc thế nào (`success`, `error_max_turns`...); chỉ `success` mới có field `result`. | [D1.2 §6](D1.2-Agent-SDK-Construction-and-Hooks#6-agent-loop-của-sdk) |
| **Routing** | Pattern phân loại input rồi chuyển tới prompt hoặc model chuyên biệt cho từng loại. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#2-routing) |
| **Session / Resume** | Session là một phiên agent có lịch sử. Resume là quay lại đúng phiên đó bằng `session_id` để giữ context, thay vì bắt đầu lại từ đầu. | [D1.2 §6](D1.2-Agent-SDK-Construction-and-Hooks#6-agent-loop-của-sdk), [D3.1 §2](D3.1-Claude-Code-Operation#2-session-lưu-quay-lại-rẽ-nhánh) |
| **Subagent** | Agent con chạy trong context riêng, nhận việc từ agent cha và chỉ trả về thông điệp cuối. Dùng để giữ context chính sạch, làm song song hoặc chuyên môn hoá. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#iii-khi-nào-cần-orchestrator-và-subagent), [D1.2 §5](D1.2-Agent-SDK-Construction-and-Hooks#5-subagent-definitions) |
| **Subagent isolation** | Subagent không thấy lịch sử của agent cha, agent cha không thấy các bước trung gian của subagent. Thông tin cần thiết phải nằm trong chuỗi giao việc. | [D1.3 §3](D1.3-Agent-Pattern-Diagnosis#3-nhóm-2-subagent-isolation), [D6.1 §6](D6.1-Context-Management-for-Long-Running-Sessions#6-subagent-isolation-để-việc-dài-nằm-ngoài-context-chính) |
| **Trace** | Bản ghi từng bước của một lần chạy agent: lượt, tool call, kết quả, stop reason. Là nguồn chính để chẩn đoán lỗi. | [D1.3 §1](D1.3-Agent-Pattern-Diagnosis#1-cách-đọc-một-trace), [D4.2 §1](D4.2-Failure-Mode-Diagnosis#1-đọc-trace-theo-thứ-tự-nào) |
| **Workflow** | Hệ thống trong đó code của bạn cố định đường đi của các lần gọi LLM. Dễ dự đoán và rẻ hơn agent. | [D1.1](D1.1-Choosing-an-Agent-Architecture-and-Runtime#workflow) |

## 8. Claude Code

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **CLAUDE.md** | File chỉ dẫn dạng văn bản được nạp vào context ở đầu mỗi session: quy ước dự án, lệnh build, "luôn làm X". Là context, không phải cấu hình được cưỡng chế. | [D2.3 §2](D2.3-Configuration-and-SDLC-Integration#2-claudemd-chỉ-dẫn-dạng-văn-bản-theo-scope), [D3.1 §3](D3.1-Claude-Code-Operation#3-claudemd-thứ-bậc-thứ-tự-nạp-và-cách-kết-hợp) |
| **Headless mode** (`claude -p`) | Chạy Claude Code không tương tác, ví dụ trong CI hoặc script, với output dạng text hoặc JSON. | [D3.1 §6](D3.1-Claude-Code-Operation#6-headless-mode-claude--p-và-stream-json), [D2.3 §9](D2.3-Configuration-and-SDLC-Integration#9-chế-độ-headless-claude--p) |
| **Hook** | Lệnh hoặc callback chạy tự động tại một thời điểm trong vòng đời agent (ví dụ `PreToolUse` trước khi chạy tool). Hook chạy bằng code nên luôn được thực thi, không phụ thuộc model "nhớ". | [D1.2 §8](D1.2-Agent-SDK-Construction-and-Hooks#8-hooks-cơ-chế), [D3.2 §5](D3.2-Claude-Code-Customization-and-Extension#5-hook-trong-claude-code) |
| **Marketplace** | Nơi phân phối plugin để người khác cài vào Claude Code. | [D3.2 §9](D3.2-Claude-Code-Customization-and-Extension#9-marketplace-và-phân-phối) |
| **Permission mode** | Mức giám sát của Claude Code và Agent SDK: `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`. Deny rule vẫn chặn ở mọi mode. | [D3.1 §5](D3.1-Claude-Code-Operation#5-permission-modes) |
| **Permission rule** (allow, ask, deny) | Quy tắc cho phép tự động, hỏi lại, hoặc chặn một tool hay lệnh cụ thể, khai báo trong settings. | [D7.2 §4](D7.2-Deterministic-Guardrails-and-Least-Privilege#4-permission-rule-trong-claude-code), [D1.2 §4](D1.2-Agent-SDK-Construction-and-Hooks#4-quyền-dùng-tool-thứ-tự-đánh-giá) |
| **Plugin** | Gói đóng sẵn skill, slash command, hook, subagent, MCP server để cài và dùng lại ở nhiều dự án. | [D3.2 §8](D3.2-Claude-Code-Customization-and-Extension#8-plugin-đóng-gói-để-dùng-lại) |
| **Scope** (managed, user, project, local) | Cấp áp dụng của settings và CLAUDE.md: từ cả tổ chức tới cá nhân, cả dự án hay chỉ máy bạn. | [D2.3 §1](D2.3-Configuration-and-SDLC-Integration#1-bản-đồ-cấu-hình-hai-trục-scope-và-giai-đoạn), [D3.1 §4](D3.1-Claude-Code-Operation#4-settingsjson-scope-và-độ-ưu-tiên) |
| **settings.json** | File cấu hình Claude Code (quyền, hook, model, biến môi trường) theo từng scope, có thứ tự ưu tiên khi trùng. | [D2.3 §3](D2.3-Configuration-and-SDLC-Integration#3-settingsjson-scope-precedence-và-merge) |
| **Skill** | Gói chỉ dẫn (file `SKILL.md` kèm script, tài liệu) mà Claude tự nạp khi task phù hợp, hoặc người dùng gọi bằng slash command. Mở rộng hiểu biết của Claude. | [D3.2 §4](D3.2-Claude-Code-Customization-and-Extension#4-skill-và-slash-command), [D8.3 §1](D8.3-Capability-Mechanism-Selection#1-bốn-cơ-chế-định-nghĩa-ngắn) |
| **Slash command** | Lệnh bắt đầu bằng `/` trong Claude Code, như `/compact`, `/clear`, hoặc lệnh do skill định nghĩa. | [D3.1 §7](D3.1-Claude-Code-Operation#7-lệnh-built-in), [D6.1 §8](D6.1-Context-Management-for-Long-Running-Sessions#8-claude-code-compact-clear-và-các-lệnh-liên-quan) |

## 9. Eval và chẩn đoán lỗi

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Behavioral check** | Kiểm tra một hành vi cụ thể phải có hoặc không được có (ví dụ không bao giờ hứa hoàn tiền), độc lập với điểm chất lượng tổng. | [D4.1 §7](D4.1-Evaluation-Design#7-capability-eval-regression-eval-và-behavioral-check) |
| **Capability eval** | Eval đo xem hệ thống làm được việc khó tới đâu; tỉ lệ pass ban đầu thường thấp và tăng dần khi cải thiện. | [D4.1 §7](D4.1-Evaluation-Design#7-capability-eval-regression-eval-và-behavioral-check) |
| **Eval** | Bộ kiểm thử có tiêu chí rõ ràng để đo chất lượng output của model trên nhiều trường hợp. Là chuẩn để quyết định đổi prompt, đổi model hay đổi effort. | [D4.1 §1](D4.1-Evaluation-Design#1-eval-là-gì-và-các-thuật-ngữ-cần-thống-nhất) |
| **Failure mode** | Một kiểu lỗi lặp lại có nguyên nhân chung (ví dụ chọn sai tool, bị cắt output, quên ràng buộc). Sửa đúng nguyên nhân thay vì chữa triệu chứng. | [D4.2 §3](D4.2-Failure-Mode-Diagnosis#3-bảng-phân-loại-sáu-failure-mode), [D4.2 §6](D4.2-Failure-Mode-Diagnosis#6-sửa-nguyên-nhân-không-sửa-triệu-chứng) |
| **Golden set** | Tập ví dụ đầu vào kèm đáp án hoặc tiêu chí đúng, đại diện cho dữ liệu thật, dùng làm nền cho eval. | [D4.1 §3](D4.1-Evaluation-Design#3-golden-set-dữ-liệu-quyết-định-eval-đo-cái-gì) |
| **Grader** | Phần chấm điểm một output trong eval: bằng code, bằng LLM, hoặc bằng người. | [D4.1 §4](D4.1-Evaluation-Design#4-ba-loại-grader-và-cách-chọn) |
| **LLM judge** | Dùng một model chấm output của model khác theo rubric. Cần hiệu chỉnh với nhãn của người để tin được. | [D4.1 §5](D4.1-Evaluation-Design#5-thiết-kế-một-llm-judge), [D4.1 §6](D4.1-Evaluation-Design#6-hiệu-chỉnh-llm-judge-với-nhãn-của-người) |
| **Regression eval** | Eval bảo đảm những gì hệ thống từng làm được vẫn làm được sau khi thay đổi; kỳ vọng tỉ lệ pass gần 100%. | [D4.1 §7](D4.1-Evaluation-Design#7-capability-eval-regression-eval-và-behavioral-check) |
| **Success criteria** | Định nghĩa "thế nào là tốt" cụ thể và đo được, viết ra trước khi xây eval. | [D4.1 §2](D4.1-Evaluation-Design#2-success-criteria-định-nghĩa-tốt-trước-khi-đo) |

## 10. Bảo mật

| Thuật ngữ | Nghĩa | Xem chi tiết |
|---|---|---|
| **Admin API key / Developer API key** | Developer key dùng để gọi Claude; Admin key dùng để quản trị tổ chức (thành viên, workspace, key). Không dùng Admin key trong ứng dụng. | [D7.3 §1](D7.3-API-Key-and-Credential-Handling#1-hai-loại-api-key-gọi-claude-và-quản-trị-tổ-chức) |
| **Credential** | Thông tin xác thực như API key, token. Không bao giờ đưa xuống client; gọi API qua proxy phía server và ưu tiên credential ngắn hạn. | [D7.3 §3](D7.3-API-Key-and-Credential-Handling#3-không-bao-giờ-đưa-key-xuống-client-server-side-proxy), [D7.3 §5](D7.3-API-Key-and-Credential-Handling#5-ưu-tiên-credential-ngắn-hạn-cli-sign-in-và-workload-identity-federation) |
| **Data retention / ZDR** | Quy định phía Anthropic lưu dữ liệu request trong bao lâu. ZDR (Zero Data Retention) là chế độ không lưu dữ liệu; không phải tính năng nào cũng đủ điều kiện. | [D2.2 §6](D2.2-Application-Boundary-and-Surface-Behavior#6-phía-dịch-vụ-lưu-gì-data-retention) |
| **Deterministic guardrail** | Rào chắn thực thi bằng code (hook, permission rule, sandbox), luôn chạy giống nhau. Khác với chỉ dẫn trong prompt, thứ model có thể không làm theo. | [D7.2 §1](D7.2-Deterministic-Guardrails-and-Least-Privilege#1-chỉ-dẫn-trong-prompt-không-phải-guardrail), [D7.2 §2](D7.2-Deterministic-Guardrails-and-Least-Privilege#2-mô-hình-guardrail-nhiều-lớp) |
| **Jailbreak** | Người dùng cố tình viết prompt để vượt qua quy tắc an toàn của model hoặc của ứng dụng. | [D7.1 §1](D7.1-Prompt-Injection-and-Jailbreak-Defense#1-hai-threat-model-khác-nhau) |
| **Least privilege** | Chỉ cấp đúng quyền tối thiểu cần cho việc (tool, file, mạng, credential), để nếu agent bị lừa thì thiệt hại cũng nhỏ. | [D7.2 §3](D7.2-Deterministic-Guardrails-and-Least-Privilege#3-least-privilege-cho-tool-filesystem-network-và-credential) |
| **Prompt injection** | Chỉ dẫn độc hại giấu trong dữ liệu model đọc (trang web, email, kết quả tool) nhằm điều khiển model làm việc khác. Khác jailbreak ở chỗ kẻ tấn công không phải người đang chat. | [D7.1 §1](D7.1-Prompt-Injection-and-Jailbreak-Defense#1-hai-threat-model-khác-nhau), [D7.1 §4](D7.1-Prompt-Injection-and-Jailbreak-Defense#4-lớp-cấu-trúc-tách-nội-dung-tin-cậy-khỏi-nội-dung-không-tin-cậy) |
| **Sandbox** | Môi trường cách ly do hệ điều hành thực thi, giới hạn file và mạng mà lệnh của agent truy cập được. | [D7.2 §5](D7.2-Deterministic-Guardrails-and-Least-Privilege#5-sandboxing-ranh-giới-do-hệ-điều-hành-thực-thi) |
| **Workspace** | Nhóm trong tổ chức Claude để tách môi trường (dev, staging, production), mỗi nhóm có key và giới hạn riêng. | [D7.3 §4](D7.3-API-Key-and-Credential-Handling#4-tách-môi-trường-bằng-workspace) |
