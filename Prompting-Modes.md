# Prompting Modes

> Issue: [#53 Prompting Modes](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/53) · Thuộc: Module 1: MSO Foundations ([#49](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/49)) · Knowledge note: `knowledge-base/fundamentals/prompting-modes.md`

## Mục tiêu

Sau bài này, bạn có thể:

- Phân biệt **zero-shot**, **one-shot** và **multi-shot (few-shot)** prompting.
- Chọn mode dựa trên trade-off giữa **chất lượng** và **chi phí token**.
- Giải thích vì sao **prompting mode** và **model choice** nên được quyết định cùng nhau.

## Vấn đề

Bạn mô tả rất kỹ format output mong muốn, nhưng model vẫn trả sai casing, thiếu một field, hoặc xử lý sai một edge case. Bạn viết thêm một đoạn instruction, rồi thêm đoạn nữa. Prompt dài ra mà lỗi không hết. Thường cách nhanh hơn là **cho model xem một ví dụ đúng**.

## 1. Ba mode

"Mode" ở đây không nói về cách bạn *diễn đạt* prompt, mà về **số ví dụ mẫu (worked examples)** bạn đặt trong prompt.

| Mode | Prompt chứa | Ví dụ |
|---|---|---|
| **Zero-shot** | Chỉ instruction | "Phân loại ticket sau thành `bug`, `feature` hoặc `question`." |
| **One-shot** | Instruction + **1** cặp input → output | Thêm: `Input: "App crash khi login" → Output: bug` |
| **Multi-shot** (few-shot) | Instruction + **nhiều** cặp | Thêm 3–5 cặp, phủ các trường hợp khác nhau |

Ví dụ multi-shot, dùng XML tags để tách ví dụ khỏi input thật (xem [System Prompts, XML, Few-shot, and Output Constraints](System-Prompts-XML-Few-shot-and-Output-Constraints)):

```xml
Chuẩn hóa tên sản phẩm thành dạng kebab-case, bỏ dung lượng.

<examples>
  <example><input>iPhone 15 Pro Max 256GB</input><output>iphone-15-pro-max</output></example>
  <example><input>Galaxy S24 Ultra (512 GB)</input><output>galaxy-s24-ultra</output></example>
  <example><input>Pixel 9</input><output>pixel-9</output></example>
</examples>

<input>MacBook Air M3 13" 512GB</input>
```

**Ví dụ không phải training data.** Model không được "huấn luyện lại". Ví dụ chỉ nằm trong prompt của request đó và cho model thấy **chính xác hình dạng** câu trả lời, điều mà mô tả bằng lời thường không chốt được (ví dụ: dấu `"` bị bỏ hay giữ? `M3` viết thường hay hoa?).

> **Analogy frontend:** mô tả bằng lời giống đưa người khác một spec viết tay; ví dụ giống đưa một Storybook story hoặc snapshot. **Chỗ analogy không đúng:** snapshot là kỳ vọng chính xác để so, còn ví dụ trong prompt chỉ là gợi ý mạnh; model vẫn có thể lệch, nên vẫn cần eval.

## 2. Trade-off chi phí và chất lượng

Mỗi ví dụ:

- tốn token ở **mọi** call (không chỉ một lần), và
- chiếm một phần **context budget** (xem [LLM Fundamentals](LLM-Fundamentals#4-context-window)).

| Dùng | Khi |
|---|---|
| **Zero-shot** | Task đơn giản, output shape hiển nhiên |
| **One-shot / multi-shot** | Output có cấu trúc, casing hoặc edge case cụ thể mà mô tả cứ bị bỏ sót |

Kinh nghiệm thực tế: **một hai ví dụ đúng thường sửa lỗi nhanh hơn thêm một đoạn instruction.** Nguyên tắc chung (Module 2 nhắc lại): thêm **lượng prompt nhỏ nhất** cho kết quả ổn định.

Ước lượng nhanh chi phí: 5 ví dụ × 60 token = 300 token thêm mỗi call. Với 1 triệu call/tháng là 300 triệu input token. Prompt caching có thể giảm chi phí phần prefix cố định này, nhưng chúng vẫn chiếm context.

### Mẹo khi chọn ví dụ (kiến thức chung về prompting)

- Ví dụ nên **đa dạng**, phủ các edge case thật sự gây lỗi, không phải 5 biến thể của cùng một trường hợp dễ.
- Ví dụ phải **đúng tuyệt đối**: model bắt chước cả lỗi trong ví dụ.
- Tránh để mọi ví dụ có chung một đặc điểm ngẫu nhiên (cùng độ dài, cùng nhãn), vì model có thể học nhầm đặc điểm đó.

## 3. Mode tương tác với model choice

Hai đòn bẩy liên quan nhau:

- Model **mạnh hơn** thường làm được **zero-shot** việc mà model **nhỏ hơn** cần vài ví dụ.
- Ngược lại, **thêm ví dụ có thể cho phép dùng model rẻ hơn**.

Quyết định cùng lúc:

```text
Bắt đầu: model đơn giản nhất + ít ví dụ nhất
   │
   └─ Chạy eval ─► chưa đạt? ─► thêm ví dụ HOẶC lên model mạnh hơn
                                (thử cái nào rẻ hơn trước, đo lại)
```

Xem thêm [Models & Reasoning](Models-and-Reasoning) về chọn tier.

## Trade-offs và giới hạn

- Ví dụ làm prompt dài hơn ở mọi call.
- Ví dụ có thể làm model **bắt chước quá mức** (copy cả nội dung, không chỉ format).
- Nếu chỉ cần JSON đúng schema, **structured outputs** (`output_config.format`) đảm bảo schema chắc chắn hơn ví dụ; ví dụ hữu ích hơn cho phần "phong cách" và edge case mà schema không diễn đạt được.

## Hiểu lầm thường gặp

- **"Few-shot là fine-tuning."** Sai. Ví dụ chỉ nằm trong prompt của request đó; model không thay đổi.
- **"Càng nhiều ví dụ càng tốt."** Không hẳn. Mỗi ví dụ tốn token mọi call; thêm khi eval cho thấy cần.
- **"Prompt chưa chạy đúng thì viết thêm instruction."** Thường một ví dụ đúng hiệu quả hơn.
- **"Model mạnh luôn không cần ví dụ."** Không chắc; với format lạ hoặc quy ước nội bộ, ví dụ vẫn giúp.

## Câu hỏi tự kiểm tra

1. Prompt zero-shot trích ngày tháng trả về lúc `2026-11-30`, lúc `30/11/2026`. Bạn đã thêm câu "dùng ISO 8601" mà vẫn lệch. Bước tiếp theo?
2. Một pipeline gửi 8 ví dụ, mỗi ví dụ ~200 token, cho 2 triệu request/tháng. Sếp hỏi sao bill input cao. Bạn đề xuất kiểm tra gì?
3. Haiku zero-shot đạt 85%, Sonnet zero-shot đạt 95%, Haiku 3-shot đạt 94%. Ngưỡng là 93%. Chọn gì?

<details>
<summary>Đáp án gợi ý</summary>

1. Thêm một hai ví dụ input → output với đúng format ISO, đặt trong `<examples>`. Nếu output là JSON, cân nhắc structured outputs với schema có pattern.
2. 8 × 200 = 1.600 token thêm mỗi request, tức ~3,2 tỷ token/tháng. Kiểm tra: số ví dụ tối thiểu mà eval vẫn đạt; bật prompt caching cho phần prefix cố định; xem có thể dùng structured outputs thay một phần ví dụ không.
3. Haiku 3-shot: đạt ngưỡng, rẻ hơn Sonnet nhiều kể cả khi cộng token của 3 ví dụ. Xác nhận bằng cách tính chi phí thực tế mỗi request ở cả hai cấu hình.

</details>

## Nguồn

- Bài "Prompting Modes", Module 1: MSO Foundations (khóa Developer, Anthropic); ghi chú trong issue [#53](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/53).
- [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview) (Anthropic). Truy cập: 2026-11-30.
- Phần "Mẹo khi chọn ví dụ" và phép tính chi phí: kiến thức chung, không trích từ tài liệu Anthropic.
