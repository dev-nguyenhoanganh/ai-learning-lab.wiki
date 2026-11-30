# Models & Reasoning

> Issue: [#52 Models & Reasoning](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/52) · Thuộc: Module 1: MSO Foundations ([#49](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/49)) · Knowledge note: `knowledge-base/fundamentals/claude-model-family.md`

## Mục tiêu

Sau bài này, bạn có thể:

- Mô tả **Claude model family** và bốn capability tier: Fable, Opus, Sonnet, Haiku.
- Áp dụng quy tắc chọn tier mặc định: bắt đầu từ Sonnet, đổi tier **chỉ khi eval cho thấy cần**.
- Phân biệt **chọn model** với **bật reasoning mode** (adaptive thinking + effort), và giải thích vì sao hai đòn bẩy này độc lập.

## Vấn đề

Khi bắt đầu một tính năng, câu hỏi đầu tiên thường là "dùng model nào?". Câu hỏi thứ hai, hay bị nhập làm một với câu đầu, là "model có cần nghĩ kỹ trước khi trả lời không?". Gộp hai câu hỏi dẫn tới hai lỗi đối xứng: dùng model đắt nhất cho mọi thứ "cho chắc", hoặc nghĩ rằng tăng effort là "nâng cấp model". Bài này tách chúng ra.

## 1. Claude model family

Mỗi tier là một trade-off giữa **cost**, **latency** và **capability**:

| Tier | Vai trò | Model hiện tại (2026-11) |
|---|---|---|
| **Fable** | Mạnh nhất: reasoning, coding, agentic work đòi hỏi cao nhất, khi trí tuệ tối đa là ưu tiên | `claude-fable-5-2` |
| **Opus** | Việc khó vượt tầm Sonnet | `claude-opus-5-5` |
| **Sonnet** | Mặc định cân bằng cho phần lớn workload production | `claude-sonnet-5-5` |
| **Haiku** | Nhanh và rẻ, cho task nằm trong năng lực của nó | `claude-haiku-5-5` |

Giá tham khảo (input / output, USD mỗi 1M token): Fable 5.2 $8/$40 · Opus 5.5 $4/$20 · Sonnet 5.5 $2/$10 · Haiku 5.5 $0.10/$0.50. Ngoài ra có **Claude Mythos** (cùng năng lực với Fable, chỉ cho tổ chức được xác minh); khóa học không nhắc tới tier này.

> Danh sách model và giá thay đổi nhanh. Đây là ảnh chụp lúc viết, không phải thứ để học thuộc. Lúc build, tra [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview) hoặc Models API.

### Quy tắc chọn tier mặc định

```text
Bắt đầu: Sonnet
   │
   ├─ Eval cho thấy chưa đạt quality bar  ──►  lên Opus, rồi Fable nếu vẫn chưa đạt
   │
   └─ Eval cho thấy Haiku giảm chất lượng ở mức chấp nhận được  ──►  xuống Haiku
```

Điểm mấu chốt: **mọi lần đổi tier đều do eval quyết định**, không do cảm giác. "Task này có vẻ khó" chưa phải lý do lên tier.

> **Analogy frontend:** giống chọn kích thước instance cho server. Bạn không mặc định thuê máy lớn nhất; bạn đo tải rồi scale. **Chỗ analogy không đúng:** máy lớn hơn chỉ chạy nhanh hơn cùng một code, còn model lớn hơn có thể cho **kết quả khác** (tốt hơn ở task khó, đôi khi không khác gì ở task dễ).

## 2. Reasoning mode là một setting riêng

Chọn model là một quyết định. Model **có suy luận trước khi trả lời không, và bao nhiêu** là một quyết định khác, đặt **theo từng request**.

Trên model hiện tại, reasoning mode là **adaptive thinking**:

- Model tự quyết **khi nào** và **bao nhiêu** để nghĩ.
- Bạn điều chỉnh độ sâu bằng **effort** (`output_config.effort`: `low | medium | high | xhigh | max`), **không** bằng một token budget cố định.
- `budget_tokens` (cách cũ) đã deprecated và trả **400** trên các model mới nhất.
- Thinking content **bị omit mặc định** trên model mới nhất; muốn hiển thị thì đặt `display: "summarized"`.

Reasoning **đáng tiền** với bài toán khó, nhiều bước. Nó **lãng phí** với lookup và classification.

### Mặc định khác nhau theo model

Khóa học nói "một model mạnh với reasoning tắt thì nhanh và trực tiếp". Điều này đúng về khái niệm, nhưng trên một số model mới nhất, **không tắt được thinking**:

| Model | Thinking mặc định | Tắt được không? | Effort mặc định |
|---|---|---|---|
| Fable 5.x | Luôn bật | Không (`disabled` → 400) | `high` |
| Opus 5.5 | Bật (adaptive) | Không (`disabled` → 400 ở mọi effort) | **`medium`** |
| Sonnet 5.5 | Bật (adaptive) | Không qua `disabled` (400); dùng `{type: "between_tools"}` ở effort `high` trở xuống | `high` |
| Haiku 5.5 | Bật (adaptive) | Có, chỉ ở effort `high` trở xuống | **`medium`** |
| Opus 4.8 / 4.7 | **Tắt** cho tới khi đặt `adaptive` | Có | `high` |

Trên các model không tắt được thinking, "giảm reasoning" nghĩa là **hạ effort** (ví dụ `low`). Chi tiết cơ chế bật thinking và xử lý thinking block: xem [Extended Thinking](Extended-Thinking).

## 3. Hai đòn bẩy kết hợp

Vì độc lập, mỗi đòn bẩy đặt riêng được:

|  | Effort thấp | Effort cao |
|---|---|---|
| **Model nhỏ** (Haiku) | Rẻ, nhanh nhất. Classification, extraction | Tốn thêm token để nghĩ; thử khi task hơi khó nhưng vẫn muốn giá Haiku |
| **Model lớn** (Opus, Fable) | Nhanh, trực tiếp, nhưng giá/token cao | Task khó nhất: lập kế hoạch nhiều bước, debug, agentic coding |

Tài liệu Anthropic còn gợi ý một điều đáng nhớ: trước khi dựng "cascade" nhiều model, hãy đo phương án đơn giản hơn là **model mạnh nhất ở effort thấp hơn**. Trên model mới, effort thấp thường bằng hoặc hơn model thế hệ trước ở effort cao.

Module 2 dạy cơ chế bật reasoning và xử lý thinking block. Module 4 bàn việc chọn model theo cost, latency và quality.

## Khi nào dùng / không dùng

| Tình huống | Gợi ý |
|---|---|
| Tính năng mới, chưa có eval | Sonnet, effort mặc định. Viết eval trước khi đổi gì |
| Phân loại 50.000 ticket/ngày | Thử Haiku, effort `low`; giữ nếu eval đạt |
| Agent sửa bug nhiều bước | Model mạnh, effort `high`/`xhigh` |
| Tra cứu một dữ kiện có sẵn trong context | Không cần reasoning sâu; effort `low` |

## Trade-offs và giới hạn

- Tier cao hơn: chất lượng cao hơn ở task khó, nhưng giá/token và latency cao hơn.
- Effort cao hơn: tốn output token và latency; không làm model "thông minh hơn" ở task dễ.
- Đổi model (kể cả lên bản mới cùng tier) có thể đổi hành vi: cần **regression eval** trước khi đổi.

## Hiểu lầm thường gặp

- **"Effort cao = model mạnh hơn."** Sai. Effort chỉ đổi lượng suy luận của *cùng* model.
- **"Cứ dùng tier cao nhất cho chắc."** Sai. Chi phí tăng nhiều lần mà task dễ không cải thiện. Đổi tier phải dựa vào eval.
- **"Tắt thinking bằng `{type: \"disabled\"}` trên mọi model."** Sai. Opus 5.5, Sonnet 5.5, Fable trả 400; hạ effort thay vào đó.
- **"Thinking rỗng trong response nghĩa là model không nghĩ."** Sai. Đó là `display: "omitted"`, vẫn tính phí.
- **"Dùng `budget_tokens` để giới hạn suy luận."** Deprecated; 400 trên model mới.

## Câu hỏi tự kiểm tra

1. Team bạn dựng chatbot hỗ trợ khách hàng mới. PM đề nghị dùng Fable "để chất lượng tốt nhất ngay từ đầu". Bạn phản hồi thế nào?
2. Một request gửi `"thinking": {"type": "disabled"}` tới `claude-opus-5-5` và nhận 400. Muốn giảm reasoning để tiết kiệm thì làm gì?
3. Đồng nghiệp nói: "Haiku với effort `max` thì ngang Opus." Câu này sai ở đâu?
4. Eval cho thấy Sonnet đạt 96% trên task trích xuất hóa đơn, Haiku đạt 94%, ngưỡng chấp nhận là 93%. Bạn chọn gì và vì sao?

<details>
<summary>Đáp án gợi ý</summary>

1. Bắt đầu với Sonnet, viết eval với quality bar rõ ràng. Chỉ lên tier khi eval cho thấy Sonnet không đạt. Fable đắt hơn nhiều lần mà có thể không cải thiện gì cho task hỗ trợ thông thường.
2. Bỏ tham số `thinking` (hoặc để `adaptive`) và đặt `output_config.effort` thấp hơn, ví dụ `low`. Opus 5.5 không cho tắt thinking.
3. Chọn model và chọn effort là hai đòn bẩy độc lập. Effort cao làm Haiku nghĩ nhiều hơn, nhưng không biến nó thành model khác; capability envelope vẫn là của Haiku. Muốn biết có "ngang" không thì phải đo bằng eval.
4. Haiku: eval cho thấy mức giảm chất lượng (96% → 94%) vẫn trên ngưỡng 93%, trong khi chi phí thấp hơn nhiều. Theo dõi bằng regression eval khi dữ liệu thay đổi.

</details>

## Nguồn

- Bài "Models & Reasoning", Module 1: MSO Foundations (khóa Developer, Anthropic); ghi chú trong issue [#52](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/52).
- [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) · [Adaptive thinking](https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking) · [Effort](https://platform.claude.com/docs/en/build-with-claude/effort)
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)
- Bảng model, giá và mặc định thinking/effort: lấy từ bản tóm tắt tài liệu trong skill `claude-api` (cache 2026-11-03), chưa đối chiếu nguyên văn từng trang. Truy cập: 2026-11-30.
