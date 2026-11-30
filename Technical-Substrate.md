# Technical Substrate

> Issue: [#54 Technical Substrate](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/54) · Thuộc: Module 1: MSO Foundations ([#49](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/49)) · Knowledge note: `knowledge-base/fundamentals/claude-api-access-patterns.md`

## Mục tiêu

Sau bài này, bạn có thể:

- Giải thích quan hệ giữa **official SDK** và **raw REST API**.
- Chọn giữa **synchronous** và **streaming** response.
- Phân biệt hai pattern cho khối lượng lớn: **async client** (concurrency) và **Message Batches API** (bulk offline, rẻ hơn).

## Vấn đề

Ba câu hỏi kỹ thuật xuất hiện ngay khi bạn viết dòng code đầu tiên: gọi bằng gì, nhận response thế nào, và xử lý hàng nghìn request ra sao. Chọn sai không làm code hỏng ngay, nhưng làm UX tệ (màn hình trắng 30 giây), tốn tiền (chạy realtime thứ có thể chờ), hoặc làm app nghẽn (block thread khi chờ API).

## 1. SDK và raw REST

Về bản chất, Claude được truy cập qua một **HTTP REST API**:

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{"model":"claude-sonnet-5-5","max_tokens":1024,
       "messages":[{"role":"user","content":"Xin chào"}]}'
```

**Official SDK** (Python, TypeScript, Java, Go, Ruby, C#, PHP) là một **lớp mỏng** trên cùng API đó. Nó lo:

- authentication (đọc `ANTHROPIC_API_KEY` từ môi trường),
- dựng request và header,
- **retry** tự động (mặc định 2 lần cho 408/409/429/5xx và lỗi kết nối),
- parse response thành object có type, typed exceptions.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic(); // đọc ANTHROPIC_API_KEY
const msg = await client.messages.create({
  model: "claude-sonnet-5-5",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Xin chào" }],
});
```

**SDK và REST tới cùng một API và cùng một model.** SDK không cho model "khả năng" gì thêm; nó chỉ bớt boilerplate. Module 2 dùng SDK + Messages API.

> **Analogy frontend:** giống `fetch` so với một API client được generate (ví dụ từ OpenAPI): cùng endpoint, nhưng client lo type, header, retry. **Chỗ analogy không đúng:** SDK của Anthropic còn có helper riêng (stream accumulator, tool runner) mà dùng `fetch` thì bạn phải tự viết.

**Khi nào dùng raw REST:** ngôn ngữ không có SDK chính thức, shell script, hoặc khi cần debug chính xác request gửi đi. Còn lại, dùng SDK.

## 2. Synchronous và streaming

| | Synchronous | Streaming |
|---|---|---|
| Cách hoạt động | Gửi request, chờ **trọn** response | Response về **từng mảnh** khi model sinh |
| UX | Người dùng chờ màn hình trống tới khi xong | Chữ hiện ngay |
| Hợp với | Response ngắn, backend job không ai chờ | Response dài, có người đang xem |
| Code | Đơn giản | Phải ghép mảnh thành message cuối |

Claude stream qua **cùng HTTP connection** bằng **server-sent events (SSE)**: server giữ kết nối mở và đẩy từng event dạng text (`event: ...` / `data: {...}`). Thứ tự event: `message_start` → (`content_block_start` → nhiều `content_block_delta` → `content_block_stop`) cho mỗi block → `message_delta` (chứa `stop_reason`, usage) → `message_stop`.

```ts
const stream = client.messages.stream({
  model: "claude-sonnet-5-5",
  max_tokens: 64000,
  messages: [{ role: "user", content: "Viết bài blog 2.000 từ về SSE" }],
});
stream.on("text", (delta) => process.stdout.write(delta)); // hiển thị dần
const final = await stream.finalMessage();                  // SDK ghép sẵn
```

Một lý do nữa để stream, ngoài UX: request có `max_tokens` lớn hoặc chạy lâu dễ chạm **HTTP timeout** nếu chờ synchronous. SDK yêu cầu streaming cho `max_tokens` rất lớn.

Module 2 dạy cách consume stream an toàn và phục hồi khi bị ngắt giữa chừng.

> **Prerequisite: SSE là gì?** SSE là chuẩn web cho server đẩy dữ liệu một chiều tới client qua một HTTP response không đóng (`Content-Type: text/event-stream`). Khác WebSocket (hai chiều, giao thức riêng), SSE chỉ là HTTP thường nên đi qua proxy và load balancer dễ hơn. Trong trình duyệt bạn có thể đã gặp nó qua `EventSource`.

## 3. Hai pattern cho khối lượng lớn

Hai pattern này giải quyết **hai vấn đề khác nhau**:

### Async client: concurrency không block

- **Python SDK** có client riêng `AsyncAnthropic` dùng `async`/`await`, gọi API mà không giữ thread.
- **TypeScript SDK**: client `Anthropic` vốn **Promise-based**, bạn `await` trực tiếp. **Không có** class async riêng.
- Request **vẫn trả về realtime**; chỉ là app làm được việc khác trong lúc chờ (ví dụ chạy 20 request song song bằng `Promise.all`, có giới hạn concurrency để không dính rate limit 429).

### Message Batches API: bulk offline, rẻ hơn

- Gửi **nhiều request trong một call**, nhận một batch ID, **poll** tới khi `processing_status` là `ended`, rồi đọc kết quả.
- Kết quả về trong **tối đa 24 giờ** (đó là thời hạn hết hạn, không phải cam kết tốc độ).
- Đổi lại, giá **thấp hơn 50%** trên mọi token, cộng dồn được với prompt caching.
- Kết quả có thể về **không theo thứ tự**: map bằng `custom_id`, không theo vị trí.
- Hợp với: offline pipeline, **eval run**, backfill, bulk job mà không ai chờ từng kết quả và chi phí quan trọng hơn thời gian.

### Chọn pattern nào?

| Tình huống | Pattern |
|---|---|
| Chatbot trả lời người dùng | Streaming |
| API backend phân loại 1 ticket khi tạo | Synchronous (response ngắn) |
| Web server xử lý nhiều request người dùng cùng lúc | Async client |
| Chạy eval 5.000 case mỗi đêm | Message Batches |
| Phân loại lại 2 triệu ticket cũ | Message Batches |

## Hiểu lầm thường gặp

- **"SDK gọi một model khác/tốt hơn REST."** Sai. Cùng API, cùng model.
- **"Async client làm request nhanh hơn hoặc rẻ hơn."** Sai. Nó chỉ không block app. Giá như cũ.
- **"Batches là async client với tên khác."** Sai. Batches là endpoint riêng, chạy offline tới 24 giờ, giá giảm 50%.
- **"TypeScript cần import `AsyncAnthropic`."** Không có class đó trong TS SDK; client vốn Promise-based.
- **"Streaming tốn thêm tiền."** Sai. Giá tính theo token như nhau.
- **"Batch dùng cho tính năng người dùng đang chờ."** Không nên; kết quả có thể mất nhiều giờ.

## Câu hỏi tự kiểm tra

1. Một tính năng "tóm tắt tài liệu" trả về sau 40 giây, người dùng tưởng app treo. Bạn đổi gì?
2. Team cần chạy eval 10.000 case trước mỗi lần release, không cần kết quả ngay. Chọn pattern nào và lợi ích chính là gì?
3. Một service Python FastAPI gọi Claude bằng client sync, và khi nhiều người dùng cùng lúc thì throughput giảm mạnh. Vấn đề và cách sửa?
4. Đồng nghiệp ghép kết quả batch theo thứ tự request đã gửi. Có vấn đề gì?

<details>
<summary>Đáp án gợi ý</summary>

1. Chuyển sang streaming để chữ hiện dần; dùng `finalMessage()` nếu vẫn cần message hoàn chỉnh ở cuối.
2. Message Batches API: giảm 50% chi phí token; eval không cần realtime nên chờ tới 24 giờ là chấp nhận được.
3. Client sync block worker trong lúc chờ API. Dùng `AsyncAnthropic` với `await` trong endpoint async để xử lý nhiều request đồng thời.
4. Kết quả batch có thể về không theo thứ tự. Phải map bằng `custom_id`.

</details>

## Nguồn

- Bài "Technical Substrate", Module 1: MSO Foundations (khóa Developer, Anthropic); ghi chú trong issue [#54](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/54).
- [Client SDKs](https://platform.claude.com/docs/en/api/client-sdks) · [Streaming](https://platform.claude.com/docs/en/build-with-claude/streaming) · [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing)
- Chi tiết retry mặc định, mức giảm 50%, thứ tự kết quả batch, `AsyncAnthropic`: lấy từ bản tóm tắt tài liệu trong skill `claude-api` (cache 2026-11-03). Truy cập: 2026-11-30.
- Phần giải thích SSE: kiến thức chung về web.
