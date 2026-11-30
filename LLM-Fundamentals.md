# LLM Fundamentals

> Issue: [#2 LLM Fundamentals](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/2) · Thuộc: D5. Model Selection and Optimization ([#1](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/1))
>
> Trang này cũng là bài **2. How LLMs Behave** của Module 1: MSO Foundations: issue [#51](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/51), thuộc [#49](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/49). Knowledge note tương ứng: `knowledge-base/fundamentals/tokens-and-context-window.md`, `knowledge-base/fundamentals/sampling-and-non-determinism.md`.

## Mục tiêu

Sau bài này, bạn có thể:

- Giải thích LLM tạo văn bản bằng cơ chế **next-token generation**.
- Định nghĩa **token** và hiểu vì sao số token quyết định chi phí và giới hạn của request.
- Giải thích **context window**, và vì sao model "nhớ" được hội thoại dù bản thân nó không có trí nhớ.
- Giải thích **sampling**, **temperature** và **non-determinism**, rồi rút ra hệ quả cho việc đánh giá (eval).

## Vấn đề

Bạn gọi API với cùng một prompt hai lần và nhận hai câu trả lời khác nhau. Có lúc model "bịa" một hàm không tồn tại. Có lúc request bị từ chối vì quá dài. Ba hiện tượng này đều xuất phát từ cách LLM thực sự hoạt động. Hiểu cơ chế giúp bạn thiết kế ứng dụng đúng, thay vì đoán mò.

## 1. LLM là gì?

LLM (Large Language Model) là một mô hình được huấn luyện trên lượng văn bản rất lớn để dự đoán văn bản tiếp theo. Về bản chất, một LLM thuần túy chỉ làm một việc:

```text
Chuỗi token đầu vào  →  [LLM]  →  phân phối xác suất cho token tiếp theo
```

Mọi khả năng khác như trả lời câu hỏi, viết code hay gọi tool đều được xây trên vòng lặp dự đoán này.

## 2. Token

**Token** là đơn vị nhỏ nhất mà model đọc và viết. Một token có thể là một từ, một phần của từ, một dấu câu hoặc khoảng trắng.

```text
"unbelievable"  →  ["un", "believ", "able"]      (minh họa, cách tách thực tế tùy tokenizer)
```

Vì sao lại tách thành token thay vì từ hay ký tự?

- Tách theo **ký tự** thì chuỗi quá dài, model phải xử lý rất nhiều bước.
- Tách theo **từ** thì từ điển quá lớn và không xử lý được từ mới.
- Tách theo **subword** (một phần của từ) cân bằng được hai điều trên. Tiền tố, hậu tố phổ biến như `un-`, `dis-`, `-able` trở thành token dùng chung.

Hệ quả thực tế:

| Điều cần nhớ | Vì sao quan trọng |
|---|---|
| Chi phí API tính theo token (input và output) | Prompt dài thì tốn tiền hơn |
| Giới hạn request tính theo token, không theo ký tự | Một trang tiếng Việt và một trang tiếng Anh có số token khác nhau |
| Tiếng Anh thường tốn ít token hơn cho cùng một nội dung | Văn bản tiếng Anh khoảng 3,5–4 ký tự/token (ước lượng phổ biến, tùy tokenizer) |

> **Đính chính so với ghi chú gốc:** ghi chú trong issue nói số ký tự mỗi token của tiếng Việt và tiếng Nhật "phụ thuộc vào chuẩn encoding (ASCII, Unicode)". Chính xác hơn là: tokenizer học các subword phổ biến từ dữ liệu huấn luyện. Dữ liệu có nhiều tiếng Anh nên các chuỗi tiếng Anh được gộp thành token dài. Tiếng Việt có dấu, tiếng Nhật có nhiều ký tự, lại xuất hiện ít hơn trong dữ liệu, nên thường bị tách vụn hơn và tốn nhiều token hơn. Encoding UTF-8 có góp phần (một ký tự có dấu chiếm nhiều byte), nhưng nguyên nhân chính là thứ tokenizer đã học. *(Kiến thức chung, không trích từ tài liệu Anthropic.)*

Muốn biết chính xác số token, hãy đo bằng API đếm token của Anthropic (`POST /v1/messages/count_tokens`) thay vì ước lượng.

### Token là đơn vị của mọi thứ (Module 1)

- **Mọi thứ model xử lý đều tính bằng token:** prompt, lịch sử hội thoại, **tool definitions**, **tool results** và response. Không chỉ phần chữ bạn gõ.
- Token là đơn vị **tính giá** và đơn vị **đo context window**. Khi ước lượng chi phí hay hỏi "input này có vừa không", bạn đếm token, không đếm từ.
- **Số ký tự/token phụ thuộc tokenizer của từng model và đổi giữa các thế hệ.** Ví dụ: tokenizer mới từ Opus 4.7 trở đi dùng khoảng 1×–1,35× số token so với Opus 4.6 / Sonnet 4.6 cho cùng một văn bản. Vì vậy mọi rule of thumb kiểu "4 ký tự/token" chỉ là ước lượng; khi đổi model, đo lại bằng `count_tokens`.

## 3. Next-token generation

LLM tạo văn bản **từng token một**. Ở mỗi bước, model nhìn vào toàn bộ token đã có, tính xác suất cho mọi token có thể xuất hiện tiếp theo, chọn một token, nối nó vào chuỗi, rồi lặp lại.

```text
"Thủ đô của Việt"        → chọn "Nam"
"Thủ đô của Việt Nam"    → chọn " là"
"Thủ đô của Việt Nam là" → chọn " Hà"
...
```

Có thể hình dung nó như tính năng gợi ý từ khi gõ phím trên điện thoại, nhưng ở cấp độ tinh vi hơn rất nhiều.

Ba hệ quả quan trọng:

1. **Model không lên kế hoạch toàn bộ câu trả lời từ đầu.** Nó không biết trước câu mình sắp viết dài bao nhiêu. Đây là lý do cần `max_tokens` và các stop condition.
2. **Model không tra cứu dữ liệu.** Nó tạo ra chuỗi "hợp lý nhất" theo những gì đã học, không phải chuỗi "đúng nhất" theo một cơ sở dữ liệu. Vì vậy mới có **hallucination** (ảo giác): câu trả lời nghe rất trôi chảy nhưng sai sự thật.
3. **Token đã sinh ra ảnh hưởng đến token sau.** Một lỗi ở đầu câu trả lời có thể kéo theo cả phần sau. Đây là một lý do khiến việc cho model suy luận trước (xem [Extended Thinking](Extended-Thinking)) hoặc chia nhỏ task giúp cải thiện chất lượng.

> **Analogy frontend:** giống một component render từng phần của một stream. Mỗi chunk mới được tạo ra dựa trên các chunk đã render. **Chỗ analogy không đúng:** component của bạn chạy theo logic tất định (deterministic), còn LLM chọn token theo xác suất.

## 4. Context window

### Model không có trí nhớ giữa các request

Mỗi lần gọi API, model bắt đầu từ con số không. Nó không lưu gì trong "bộ não" giữa các lượt chat. Vậy tại sao nó vẫn trả lời đúng ngữ cảnh của câu hỏi 10 phút trước?

Câu trả lời: **ứng dụng gửi lại toàn bộ lịch sử hội thoại trong mỗi request.**

```text
Lượt 1:  Request = [A]                  → Response A'
Lượt 2:  Request = [A, A', B]           → Response B'
Lượt 3:  Request = [A, A', B, B', C]    → Response C'
```

Trong Messages API, đây chính là mảng `messages` mà bạn tự quản lý và gửi lên ở mỗi lượt.

> **Analogy frontend:** giống một REST API **stateless**. Server không giữ session, client phải gửi lại mọi thứ cần thiết trong mỗi request. "Trí nhớ" nằm ở phía client (state của ứng dụng), không nằm ở server.

### Context window là gì?

**Context window** là số token tối đa mà model xử lý được trong **một request**, bao gồm cả input (system prompt, lịch sử hội thoại, tài liệu, kết quả tool) và output mà model sinh ra.

Hệ quả:

- Hội thoại càng dài thì càng tốn token, nên **chi phí mỗi lượt tăng dần**.
- Khi lịch sử vượt quá context window, ứng dụng phải cắt bớt, tóm tắt hoặc nén lại (compaction). Đây là chủ đề của **context engineering**.
- Context window lớn không có nghĩa là nên nhồi hết vào. Thông tin không liên quan có thể làm giảm chất lượng suy luận (context pollution, xem [Agent Architecture](Agent-Architecture)).

### Một ngân sách cố định với hai hành vi ở biên (Module 1)

Hãy coi context window như **một ngân sách cố định** dùng chung cho system prompt, hội thoại, tài liệu, tool result **và** output. Khi ngân sách cạn, có hai trường hợp khác nhau:

| Thời điểm chạm trần | Điều xảy ra | Code cần làm gì |
|---|---|---|
| **Input** đã lớn hơn window | Request bị từ chối **trước khi sinh**: lỗi 400 `invalid_request_error` (`prompt is too long`) | Bắt lỗi, cắt/tóm tắt lịch sử rồi gửi lại. Retry nguyên request sẽ lỗi mãi |
| Input vừa, nhưng **output** chạm trần khi đang sinh | Model hiện tại **dừng** và trả phần đã sinh, HTTP 200, `stop_reason: "model_context_window_exceeded"` (model 4.5 trở đi). **Không** raise error | Kiểm tra `stop_reason` trước khi dùng kết quả; output có thể bị cụt |

Trường hợp thứ hai nguy hiểm hơn vì không có exception: code chỉ đọc `content` sẽ coi một câu trả lời cụt là thành công. Cách xử lý giống như với `stop_reason: "max_tokens"`.

Dù là trường hợp nào, muốn một session dài chạy tiếp thì **ứng dụng** phải trim hoặc summarize lịch sử trước mỗi call. Lúc dev hiếm gặp vì input test ngắn; lên production, input dài hơn và nhiều lượt hơn nên window đầy nhanh hơn. Module 2 đi sâu vào lỗi này.

> **Analogy frontend:** giống giới hạn kích thước request body của một server (ví dụ 1 MB). Body quá lớn thì bị trả 413 ngay. **Chỗ analogy không đúng:** ở LLM, phần *response* cũng ăn vào cùng ngân sách, nên request "vừa" lúc gửi đi vẫn có thể bị cắt giữa chừng.

Kích thước window khác nhau theo model (phần lớn model hiện tại là 1M token, Haiku 4.5 là 200K). Tra bằng Models API (`max_input_tokens`) thay vì nhớ.

## 5. Sampling, temperature và non-determinism

| Khái niệm | Ý nghĩa | Hệ quả |
|---|---|---|
| Next-token generation | Model chọn từng token một, dựa trên tất cả token trước đó | Model không biết trước câu nó sắp viết dài bao nhiêu |
| Sampling | Chọn token theo phân phối xác suất, điều chỉnh bằng temperature | Temperature thấp thì ổn định hơn, **không phải** "đúng hơn" |
| Non-determinism | Cùng một đầu vào vẫn có thể ra kết quả khác | Eval phải chạy nhiều lượt. Một lượt chạy không đủ để kết luận |

### Sampling

Sau mỗi bước, model có một phân phối xác suất, ví dụ:

```text
" Hà"     0.92
" thành"  0.05
" ở"      0.02
...
```

**Sampling** là cách chọn một token từ phân phối này. Nếu luôn chọn token có xác suất cao nhất thì gọi là greedy decoding. Nếu chọn ngẫu nhiên theo trọng số xác suất thì kết quả đa dạng hơn.

### Temperature

**Temperature** điều chỉnh độ "nhọn" của phân phối:

- **Thấp** (gần 0): token xác suất cao càng chiếm ưu thế, nên đầu ra ổn định và lặp lại được nhiều hơn. Hợp với extraction, classification, code.
- **Cao**: phân phối phẳng hơn, đầu ra đa dạng hơn. Hợp với brainstorm hay viết sáng tạo.

> **Hiểu lầm phổ biến:** "Temperature 0 thì câu trả lời đúng." Sai. Temperature thấp chỉ làm câu trả lời **nhất quán** hơn. Nếu model "tin" vào một đáp án sai thì nó sẽ nhất quán trả lời sai. Hơn nữa, ngay cả ở temperature 0, đầu ra vẫn không được đảm bảo giống hệt nhau tuyệt đối.

### Sampling parameter trên model mới (Module 1)

Phần trên là cơ chế chung. Còn **có được chỉnh hay không** thì tùy model, và đang thay đổi nhanh:

| Model / điều kiện | `temperature`, `top_p`, `top_k` |
|---|---|
| Fable 5.x, Opus 5.5 / 5 / 4.8 / 4.7, Sonnet 5 | Đã bỏ: gửi lên → **400** |
| Sonnet 5.5, Haiku 5.5 | Giá trị khác mặc định → **400** |
| Opus 4.6, Sonnet 4.6, Haiku 4.5 và cũ hơn | Còn nhận |
| API version `2026-10-21` | **400 trên mọi model** |

Trên các model này, bạn **điều khiển hành vi bằng prompting** (và `effort`), không bằng sampling parameter. Nơi nào còn nhận `temperature`, thì `temperature: 0` cũng chỉ làm output lặp lại hơn, không đảm bảo giống hệt giữa các lần gọi. Luôn kiểm tra API reference lúc build.

### Non-determinism và eval

Vì đầu ra có tính ngẫu nhiên, **một lần chạy thử không chứng minh được gì**. Prompt chạy đúng một lần có thể sai ở lần thứ mười.

Quy tắc thực hành:

- Khi đánh giá prompt, hãy chạy **nhiều lượt** trên **nhiều input**, rồi đo tỉ lệ đạt.
- So sánh hai phiên bản prompt bằng tỉ lệ đạt trên cùng một bộ test, không bằng ấn tượng từ một lần chạy.
- Phần nào cần tính tất định (validate JSON, tính toán, kiểm tra quyền) thì để **code** làm, không giao cho model.

### Assert theo property, không theo exact text (Module 1)

Non-determinism đổi cách bạn viết test cho một tính năng dùng Claude. Model có thể diễn đạt cùng một đáp án đúng theo nhiều cách, nên test so **nguyên văn** sẽ lúc pass lúc fail (flaky).

```ts
// Flaky: phụ thuộc cách diễn đạt
expect(reply).toBe("Đơn hàng #123 đang được giao.");

// Ổn định: kiểm tra property phải đúng
const data = JSON.parse(reply);              // cấu trúc parse được
expect(data.orderId).toBe("123");            // field bắt buộc có mặt, đúng giá trị
expect(["shipping", "delivered"]).toContain(data.status); // giá trị trong tập cho phép
```

| Cần kiểm tra | Cách |
|---|---|
| **Cấu trúc**: field có mặt, giá trị trong khoảng, JSON parse được | Assertion bằng code (rẻ, tất định) |
| **Ý nghĩa**: trả lời có đúng ý, có lịch sự, có bám tài liệu | **Eval** với **model-graded judge** (LLM-as-judge), chạy trên nhiều case |

Đây là lý do khóa học coi **eval** là chuẩn để biết một tính năng đúng (Module 3).

> **Analogy frontend:** giống khác biệt giữa snapshot test (so nguyên văn, vỡ khi đổi một khoảng trắng) và test bằng Testing Library theo role/behavior. **Chỗ analogy không đúng:** UI của bạn tất định, còn output của model thì không, nên ở đây chạy nhiều lượt và đo tỉ lệ là bắt buộc, không chỉ là good practice.

## Khi nào kiến thức này quan trọng

| Tình huống | Áp dụng |
|---|---|
| Ước lượng chi phí một tính năng | Đếm token input/output, nhớ rằng lịch sử hội thoại làm chi phí tăng dần |
| Chatbot "quên" đầu cuộc hội thoại | Lịch sử đã bị cắt vì vượt context window |
| Model trả lời bịa | Đây là hệ quả của next-token generation. Hãy cung cấp dữ liệu nguồn trong context, yêu cầu trích dẫn, kiểm chứng bằng code |
| Test prompt "lúc được lúc không" | Non-determinism. Chạy nhiều lượt, đo tỉ lệ |

## Hiểu lầm thường gặp

- **"Model nhớ cuộc hội thoại."** Sai. Ứng dụng gửi lại lịch sử trong mỗi request.
- **"Model tra cứu kiến thức như Google."** Sai. Nó sinh ra văn bản theo xác suất, không truy vấn một nguồn dữ liệu (trừ khi bạn cho nó tool để tìm kiếm).
- **"Temperature 0 = chính xác."** Sai. Chỉ là nhất quán hơn.
- **"1 token = 1 từ."** Sai. Token là subword, và tỉ lệ token/từ khác nhau giữa các ngôn ngữ.
- **"Context window càng lớn thì cứ nhồi hết vào."** Không nên. Chi phí tăng và thông tin nhiễu có thể làm giảm chất lượng.
- **"Chạm trần context window thì API luôn trả lỗi."** Sai. Chỉ khi *input* đã vượt window. Nếu chạm trần lúc đang sinh, API trả 200 với `stop_reason: "model_context_window_exceeded"` và output bị cụt.
- **"Muốn output ổn định thì đặt `temperature: 0`."** Trên model mới nhất, gửi `temperature` trả 400. Ổn định hóa bằng prompt (output constraint, few-shot) và test theo property.
- **"Một ký tự/token cố định cho mọi model."** Sai. Tokenizer đổi giữa các thế hệ; đo lại bằng `count_tokens`.

## Câu hỏi tự kiểm tra

1. Một chatbot trả lời đúng câu hỏi thứ 3 dựa vào thông tin ở câu hỏi thứ 1. Điều gì thực sự xảy ra ở tầng API?
2. Vì sao chi phí của lượt thứ 20 trong một hội thoại thường cao hơn lượt thứ 2, dù câu hỏi ngắn như nhau?
3. Một đồng nghiệp đặt temperature = 0 và nói "giờ model sẽ không trả lời sai nữa". Bạn phản hồi thế nào?
4. Prompt của bạn chạy đúng trong lần thử đầu tiên. Đã đủ để đưa lên production chưa? Bạn sẽ kiểm tra thêm gì?
5. Một agent tóm tắt tài liệu chạy tốt khi dev. Trên production, đôi khi bản tóm tắt bị cụt giữa câu nhưng log không có lỗi nào. Nguyên nhân khả dĩ và code nên kiểm tra gì?
6. Đồng nghiệp viết test `expect(reply).toBe("Xin chào, tôi có thể giúp gì?")` cho chatbot và test lúc pass lúc fail. Bạn đề xuất sửa thế nào?

<details>
<summary>Đáp án gợi ý</summary>

1. Ứng dụng gửi lại toàn bộ lịch sử (câu 1, trả lời 1, câu 2, trả lời 2, câu 3) trong mảng `messages`. Model không có trí nhớ riêng.
2. Input của lượt 20 gồm toàn bộ 19 lượt trước, nên số input token lớn hơn nhiều.
3. Temperature thấp chỉ làm đầu ra nhất quán hơn. Nếu model sai thì nó sẽ sai một cách nhất quán. Cần cải thiện prompt, cung cấp dữ liệu nguồn và kiểm chứng đầu ra.
4. Chưa. Một lượt chạy không có ý nghĩa thống kê. Cần chạy nhiều lượt trên một bộ input đa dạng và đo tỉ lệ đạt.
5. Tài liệu production dài hơn nên chạm trần (context window hoặc `max_tokens`) trong lúc sinh. API trả 200 với `stop_reason` là `model_context_window_exceeded` hoặc `max_tokens`, không raise error. Code phải kiểm tra `stop_reason` trước khi dùng kết quả, và trim/summarize input trước mỗi call.
6. Bỏ so nguyên văn. Assert theo property (ví dụ: có trả lời, không rỗng, đúng ngôn ngữ, đúng JSON schema nếu có). Phần cần đánh giá ý nghĩa (lời chào có lịch sự, đúng vai) thì đưa vào eval với model-graded judge.

</details>

## Nguồn

- Ghi chú học tập của người học trong issue [#2](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/2).
- Phần tokenization và sampling: kiến thức chung về LLM, không trích từ tài liệu Anthropic.
- Tài liệu chính thức nên đọc thêm: [Claude API docs](https://platform.claude.com/docs) (context windows, token counting). Truy cập: 2026-11-30.
- Bài "How LLMs Behave", Module 1: MSO Foundations (khóa Developer, Anthropic); ghi chú trong issue [#51](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/51).
- Các mục đánh dấu "(Module 1)": đối chiếu với [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview), [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) và tài liệu tham khảo Claude API (stop reasons, error codes, tokenizer) qua bản tóm tắt của skill `claude-api` (cache 2026-11-03). Bảng sampling parameter thay đổi nhanh: kiểm tra lại API reference lúc build. Truy cập: 2026-11-30.
