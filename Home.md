# AI Learning Lab Wiki

Wiki này tổng hợp các bài học trong quá trình ôn thi **Claude Certified Developer – Foundations (CCDV-F)** và học AI engineering. Mỗi trang ứng với một GitHub Issue bài học. Trang được viết lại thành bài học hoàn chỉnh từ ghi chú trong issue.

> **Phạm vi thi chính thức:** chỉ lấy theo Exam Guide của Anthropic (v1.1). Wiki là tài liệu học, không phải nguồn xác định phạm vi thi. Xem `certification/claude-developer-foundations/exam-blueprint.md` trong repo.

## Danh sách bài học

### Module 1: MSO Foundations (#49)

> Before you write a line of code against Claude, it helps to know what the words mean.

Module mở đầu khóa Developer: nền tảng về model và kỹ thuật mà các module sau mặc định là bạn đã có.

**1. Orientation** ([#50](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/50)). Sau module này, bạn có thể:

1. Giải thích **token**, **context window** như một ngân sách cố định, vì sao **sampling** làm output thay đổi, và **non-determinism** ảnh hưởng thế nào tới testing và eval.
2. Mô tả **Claude model family** và các capability tier; phân biệt **chọn model** với **bật reasoning mode**.
3. Chọn giữa **zero-shot, one-shot, multi-shot** prompting và cân trade-off chi phí/chất lượng của ví dụ.
4. Mô tả cách truy cập Claude: **SDK vs raw REST**, **synchronous vs streaming**, và pattern **asynchronous** cho khối lượng lớn.

| Bài | Issue | Trạng thái |
|---|---|---|
| 2. How LLMs Behave → [LLM Fundamentals](LLM-Fundamentals) (đã gộp) | [#51](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/51) | Đang học |
| 3. [Models & Reasoning](Models-and-Reasoning) | [#52](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/52) | Đang học |
| 4. [Prompting Modes](Prompting-Modes) | [#53](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/53) | Đang học |
| 5. [Technical Substrate](Technical-Substrate) | [#54](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/54) | Đang học |
| 6. Module Wrap-up | [#55](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/55) | TBD |

### Nền tảng (D5. Model Selection and Optimization, #1)

| Bài | Issue | Trạng thái |
|---|---|---|
| [LLM Fundamentals](LLM-Fundamentals) | [#2](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/2) | Đã học |

### D1. Agents and Workflows (#26, #34)

| Bài | Issue | Trạng thái |
|---|---|---|
| [Agent Architecture](Agent-Architecture) | [#27](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/27) | Đã học |
| [Agent Construction with Claude](Agent-Construction-with-Claude) | [#28](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/28) | Đã học |
| [Agent Patterns and Frameworks](Agent-Patterns-and-Frameworks) | [#29](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/29) | Đang học |
| [1.1. Choosing an Agent Architecture and Runtime](Choosing-an-Agent-Architecture-and-Runtime) | [#35](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/35) | Đã học |

### Prompting Craft (#39)

| Bài | Issue | Trạng thái |
|---|---|---|
| [System Prompts, XML, Few-shot, and Output Constraints](System-Prompts-XML-Few-shot-and-Output-Constraints) | [#40](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/40) | Đã học |
| [Extended Thinking](Extended-Thinking) | [#41](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/41) | Đang học |

## Cách đọc một trang

Trang nào cũng có cấu trúc giống nhau:

1. **Mục tiêu**: sau bài học, bạn làm được gì.
2. **Vấn đề**: khái niệm sinh ra để giải quyết điều gì.
3. **Nội dung chính**: giải thích từ nguyên lý, có ví dụ.
4. **Khi nào dùng / không dùng** và **trade-offs**.
5. **Hiểu lầm thường gặp**.
6. **Câu hỏi tự kiểm tra**: đáp án nằm trong phần thu gọn, hãy tự trả lời trước khi mở.
7. **Nguồn**: ghi rõ đâu là tài liệu chính thức, đâu là ghi chú khóa học, đâu là kiến thức chung.

Các nhãn dùng trong wiki:

- **UNVERIFIED**: chưa đối chiếu với tài liệu chính thức của Anthropic.
- **TBD**: nội dung chưa được học hoặc chưa có nguồn.
