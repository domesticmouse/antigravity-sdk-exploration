# Python Antigravity SDK Capabilities for Web UI Integration

> **Ticket**: #3 (Part of #1)  
> **Primary sources inspected**:
> - [`google-antigravity/antigravity-sdk-python`](https://github.com/google-antigravity/antigravity-sdk-python) (`v0.1.24`, commit [`97c5c53d07`](https://github.com/google-antigravity/antigravity-sdk-python/tree/97c5c53d07), Python `>=3.10`, Apache-2.0) — source files under `google/antigravity/`, `google/antigravity/proto/localharness.proto`, `pyproject.toml`, and `examples/`.
> - Installed `google-antigravity-sdk` plugin skill docs (`SKILL.md`, `references/*.md`, `examples/getting_started/*.md`) and `antigravity-guide/references/sdk.md`.

---

## Executive Summary & Architectural Implications for Web UIs

The Python Antigravity SDK (`google-antigravity`) is **fully `asyncio`-native** and wraps a **bundled Go `localharness` subprocess** per active agent session over a **local JSON-encoded protobuf WebSocket**. Designing an alternate web UI (e.g., FastAPI/Starlette backend + browser client) around it is shaped by six concrete primitives and constraints:

1. **One `localharness` subprocess per active session**: Each `Agent` / `Conversation` spawns a child process and holds an open WebSocket; a web backend must manage a session pool with explicit lifecycle (`AsyncExitStack` / FastAPI `lifespan`) and idle eviction.
2. **Use `Conversation.receive_steps()` + `PostToolCallHook` for rich UIs, not just `ChatResponse`**: High-level `ChatResponse.chunks` only yields `Thought`, `Text`, and deduplicated `ToolCall` — it omits `ToolResult` payloads, subagent hierarchy (`depth`, `parent_trajectory_id`), `COMPACTION`, `FINISH`, and `WAITING_FOR_USER` states.
3. **Strict single-consumer / single-turn per `Conversation`**: `LocalConnection.receive_steps()` raises `RuntimeError` if two coroutines consume it concurrently, and `Conversation.send()` drains any in-flight turn before dispatching a new prompt. Multi-tab web UIs must serialize turns per session and fan out events through an internal pub/sub queue.
4. **No built-in session listing, deletion, or branching/forking**: The SDK persists and resumes sessions via `save_dir` + `conversation_id` + `SessionContinuationMode`, returning prior `history` on handshake, but the web backend must maintain its own session catalog (SQLite/JSON) and cannot fork a live trajectory via SDK APIs.
5. **No dedicated `Artifact` streaming event**: Artifacts (`task.md`, plans, generated images, scratch files) are written to disk under `app_data_dir` via standard tools. An "Artifacts" UI pane must watch `app_data_dir` or intercept file/image tool calls via `PostToolCallHook`.
6. **Async HITL hooks bridge cleanly to browsers via `asyncio.Future`**: Because `LocalHarnessEventProcessor` dispatches hooks, dynamic policies (`policy.ask_user`), and `ask_question` requests as background `asyncio` tasks, suspending a hook on a per-request `asyncio.Future` until the browser responds does **not** stall the harness WebSocket reader loop.

---

## 1. Architecture & Runtime Transport

The SDK is organized into three layers ([`references/architecture.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/references/architecture.md), [`conversation.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L15-L24)):

| Layer | Class | Source | Role |
|---|---|---|---|
| Layer 1 | `Agent` | [`agent.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/agent.py#L153-L270) | High-level async context manager; wires `HookRunner`, `ToolRunner`, `TriggerRunner`, `Policy` validation, and `Conversation`. |
| Layer 2 | `Conversation` | [`conversation.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L56-L113) | Stateful session; accumulates `Step` history, turn indices, compaction indices, usage deltas, and exposes `send()`, `receive_steps()`, `receive_chunks()`, `chat()`, `cancel()`. |
| Layer 3 | `Connection` / `ConnectionStrategy` | [`connection.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/connection.py#L580-L747) | Abstract transport contract. |

### How `LocalConnectionStrategy` Works Under the Hood

When entering `async with Agent(LocalAgentConfig(...)) as agent:` ([`local_connection.py:1634-1774`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L1634-L1774)):

1. **Binary discovery**: Locates the pre-compiled Go binary `google/antigravity/bin/localharness` bundled in the PyPI wheel (or `ANTIGRAVITY_HARNESS_PATH` / `PATH`) ([`pyproject.toml:63-67`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/pyproject.toml#L63-L67), [`local_connection.py:830-886`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L830-L886)).
2. **Stdio bootstrap handshake**: Spawns `localharness` via `subprocess.Popen`, writes a 4-byte little-endian length-prefixed protobuf `InputConfig` (`storage_directory`, `client_info`, `env`) to `stdin`, and reads a length-prefixed `OutputConfig` (`port`, per-session `api_key`) from `stdout`.
3. **Local WebSocket**: Connects via `websockets.connect(f"ws://{host}:{port}/", additional_headers={"x-goog-api-key": api_key}, max_size=None)` (tries `localhost` then `127.0.0.1` with exponential backoff up to 5 attempts).
4. **Conversation handshake**: Sends JSON-encoded `InitializeConversationEvent(config=HarnessConfig)` and receives `InitializeConversationResponse` containing restored `history`, `cumulative_usage`, `trajectory_usages`, and `sandbox_status` ([`event_processor.py:533-573`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/event_processor.py#L533-L573)).
5. **Background loops**: Starts one `asyncio.Task` (`_ws_reader_loop`) parsing incoming JSON `OutputEvent` frames into `LocalHarnessEventProcessor`, plus one daemon `threading.Thread` (`harness-stderr`) draining stderr into a 100-line deque ([`local_connection.py:410-416, 569-589`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L410-L416)).

Alternative connection strategies (`LiteRTAgentConfig` for on-device LiteRT-LM, `LocalOpenAIAgentConfig` for Ollama/LM Studio) share the same `Agent`/`Conversation` API ([`references/architecture.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/references/architecture.md#L33-L40)).

---

## 2. Streaming & Event Model

The SDK exposes **two** streaming surfaces, plus **hooks** for events not surfaced directly in the high-level chunk stream.

### 2.1 High-Level Streaming: `ChatResponse`

`response = await agent.chat(prompt)` sends the prompt and returns a lazy `ChatResponse` immediately ([`conversation.py:235-254`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L235-L254), [`types.py:1743-1921`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1743-L1921)):

- `async for delta in response` → `str` incremental text deltas (`Text.text`).
- `async for thought in response.thoughts` → `str` incremental reasoning/thinking deltas (`Thought.text`).
- `async for call in response.tool_calls` → deduplicated `types.ToolCall` (`id`, `step_id`, `name`, `args`, `canonical_path`, `server_name`).
- `async for chunk in response.chunks` → unified stream of `Thought | Text | ToolCall`.
- Deferred aggregation: `await response.text()`, `await response.resolve()`, `await response.structured_output()`.
- Turn metadata: `response.usage_metadata` (`UsageMetadata`), `response.stop_reason` (`StopReason`).

**Multi-cursor buffering**: Every iterator on `ChatResponse` returns an independent cursor over `self._buffered_chunks` protected by `self._pull_lock = asyncio.Lock()`. Cursors can be consumed sequentially (e.g., `response.thoughts` then `response`) or concurrently via `asyncio.gather()` without losing chunks ([`types.py:1749-1830`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1749-L1830)).

**Constraint for rich web UIs**: Although `ChatResponse.chunks` is type-annotated as `AsyncIterator[StreamChunk | ToolCall | ToolResult]`, [`Conversation.receive_chunks()`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L185-L226) **only yields `Thought`, `Text`, and `ToolCall`**. It filters `Text`/`Thought` to `source == MODEL and target == USER and status != ERROR` and drops `ToolResult`, `StepStatus`, `depth`/`parent_trajectory_id`, `COMPACTION`, and `FINISH`.

### 2.2 Low-Level Streaming: `Conversation.receive_steps()`

For a full-featured web UI (showing subagent trees, step statuses, compaction banners, workflow progress, and error states), use `agent.conversation.send(prompt)` + `async for step in agent.conversation.receive_steps()` ([`conversation.py:118-183`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L118-L183)).

Each yielded `Step` (`LocalConnectionStep`, [`types.py:1427-1488`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1427-L1488), [`event_processor.py:352-520`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/event_processor.py#L352-L520)) includes:

| Field | Type / Values | Web UI Use |
|---|---|---|
| `id`, `step_index` | `str` (`"{trajectory_id}:{step_index}"`), `int` | Stable message/block key for incremental patching in the DOM |
| `trajectory_id`, `parent_trajectory_id`, `depth` | `str`, `str`, `int` (`0` = root, `>0` = subagent) | Render nested subagent activity panels (subagent steps are multiplexed into the same stream) |
| `type` | `StepType`: `TEXT_RESPONSE`, `TOOL_CALL`, `SYSTEM_MESSAGE`, `COMPACTION`, `FINISH`, `THINKING`, `UNKNOWN` | Choose card/renderer component |
| `source`, `target` | `StepSource` (`SYSTEM`, `USER`, `MODEL`), `StepTarget` (`USER`, `ENVIRONMENT`, `UNSPECIFIED`) | Distinguish user-facing text vs. internal/environment steps |
| `status` | `StepStatus`: `ACTIVE`, `DONE`, `WAITING_FOR_USER`, `ERROR`, `CANCELED` | Spinners, waiting badges, error states |
| `content`, `content_delta` | `str`, `str` | Full accumulated text vs. incremental token delta |
| `thinking`, `thinking_delta` | `str`, `str` | Collapsible thinking/reasoning panel |
| `tool_calls` | `list[ToolCall]` | Tool invocation card (name, normalized `args`, `server_name` for MCP, `canonical_path`) |
| `error`, `http_code` | `str`, `int` (on `LocalConnectionStep`) | Inline step error display |
| `is_complete_response` | `bool \| None` | Marks completed user-facing model response steps |
| `structured_output` | `Any \| None` | Parsed JSON payload on `FINISH` when `response_schema` is set |
| `workflow_progress` | `WorkflowProgress \| None` | `script_path`, `description`, `output` for `run_workflow` steps |

### 2.3 Tool Results, Artifacts, Usage, Completion & Errors

- **Tool Results**:
  - *Custom Python tools* (`LocalAgentConfig(tools=[...])`): `event_processor.py:1168-1179` synthesizes a `DONE` (or `ERROR`) `LocalConnectionStep` with `content` set to the JSON/string result (with media split out).
  - *Built-in and MCP tools* (executed inside Go `localharness`): Structured/raw tool results are delivered to **`@hooks.post_tool_call`** (`HookRouter._handle_post_tool`, [`hook_router.py:220-257`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/hook_router.py#L220-L257)) as `types.ToolResult` (`name`, `id`, `step_id`, `server_name`, `result`, `error`), with built-in results parsed into typed models (`RunCommandResult`, `EditFileResult`, `ListDirectoryResult`, `FindFileResult`, `SearchDirectoryResult`, `GenerateImageResult`, `SearchWebResult`, `ReadUrlContentResult`; [`event_processor.py:182-212`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/event_processor.py#L182-L212)).
  - **Web UI takeaway**: Register a `PostToolCallHook` that pushes `tool_result` events (keyed by `step_id` / `id`) into the same session event bus as `receive_steps()`.
- **Artifacts**:
  - There is **no dedicated `Artifact` step type or WebSocket event** in `types.py` or `localharness.proto`.
  - Artifacts (`task.md`, implementation plans, scratch files, generated images) are written to disk under `app_data_dir` (default `~/.gemini/antigravity/brain/`, configurable via absolute path `LocalAgentConfig(app_data_dir=...)`) ([`examples/getting_started/app_data_dir_override.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/examples/getting_started/app_data_dir_override.md)).
  - **Web UI takeaway**: Isolate `app_data_dir` per session or app, detect created/updated artifacts via `PostToolCallHook` (e.g., `create_file`, `edit_file`, `generate_image`) or a filesystem watcher (`watchfiles`), and serve them via a backend file endpoint.
- **Completion & Stop Reason**:
  - Turn completion occurs when `TrajectoryStateUpdate` transitions to `STATE_FULLY_IDLE`, setting `is_idle` and enqueuing `IDLE_SENTINEL` so `receive_steps()` / `ChatResponse` finishes cleanly ([`event_processor.py:1011-1018`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/event_processor.py#L1011-L1018)).
  - `ChatResponse.stop_reason` (`StopReason`, [`types.py:1379-1403`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1379-L1403)) distinguishes normal completion (`UNSPECIFIED`) from `MAX_MODEL_CALLS_EXCEEDED`, `MAX_TOOL_CALLS_EXCEEDED`, `MAX_INPUT_TOKENS_EXCEEDED`, `MAX_OUTPUT_TOKENS_EXCEEDED`, `MAX_TOTAL_TOKENS_EXCEEDED`, and `QUOTA_EXHAUSTED`.
- **Token Usage**:
  - Live `usage_update` events update `conversation.total_usage` (cumulative) and `conversation.trajectory_usages` (per-trajectory dict for root + subagents); per-turn usage is available via `conversation.last_turn_usage` / `response.usage_metadata` ([`conversation.py:348-373`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L348-L373)).
  - `UsageMetadata` tracks `prompt_token_count`, `cached_content_token_count`, `candidates_token_count`, `thoughts_token_count`, `total_token_count`, and `service_tier` ([`types.py:1113-1143`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1113-L1143)).
- **Errors & Exceptions** ([`types.py:1636-1715`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1636-L1715), [`local_connection.py:544-556, 708-730`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L544-L556)):
  - `AntigravityConnectionError`: WebSocket drop, reader loop failure, or `SYSTEM` error step with HTTP 400/401/403.
  - `AntigravityExecutionError`: Fatal trajectory error (`TrajectoryStateUpdate.error`), `STATE_CANCELLED`, or non-zero `localharness` exit code on disconnect.
  - `AntigravityValidationError`: Wraps Pydantic `ValidationError` at SDK boundary.
  - `ToolExecutionError`: Tool failure carrying `tool_name`, `server_name`, `call_id`, `step_id`.
  - `AntigravityCancelledError`: **Subclasses `asyncio.CancelledError` (`BaseException`)** — bypasses `except Exception` blocks! Web handlers must catch `AntigravityCancelledError` explicitly before `asyncio.CancelledError` so turn cancellations are reported cleanly to the browser rather than treated as dropped HTTP/WS tasks ([`examples/getting_started/cancellation.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/examples/getting_started/cancellation.md)).

---

## 3. Session & Conversation Lifecycle

| Operation | SDK Support | Primary Source & Details |
|---|---|---|
| **Create** | Native | `async with Agent(LocalAgentConfig(...)) as agent:` or `Conversation.create(strategy)`. |
| **Persist** | Native (opt-in `save_dir`) | Pass `save_dir="/path/to/dir"`. If omitted, `LocalAgentConfig` creates an ephemeral `tempfile.mkdtemp(prefix="antigravity_")` ([`local_connection_config.py:184-190`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection_config.py#L184-L190)). |
| **Identify** | Native | `agent.conversation_id` (populated once the first step arrives from `main_trajectory_id`; caller-supplied IDs must be `>=32` chars matching `^[a-zA-Z0-9-]+$`) ([`agent.py:462-472`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/agent.py#L462-L472), [`connection.py:235-247`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/connection.py#L235-L247)). |
| **Resume** | Native | Instantiate a new `Agent` with `conversation_id`, `save_dir`, and `session_continuation_mode` (`RESUME`, `CREATE_OR_RESUME`, or `CREATE_ONLY`; [`types.py:1315-1326`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1315-L1326)). Handshake automatically restores `conversation.history`, `total_usage`, and `trajectory_usages` ([`local_connection.py:1738-1745`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L1738-L1745)). |
| **List / Delete sessions** | **Not provided** | No `list_conversations()` or delete API exists in `Agent`, `Conversation`, or `localharness.proto`. The web backend must persist its own session index (ID, title, workspace, timestamps, `save_dir`). |
| **Branch / Fork** | **Not provided** | No API to clone/fork a trajectory at a prior step index. (Could only be approximated at the app layer by summarizing history into a new session or manipulating `save_dir` storage outside the public contract.) |
| **Cancel turn** | Native | `await response.cancel()` or `await conversation.cancel()` sends `InputEvent(halt_request=True)` ([`local_connection.py:690-694`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L690-L694)). Stops backend inference & subagents, raises `AntigravityCancelledError` in the active iterator, keeps the session open, and preserves prior completed steps in `conversation.history`. |
| **Transcript & Compaction** | Native | `conversation.history` retains up to `max_history_size` (default `10_000`) uncompacted `Step`s; `clear_history()` frees memory without closing the session ([`conversation.py:260-304`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L260-L304)). Automatic context compaction via `CompactionConfig(token_threshold=...)` records `conversation.compaction_indices` and fires `@hooks.on_compaction`. |

---

## 4. Async & Web-Server Integration (FastAPI / Starlette)

### 4.1 Asyncio Compatibility & Concurrency Constraints

The SDK is built natively on `asyncio` (and even depends on `uvicorn>=0.46` and `websockets>=12.0` in [`pyproject.toml:37-45`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/pyproject.toml#L37-L45)). Multiple `Agent` instances can run concurrently in the same event loop (see [`examples/deep_dives/async_chat.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/examples/deep_dives/async_chat.py)).

However, **three runtime constraints** directly govern web-server architecture:

1. **Single-consumer `receive_steps()` guard**:
   `LocalConnection.receive_steps()` sets `self._is_receiving = True` and raises `RuntimeError("Concurrent receive_steps() calls are not supported on this connection.")` if entered concurrently ([`local_connection.py:508-512`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L508-L512)).
   - *Implication*: Never let HTTP/WebSocket request handlers iterate `conversation.receive_steps()` directly. Run **one** turn-driver coroutine per session that reads `receive_steps()` and fans out normalized events to any number of subscribed browser tabs via per-subscriber `asyncio.Queue`s.
2. **Serialized turns per session**:
   `Conversation.send()` automatically drains any in-flight turn (or waits for idle) before sending a new prompt ([`conversation.py:134-162`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/conversation/conversation.py#L134-L162)).
   - *Implication*: Guard `send()` + `receive_steps()` with a per-session `asyncio.Lock` (or reject/queue overlapping user prompts with `409 Conflict` / a queued message indicator in the UI).
3. **Synchronous subprocess I/O on start and teardown**:
   - Startup (`_spawn_harness_and_connect_ws`) calls synchronous `subprocess.Popen` + blocking `process.stdout.read(4)` ([`local_connection.py:1657-1678`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L1657-L1678)).
   - Shutdown (`disconnect()`) calls synchronous `self._process.wait(timeout=180)` ([`local_connection.py:632-645`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L632-L645)).
   - *Implication*: Under load, session startup/teardown can momentarily block the ASGI event loop. Keep sessions warm in a `SessionManager` keyed by `conversation_id`, evict idle sessions gracefully, and close all active `Agent` contexts in FastAPI's `lifespan` shutdown hook so `localharness` child processes are never orphaned.

### 4.2 Bridging Patterns: WebSockets vs. SSE + REST

Because `LocalHarnessEventProcessor` dispatches `call_hook_request`, `policy_decision_request`, `questions_request`, and `tool_call` via `asyncio.create_task` (`_run_in_background`, [`event_processor.py:650-653, 890-973`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/event_processor.py#L890-L973)), **HITL callbacks can safely `await` an `asyncio.Future` waiting for browser input without deadlocking the harness WebSocket**.

| Pattern | Transport | Strengths | Trade-offs |
|---|---|---|---|
| **WebSocket per session** *(Recommended for full interactive UI)* | `WS /ws/sessions/{id}` | Single bidirectional channel for streamed events (`thought`, `text`, `step`, `tool_result`, `approval_request`, `question_request`, `usage`, `done`, `error`) AND client commands (`prompt`, `cancel`, `approval_response`, `question_response`). Low latency; easy disconnect detection. | Requires client reconnect + replay logic (using `conversation.history` + buffered turn events). |
| **SSE + REST POST** *(Simpler HTTP-native alternative)* | `GET /sessions/{id}/events` (SSE) + `POST /sessions/{id}/messages`, `/cancel`, `/approvals/{req_id}`, `/questions/{req_id}` | Native browser `EventSource` auto-reconnect with `Last-Event-ID`; easy proxy/DevTools inspection; works well with standard REST auth/CSRF. | Two-channel split; needs explicit correlation IDs for HITL `Future` resolution; browser connection limits under HTTP/1.1. |

**Recommended Backend Session Bridge Sketch**:

```python
class SessionBridge:
    def __init__(self, agent: Agent):
        self.agent = agent
        self.turn_lock = asyncio.Lock()
        self.subscribers: set[asyncio.Queue[dict]] = set()
        self.pending_approvals: dict[str, asyncio.Future[bool]] = {}
        self.pending_questions: dict[str, asyncio.Future[types.QuestionHookResult]] = {}

    async def broadcast(self, event: dict) -> None:
        for q in list(self.subscribers):
            await q.put(event)

    async def approval_handler(self, tool_call: types.ToolCall) -> bool:
        req_id = uuid4().hex
        fut: asyncio.Future[bool] = asyncio.get_running_loop().create_future()
        self.pending_approvals[req_id] = fut
        await self.broadcast({"type": "approval_request", "req_id": req_id, "tool": tool_call.model_dump()})
        try:
            return await fut  # Resolved by WS message or POST /approvals/{req_id}
        finally:
            self.pending_approvals.pop(req_id, None)
```

---

## 5. Configuration & Extensibility

### 5.1 Workspace, Storage & Environment Binding

- **`workspaces`**: `LocalAgentConfig(workspaces=["/abs/path"])` (accepts single path or list; defaults to `[os.getcwd()]`; expands `~` and resolves relative paths via `normalize_workspace_paths`, [`local_connection_config.py:126-131`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection_config.py#L126-L131)). Automatically prepends `policy.workspace_only()`, restricting `view_file`, `create_file`, and `edit_file` to those directories ([`references/safety_policies.md:22-24`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/references/safety_policies.md#L22-L24)).
- **`app_data_dir`**: Must be an **absolute path** (relative paths or unexpanded `~/` raise `ValueError`; [`local_connection_config.py:133-138`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection_config.py#L133-L138)). Controls where artifacts, scratch files, and media are written.
- **`save_dir`**: Controls trajectory persistence directory for `conversation_id` resume.
- **`env`**: `dict[str, str]` merged over `os.environ` for the `localharness` subprocess and inherited by `run_command` ([`local_connection.py:1655-1663`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L1655-L1663)).

### 5.2 Model Selection, Auth & Budgets

- **Defaults**: `gemini-3.8-flash` (text) and `gemini-3.1-flash-lite-image` (image) ([`references/agent_configuration.md:9-15`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/references/agent_configuration.md#L9-L15)).
- **Selection**: Shorthand `LocalAgentConfig(model="...", api_key="...")`, Vertex AI (`vertex=True` with Express `api_key` or Standard ADC `project` + `location`), or explicit `models=[ModelTarget(..., endpoint=GeminiAPIEndpoint(options=GeminiModelOptions(thinking_level=..., service_tier=..., max_output_tokens=...)))]` ([`local_connection_config.py:208-338`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection_config.py#L208-L338)).
- **Local models**: `LiteRTAgentConfig(model_path=...)` (auto-applies `.lightweight()` preset) or `LocalOpenAIAgentConfig(...)` (Ollama/LM Studio).
- **Guardrails**: `BudgetConfig(max_model_calls, max_tool_calls, max_input_tokens, max_output_tokens, max_total_tokens, scope=BudgetScope.LIFETIME | FORWARD_LOOKING)`, `RetryConfig`, `CompactionConfig(token_threshold=...)`, `ToolOutputTruncationConfig(max_tokens=...)` ([`types.py:212-227, 864-940, 1329-1377`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1329-L1377)).
- **Multimodal & Slash Commands**: `agent.chat()` accepts `str`, `Image`, `Document`, `Audio`, `Video` (via `from_file` / `from_bytes` — ideal for web uploads!), `SlashCommand(name=BuiltinSlashCommandName.PLAN)`, or a sequence of them ([`types.py:2019-2281`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L2019-L2281)).

### 5.3 Tools, Skills, MCP & Subagents

- **Built-in tools**: Configured via mutually exclusive `CapabilitiesConfig(enabled_tools=...)` or `disabled_tools=...`. Default (`BuiltinTools.default()`) enables all tools **except** `ASK_QUESTION` and deprecated `LIST_DIR`, `SEARCH_DIR`, `FIND_FILE` ([`types.py:670-681, 696-758`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L670-L681)). `RunCommandConfig(enable_sandbox=True, enable_daemons=..., timeout_seconds=...)` enables OS command sandboxing — inspect `agent.sandbox_status` after `__aenter__` because `enable_sandbox=True` silently runs unsandboxed if unavailable ([`agent.py:474-485`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/agent.py#L474-L485), [`local_connection.py:343-365`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection.py#L343-L365)).
- **Custom Python tools**: `tools=[my_fn]` (sync or async); JSON schema extracted from type hints + docstrings; optional `ToolContext` parameter injected for per-conversation state; registering a function with a built-in tool's name automatically overrides that built-in ([`examples/getting_started/custom_tool.md`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/examples/getting_started/custom_tool.md)).
- **Skills**: `skills_paths=["/path/to/skills"]` (filesystem `SKILL.md` discovery) **or** `inline_skills=[InlineSkill(...)]`. **Constraint**: Combining both `skills_paths` and `inline_skills` raises `ValueError` in `LocalHarness` ([`local_connection_config.py:164-172`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/local_connection_config.py#L164-L172)).
- **MCP servers**: `mcp_servers=[McpStdioServer(...), McpStreamableHttpServer(...)]` with `enabled_tools` / `disabled_tools`, `timeout_seconds`, `force_all_tools_eager`, and `CapabilitiesConfig.mcp_max_output_bytes` (default `4096` bytes before spilling to disk) ([`types.py:749-752, 943-1019`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L943-L1019)).
- **Subagents & Workflows**: `subagents=[SubagentConfig(...)]`, `CapabilitiesConfig(enable_subagents=True, max_subagent_depth=..., allowed_subagents=...)`, plus `@beta` `await agent.beta.run_workflow(...)` ([`agent.py:301-438`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/agent.py#L301-L438)).

### 5.4 Safety Policies & Human-in-the-Loop (HITL) Callbacks

- **Default safety**: `LocalAgentConfig` defaults to `policy.confirm_run_command()`, which **denies** `run_command` and allows all other tools. Enabling write tools or MCP servers with an empty `policies=[]` and no `pre_tool_call_decide` hook raises `ValueError` at session start ([`agent.py:205-215`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/agent.py#L205-L215)).
- **9-level policy precedence**: Specific (`deny` > `ask_user` > `allow`) > Prefix wildcard (`server/*` or MCP config object) > Global wildcard (`*`), with optional `when=lambda args: ...` predicates that **fail closed** on exception ([`references/safety_policies.md:46-65, 145-163`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/references/safety_policies.md#L46-L65)).
- **Two HITL hooks for web UIs**:
  1. **Tool approval / argument editing**:
     - `policy.ask_user("run_command", handler=async_fn)` — receives `ToolCall`, returns `bool` ([`references/safety_policies.md:107-129`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/skills/google-antigravity-sdk/references/safety_policies.md#L107-L129)).
     - `@hooks.pre_tool_call_decide` — receives `ToolCall`, returns `HookResult(allow, message, modified_args)` (supports modifying tool arguments before execution; [`hook_router.py:166-218`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/hook_router.py#L166-L218)).
  2. **Structured clarifying questions**:
     - Enable `BuiltinTools.ASK_QUESTION` + `CapabilitiesConfig(agent_behavior=AgentBehavior.INTERACTIVE)` + `@hooks.on_interaction`.
     - Receives `AskQuestionInteractionSpec(questions=[AskQuestionEntry(question, options, is_multi_select)])` and returns `QuestionHookResult(responses=[QuestionResponse(selected_option_ids, freeform_response, skipped)], cancelled)` ([`types.py:1512-1567`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/types.py#L1512-L1567), [`event_processor.py:1034-1102`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/event_processor.py#L1034-L1102)).
- **Other lifecycle hooks**: `on_session_start`, `on_session_end`, `pre_turn` (can deny turn), `post_turn`, `post_tool_call`, `on_tool_error` (can return custom recovery guidance string to the model), `on_compaction`, and `stop` (can return `StopDecision.CONTINUE` with mandatory non-empty `reason` to inject a system message and continue the loop; [`hook_router.py:81-108, 331-359`](https://github.com/google-antigravity/antigravity-sdk-python/blob/97c5c53d07/google/antigravity/connections/local/hook_router.py#L331-L359)).
