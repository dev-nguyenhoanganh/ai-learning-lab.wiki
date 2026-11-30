# Extended Thinking

> Issue: [#41 Extended Thinking](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/41) · Thuộc: Prompting Craft ([#39](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/39)) · **Trạng thái: đang học.** Knowledge note tương ứng: `knowledge-base/fundamentals/extended-thinking.md`.

## Mục tiêu

Bài gồm ba phần chính:

1. **Turning reasoning on**: bật chế độ suy luận.
2. **Calibrating effort**: chọn mức effort phù hợp với độ khó của task.
3. **Reading it back correctly**: xử lý đúng phần reasoning mà API trả về, nhất là khi phải gửi nó lại cho API.

## Vấn đề

Kỹ thuật prompting quyết định Claude tạo ra **cái gì**. Extended thinking quyết định Claude làm **bao nhiêu việc** trước khi trả lời.

| | Prompting | Extended thinking |
|---|---|---|
| Điều khiển | **Nội dung, hình thức** của output | **Lượng suy luận** trước khi ra output |
| Câu hỏi nó trả lời | "Trả lời cái gì, theo format nào?" | "Nghĩ kỹ đến mức nào trước khi trả lời?" |

Có những task model phải giữ nhiều ràng buộc cùng lúc: biến đổi toán học, logic nhiều bước (multi-hop), hay lập kế hoạch cho chuỗi hành động phụ thuộc nhau. Nhớ lại [LLM Fundamentals](LLM-Fundamentals#3-next-token-generation): model sinh từng token và token trước ảnh hưởng token sau. Nếu trả lời ngay, model dễ bỏ sót phụ thuộc. Lượt suy luận là nơi model xử lý chúng **trước khi** viết câu trả lời.

Việc của bạn là quyết định khi nào phần việc thêm đó đáng với chi phí, và xử lý đúng phần reasoning được gửi về.

## 1. Bật thinking

### Request

```json
{
  "model": "claude-opus-5-5",
  "max_tokens": 16000,
  "thinking": { "type": "adaptive", "display": "summarized" },
  "output_config": { "effort": "medium" },
  "messages": [ ... ]
}
```

### `thinking.type`

| Giá trị | Ý nghĩa |
|---|---|
| `"adaptive"` | Cách khuyến nghị. Model tự quyết định cần suy luận bao nhiêu cho từng request |
| `"enabled"` + `budget_tokens` | Cách cũ, **đã deprecated** |
| `"disabled"` | Tắt thinking |

Hành vi mặc định khác nhau theo thế hệ model:

- **Claude 5 trở lên:** thinking bật sẵn, không cần cấu hình.
- **Opus 4.8/4.7/4.6 và Sonnet 4.6:** thinking tắt cho tới khi đặt `type: "adaptive"`.
- `budget_tokens`: model 4.7 trở đi trả lỗi **400** nếu dùng. Ngược lại, model 4.5 trở về trước trả 400 nếu dùng `adaptive`.

## 2. Hiệu chỉnh effort

`output_config.effort` điều chỉnh mức nỗ lực của model.

- Nằm ở **top-level** của request, **không** nằm trong `thinking`.
- Giá trị: `low | medium | high | xhigh | max`. Không phải model nào cũng hỗ trợ `xhigh`/`max`.
- Mặc định là `high` trên hầu hết model, `medium` trên Opus 5.5 và Haiku 5.5.
- Effort là **gợi ý mềm (soft guidance)**. `max_tokens` mới là giới hạn cứng.
- Effort ảnh hưởng đến **mọi** output token: text, tool call và thinking.

### Chọn effort theo task

| Task | Thinking? |
|---|---|
| Xếp lịch cho 6 người với nhiều ràng buộc | Bật, chọn effort theo độ khó |
| Phân loại ticket bug/feature/question | Tắt. Dùng prompt có output constraint (xem [System Prompts, XML, Few-shot, and Output Constraints](System-Prompts-XML-Few-shot-and-Output-Constraints)) |
| Chuyển CSV sang JSON, trích xuất email | Tắt |
| Agent debug: đọc log → sửa → chạy test | Bật, ưu tiên suy luận cho bước lập kế hoạch. Bắt buộc tuân thủ carry-back |

Quy tắc chung:

- **Dùng** cho task suy luận hoặc lập kế hoạch khó, khi trả lời sai thì đắt, và cho agentic loop có nhiều tool call.
- **Không dùng** cho classification, extraction, chuyển đổi format, câu trả lời ngắn mang tính dữ kiện. Với các task này, một prompt có ràng buộc tốt thì rẻ hơn và chính xác không kém.

> **Analogy frontend:** effort giống chọn mức tối ưu khi build (`-O1` hay `-O3`): tốn thêm thời gian để có kết quả tốt hơn, và không phải dự án nào cũng cần mức cao nhất. **Chỗ analogy không đúng:** effort chỉ là gợi ý, model có thể suy luận ít hơn nếu task dễ, và không có gì đảm bảo mỗi request đều có thinking block.

## 3. Đọc kết quả trả về

### Response

```json
{
  "content": [
    { "type": "thinking", "thinking": "Let me break this down...", "signature": "WaUj..." },
    { "type": "text", "text": "Based on my analysis..." }
  ],
  "usage": {
    "input_tokens": 25,
    "output_tokens": 348,
    "output_tokens_details": { "thinking_tokens": 312 }
  }
}
```

Thinking block đứng **trước** text block. Vì vậy:

```ts
// Sai: khi bật thinking, content[0] là thinking block
const answer = res.content[0].text;

// Đúng: lọc theo type
const answer = res.content.filter((b) => b.type === "text").map((b) => b.text).join("");
```

### `thinking.display`

| Giá trị | Ý nghĩa |
|---|---|
| `"summarized"` | Có bản tóm tắt dễ đọc. Mặc định trên Opus/Sonnet 4.6 trở về trước |
| `"omitted"` | Field `thinking` rỗng (`""`), phần suy luận đã mã hóa nằm trong `signature`. Mặc định trên Claude 5.x và Opus 4.7/4.8 |
| `"updates"` | Bản beta, cần header riêng |

### Redacted thinking

`{ "type": "redacted_thinking", "data": "..." }` là một loại block khác, do hệ thống an toàn tạo ra. Nó **không liên quan** đến `display`. Nội dung không đọc được nhưng vẫn phải gửi lại.

Khi model không suy nghĩ ở một request, response không có thinking block nào. Không mức effort nào đảm bảo luôn có thinking block.

### Streaming

Thứ tự event:

1. `content_block_start` (type `thinking`)
2. `thinking_delta`
3. `signature_delta` (gửi một lần, ngay trước `content_block_stop`)
4. Sau đó là các text block, đến qua `text_delta`.

## 4. Carry-back rule trong tool use

Đây là phần dễ gây lỗi nhất khi viết code. Tài liệu Anthropic nêu rõ: khi trả tool result, bạn phải gửi lại các thinking block của assistant message cho API, **đầy đủ và không sửa đổi**.

```text
1. Request:  user message + tools
2. Response: [thinking] [tool_use]
3. Bạn chạy tool
4. Request tiếp theo phải chứa:
     assistant: [thinking (nguyên vẹn, kèm signature)] [tool_use]
     user:      [tool_result]
```

- Sửa, sắp xếp lại hoặc bỏ một phần các block này → lỗi **400**. Áp dụng cả cho `redacted_thinking`.
- Một tool-use loop được tính là **một assistant turn**. Không bật/tắt thinking giữa turn.

Ba mức yêu cầu:

| Mức | Quy tắc |
|---|---|
| **Bắt buộc** | Gửi lại trong cùng một tool-use turn |
| **Khuyến nghị** | Gửi lại toàn bộ qua các turn |
| **Được phép** | Khi không dùng tool, có thể bỏ thinking của các turn trước |

> **Bẫy khi viết code:** lọc bằng `block.type === "thinking"` để giữ thinking block sẽ âm thầm làm rơi `redacted_thinking`. Cách an toàn nhất là gửi lại **nguyên vẹn** mảng `content` của assistant message.

Nếu lo context phình to, hãy dùng các kỹ thuật context engineering. **Không** xóa thinking block.

## 5. Chi phí

- Thinking token được tính giá như output token và được tính vào `max_tokens`.
- Bạn trả tiền cho **toàn bộ** quá trình suy luận, không chỉ phần summary hiển thị. Việc tạo summary không mất thêm phí.
- Chi phí như nhau với mọi giá trị `display`.

## Trade-offs và giới hạn

- Tốn thêm output token và tăng latency.
- Phải tự hiệu chỉnh effort cho từng loại task.
- Phải tuân thủ carry-back trong tool loop.
- Trên Opus 5.5 / Sonnet 5.5 / Fable 5.x, forced tool use (`tool_choice` = `any`/`tool`) bị từ chối với lỗi 400. Ở chế độ `enabled`, `tool_choice` chỉ được là `auto` hoặc `none`.

## Extended thinking trong Claude Code

> **UNVERIFIED:** phần này lấy từ bản tóm tắt trang [model-config](https://code.claude.com/docs/en/model-config), chưa đối chiếu nguyên văn.

- **Chỉnh effort:** `/effort` hoặc cờ `--effort`; biến môi trường `CLAUDE_CODE_EFFORT_LEVEL`; setting `effortLevel` hoặc `modelSettings`.
- **Bật/tắt thinking:** phím `Alt+T` trên Windows; mặc định toàn cục qua setting `alwaysThinkingEnabled`.
- **Xem suy luận:** `Ctrl+O`; `showThinkingSummaries: true` để có summary.
- Từ khóa `ultrathink` trong prompt yêu cầu suy luận sâu hơn cho một lượt.
- Effort mặc định trong Claude Code có thể khác mặc định của API (chưa xác định rõ).

## Hiểu lầm thường gặp

- **"Thinking rỗng nghĩa là model không suy nghĩ."** Sai. Đó là `display: "omitted"`, và bạn vẫn trả tiền cho phần suy luận.
- **"Dùng `budget_tokens` để chỉnh độ sâu."** Sai. Cách này đã deprecated và trả 400 trên model 4.7 trở đi. Dùng `effort`.
- **"`effort` nằm trong `thinking`."** Sai. Nó nằm ở `output_config.effort`.
- **"Tóm tắt hoặc xóa thinking block để tiết kiệm context."** Sai. Request sẽ bị 400.
- **"`display: summarized` thì rẻ hơn."** Sai. Chi phí như nhau.
- **"Effort cao = model mạnh hơn."** Sai. Chọn model là một quyết định riêng.
- **"Lấy câu trả lời bằng `content[0].text`."** Sai. Khi bật thinking, `content[0]` là thinking block.

## Câu hỏi tự kiểm tra

1. Hệ thống của bạn phân loại 50.000 email mỗi ngày thành 5 nhóm. Có nên bật thinking với effort `high` không?
2. Agent của bạn gặp lỗi 400 ở lượt thứ hai của tool loop sau khi bạn thêm bước "lọc chỉ giữ block `thinking` và `tool_use`". Vì sao?
3. Response có thinking block với `"thinking": ""`. Đồng nghiệp kết luận "model không suy luận nên không tốn token thinking". Bạn phản hồi thế nào?
4. Bạn đặt `"thinking": { "type": "adaptive", "effort": "low" }` nhưng không thấy hiệu ứng gì. Sai ở đâu?

<details>
<summary>Đáp án gợi ý</summary>

1. Không. Đây là classification. Một prompt có output constraint là đủ, rẻ hơn và nhanh hơn. Thinking với effort `high` nhân với 50.000 request là chi phí rất lớn mà không cải thiện độ chính xác.
2. Bộ lọc đã làm rơi `redacted_thinking` (hoặc làm sai thứ tự block). Carry-back yêu cầu gửi lại thinking block đầy đủ và không sửa đổi. Hãy gửi lại nguyên mảng `content` của assistant message.
3. Chuỗi rỗng là do `display: "omitted"`. Phần suy luận vẫn diễn ra (đã mã hóa trong `signature`) và vẫn được tính phí. Hãy kiểm tra `usage.output_tokens_details.thinking_tokens`.
4. `effort` không nằm trong `thinking`. Phải đặt ở top-level: `"output_config": { "effort": "low" }`.

</details>

## Nguồn

- Bài học "Extended Thinking" trên Anthropic Partner Academy (khóa CCDV-F); ghi chú trong issue [#41](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/41).
- [Extended thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)
- [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)
- [Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Thinking steering and cost](https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost)
- [Claude Code model config](https://code.claude.com/docs/en/model-config) (chỉ có bản tóm tắt, UNVERIFIED)
- Truy cập: 2026-11-30.
