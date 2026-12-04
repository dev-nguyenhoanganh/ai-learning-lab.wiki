# Agent Construction with Claude

> Issue: [#28 Agent Construction with Claude](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/28) · Thuộc: D1. Agents and Workflows ([#26](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/26))

## Mục tiêu

Sau bài này, bạn có thể:

- Chọn giữa **Client SDK**, **Agent SDK** và **Claude Managed Agents** dựa trên mức độ mỗi lựa chọn lo giúp bạn agent loop, tool và hosting.
- Mô tả bốn khối xây dựng của Managed Agents: **agent, environment, session, events**.
- Phân biệt ba mô hình triển khai: Agent SDK trong process của bạn, Managed Agents với cloud sandbox của Anthropic, và Managed Agents với self-hosted sandbox.
- Dùng `query()`, tool permissions, giới hạn lượt chạy, **hooks** và **subagents** trong Agent SDK.

## Vấn đề

Bạn đã biết agent là một vòng lặp: gửi prompt, model yêu cầu tool, chạy tool, gửi kết quả lại, lặp đến khi xong (xem [Agent Architecture](Agent-Architecture)). Câu hỏi tiếp theo rất thực tế: **ai viết và chạy vòng lặp đó, tool chạy ở đâu, trạng thái lưu ở đâu?** Chọn sai thì bạn hoặc phải tự xây rất nhiều hạ tầng, hoặc mất quyền kiểm soát mà yêu cầu compliance cần.

## Khái niệm cốt lõi: agent harness

**Harness** là phần code chạy agent loop xung quanh model. Nó:

1. Gửi prompt.
2. Thực thi tool mà Claude yêu cầu.
3. Đưa kết quả quay lại model.
4. Quyết định khi nào dừng.

Các cách xây Claude agent khác nhau chủ yếu ở việc **ai viết và chạy harness**: chính bạn, một thư viện chạy trong process của bạn, hay Anthropic.

<img width="777" height="503" alt="Các cách xây Claude agent" src="https://github.com/user-attachments/assets/54497b0c-4e6f-4047-be35-2917e478488f" />

> **Analogy frontend:** giống khác biệt giữa tự viết `fetch` + state management, dùng một thư viện như React Query trong app, và dùng một BaaS (Backend-as-a-Service) lo cả server lẫn storage. **Chỗ analogy không đúng:** ở đây phần "ai chạy" còn quyết định dữ liệu (tool input/output, lịch sử phiên) nằm ở đâu, điều này ảnh hưởng trực tiếp đến compliance.

## 1. Bốn cách xây dựng một Claude agent

| Lựa chọn | Ai chạy vòng lặp | Tool | Phù hợp khi |
|---|---|---|---|
| **Client SDK** | Bạn tự viết tool loop (hoặc dùng beta tool runner) | Bạn tự định nghĩa và thực thi | Cần kiểm soát chi tiết: custom loop, quy tắc dừng riêng, tự cắt tỉa context |
| **Agent SDK** | Thư viện Python/TypeScript; SDK chạy Claude Code binary như một **tiến trình con** (subprocess) bên trong ứng dụng của bạn | Có sẵn: Read, Edit, Bash, Grep...; kèm permissions, sessions, hooks, subagents, MCP | Muốn nhanh chóng đưa một coding agent vào dịch vụ của mình |
| **Claude Managed Agents** | Anthropic host harness, bạn cấu hình qua Claude API | Có sẵn: Bash, thao tác file, web search/fetch, MCP; kèm prompt caching và compaction | Task chạy dài (hàng phút, hàng giờ) mà không muốn tự quản lý sandbox, lớp chạy tool hay lưu phiên |
| **Claude Code CLI** | Claude Code trong terminal | Có sẵn | Phát triển tương tác hoặc task làm một lần |

Quy tắc chọn: đi từ **ít hạ tầng nhất** mà vẫn đáp ứng yêu cầu kiểm soát. Cần kiểm soát từng bước thì dùng Client SDK. Muốn agent đầy đủ chạy trong hệ thống của mình thì dùng Agent SDK. Không muốn vận hành gì cả thì dùng Managed Agents.

## 2. Bốn khối xây dựng của Claude Managed Agents

| Khối | Là gì |
|---|---|
| **Agent** | Gồm model, system prompt, tools, MCP servers và skills. Tạo một lần, gọi lại bằng ID qua nhiều session |
| **Environment** | Nơi session chạy: cloud sandbox do Anthropic quản lý, hoặc self-hosted sandbox trên hạ tầng của bạn |
| **Session** | Một phiên agent đang chạy để làm một task cụ thể trong một environment. Kết quả stream qua **SSE** (server-sent events); bạn có thể gửi thêm user event để **steer** (điều hướng) hoặc **interrupt** (ngắt) |
| **Events** | Các thông điệp giữa ứng dụng và agent: user turns, tool results, status updates. Lịch sử được lưu trên server |

> **Analogy:** Agent giống một "class" cấu hình, Session là một "instance" đang chạy, Environment là "máy" chạy instance, Events là "log" giao tiếp hai chiều.

**Lưu ý compliance (đã đối chiếu docs 2026-12-04):** Managed Agents hỗ trợ task dài, session có trạng thái (stateful sessions) và chạy định kỳ qua scheduled deployments. Vì session là tài nguyên có trạng thái và transcript được lưu cho tới khi bạn xóa, trang API and data retention ghi Managed Agents **không đủ điều kiện ZDR** (cả Legacy ZDR lẫn EFS ZDR) và **không đủ điều kiện HIPAA**. Ngoại lệ duy nhất: **self-hosted Managed Agents** dưới Legacy ZDR, vì khi đó bạn tự lưu transcript.

## 3. Ba mô hình triển khai

| Mô hình | Vòng lặp và model | Tool chạy ở đâu | Ai quản lý hạ tầng |
|---|---|---|---|
| **Agent SDK trong process của bạn** | Trong process của bạn | Trong process của bạn (container hoặc serverless) | Bạn, kể cả lưu session nếu cần |
| **Managed Agents + cloud sandbox** | Anthropic | Cloud sandbox của Anthropic | Anthropic: sandbox, network egress controls, mount file/repo, vòng đời sandbox |
| **Managed Agents + self-hosted sandbox** | Control plane của Anthropic | **Hạ tầng của bạn** | Bạn quản lý sandbox; Anthropic điều phối |

Với self-hosted sandbox:

- Bạn kiểm soát file, process và mạng nơi tool chạy.
- **Tool input/output vẫn được gửi về phía Anthropic** vì model và phần điều phối nằm ở đó.
- Theo ghi chú khóa học, skills và memory stores được đưa vào sandbox và đồng bộ qua thư mục `/mnt/memory/` bởi SDK worker (UNVERIFIED).

**Khi nào chọn self-hosted sandbox?**

- Dữ liệu không được rời khỏi ranh giới mạng của bạn.
- Agent cần truy cập dịch vụ nội bộ không có đường định tuyến công khai (not publicly routable).
- Cần kiểm soát compliance/audit riêng.

Nếu không rơi vào các trường hợp trên, cloud sandbox giảm gánh nặng vận hành.

## 4. Agent SDK: vòng lặp `query()`

Agent SDK cung cấp sẵn agent loop qua hàm `query()`. Bạn chỉ cần:

1. Truyền **prompt**: yêu cầu agent thực hiện.
2. Truyền **options**: quyền, tools, giới hạn.
3. Đọc các **message** mà SDK stream về.

<img width="779" height="628" alt="Agent SDK query loop" src="https://github.com/user-attachments/assets/4481b732-e247-48ae-8190-134dfd3ab8f7" />

## 5. Tool permissions, giới hạn lượt chạy và ngân sách

### Ba option kiểm soát tool

| Option | Chức năng | Ý nghĩa |
|---|---|---|
| `allowedTools` | Auto-approve | Tự động cho phép các tool được liệt kê |
| `disallowedTools` | Block | Chặn hoàn toàn các tool được liệt kê |
| `permissionMode` | Permission policy | Mức kiểm soát và yêu cầu phê duyệt |

> **Bẫy hay gặp:** `allowedTools` **không** có nghĩa là "chỉ cho phép những tool này". Nó nghĩa là "những tool này không cần hỏi". Muốn chặn hẳn thì dùng `disallowedTools`.

### `canUseTool`: phê duyệt do ứng dụng quyết định

`canUseTool` là callback cho ứng dụng quyết định có chấp nhận một tool call hay không:

- Agent muốn đọc file: cho phép tự động.
- Agent muốn sửa source code: yêu cầu người dùng xác nhận.
- Agent muốn chạy lệnh nguy hiểm: từ chối.

<img width="775" height="217" alt="canUseTool" src="https://github.com/user-attachments/assets/eedf75e6-d440-4bec-9f71-98bb1dc96c36" />

### Giới hạn lượt chạy và chi phí

| Option | Ý nghĩa |
|---|---|
| `maxTurns` | Giới hạn số lượt agent thực thi |
| `maxBudgetUsd` | Giới hạn ngân sách cho một lần chạy |

### Result subtype

| Subtype | Ý nghĩa |
|---|---|
| `success` | Hoàn thành thành công |
| `error_max_turns` | Vượt giới hạn số lượt |
| `error_max_budget_usd` | Vượt ngân sách |
| `error_during_execution` | Lỗi trong quá trình thực thi |
| `error_max_structured_output_retries` | Không tạo được structured output hợp lệ sau số lần retry cho phép |

Hai điều cần nhớ:

- **Chỉ `success` mới có field `result`** chứa kết quả cuối cùng. Code đọc `result` mà không kiểm tra subtype sẽ lỗi ở các trường hợp còn lại.
- Nếu agent vượt `maxTurns`, bạn có thể lưu `session_id` và **resume** session đó với giới hạn mới, thay vì chạy lại từ đầu.

## 6. Hooks: kiểm soát tất định trong vòng đời agent

**Hook** là code do developer định nghĩa, chạy tại các thời điểm cố định trong vòng đời agent. Khác với prompt, hook **không phụ thuộc vào việc model có nhớ làm một việc hay không**.

Ví dụ: bạn muốn agent không bao giờ sửa file `.env`.

- Viết "Không được sửa `.env`" trong prompt: chỉ là **chỉ dẫn** cho model. Model có thể quên, hiểu sai hoặc bị prompt injection.
- Dùng hook `PreToolUse` kiểm tra đường dẫn trước khi tool chạy: đây là **cơ chế kiểm soát thực sự**, chạy bằng code.

> **Analogy frontend:** prompt giống dòng comment "đừng gọi API này khi chưa login"; hook giống một **route guard** hoặc **axios interceptor** chặn request ngay ở tầng code.

### Các hook quan trọng

| Hook | Ứng dụng |
|---|---|
| `PreToolUse` | Kiểm tra, chặn hoặc sửa tool call trước khi thực thi |
| `PostToolUse` | Ghi log sau khi tool thực thi |
| `UserPromptSubmit` | Bổ sung context trước khi prompt được gửi cho Claude |
| `PreCompact` | Lưu lịch sử trước khi context bị nén |
| `Stop` | Lưu trạng thái khi agent dừng |
| `SubagentStop` | Thu thập kết quả khi subagent kết thúc |

Docs Agent SDK hooks xác nhận một số event chỉ có ở TypeScript SDK, ví dụ `SessionStart`, `SessionEnd`, `PostCompact`, `StopFailure`, `PostToolBatch`, `TaskCompleted`, `InstructionsLoaded`. Trong Python, `SessionStart` và `SessionEnd` chỉ dùng được dưới dạng shell hook trong settings file. Chi tiết ở [D1.2](D1.2-Agent-SDK-Construction-and-Hooks).

### Ví dụ: bảo vệ file `.env`

Luồng xử lý:

1. Claude yêu cầu ghi file.
2. `PreToolUse` được gọi trước khi thực thi.
3. Hook kiểm tra đường dẫn file.
4. Nếu là `.env`, hook trả về `deny`.
5. Tool không được thực thi.

```ts
const options = {
  hooks: {
    PreToolUse: [
      {
        matcher: "Write|Edit",
        hooks: [
          async (input, toolUseID, context) => {
            const filePath = input.tool_input?.file_path;

            if (filePath?.endsWith(".env")) {
              return {
                hookSpecificOutput: {
                  hookEventName: input.hook_event_name, // bắt buộc trong hookSpecificOutput
                  permissionDecision: "deny",
                  permissionDecisionReason: "Không được sửa file .env",
                },
              };
            }

            return {};
          },
        ],
      },
    ],
  },
};
```

> Hook có quyền từ chối tool call **ngay cả khi session dùng `bypassPermissions`**. Đây là lý do hook có giá trị lớn để xây cơ chế bảo vệ ở tầng runtime.

### Hook còn làm được gì?

- **Audit logging**: ghi lại mọi thao tác sửa file và chạy lệnh.
- **Context injection**: tự động bổ sung thông tin dự án trước khi Claude xử lý yêu cầu.
- **Transcript archiving**: lưu lịch sử hội thoại trước khi context bị compaction.
- **Lifecycle management**: lưu session state, tổng hợp kết quả khi subagent kết thúc.

## 7. Subagents trong Agent SDK

Thay vì để một agent làm mọi thứ, bạn chia việc cho các agent chuyên biệt theo mô hình orchestrator–subagent.

<img width="777" height="323" alt="Orchestrator và subagent" src="https://github.com/user-attachments/assets/e05f2712-ea08-46ab-aa56-7b177228ec9e" />

### Khai báo subagent

Subagent được khai báo qua option `agents` (kiểu `AgentDefinition`). Hai thuộc tính bắt buộc là `description` và `prompt`; các thuộc tính hay dùng nhất:

| Property | Bắt buộc | Vai trò |
|---|---|---|
| `description` | Có | **Khi nào** orchestrator nên giao việc cho subagent này |
| `prompt` | Có | System prompt: subagent **phải làm gì** (hành vi, nhiệm vụ) |
| `tools` | Không | Subagent **được phép làm gì** (giới hạn tool). Liệt kê tool ở đây không có nghĩa là tool được tự duyệt. Bỏ trống thì kế thừa mọi tool dành cho subagent |
| `model` | Không | Model riêng (alias như `'sonnet'`, `'inherit'`, hoặc model ID đầy đủ) |

Ngoài ra docs còn liệt kê `disallowedTools`, `skills`, `memory`, `mcpServers`, `maxTurns`, `background`, `omitClaudeMd`, `effort`, `permissionMode` và vài trường khác. Bảng đầy đủ ở [D1.2](D1.2-Agent-SDK-Construction-and-Hooks) và docs [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents).

Orchestrator gọi subagent qua tool `Agent`. Trong các phiên bản SDK cũ, tool này tên là `Task`.

```ts
const options = {
  allowedTools: ["Read", "Glob", "Grep", "Agent"],
  agents: {
    "code-reviewer": {
      description: "Expert code reviewer.",
      prompt: "Analyze code quality and suggest improvements.",
      tools: ["Read", "Glob", "Grep"], // read-only: review được nhưng không sửa được
    },
  },
};
```

### Vì sao cần subagent?

- **Specialization**: mỗi agent có prompt và tool riêng.
- **Context isolation**: quá trình làm việc của subagent không bị đưa thẳng vào context của orchestrator, chỉ kết quả cuối cùng được trả về.

Xem thêm khi nào subagent thực sự đáng giá ở [Agent Architecture](Agent-Architecture).

## 8. Agent SDK hay Managed Agents?

<img width="777" height="672" alt="Agent SDK và Managed Agents" src="https://github.com/user-attachments/assets/b0fe4a94-3720-477f-a98c-1b1d1a231c51" />

| Tiêu chí | Agent SDK | Managed Agents |
|---|---|---|
| Hình thức | SDK trong ứng dụng | Hosted REST API |
| Quản lý sandbox | Bạn | Anthropic |
| Session storage | Bạn | Anthropic |
| Tùy chỉnh môi trường | Chủ động hơn | Theo khả năng của dịch vụ |
| Agent chạy dài | Bạn tự xây hạ tầng | Hỗ trợ phiên chạy bất đồng bộ dài hạn |

Chọn Managed Agents khi bạn xây sản phẩm agent chạy nhiều giờ, phục vụ nhiều khách hàng, và không muốn tự vận hành sandbox/container orchestration, session storage và hạ tầng event log.

Mô hình ứng dụng Agent SDK thực tế:

<img width="779" height="681" alt="Mô hình ứng dụng Agent SDK" src="https://github.com/user-attachments/assets/c0f40671-4139-4a48-a162-9751606d13db" />

## Hiểu lầm thường gặp

- **"`allowedTools` là whitelist."** Sai. Nó là danh sách auto-approve. Chặn hẳn thì dùng `disallowedTools`.
- **"Viết quy tắc trong system prompt là đủ an toàn."** Sai. Prompt là chỉ dẫn, hook mới là cơ chế kiểm soát.
- **"Self-hosted sandbox nghĩa là dữ liệu không rời khỏi hạ tầng của tôi."** Sai. Tool chạy ở chỗ bạn, nhưng tool input/output vẫn được gửi cho model ở phía Anthropic.
- **"Mọi result đều có field `result`."** Sai. Chỉ subtype `success` mới có.

## Câu hỏi tự kiểm tra

1. Một ngân hàng muốn agent truy cập database nội bộ không có địa chỉ công khai, nhưng không muốn tự xây agent loop. Chọn mô hình triển khai nào? Dữ liệu nào vẫn rời khỏi mạng của họ?
2. Agent của bạn thỉnh thoảng sửa file trong thư mục `migrations/` dù system prompt đã cấm. Bạn sửa thế nào cho chắc chắn?
3. Code của bạn đọc `message.result` và đôi khi bị `undefined`. Nguyên nhân có thể là gì?
4. Bạn khai báo `allowedTools: ["Read"]` và ngạc nhiên khi agent vẫn yêu cầu dùng `Bash`. Vì sao?

<details>
<summary>Đáp án gợi ý</summary>

1. Managed Agents với self-hosted sandbox: tool chạy trong mạng của họ và truy cập được dịch vụ nội bộ. Tool input/output vẫn được gửi về Anthropic vì model và phần điều phối nằm ở đó.
2. Dùng hook `PreToolUse` với matcher `Write|Edit`, kiểm tra đường dẫn và trả về `deny` cho `migrations/`. Hook chạy bằng code, không phụ thuộc vào model.
3. Run kết thúc với subtype khác `success` (ví dụ `error_max_turns`). Chỉ `success` mới có `result`. Hãy kiểm tra subtype trước.
4. `allowedTools` chỉ là danh sách auto-approve, không phải whitelist. Các tool khác vẫn có thể được yêu cầu và đi qua permission flow. Muốn chặn thì dùng `disallowedTools`.

</details>

## Nguồn

- Ghi chú khóa học trong issue [#28](https://github.com/dev-nguyenhoanganh/ai-learning-lab/issues/28), dựa trên khóa CCDV-F (Anthropic Partner Academy).
- Tài liệu chính thức nên đối chiếu: [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview), [Claude Managed Agents](https://platform.claude.com/docs).
- Tài liệu bổ sung bên thứ ba (không phải nguồn chính thức): Certsafari, bài về Agent SDK build paths và query loop.
- Cập nhật 2026-12-04 theo docs: [API and data retention](https://platform.claude.com/docs/en/build-with-claude/zero-data-retention) (ZDR, HIPAA và ngoại lệ self-hosted), [Agent SDK hooks](https://code.claude.com/docs/en/agent-sdk/hooks) (`hookEventName`, event chỉ có ở TypeScript), [Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents) (`AgentDefinition`), [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview) (SDK chạy Claude Code như tiến trình con). Tên các result subtype khớp với docs (xem [D1.2](D1.2-Agent-SDK-Construction-and-Hooks)).
- Truy cập: 2026-11-30; cập nhật 2026-12-04. Riêng `/mnt/memory/` vẫn **chưa đối chiếu với tài liệu chính thức** (UNVERIFIED).
