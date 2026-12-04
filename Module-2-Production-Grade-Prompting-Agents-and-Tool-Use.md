> [!Note]
> Build your first production integration on Claude, with reliable prompts, tools, context management, and agent loops. <br/>
> Writing code that uses Claude is different from using Claude to write code. 

Module này đi từ việc dùng Claude tương tác (gõ prompt, đọc, chỉnh) sang **tích hợp Claude bằng code**: tool schema, context management, agent loop, xử lý output tin cậy và deploy production. Mỗi bài nhắm một failure mode hay bị bỏ qua lúc dev nhưng tốn nhiều công sửa về sau.

## 2.1 Orientation

### "The build"

Toàn module xoay quanh một bài toán: **một integration chạy tốt lúc dev phải trụ được trên production.**

| Lúc dev | Trên production |
|---|---|
| Prompt trông ổn | Input chưa từng test |
| Tool call chạy được | Tool output lớn hơn nhiều |
| Session ngắn | Session dài, memory qua nhiều lượt |
| Input test dễ quản lý | Stream bị ngắt, ràng buộc chi phí/latency chặt hơn |
| | Hành động có thể không hoàn tác được |

Module dạy **quyết định triển khai nào ngăn failure nào**, trước khi failure xuất hiện.

### Mục tiêu

Sau module này, bạn có thể:

1. Viết prompt production bằng system prompt, XML tags, few-shot, output constraints; chẩn đoán vì sao prompt chưa đạt khi kết quả đầu tiên trượt.
2. Quyết định khi nào bật extended thinking, chỉnh effort, xử lý đúng thinking block qua các lượt tool-use.
3. Định nghĩa tool schema để Claude chọn đúng, dựng tool-use loop, xử lý message block nhiều lượt, phân biệt single tool call với parallel calls.
4. Consume streamed response, ghép event thành content block hoàn chỉnh, phục hồi khi stream bị ngắt giữa chừng.
5. Áp dụng context engineering (quản lý context window, compaction, clear history giữa các task, subagent handoff) để giữ session nhiều lượt trong ngân sách mà không mất tính liên tục.
6. Xây production agent: chọn workflow hay agent, nối tool và context thành loop, chọn wiring path theo ràng buộc deploy, thêm Human-in-the-loop (HITL) checkpoint cho hành động không hoàn tác được.
7. Quản lý agent memory qua nhiều session bằng persistent storage và chọn đúng memory scope, để state tồn tại qua các lượt mà không làm phình chi phí context.
8. Gửi ảnh và PDF với đúng message block, dùng Files API cho asset tái sử dụng, dùng Message Batches API cho workload lớn chạy bất đồng bộ.

**Đối tượng:** developer đã quen viết code, muốn đưa prototype lên production. Module không dạy lập trình cơ bản, và không nói về dùng Claude trong cửa sổ chat.

## Bài học

| Bài | Mục tiêu | Issue | Trạng thái |
|---|---|---|---|
| 2.1 Orientation | (phần trên) | [#60](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/60) | Đã học |
| [2.2 Prompting Craft](2.2-Prompting-Craft) | 1 | [#40](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/40) | Đã học |
| [2.3 Extended Thinking](2.3-Extended-Thinking) | 2 | [#41](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/41) | Đang học |
| [2.4 Tool-use and Schema Design](2.4-Tool-use-and-Schema-Design) | 3 | [#61](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/61) | Đang học |
| [2.5 Streaming Responses](2.5-Streaming-Responses) | 4 | [#62](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/62) | Đang học |
| [2.6 Context Engineering](2.6-Context-Engineering) | 5 | [#63](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/63) | Đang học |
| 2.7 Agent Construction | 6 | [#64](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/64) | TBD |
| 2.8 Agent Memory | 7 | [#65](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/65) | TBD |
| 2.9 Cumulative debug task | | [#66](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/66) | TBD |
| 2.10 Multimodal and Batch Ingestion | 8 | [#67](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/67) | TBD |
| 2.11 Module Wrap-up | | [#68](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/68) | TBD |

Nội dung của các trang Agent cũ đã được gộp vào phần ôn thi [D1.1 Choosing an Agent Architecture and Runtime](D1.1-Choosing-an-Agent-Architecture-and-Runtime) và [D1.2 Agent SDK Construction and Hooks](D1.2-Agent-SDK-Construction-and-Hooks). Bài 2.7 Agent Construction sẽ dựa trên hai trang này khi học tới.

## 2.11 Module Wrap-up

TBD: chưa có nội dung bài Wrap-up.

## Nguồn

- Khóa Developer Foundations (Anthropic), Module 2: Production-Grade Prompting, Agents & Tool Use; issue [#39](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/39).
- Phạm vi thi chính thức chỉ lấy theo Exam Guide v1.1 (`certification/claude-developer-foundations/exam-blueprint.md`), không theo danh sách bài của khóa học.
