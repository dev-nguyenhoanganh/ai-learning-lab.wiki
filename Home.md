Wiki này tổng hợp các bài học của khóa **Claude Developer Foundations** (Anthropic) trong quá trình ôn thi **Claude Certified Developer – Foundations (CCDV-F)**. Wiki được tổ chức theo 5 module của khóa học; mỗi bài là một trang, ứng với một GitHub Issue.

> **Phạm vi thi chính thức:** chỉ lấy theo Exam Guide của Anthropic (v1.1). Wiki là tài liệu học, không phải nguồn xác định phạm vi thi. Xem `certification/claude-developer-foundations/exam-blueprint.md` trong repo.

## Các module

### [Module 1: MSO Foundations](Module-1-MSO-Foundations)

Learn the model fundamentals and technical foundations the rest of the Developer Foundations course builds on.

| Bài | Issue | Trạng thái |
|---|---|---|
| 1.1 Orientation (trong trang module) | [#50](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/50) | Đã học |
| [1.2 How LLMs Behave](1.2-How-LLMs-Behave) | [#51](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/51) | Đang học |
| [1.3 Models & Reasoning](1.3-Models-and-Reasoning) | [#52](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/52) | Đang học |
| [1.4 Prompting Modes](1.4-Prompting-Modes) | [#53](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/53) | Đang học |
| [1.5 Technical Substrate](1.5-Technical-Substrate) | [#54](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/54) | Đang học |
| 1.6 Module Wrap-up | [#55](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/55) | TBD |

### [Module 2: Production-Grade Prompting, Agents & Tool Use](Module-2-Production-Grade-Prompting-Agents-and-Tool-Use)

Build your first production integration on Claude, with reliable prompts, tools, context management, and agent loops.

| Bài | Issue | Trạng thái |
|---|---|---|
| 2.1 Orientation (trong trang module) | [#60](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/60) | Đã học |
| [2.2 Prompting Craft](2.2-Prompting-Craft) | [#40](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/40) | Đã học |
| [2.3 Extended Thinking](2.3-Extended-Thinking) | [#41](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/41) | Đang học |
| [2.4 Tool-use and Schema Design](2.4-Tool-use-and-Schema-Design) | [#61](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/61) | Đang học |
| [2.5 Streaming Responses](2.5-Streaming-Responses) | [#62](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/62) | Đang học |
| [2.6 Context Engineering](2.6-Context-Engineering) | [#63](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/63) | Đang học |
| 2.7 – 2.11 | [#64](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/64) – [#68](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/68) | TBD |

### Module 3: Claude Code, MCP & Integration

Learn to make a working Claude integration configurable, shareable, and safe to connect to real systems.

TBD: chưa có danh sách bài.

### Module 4: Production Engineering, Evals & Security

Learn to take an agent that works in development and prove it holds up under real production traffic.

TBD: chưa có danh sách bài.

### Module 5: Accelerators & IP Contribution

Package a build that works into one that survives reuse, review, and deployment beyond the engagement that created it.

TBD: chưa có danh sách bài.

### Chưa xếp module

Các trang viết theo domain D1 của đề thi trước khi wiki theo cấu trúc khóa học. Sẽ được gộp vào **2.7 Agent Construction** khi học tới, rồi xoá.

| Trang | Issue |
|---|---|
| [Agent Architecture](Agent-Architecture) | [#27](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/27) |
| [Agent Construction with Claude](Agent-Construction-with-Claude) | [#28](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/28) |
| [Agent Patterns and Frameworks](Agent-Patterns-and-Frameworks) | [#29](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/29) |
| [Choosing an Agent Architecture and Runtime](Choosing-an-Agent-Architecture-and-Runtime) | [#35](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/35) |

## Quy ước

- **Tên trang:** `<module>.<bài> <Tên bài>`, ví dụ `1.2 How LLMs Behave`. Orientation và Wrap-up nằm trong trang tổng quan của module.
- **Đầu trang:** không có H1 (wiki đã hiển thị tên trang). Link issue, module và knowledge note nằm ở phần **Nguồn** cuối trang.

Trang bài học có cấu trúc giống nhau:

1. **Mục tiêu**: sau bài học, bạn làm được gì.
2. **Vấn đề**: khái niệm sinh ra để giải quyết điều gì.
3. **Nội dung chính**: giải thích từ nguyên lý, có ví dụ.
4. **Khi nào dùng / không dùng** và **trade-offs**.
5. **Hiểu lầm thường gặp**.
6. **Câu hỏi tự kiểm tra**: đáp án nằm trong phần thu gọn, hãy tự trả lời trước khi mở.
7. **Nguồn**: ghi rõ đâu là tài liệu chính thức, đâu là ghi chú khóa học, đâu là kiến thức chung.

Các nhãn:

- **UNVERIFIED**: chưa đối chiếu với tài liệu chính thức của Anthropic.
- **TBD**: nội dung chưa được học hoặc chưa có nguồn.
