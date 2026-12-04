# Agent Patterns and Frameworks

> Issue: [#29 Agent Patterns and Frameworks](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/29) · Thuộc: D1. Agents and Workflows ([#26](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/26)) · **Trạng thái: đang học.** Một số phần còn TBD.

## Mục tiêu

Sau bài này, bạn có thể:

- Ghép một task với **prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer** hoặc **autonomous agent**.
- Chỉ ra **ai chạy tool-use loop** trong từng cách thiết lập: code của bạn, server của Anthropic, Agent SDK, hay một framework. Từ đó quyết định khi nào gọi API trực tiếp là lựa chọn tốt hơn.
- Dùng **subagent** để giữ phần khám phá (exploration) ngoài context window chính.
- **Resume** một subagent trước đó qua nhiều lần gọi `query()` bằng session ID và agent ID.
- Chọn giữa **memory file** (tồn tại qua nhiều session) và **context window** (chỉ tồn tại trong một session).

## Khái niệm cốt lõi: workflow và agent

Trong **workflow**, code của bạn cố định đường đi của các lần gọi LLM. Trong **agent**, model quyết định bước tiếp theo từ những gì nó đã thấy. Hãy chọn cấu trúc đơn giản nhất giải quyết được task, và chỉ dùng agent khi các bước không thể biết trước.

## 1. Ghép task với pattern

Phần này đã được trình bày đầy đủ, kèm ví dụ và bảng tra nhanh, ở [1.1. Choosing an Agent Architecture and Runtime](Choosing-an-Agent-Architecture-and-Runtime#ii-năm-workflow-pattern). Tóm tắt câu hỏi cần đặt ra:

1. Các bước có biết trước không? Có thì dùng workflow, không thì cân nhắc agent.
2. Nếu là workflow: bước tuần tự (chaining), phân nhánh theo loại input (routing), phần độc lập biết trước (sectioning), hay cần độ tin cậy cho một quyết định (voting)?
3. Subtask có phụ thuộc vào input và không biết trước không? Có thì dùng orchestrator-workers.
4. Có tiêu chí chất lượng rõ ràng để lặp cải thiện không? Có thì dùng evaluator-optimizer.

## 2. Ai chạy tool-use loop?

Mọi agent đều có cùng một vòng lặp: model yêu cầu tool, một bên nào đó thực thi tool, kết quả được gửi lại, lặp đến khi xong. Điều khác nhau là **bên nào chạy vòng lặp đó**.

| Thiết lập | Ai chạy loop | Bạn kiểm soát | Bạn phải tự làm |
|---|---|---|---|
| **Gọi API trực tiếp (Client SDK), tự viết loop** | Code của bạn | Mọi thứ: thứ tự, điều kiện dừng, cắt tỉa context, retry | Viết loop, thực thi tool, quản lý `messages` |
| **Server tools của Anthropic** (ví dụ web search) | Server của Anthropic thực thi tool đó trong cùng request | Bật/tắt tool và tham số | Ít: kết quả tool trả về sẵn trong response |
| **Agent SDK** | Thư viện chạy trong process của bạn | Cấu hình: tools, permissions, hooks, subagents, giới hạn | Hosting, lưu session nếu cần bền vững |
| **Claude Managed Agents** | Harness do Anthropic host | Cấu hình agent và environment | Gần như không có hạ tầng phải vận hành |
| **Framework bên thứ ba** | Framework (một lớp trừu tượng trong code của bạn) | Theo những gì framework cho phép | Học framework, debug qua lớp trừu tượng |

> **Analogy frontend:** giống chọn giữa tự viết `fetch`, dùng một hook có sẵn, hay dùng một framework lớn. Framework giúp khởi đầu nhanh, nhưng khi có lỗi bạn phải hiểu cả lớp trừu tượng của nó.

### Khi nào gọi API trực tiếp là lựa chọn tốt hơn?

Bài viết *Building effective agents* của Anthropic khuyên **bắt đầu bằng việc gọi API trực tiếp**. Nhiều pattern chỉ cần vài dòng code. Framework có thể thêm các lớp trừu tượng làm che khuất prompt và response thực sự, khiến việc debug khó hơn và dễ dẫn đến thêm độ phức tạp không cần thiết. Nếu dùng framework, hãy hiểu code bên dưới nó làm gì.

Gọi API trực tiếp phù hợp khi:

- Workflow đơn giản (chaining, routing) mà vài dòng code là đủ.
- Bạn cần kiểm soát chính xác điều kiện dừng, retry, hoặc nội dung context gửi lên.
- Bạn cần debug và quan sát chính xác prompt/response.

Agent SDK hoặc Managed Agents phù hợp hơn khi bạn cần nhiều tính năng agent có sẵn (built-in tools, permissions, hooks, subagents, sessions) và không muốn tự xây lại.

## 3. Subagent giữ phần khám phá ngoài context chính

Khám phá (exploration), như đọc nhiều file, tìm kiếm, thử nhiều hướng, tạo ra rất nhiều token mà phần lớn không cần cho task chính. Nếu làm trong agent chính, context bị **ô nhiễm** và đắt dần theo từng lượt.

Giải pháp: giao phần khám phá cho một subagent. Subagent làm việc trong context riêng và chỉ trả về kết quả cuối cùng.

```text
Agent chính: "Tìm nơi xử lý refresh token trong repo"
   └─ Subagent explorer (tools: Read, Glob, Grep — read-only)
        đọc 25 file, ~60.000 token trong context riêng
        → trả về: "src/auth/refresh.ts: hàm refreshSession(), gọi từ api/client.ts:88"
Agent chính chỉ nhận ~100 token, context vẫn sạch.
```

Thiết kế tốt:

- Cho subagent khám phá **tool read-only**.
- Yêu cầu nó trả về kết quả **có cấu trúc và có bằng chứng** (đường dẫn file, số dòng), để agent chính không phải tin mù quáng.

Cách khai báo subagent trong Agent SDK có ở [Agent Construction with Claude](Agent-Construction-with-Claude#7-subagents-trong-agent-sdk).

## 4. Resume subagent qua nhiều lần gọi `query()`

Mục tiêu bài học: resume một subagent trước đó qua các lần gọi `query()` bằng **session ID** và **agent ID**.

Ý tưởng chung: mỗi lần `query()` tạo hoặc tiếp tục một session. Lưu ID lại thì lần gọi sau có thể tiếp tục đúng phiên đó, thay vì bắt đầu lại và mất toàn bộ context. Với subagent, cần thêm agent ID để chỉ định đúng subagent nào được tiếp tục.

Docs [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents) (mục Resume subagents) mô tả ba bước:

1. **Lấy session ID:** đọc `session_id` từ các message của lần `query()` đầu (ví dụ từ `ResultMessage`).
2. **Lấy agent ID:** khi subagent xong, tool result của tool `Agent` có một text block chứa `agentId: <id>`. Parse giá trị đó. Hai agent dựng sẵn `Explore` và `Plan` có thể không ghi ID, nên khi cần resume hãy dùng custom agent hoặc `general-purpose`.
3. **Resume session:** ở lần `query()` sau, truyền `resume: sessionId` trong options và nhắc agent ID trong prompt. Mỗi lần `query()` mặc định tạo session mới, nên phải resume đúng session thì mới truy cập được transcript của subagent. Nếu dùng custom agent, truyền cùng định nghĩa trong `agents` ở cả hai lần gọi.

```ts
// Lần 2: tiếp tục subagent đã chạy ở lần 1 (sessionId, agentId lấy từ lần 1)
for await (const msg of query({
  prompt: `Resume agent ${agentId} and list the top 3 most complex endpoints`,
  options: { allowedTools: ["Read", "Grep", "Glob", "Agent"], agents: AGENTS, resume: sessionId },
})) { /* ... */ }
```

Subagent được resume giữ toàn bộ lịch sử của nó, gồm tool call, kết quả và suy luận trước đó. Khi subagent dừng vì chạm `maxTurns`, output được đánh dấu partial để Claude biết việc chưa xong và có thể resume.

Liên hệ đã biết: khi một run vượt `maxTurns`, bạn có thể lưu `session_id` và resume session đó với giới hạn mới (xem [Agent Construction with Claude](Agent-Construction-with-Claude#5-tool-permissions-giới-hạn-lượt-chạy-và-ngân-sách)).

## 5. Memory file và context window

| | Context window | Memory file |
|---|---|---|
| Tồn tại bao lâu | Một session (một chuỗi request) | Qua nhiều session |
| Nằm ở đâu | Trong request gửi lên model | Trong file (hoặc memory store), được nạp vào context khi cần |
| Dùng cho | Trạng thái làm việc hiện tại: lịch sử hội thoại, kết quả tool | Kiến thức cần giữ lâu dài: quy ước dự án, quyết định, tiến độ |
| Giới hạn | Số token tối đa của model | Dung lượng file, và phần được nạp vẫn tính vào context |

Nhắc lại từ [1.2 How LLMs Behave](1.2-How-LLMs-Behave#3-context-window-một-ngân-sách-cố-định): model không có trí nhớ giữa các request. Mọi thứ "nhớ được" đều phải nằm trong context của request hiện tại. Memory file chỉ là cách **lưu bên ngoài, rồi nạp lại** những gì cần giữ qua nhiều session.

Ví dụ quen thuộc: `CLAUDE.md` trong Claude Code là một memory file. Nó được nạp vào context ở đầu mỗi session, nên quy ước dự án không bị mất khi session kết thúc. Ví dụ về Research của Anthropic ở [Agent Architecture](Agent-Architecture#ví-dụ-thực-tế-tính-năng-research-của-anthropic) cũng lưu kế hoạch vào memory, vì context có thể bị cắt khi vượt giới hạn.

Quy tắc chọn:

- Thông tin chỉ cần cho task hiện tại: để trong context.
- Thông tin cần cho các session sau: ghi vào memory file.
- Đừng nhồi mọi thứ vào memory file. Mỗi lần nạp vẫn tốn token, và thông tin cũ hoặc sai sẽ làm model hiểu sai.

## Hiểu lầm thường gặp

- **"Dùng framework thì không cần hiểu tool-use loop."** Sai. Khi có lỗi, bạn vẫn phải biết prompt và response thực sự là gì.
- **"Subagent làm task nhanh hơn."** Không phải mục đích chính. Mục đích là giữ context sạch, làm song song và chuyên môn hóa, với cái giá là nhiều token hơn.
- **"Memory file là trí nhớ của model."** Sai. Nó là dữ liệu bên ngoài được nạp lại vào context.

## Câu hỏi tự kiểm tra

1. Bạn cần một workflow 2 bước: phân loại ticket rồi soạn trả lời theo loại. Nên dùng framework, Agent SDK hay gọi API trực tiếp? Vì sao?
2. Agent chính của bạn ngày càng chậm và đắt sau khi đọc nhiều file để tìm lỗi. Bạn tái cấu trúc thế nào?
3. Một quy ước "luôn dùng pnpm, không dùng npm" bị agent quên ở mỗi session mới. Bạn đặt quy ước này ở đâu?

<details>
<summary>Đáp án gợi ý</summary>

1. Gọi API trực tiếp. Đây là routing đơn giản, vài dòng code là đủ, và bạn quan sát được chính xác prompt/response. Framework hay Agent SDK sẽ thêm phức tạp không cần thiết.
2. Giao phần đọc file và tìm kiếm cho một subagent read-only, yêu cầu trả về kết quả ngắn gọn kèm bằng chứng. Context của agent chính sẽ sạch hơn.
3. Trong memory file được nạp ở mỗi session (ví dụ `CLAUDE.md`). Context window mất khi session kết thúc. Nếu quy ước cần được đảm bảo tuyệt đối, có thể thêm hook chặn lệnh `npm`.

</details>

## Nguồn

- Mục tiêu bài học và key concept trong issue [#29](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/29), dựa trên khóa CCDV-F (Anthropic Partner Academy).
- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): khuyến nghị bắt đầu bằng gọi API trực tiếp và cảnh báo về lớp trừu tượng của framework.
- [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents), mục Resume subagents: ba bước resume và ví dụ (đã đối chiếu 2026-12-04).
- Phần memory file và context window, ví dụ explorer subagent: diễn giải của người học, kết hợp kiến thức từ các bài trước.
- Truy cập: 2026-11-30; cập nhật 2026-12-04.
