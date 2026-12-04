# 1.1. Choosing an Agent Architecture and Runtime

> Issue: [#35 1.1. Choosing an agent architecture and runtime](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/35) · Thuộc: D1. Agents and Workflows, cấu trúc đề mới ([#34](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/34))

## Mục tiêu

Sau bài này, bạn có thể:

- Quyết định một yêu cầu nghiệp vụ cần **single call**, **fixed workflow** hay **autonomous agent**, dựa trên mức chịu lỗi (error tolerance) của nó.
- Ghép một task với đúng pattern: **prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer**.
- Quyết định khi nào chia việc cho orchestrator và subagent, và cái giá phải trả.
- Chọn giữa **Client SDK**, **Agent SDK** và **Claude Managed Agents**, cũng như giữa managed và self-hosted sandbox khi có ràng buộc audit/compliance.

## Câu hỏi trung tâm

> Khi nào nên dùng workflow, khi nào nên dùng agent, khi nào cần multi-agent, và nên triển khai bằng công nghệ nào?

**Nguyên tắc:** không phải ứng dụng AI nào cũng cần agent. Hãy chọn kiến trúc **đơn giản nhất** đáp ứng được yêu cầu về độ chính xác, tính linh hoạt, chi phí và khả năng kiểm soát.

## I. Workflow và agent

### Workflow

**Workflow** là quy trình mà developer định nghĩa trước từng bước. LLM chỉ thực hiện những nhiệm vụ được giao trong quy trình. **Code quyết định:**

- Gọi LLM ở bước nào.
- Dùng tool nào.
- Kết quả bước trước được truyền sang bước sau thế nào.
- Điều kiện nào thì tiếp tục hoặc dừng.
- Khi nào kiểm tra tính hợp lệ của kết quả.

<details>
<summary>Ví dụ: hệ thống xử lý yêu cầu hoàn tiền</summary>

<img width="643" height="449" alt="Workflow hoàn tiền" src="https://github.com/user-attachments/assets/3613f9b2-e17c-4b1b-8960-c740d7442b8a" />

</details>

### Agent

**Agent** là hệ thống trong đó LLM quyết định bước tiếp theo. Agent có thể:

- Tự chọn tool.
- Đọc kết quả trả về từ tool.
- Quyết định có cần dùng tool tiếp theo hay không.
- Điều chỉnh kế hoạch khi gặp lỗi.
- Tiếp tục cho đến khi tự đánh giá là đã xong.

<details>
<summary>Ví dụ: yêu cầu agent điều tra lỗi trong một dự án React</summary>

Agent có thể tự quyết định:

1. Đọc cấu trúc dự án.
2. Tìm các component liên quan.
3. Đọc API và các hook.
4. Phân tích nguyên nhân lỗi.
5. Sửa nhiều file.
6. Chạy test.
7. Nếu test thất bại, tiếp tục tìm và sửa.
8. Báo cáo kết quả.

Không ai biết trước sẽ phải đọc bao nhiêu file hay chạy test bao nhiêu lần. Đó là dấu hiệu của một task cần agent.

</details>

### So sánh

Task càng rõ ràng và càng cần nhất quán thì càng nên ưu tiên workflow.

| Tiêu chí | Workflow | Agent |
|---|---|---|
| Ai quyết định bước tiếp theo? | Developer/code | LLM |
| Luồng xử lý | Cố định | Linh hoạt |
| Khả năng dự đoán | Cao | Thấp hơn |
| Khả năng thích ứng | Hạn chế | Cao |
| Chi phí và latency | Thường thấp hơn | Có thể cao hơn |
| Phù hợp | Quy trình rõ ràng | Nhiệm vụ phức tạp, mở |

### Error tolerance: biến số hay bị quên

Mục tiêu của bài nhắc tới **error tolerance**. Cùng một task, mức chịu lỗi khác nhau sẽ dẫn đến kiến trúc khác nhau:

- **Chịu lỗi thấp** (tài chính, y tế, hoàn tiền): ưu tiên workflow có các bước kiểm tra bằng code. Mỗi path phải verify được.
- **Chịu lỗi cao hơn** (gợi ý, nghiên cứu, bản nháp có người review): có thể chấp nhận agent để đổi lấy sự linh hoạt.

*(Diễn giải của người học dựa trên mục tiêu bài học. Mục tiêu không nói cụ thể cách đánh giá error tolerance.)*

### Ví dụ chọn kiến trúc

| Bài toán | Giải pháp nên cân nhắc |
|---|---|
| Tóm tắt một đoạn văn | Single LLM call |
| Chatbot trả lời về chính sách nhân sự; tài liệu gồm 500 file PDF thường xuyên cập nhật | LLM + RAG (retrieval) |
| Phân loại và xử lý ticket | Workflow + routing |
| Tự động sửa lỗi trên nhiều file | Agent |
| Nghiên cứu nhiều lĩnh vực độc lập | Multi-agent |

## II. Năm workflow pattern

### 1. Prompt chaining

Chia task thành nhiều bước cố định. Output của bước trước là input của bước sau.

**Dùng khi:**

- Task chia được thành các bước rõ ràng.
- Output mỗi bước là đầu vào cho bước tiếp theo.
- Chấp nhận latency cao hơn để đổi lấy độ chính xác.
- Cần kiểm tra kết quả ở giữa quy trình (gate).

<details>
<summary>Ví dụ: ứng dụng tạo tài liệu kỹ thuật</summary>

1. Phân tích yêu cầu.
2. Tạo cấu trúc tài liệu.
3. Viết nội dung.
4. Kiểm tra tính nhất quán.
5. Xuất tài liệu.

<img width="432" height="385" alt="Prompt chaining" src="https://github.com/user-attachments/assets/28ccc4df-d2c3-4028-ab95-5e263601e344" />

</details>

> **Analogy frontend:** giống một chuỗi `.then()` hoặc pipeline build (lint → test → build → deploy), mỗi bước có thể chặn nếu thất bại.

### 2. Routing

Phân loại input trước, rồi chuyển nó đến prompt, tool hoặc model chuyên biệt.

**Điểm đặc biệt:** routing còn giúp **tối ưu chi phí**: yêu cầu đơn giản đi tới model nhỏ, yêu cầu phức tạp đi tới model mạnh.

<details>
<summary>Ví dụ: AI assistant hỗ trợ nhân viên công ty</summary>

<img width="602" height="437" alt="Routing" src="https://github.com/user-attachments/assets/37e4767e-c516-4b0f-afd3-e4668ab8160d" />

- "Tôi còn bao nhiêu ngày nghỉ phép?" → HR workflow.
- "Tại sao API trả về lỗi 500?" → Tech workflow.
- "Doanh thu tháng này là bao nhiêu?" → Finance workflow.

</details>

> **Analogy frontend:** giống React Router. Một bước phân loại chọn "route", mỗi route có component (prompt) riêng.

### 3. Parallelization – Sectioning

Chia task thành nhiều công việc **độc lập, đã được developer định nghĩa trước**, chạy song song rồi tổng hợp kết quả.

**Điểm đặc biệt:** subtask được định nghĩa **bằng code**, không phải do LLM quyết định.

<details>
<summary>Ví dụ: hệ thống review pull request</summary>

<img width="431" height="259" alt="Sectioning" src="https://github.com/user-attachments/assets/38349c6d-011f-4061-852a-384ed56cbea4" />

Developer định nghĩa sẵn 3 nhiệm vụ chạy song song:

- Kiểm tra lỗi bảo mật.
- Kiểm tra rò rỉ thông tin nhạy cảm.
- Kiểm tra các đoạn code không an toàn.

</details>

> **Analogy frontend:** `Promise.all([checkSecurity(), checkSecrets(), checkUnsafeCode()])`, danh sách promise cố định trong code.

### 4. Parallelization – Voting

Chạy **cùng một task** nhiều lần để có nhiều kết quả, sau đó kết hợp hoặc chọn kết quả đáng tin cậy hơn.

**Điểm đặc biệt:** voting **không** chia task thành nhiều phần. Mọi lần chạy đều làm cùng một việc.

<details>
<summary>Ví dụ: hệ thống review code</summary>

<img width="426" height="280" alt="Voting" src="https://github.com/user-attachments/assets/2fef4110-663f-424a-b72b-482280e924b2" />

Hệ thống chạy cùng một tác vụ đánh giá 5 lần rồi tổng hợp kết quả để có nhận định đáng tin hơn. Ý tưởng tương tự brainstorm nhóm. Voting tận dụng chính tính non-determinism của LLM (xem [1.2 How LLMs Behave](1.2-How-LLMs-Behave)).

</details>

### 5. Orchestrator-workers

Một LLM trung tâm (orchestrator) phân tích task **lúc chạy**, tự quyết định cách chia việc và giao cho các worker.

> **Dễ nhầm với sectioning.** Khác biệt nằm ở **ai định nghĩa subtask**: sectioning thì code định nghĩa trước; orchestrator-workers thì LLM quyết định dựa trên input. Số lượng và nhiệm vụ của worker thay đổi theo input.

<details>
<summary>Ví dụ: nâng cấp ứng dụng React</summary>

> Hãy nâng cấp ứng dụng React từ phiên bản cũ lên phiên bản mới, kiểm tra các breaking changes và cập nhật toàn bộ code liên quan.

<img width="429" height="360" alt="Orchestrator-workers" src="https://github.com/user-attachments/assets/982a476a-ef0f-403b-af02-d780d8dc4f26" />

Orchestrator đọc yêu cầu, phân tích dự án rồi quyết định:

- Worker A: kiểm tra dependencies.
- Worker B: phân tích các component bị ảnh hưởng.
- Worker C: kiểm tra routing và API.
- Worker D: kiểm tra test.

Với một dự án khác, danh sách worker có thể hoàn toàn khác.

</details>

### 6. Evaluator-optimizer

Một LLM tạo kết quả, một LLM khác đánh giá và phản hồi. Vòng lặp tiếp tục cho đến khi đạt chất lượng mong muốn hoặc chạm điều kiện dừng.

**Điều kiện tiên quyết:** phải có **tiêu chí đánh giá rõ ràng**. Nếu không định nghĩa được thế nào là tốt, evaluator cũng không biết phải cải thiện gì. Luôn đặt giới hạn số vòng lặp để tránh lặp vô hạn.

<details>
<summary>Ví dụ: dịch thuật văn học</summary>

1. Generator dịch đoạn văn.
2. Evaluator kiểm tra độ chính xác, ngữ cảnh và văn phong.
3. Evaluator đưa ra phản hồi.
4. Generator sửa bản dịch.
5. Lặp lại cho đến khi đạt tiêu chí.

<img width="429" height="357" alt="Evaluator-optimizer" src="https://github.com/user-attachments/assets/9c2a39fb-5c8e-41ec-9f7a-fa32828d7a43" />

</details>

> Mục tiêu bài nói "5 pattern": prompt chaining, routing, parallelization (gồm hai biến thể sectioning và voting), orchestrator-workers, evaluator-optimizer.

### Bảng tra nhanh

| Dấu hiệu của task | Pattern |
|---|---|
| Các bước tuần tự, biết trước, cần gate ở giữa | Prompt chaining |
| Input thuộc các nhóm khác nhau, mỗi nhóm xử lý khác | Routing |
| Nhiều phần độc lập, **biết trước** | Sectioning |
| Cần độ tin cậy cao cho **một** quyết định | Voting |
| Phần việc con **không biết trước**, phụ thuộc input | Orchestrator-workers |
| Có tiêu chí chất lượng rõ, cải thiện được qua phản hồi | Evaluator-optimizer |
| Các bước không biết trước và phụ thuộc kết quả từng bước | Autonomous agent |

## III. Khi nào cần orchestrator và subagent?

Chỉ khi rơi vào một trong ba tình huống: **context pollution**, **parallel work** hoặc **specialization**. Cái giá là token tăng nhiều lần, cùng nhiều điểm có thể lỗi hơn. Xem phân tích đầy đủ ở [Agent Architecture](Agent-Architecture#4-khi-nào-subagent-đáng-giá-và-chi-phí-bao-nhiêu).

## IV. Chọn runtime

| Câu hỏi | Nếu "có" |
|---|---|
| Cần kiểm soát từng bước của loop, quy tắc dừng riêng, tự cắt tỉa context? | **Client SDK** |
| Muốn có sẵn loop, built-in tools, hooks, subagents, chạy trong hạ tầng của mình? | **Agent SDK** |
| Task chạy dài, không muốn vận hành sandbox, session storage, event log? | **Claude Managed Agents** |
| Dùng Managed Agents nhưng dữ liệu hoặc dịch vụ nội bộ không được ra ngoài mạng, hoặc cần audit riêng? | **Self-hosted sandbox** |
| Có yêu cầu ZDR/HIPAA BAA? | Managed Agents (bản Anthropic host) **không** đủ điều kiện ZDR hay HIPAA. Ngoại lệ: self-hosted Managed Agents dưới Legacy ZDR. Nếu không, cân nhắc Agent SDK hoặc Client SDK trong hạ tầng của bạn, và kiểm tra từng tính năng dùng tới trong bảng feature eligibility |

Chi tiết từng runtime có ở [Agent Construction with Claude](Agent-Construction-with-Claude).

## Hiểu lầm thường gặp

- **"Sectioning và orchestrator-workers giống nhau vì đều chạy song song."** Sai. Khác nhau ở chỗ subtask do code hay do LLM định nghĩa.
- **"Voting là chia task cho nhiều model."** Sai. Voting chạy cùng một task nhiều lần.
- **"Evaluator-optimizer luôn cải thiện kết quả."** Chỉ khi có tiêu chí đánh giá rõ ràng và giới hạn vòng lặp.
- **"Task khó thì cần agent."** Chưa chắc. Task khó nhưng các bước biết trước vẫn nên dùng workflow.

## Câu hỏi tự kiểm tra

1. Hệ thống nhận hóa đơn PDF, trích xuất 10 field cố định, validate bằng code rồi ghi vào ERP. Mức chịu lỗi rất thấp. Kiến trúc nào phù hợp?
2. Một tool review PR luôn chạy 3 kiểm tra (security, performance, style) song song. Đây là sectioning hay orchestrator-workers?
3. Bạn cần một bản tóm tắt pháp lý mà team pháp chế có checklist 12 tiêu chí. Pattern nào giúp nâng chất lượng, và cần điều kiện gì để nó không lặp vô hạn?
4. Một công ty y tế muốn agent chạy nhiều giờ, cần ZDR. Bạn có chọn Managed Agents không? Vì sao?

<details>
<summary>Đáp án gợi ý</summary>

1. Fixed workflow (prompt chaining): trích xuất → validate bằng code → ghi. Có thể chỉ cần một LLM call cho bước trích xuất. Không cần agent vì các bước đã biết trước và mức chịu lỗi thấp.
2. Sectioning. Ba kiểm tra được định nghĩa sẵn trong code, không do LLM quyết định.
3. Evaluator-optimizer, dùng checklist 12 tiêu chí làm tiêu chí đánh giá. Cần giới hạn số vòng và điều kiện dừng khi đạt đủ tiêu chí.
4. Không chọn Managed Agents bản Anthropic host: theo trang API and data retention, nó không đủ điều kiện ZDR (session là tài nguyên có trạng thái, transcript lưu tới khi bạn xóa) và cũng không đủ điều kiện HIPAA. Hai hướng còn lại: self-hosted Managed Agents dưới Legacy ZDR (bạn tự lưu transcript), hoặc Agent SDK chạy trong hạ tầng của mình và tự xây phần chạy dài. Dù chọn hướng nào, vẫn phải kiểm tra từng tính năng và model có nằm trong diện ZDR không (ví dụ các model Fable yêu cầu lưu dữ liệu 30 ngày).

</details>

## Nguồn

- Ghi chú khóa học trong issue [#35](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/35), dựa trên khóa CCDV-F (Anthropic Partner Academy).
- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): định nghĩa các workflow pattern.
- Phạm vi thi chính thức: Exam Guide v1.1, xem `certification/claude-developer-foundations/exam-blueprint.md`.
- [API and data retention](https://platform.claude.com/docs/en/build-with-claude/zero-data-retention): Managed Agents không đủ điều kiện ZDR và HIPAA, ngoại lệ self-hosted dưới Legacy ZDR. Truy cập: 2026-12-04.
- Truy cập: 2026-11-30; cập nhật 2026-12-04.
