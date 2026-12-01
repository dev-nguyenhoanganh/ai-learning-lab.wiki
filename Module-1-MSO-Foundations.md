> [!NOTE]
> Learn the model fundamentals and technical foundations the rest of the Developer Foundations course builds on.
> Before you write a line of code against Claude, it helps to know what the words mean. 

Module mở đầu này giới thiệu nền tảng về model và kỹ thuật mà các module sau mặc định là bạn đã có.

## 1.1 Orientation

Sau module này, bạn có thể:

1. Giải thích **token** là gì, **context window** hoạt động như một ngân sách cố định ra sao, vì sao **sampling** làm output thay đổi, và **non-determinism** ảnh hưởng thế nào đến testing và eval.
2. Mô tả **Claude model family** và các capability tier; phân biệt **chọn model** với **bật reasoning mode** như extended thinking.
3. Chọn giữa **zero-shot, one-shot, multi-shot** prompting và cân nhắc trade-off chi phí/chất lượng khi thêm ví dụ.
4. Mô tả cách developer truy cập Claude: **SDK vs raw REST**, **synchronous vs streaming**, và các pattern **asynchronous** cho khối lượng lớn.

> Ghi chú khóa học: nội dung mang tính giáo dục; sản phẩm thay đổi nhanh, luôn đối chiếu lại với tài liệu chính thức của Anthropic.

## Bài học

| Bài | Mục tiêu | Issue | Trạng thái |
|---|---|---|---|
| 1.1 Orientation | (phần trên) | [#50](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/50) | Đã học |
| [1.2 How LLMs Behave](1.2-How-LLMs-Behave) | 1 | [#51](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/51) | Đang học |
| [1.3 Models & Reasoning](1.3-Models-and-Reasoning) | 2 | [#52](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/52) | Đang học |
| [1.4 Prompting Modes](1.4-Prompting-Modes) | 3 | [#53](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/53) | Đang học |
| [1.5 Technical Substrate](1.5-Technical-Substrate) | 4 | [#54](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/54) | Đang học |
| 1.6 Module Wrap-up | | [#55](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/55) | TBD |

## 1.6 Module Wrap-up

TBD: chưa có nội dung bài Wrap-up. Khi học xong, phần này sẽ gồm takeaways của các bài 1.2–1.5, tự kiểm tra theo 4 mục tiêu ở trên, misconceptions và open questions.

## Nguồn

- Khóa Developer Foundations (Anthropic), Module 1: MSO Foundations; issue [#49](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/49).
- Phạm vi thi chính thức chỉ lấy theo Exam Guide v1.1 (`certification/claude-developer-foundations/exam-blueprint.md`), không theo danh sách bài của khóa học.
