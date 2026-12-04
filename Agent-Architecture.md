# Agent Architecture

> Issue: [#27 Agent Architecture](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/27) · Thuộc: D1. Agents and Workflows ([#26](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/26))

## Mục tiêu

Sau bài này, bạn có thể:

- Phân biệt **workflow** với **agent** bằng một câu hỏi: *ai quyết định bước tiếp theo, code của bạn hay model?*
- Chọn **mức độ tự chủ (autonomy) thấp nhất** vẫn đáp ứng yêu cầu, và nêu được cái giá (latency, chi phí) khi tăng thêm một nấc.
- Mô tả cách một **orchestrator** giao việc cho các **subagent** và nó nhận lại những gì.
- Kể ra 3 tình huống subagent tốt hơn một agent đơn lẻ, và ước lượng chi phí token của hệ thống đa agent.

## Vấn đề

Khi đưa LLM vào sản phẩm và kết nối nó với tool, hệ thống nào cũng phải trả lời một câu hỏi kiến trúc: **ai sở hữu control flow?** Nếu chọn sai, bạn sẽ gặp một trong hai kiểu thất bại:

- Dùng agent cho một quy trình cố định: tốn tiền, chậm, khó dự đoán và khó debug.
- Dùng workflow cứng cho một task mở: hệ thống không xử lý được các trường hợp không lường trước.

## 1. Workflow và agent: ai sở hữu control flow?

Anthropic gọi chung các hệ thống này là **agentic systems** và chia thành hai loại:

| | Workflow | Agent |
|---|---|---|
| Ai quyết định bước tiếp theo? | **Code của bạn** | **Model**, theo từng lượt |
| Luồng xử lý | Cố định, viết sẵn trong code | Linh hoạt, quyết định lúc chạy |
| Đọc code có biết đường đi không? | Có | Không. Số lượt và thứ tự gọi tool không nằm trong code |
| Khả năng dự đoán, kiểm thử | Cao: verify được từng path và chi phí của path đó | Thấp hơn |
| Phù hợp | Các bước biết trước | Các bước không biết trước |

### Ví dụ workflow

```ts
// Code quyết định thứ tự. Đọc code là thấy toàn bộ đường đi.
const draft = await callModel("Soạn văn bản về ...");
const checked = await grammarCheckTool(draft);
const translated = await callModel(`Dịch sang tiếng Nhật: ${checked}`);
```

### Ví dụ agent

```ts
// Code chỉ chạy vòng lặp. Model quyết định gọi tool nào, khi nào dừng.
let messages = [{ role: "user", content: task }];
while (true) {
  const res = await callModel({ messages, tools });
  if (res.stop_reason !== "tool_use") break;     // model tự quyết định là đã xong
  const results = await runRequestedTools(res);  // thực thi tool mà model yêu cầu
  messages.push(assistantTurn(res), userTurn(results));
}
```

Ở mỗi lượt, Claude xem xét và quyết định: trả lời ngay, gọi tool, hay cả hai. Kết quả tool được gửi lại cho model và vòng lặp tiếp tục cho đến khi Claude trả lời mà không cần tool nào nữa.

> **Analogy frontend:** workflow giống một **form wizard** nhiều bước, thứ tự các step do bạn code sẵn. Agent giống một **event loop** mà mỗi lần lặp lại có "người dùng" (model) chọn hành động tiếp theo. **Chỗ analogy không đúng:** người dùng thật chọn hành động trong giới hạn UI bạn cho phép, còn model có thể gọi bất kỳ tool nào bạn cấp. Vì vậy quyền của tool phải được kiểm soát bằng code (xem [Agent Construction with Claude](Agent-Construction-with-Claude), phần hooks và permissions).

### Khi nào agent thực sự cần thiết?

Ví dụ điển hình là **research** (nghiên cứu): bước tiếp theo luôn phụ thuộc vào kết quả bước trước, và bạn không thể biết trước sẽ phải đi qua những bước nào.

## 2. Bắt đầu từ nấc thang tự chủ thấp nhất

Nguyên tắc thiết kế: **xây giải pháp đơn giản nhất, chỉ tăng độ phức tạp khi yêu cầu bắt buộc.** Nhiều khi điều đó có nghĩa là không cần agentic system nào cả. Một lần gọi LLM với đủ context là đủ.

Mỗi nấc tự chủ tăng thêm sẽ đổi **latency và chi phí** lấy **performance**. Hãy hỏi: sự đánh đổi này có đáng không?

| Nấc | Ai quyết định các bước? | Đủ dùng khi |
|---|---|---|
| **Single LLM call** (kèm retrieval và ví dụ trong context) | Không ai cả, chỉ có một bước | Một lần gọi được prompt tốt đã đạt ngưỡng chất lượng |
| **Fixed workflow** (prompt chaining, routing, parallelization) | Code của bạn | Task chia được thành các bước hoặc nhóm xác định trước |
| **Orchestrator-workers** | Một LLM trung tâm chọn subtask. Code của bạn vận hành phần khung xung quanh | Không đoán trước được subtask (ví dụ: một thay đổi code sẽ chạm đến bao nhiêu file) |
| **Autonomous agent** | Model, theo từng lượt | Task đòi hỏi linh hoạt và các quyết định do model dẫn dắt ở quy mô lớn |

Điểm tinh tế: trong 5 workflow pattern, phần lớn giữ thứ tự bước **trong code**. **Orchestrator-workers** là nơi model bắt đầu tự chọn subtask: subtask không định nghĩa trước mà do orchestrator quyết định dựa trên input. Chi tiết 5 pattern có trong bài [1.1. Choosing an Agent Architecture and Runtime](Choosing-an-Agent-Architecture-and-Runtime).

## 3. Orchestrator và subagent

**Orchestrator–subagent** là mô hình multi-agent có một agent điều phối ở trung tâm (lead agent):

1. **Decompose**: chia yêu cầu thành các khía cạnh nhỏ hơn.
2. **Delegate**: khởi chạy subagent cho từng khía cạnh, thường chạy song song.
3. **Synthesize**: tổng hợp kết quả.

Mỗi subagent là một phiên LLM riêng biệt với **context riêng**, bắt đầu từ context mới. Ngoại lệ là **fork**: subagent kiểu fork sao chép hội thoại hiện tại của agent cha thay vì bắt đầu mới (trong Agent SDK, Claude tạo fork bằng tool `Agent` với `subagent_type: "fork"`; chặn bằng deny rule `Agent(fork)`). Dù là fork hay không, tool call trung gian vẫn nằm trong subagent. Trong các mô hình multi-agent, đây là mô hình có cơ chế điều phối đơn giản nhất, nên thường là điểm khởi đầu.

### Thứ gì được truyền ngược lên?

Đây là yếu tố cấu trúc quan trọng nhất. Subagent chạy trong hội thoại riêng của nó. Mọi tool call trung gian và kết quả đều nằm gọn bên trong, **chỉ thông điệp cuối cùng được trả về cho agent cha**.

```text
Subagent đọc 30 file (≈ 80.000 token trong context của nó)
        │
        ▼  chỉ trả về
"Tóm tắt: lỗi nằm ở src/auth/token.ts, dòng 42, do..." (≈ 300 token)
        │
        ▼
Orchestrator làm việc trên góc nhìn đã nén (compressed view)
```

> **Analogy frontend:** giống một child component gọi `onComplete(summary)` lên parent. Parent không thấy state nội bộ của child, chỉ nhận giá trị được truyền lên. **Chỗ analogy không đúng:** "summary" do model viết, nên có thể thiếu hoặc sai chi tiết. Bạn cần thiết kế rõ subagent phải trả về những gì.

### Ví dụ thực tế: tính năng Research của Anthropic

- Một `LeadResearcher` lên kế hoạch và lưu kế hoạch vào memory, vì phần vượt quá 200.000 token context sẽ bị cắt (truncated).
- Lead tạo các subagent với nhiệm vụ nghiên cứu cụ thể. Mỗi subagent tự tìm kiếm và trả về kết quả.
- Lead tổng hợp và quyết định có cần nghiên cứu thêm không.
- Một `CitationAgent` riêng gán nguồn trích dẫn cho các nhận định.
- Opus 4 làm lead kết hợp Sonnet 4 làm subagent cho kết quả tốt hơn **90,2%** so với một agent Opus 4 đơn lẻ trên bộ đánh giá research nội bộ của Anthropic.

Hai lựa chọn cấu trúc ảnh hưởng đến hiệu năng:

1. **Đồng bộ (synchronous):** lead đợi cả nhóm subagent xong mới đi tiếp. Điều phối đơn giản, nhưng một subagent chậm sẽ làm chậm cả hệ thống.
2. **Truyền qua lead hay qua storage:** chuyển mọi output qua lead dễ thành "tam sao thất bản". Thay vào đó, subagent có thể ghi kết quả vào **external storage** và chỉ trả về một tham chiếu nhẹ (lightweight reference). Cách này giữ nguyên chi tiết và tránh chép output lớn qua hội thoại.

## 4. Khi nào subagent đáng giá, và chi phí bao nhiêu?

Nhiều đội đã mất hàng tháng xây hệ thống đa agent để rồi nhận ra rằng cải thiện prompt của một agent đơn lẻ cũng cho kết quả tương đương. **Một agent đơn lẻ với tool tốt làm được nhiều hơn bạn nghĩ.** Subagent chỉ thắng trong 3 tình huống:

| Tình huống | Vấn đề khi dùng một agent | Subagent giúp gì |
|---|---|---|
| **Context pollution** (ô nhiễm ngữ cảnh) | Output của một subtask (ví dụ hơn 2.000 token lịch sử đơn hàng) làm loãng suy luận ở bước sau | Context sạch, tách biệt, chỉ trả về bản tóm tắt |
| **Parallel work** (làm song song) | Một agent tìm kiếm tuần tự chỉ bao quát được phạm vi hẹp | Nhiều subagent khám phá nhiều khía cạnh cùng lúc |
| **Specialization** (chuyên môn hóa) | Quá nhiều tool (thường từ 20 trở lên) thuộc các lĩnh vực không liên quan làm model chọn tool kém chính xác | Mỗi subagent có bộ tool tập trung và system prompt riêng |

Một số điểm cần nhớ:

- **Context isolation** hiệu quả nhất khi subtask tạo ra nhiều context (hơn 1.000 token) mà phần lớn không cần cho task chính, ví dụ các thao tác lookup hay retrieval cần lọc trước khi dùng.
- **Specialization cũng là một biện pháp bảo mật.** Trong Agent SDK, mỗi subagent có system prompt và danh sách tool riêng. Một reviewer chỉ có tool read-only thì đọc được file nhưng không sửa được.

### Chi phí

- **Token là chi phí lớn nhất.** Theo ghi chú khóa học, hệ thống đa agent thường dùng **gấp 3–10 lần** token so với một agent cho cùng task. Bài viết kỹ thuật của Anthropic về hệ thống Research đưa ra con số so với chat thường: agent khoảng 4 lần, multi-agent khoảng 15 lần. Chi phí đến từ việc nhân bản context ở mỗi agent, tin nhắn giữa các agent và bản tóm tắt ở mỗi lần bàn giao (handoff).
- **Song song không chủ yếu để nhanh.** Các subagent chạy song song xong trong thời gian của subagent chậm nhất, nhưng tổng hệ thống vẫn tốn nhiều token hơn. Lợi ích thật của song song là **độ bao quát (thoroughness)**. Chỉ đáng tiền khi task đủ giá trị.

### Khi nào không nên tách

- Mọi agent cần chung một context, hoặc các agent phụ thuộc chặt vào nhau.
- Phần lớn task lập trình (coding) có ít phần thực sự song song được so với research.

### Rủi ro của việc điều phối

- Phiên bản đầu của hệ thống Research từng khởi chạy tới **50 subagent** cho các truy vấn đơn giản.
- Tách lập kế hoạch, thực thi và review thành các agent riêng dễ làm mất context ở mỗi điểm bàn giao, dẫn đến tốn token cho điều phối nhiều hơn cho thực thi.
- Mỗi agent thêm vào là thêm một điểm có thể lỗi và thêm một prompt phải bảo trì.

## Hiểu lầm thường gặp

- **"Agent luôn tốt hơn workflow."** Sai. Agent đổi tính dự đoán và chi phí lấy sự linh hoạt. Nếu các bước đã biết trước thì workflow tốt hơn.
- **"Có tool thì phải là agent."** Sai. Workflow cũng gọi tool. Điều phân biệt là ai quyết định bước tiếp theo.
- **"Multi-agent chạy song song nên rẻ và nhanh hơn."** Sai. Tổng token tăng mạnh. Lợi ích chính là độ bao quát.
- **"Orchestrator thấy mọi thứ subagent đã làm."** Sai. Nó chỉ nhận thông điệp cuối cùng.

## Câu hỏi tự kiểm tra

1. Một hệ thống phân loại email thành 4 nhóm cố định rồi chuyển cho 4 prompt chuyên biệt. Đây là workflow hay agent? Vì sao?
2. Team bạn muốn chuyển một chatbot hỗ trợ khách hàng (hiện là một agent với 8 tool) sang kiến trúc 5 subagent. Bạn sẽ hỏi những câu gì trước khi đồng ý?
3. Subagent của bạn đọc 40 file log và trả về "Không tìm thấy lỗi". Orchestrator không thể kiểm chứng. Bạn sửa thiết kế thế nào?
4. Vì sao giới hạn tool của một subagent reviewer ở mức read-only vừa là quyết định chất lượng, vừa là quyết định bảo mật?

<details>
<summary>Đáp án gợi ý</summary>

1. Workflow (routing). Các nhóm và đường đi được định nghĩa trước trong code. Model chỉ phân loại, không quyết định luồng.
2. Context có bị ô nhiễm không? Có phần việc nào song song được không? Có quá nhiều tool khác lĩnh vực khiến chọn tool sai không? Nếu không rơi vào 3 tình huống này, hãy cải thiện prompt và tool của agent hiện tại trước. Đồng thời ước lượng chi phí token tăng thêm (nhiều lần so với hiện tại).
3. Yêu cầu subagent trả về kết quả có cấu trúc kèm bằng chứng (file, dòng, đoạn log), hoặc ghi kết quả chi tiết vào external storage và trả về tham chiếu để orchestrator hay code kiểm tra.
4. Chất lượng: bộ tool nhỏ, tập trung giúp chọn tool chính xác hơn. Bảo mật: kể cả khi bị prompt injection hoặc suy luận sai, subagent cũng không thể sửa file.

</details>

## Nguồn

- Ghi chú khóa học trong issue [#27](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/27). Nội dung dựa trên khóa CCDV-F (Anthropic Partner Academy).
- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): phân loại workflow/agent và các pattern.
- Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system): LeadResearcher, CitationAgent, con số 90,2% và chi phí token.
- Tài liệu bổ sung bên thứ ba (không phải nguồn chính thức): Certsafari, các bài về Agent SDK query loop và workflow patterns.
- [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents): context mới và ngoại lệ fork. Truy cập: 2026-12-04.
- Truy cập: 2026-11-30. Các con số trong bài lấy từ ghi chú khóa học và bài viết trên, **chưa đối chiếu lại nguyên văn** (UNVERIFIED).
