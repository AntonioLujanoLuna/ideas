# Agents Portal: Electron-Based Local Execution Worker

**Status:** Architecture proposal and implementation plan; not implemented or benchmarked.  
**Updated:** 2026-12-19  
**Scope:** Existing Electron frontend over the web backend, server-side LangGraph/Copilot agents, local sandboxed Python and shell execution, optional local Copilot SDK agent, and future microVM/container execution.

## 1. Decision and motivation

Dedicated execution hosts, pods and microVMs are not yet available at the required scale. Use managed employee workstations as **user-scoped tool execution workers**, without moving the existing web backend or LLM infrastructure onto them.

Separate two concepts:

- **Agent runtime:** LangGraph/Copilot orchestration, tool selection, conversation state, memory, authorization and inference requests stay in the backend.
- **Execution runtime:** Python, approved native utilities, isolated workspaces and subprocesses run on the Electron client.

The recommended MVP is **backend LangGraph + existing Tool Router + Electron execution broker + an OS-enforced sandbox + managed Python dependency packs**. Copilot SDK on the client is optional and is useful for delegating an entire coding task, not required for individual tool execution.

The application currently serves as an Electron equivalent of the web frontend. Preserve this architecture: the renderer continues consuming the web backend. Add a native execution component behind the Electron main process. Do not duplicate the frontend, agent state, RAG, identity system or gateway.

This is a complement to, not a replacement for:

- [Portal Agent Tool Execution Architecture](portal_agent_tool_execution_architecture.md)
- [Isolated and Distributed Agent Runtime](agent_runtime_isolation_and_remote_workers.md)
- [Ultra-light MicroVM Sandboxes](ultralight_microvm_agent_tool_sandboxes_poc.md)
- [Agent-to-Agent Interoperability](agent_to_agent_interoperability.md)
- [Browser Agent Architecture](browser_agent_architecture.md) (alternative placement of the agent harness; not the default here)
- [PDF Intelligence and Editing](agent_portal_pdf_intelligence_editing.md)
- [Presentation Generation and Editing](agent_portal_presentation_generation_editing_microvm.md)

Maintain the organization's existing self-hosted services and approved network paths. Do not introduce hosted execution/MCP services or external inference as a fallback.

## 2. Logical architecture

```mermaid
flowchart TB
    UI[Web or Electron renderer] <-->|Existing HTTPS / streaming| API[Portal backend]
    API --> AG[LangGraph / backend Copilot agents]
    AG --> GW[Corporate LLM gateway]
    GW --> LLM[vLLM inference]
    AG --> TR[Existing Tool Router]
    TR --> MCP[Internal native / MCP tools]
    TR --> EP[Execution Provider manager]
    EP <-->|Authenticated outbound WSS session| BROKER[Electron native execution broker]
    BROKER --> POLICY[Local policy and user approvals]
    POLICY --> SANDBOX[OS-isolated per-task workspace]
    SANDBOX --> PY[Managed Python and utilities]
    SANDBOX --> FILE[Scoped inputs / outputs]
    EP -. future .-> VM[MicroVM or container provider]
    API <--> STATE[(Conversation state / checkpoints / artifacts)]
    BROKER <-->|Restricted IPC| UI
```

The desktop worker is not a shared compute pool: one employee's workstation must never run another user's job. A server-owned placement policy selects the eligible provider; the client independently enforces local restrictions. A user's prompt cannot override these constraints.

| Responsibility | Backend | Electron client |
| --- | --- | --- |
| Planning, tool selection, checkpointing | Yes | No |
| RAG/search/enterprise service ACLs | Yes | No |
| Gateway credentials/inference quotas | Yes | No |
| Device/task authorization and scheduling | Yes | Independently validates grants |
| User file selection and local approvals | Records decisions | Native trusted UI |
| Python, shell, local document tools | Dispatch | Execute in isolation |
| Session workspace | Metadata and optional artifacts | Scoped local files |
| Reporting and cancellation | Coordinates | Streams events and kills workloads |

## 3. Electron application design

Use the main process as the trusted entry point and run broker networking/supervision in a separate trusted helper where useful (Node utility process or a signed native executable). Do not execute agent code in the main process or renderer.

Suggested layout:

```text
desktop/
  main/
    execution/
      broker.ts
      device-session.ts
      policy.ts
      approvals.ts
      workspace.ts
      sandbox-adapter.ts
      lifecycle.ts
      artifact-transfer.ts
      runtime-manifest.ts
  preload/
    execution-ui.ts
  renderer/
    execution-status/
  resources/
    python/
    uv/
    sandbox/
    wheelhouse/
    skills/
backend/
  tools/
    router.py
    desktop_tools.py
  execution/
    provider_contracts.py
    desktop_provider.py
    device_registry.py
    dispatch.py
    policy.py
    events.py
    artifacts.py
```

Paths are illustrative, not assertions about the present codebase. Reuse an existing client-tool relay whenever possible.

Electron hardening:

- Keep remote renderer content at HTTPS, `nodeIntegration: false`, `contextIsolation: true`, `sandbox: true`, and strict navigation/window-open handling.
- Expose only specific UI operations through a preload/contextBridge API: status, bounded cancellation, selected files, approval/rejection. Validate IPC origins, arguments and caller identity; never expose raw IPC, shell or filesystem APIs.
- Display sensitive approval decisions in trusted native or packaged UI; remotely loaded page content cannot authorize arbitrary native execution.
- The broker accepts requests from an authenticated backend connection, not commands from web page JavaScript. Backend authentication alone is not blanket authorization for host execution.
- Electron renderer isolation and utilityProcess separation are not isolation for generated Python, native tools or their descendants. Use explicit OS enforcement.
- Do not expose a listening HTTP or MCP server on the desktop LAN. Use stdio/private IPC for local MCP processes.

If users run the browser instead, omit desktop-only tools from the session tool catalog or provide a clearly approved server-side equivalent. Never silently relocate local data or execution.

## 4. Backend-to-client transport

Prefer a persistent outbound WSS connection opened by the trusted Electron broker to the existing portal endpoint. No inbound firewall exception or workstation port forwarding is required. Reuse the current session/event transport if it can meet the following requirements.

### 4.1 Connection lifecycle and identity

1. Desktop signs in through existing identity flow; obtain a short-lived, audience-restricted broker token through the backend. Do not pass a browser cookie, broad service token or LLM API key into generated code.
2. Establish WSS (corporate CA/proxy support); register a device session with protocol version, runtime version, OS/architecture, supported sandbox capabilities, available dependency profiles and resource availability.
3. Bind connection to authenticated user, tenant, device and login session. Use managed-device enrollment/attestation if available; advertised capabilities are hints, not proof of isolation.
4. Bind an agent run to an explicitly selected eligible device; no routing to another user's device. Multiple devices are not interchangeable without authorization.
5. Refresh credentials in the trusted broker, maintain heartbeats and a short connection lease, and revoke on logout, device removal or admin action.
6. On disconnect, default to cancellation or a bounded lease expiry for MVP; checkpoint/report interruption on the backend. Never automatically repeat a potentially side-effecting operation.

For multiple FastAPI instances, maintain device routing and short-lived run state in an existing shared registry/message transport. A connection-owning instance relays events; all instances enforce authorization. Avoid blocking server workers during a long execution.

### 4.2 Protocol (illustrative v1)

```json
{
  "type": "execution.request",
  "protocol_version": 1,
  "request_id": "req-42",
  "run_id": "run-123",
  "workspace_id": "ws-123",
  "device_session_id": "device-session-7",
  "operation": "python.execute",
  "arguments": {
    "script": "print('hello')",
    "profile": "documents"
  },
  "input_artifact_ids": [],
  "policy_id": "desktop-restricted-v1",
  "deadline_ms": 60000,
  "authorization_grant": "short-lived-purpose-bound-token"
}
```

Use a concrete schema (Pydantic + TypeScript validation) with payload size limits. The grant binds operation, run, workspace, user/device, expiry, policy and normalized arguments or digest. Reject expired, replayed, wrong-device, wrong-version or unauthorized messages. The client intersects centrally granted access, device policy and user consent; more restrictive always wins.

Message types: `register`, `heartbeat`, `execution.request`, `execution.accepted`, `approval.required`, `approval.result`, `execution.output`, `artifact.ready`, `execution.completed`, `execution.failed`, `execution.cancel`, `execution.cancelled`.

Maintain a request ID, monotonic event sequence and explicit terminal states. Keep an idempotency record, bounded output buffers and backpressure. Redact secrets and return truncated output with an explicit marker. Distinguish tool exit code, policy denial, timeout, lost connection and infrastructure error. On reconnection reconcile known requests before retrying; guarantee neither exactly-once execution nor recovery of in-flight side effects.

## 5. Stable execution interface and LangGraph integration

The existing Tool Router should resolve tool schemas and invoke providers independently of the physical execution location.

| Provider operation | Required semantics |
| --- | --- |
| create_workspace | Allocate session-scoped, bounded workspace with effective policy |
| stage_input | Copy or mount an authorized input identified by artifact ID |
| execute | Run a typed operation in an approved profile, stream bounded events |
| list_artifacts | Enumerate allowed outputs with metadata |
| export_artifact | Return/download only authorized outputs |
| cancel | Stop the whole execution/process tree |
| close_workspace | Clean temporary data and revoke access |

Initial tools: `execute_python`, `list_workspace_files`, `read_workspace_file`, `write_workspace_file`, `list_artifacts`. Introduce `execute_shell` only after a stronger policy review; Python is already arbitrary code, so it requires the same sandbox guarantees.

Wrap operations as asynchronous LangGraph tools; persist correlation IDs in checkpoints, use existing cancellation/interruption semantics, and return bounded structured results. Backend Copilot agents can receive the same tools as registered custom tools or through internally hosted MCP adapters. MCP describes tools; it does not solve client routing/isolation. Existing client-side Excel tools can use the same policy and transport.

For long-running tasks, return progress and artifact IDs instead of dumping files into model context. Keep an execution workspace across a run when iterative scripts need earlier outputs. Explicitly classify whether it can be retained across turns and expire it automatically.

Future implementations: DesktopExecutionProvider, MicroVMExecutionProvider, ContainerExecutionProvider. Keep full agent placement (Agent Runtime Manager) separate from tool placement (Execution Provider).

## 6. Packaging Python and native dependencies

Avoid copying a development .venv: interpreter paths and compiled wheels are platform-specific. Distribute a managed, pinned Python distribution appropriate to target OS/architecture, uv (optional but preferred for provisioning), lockfiles, signed dependency manifests and an offline wheelhouse for approved packages. Create the environment on the destination at a stable managed path. Test relocatability, Windows DLL dependencies and corporate antivirus before release.

If using electron-builder, package binaries/resources outside ASAR using extraResources and resolve using process.resourcesPath. Keep immutable signed resources separate from writable app data. Native Node modules need Electron ABI compatibility; check that any selected MXC SDK can be loaded in the actual Electron version or use a signed standalone helper.

```yaml
extraResources:
  - from: runtime/python
    to: runtime/python
  - from: runtime/uv
    to: runtime/uv
  - from: runtime/sandbox
    to: runtime/sandbox
  - from: runtime/wheelhouse
    to: runtime/wheelhouse
  - from: runtime/skills
    to: runtime/skills
```

Suggested profiles:

| Profile | Example libraries |
| --- | --- |
| core | Pydantic, standard library, approved MCP client |
| data | NumPy, Pandas, Polars, SciPy, DuckDB |
| charts | Matplotlib, Plotly |
| office | python-docx, OpenPyXL, XlsxWriter, python-pptx |
| pdf | pypdf, PyMuPDF, ReportLab |
| image/OCR (optional) | Pillow, OpenCV, Tesseract or approved ONNX/OCR components |

Review licenses individually (including PyMuPDF AGPL/commercial licensing), transitive dependencies, native binary redistribution and corporate policy before shipping. Prefer a small core installer with signed optional packs from an internally managed artifact server; offline environments must work without Internet access. Never allow the agent to invoke unrestricted pip/npm or fetch packages from public repositories.

Generate SBOMs and hashes; scan and sign packs in CI, maintain versioned immutable profiles, staged rollouts, rollback and revocation. Interpreter, packs, skills and sandbox updates must be independently versioned and controlled by IT. Existing skills can document profile/tool requirements; skills are not security rules.

## 7. Sandbox candidates and threat model

Generated code, user-selected documents, model output and local MCP servers can be malicious or compromised. A managed employee device is high-value and may hold corporate credentials and private-network access. The goal is bounded execution, not unrestricted remote control.

| Candidate | Assessment |
| --- | --- |
| Microsoft eXecution Container (MXC) | Preferred time-boxed PoC. SDKs include Node/.NET/Rust; policy-controlled process containment and platform-dependent backends. Evaluate actual Windows support, native-module packaging, API stability, redistribution/licensing, OS-enforced controls and bypass behavior. |
| Copilot CLI local sandbox | Uses MXC but tied to Copilot tool execution. Some built-in file operations rely on in-process policy checks; not a general isolation guarantee. Verify SDK exposure and effective policy before enabling. |
| Linux Bubblewrap + appropriate network/resource controls | Alternative on supported Linux machines; namespaces and policy enforcement need validation. |
| Windows Sandbox/managed WSL or container | Potential stronger alternative if required virtualization, OS support, policy and installation permissions exist. Not guaranteed on corporate laptops. |
| Backend microVMs | Future preferred option for higher-risk code and unattended tasks. Hardware boundary and dedicated infrastructure, with explicit policy and artifact paths. |
| Plain subprocess, venv, cwd, or command-string filtering | Not an adequate sandbox; do not use for generated code. |

MXC advertises platform-appropriate backends (ProcessContainer on supported Windows, Bubblewrap on Linux, Seatbelt on macOS). Its Windows support is version/build/backend-dependent; inspect the actual fleet and MXC release rather than assuming generic Windows compatibility. Test what restrictions work on every supported tier. Do not claim VM-equivalent isolation.

Minimum local policy:

- Allow write only to per-task/per-session workspace and private temporary directory; read-only approved runtime files and copied inputs. No arbitrary host directory reads, inherited home folder, credentials, roaming profiles, browser cookies, SSH keys, registry secrets or other workspaces.
- Default deny both Internet and private-network egress; no loopback access to privileged local services. Backend broker connection is outside the untrusted process. Block access to IPC endpoints, inherited handles, clipboard, GUI and desktop automation by default.
- Verify filesystem containment against symlinks, junctions/reparse points, traversal, hardlinks, file replacement races and device/UNC path access. Use real path/handle-safe broker operations, not string-prefix checks.
- Apply CPU, memory, disk, process count, output and wall-time bounds; kill descendants on cancellation and lease expiry. Validate resource guarantees on actual backend.
- Strip environment variables, credentials and inherited descriptors; run as non-admin. Never execute unrestricted commands if initialization fails, including when a user approves a task.
- No arbitrary mount expansion, host privilege escalation or sandbox bypass. Local approvals only narrow or grant specific preapproved capabilities.
- Treat script stdout, files and document content as untrusted; nothing in tool results may change policy.
- Disable local execution if the selected device cannot satisfy the required policy. Fall back only to a separately approved and available isolated provider.

Start with foreground user-initiated work and one active job per device; do not launch background jobs on locked/logged-out devices. CPU/memory and concurrency limits are defaults to tune in pilot, not guaranteed capacity.

## 8. Data and artifact handling

Local execution does not automatically imply that data stays local: model prompts, tool snippets, logs and outputs may be returned to the backend or gateway.

- Use native file picker to grant explicit files, copy into input area, and preserve originals. Do not accept arbitrary absolute paths from the model.
- Use opaque artifact IDs with workspace/user/session ACLs, checksums, type/size limits and malware scanning where applicable.
- Separate local-only artifacts from server-uploadable artifacts. Require the existing data-classification/PII/DLP checks before transferring files or excerpts. When policy forbids transfer, return only permitted metadata or sanitized aggregates, or reject the operation.
- Stage server artifacts over authenticated short-lived scoped transfers, not unbounded WebSocket base64 payloads. Validate output paths and formats, file size, and archive expansion before exporting.
- Deliver final files via a controlled save dialog or existing artifact store, with explicit overwrite approval.
- Set retention/cleanup, per-user protected storage and disk quotas; avoid plaintext sensitive logs. Provide admins with metadata and audit events, not universal access to document contents.

## 9. Optional local Copilot SDK

A distinct architecture is to embed the Copilot runtime as a local specialized agent and delegate a complete task via existing A2A support.

| | Recommended MVP | Optional Copilot subagent |
| --- | --- | --- |
| Agentic loop | Backend LangGraph/Copilot | Local Copilot agent for delegated task |
| Backend interaction | Individual typed tool calls | A2A task, progress, artifacts |
| Local component | Execution broker + Python | Broker + Copilot SDK + sandbox + Python |
| Inference | Central gateway | Central gateway through approved provider/BYOK adapter |
| Benefits | Single orchestration/state/audit layer | Autonomous local coding and fewer remote round trips |
| Cost | More tool round trips | Extra runtime, session consistency and policy integration |

Copilot SDK has documented bundled runtime options and BYOK OpenAI-compatible provider support. Pin the SDK/runtime version and test Qwen tool schemas, streaming, cancellation, context handling and gateway compatibility. Do not equate transport compatibility with agent quality. Bind budgets centrally; use short-lived scoped credentials or trusted broker mediation, never long-lived gateway secrets inside the task sandbox. Verify licensing and policy before redistribution, and disable external telemetry/inference routes as required.

Any local subagent must itself run its code and tools under equivalent enforced isolation; wrapping Copilot with callbacks alone is insufficient. Verify SDK permission controls, built-in filesystem enforcement, subprocess behavior and whether its sandbox can be configured programmatically. If not demonstrably enforceable, do not enable this mode. Keep the existing backend agents unchanged and expose the local subagent only when its device is eligible, using the existing authenticated A2A relay rather than an externally accessible Agent Card endpoint.

## 10. Implementation roadmap

| Phase | Deliverable | Exit gate |
| --- | --- | --- |
| 0 | Desktop fleet/OS inventory, IT/EDR review, existing relay and auth review, MXC PoC in non-production | Approved sandbox backend, package licensing and distribution viability |
| 1 | Broker, registration, device binding, capability negotiation, requests/events/cancellation | Harmless fixed diagnostic job round trip; cross-user and replay requests rejected |
| 2 | Signed portable Python + offline profiles, per-task sandbox and workspace lifecycle | Isolation tests pass; no unrestricted fallback; process-tree kill and resource bounds verified |
| 3 | Execution Provider + Tool Router + LangGraph tools + UI approvals | Complete iterative analysis of authorized sample files; web client behavior unchanged |
| 4 | Artifact integration, office/PDF/slide profiles, DLP, MCP local stdio | Reproducible outputs, artifact ACLs, data classification and cleanup verified |
| 5 | Controlled rollout, metrics, admin quotas, kill switch, version enforcement | Security sign-off and pilot performance thresholds met |
| 6 | Optional local Copilot A2A agent | Gateway/BYOK compatibility, sandbox and policy parity demonstrably verified |
| 7 | MicroVM/container provider | Same tool schemas run against stronger backend isolation when infra is ready |

Phases 0-2 must precede exposing generated code to real employee devices. Test integration without arbitrary execution first.

### Acceptance tests

- Clean managed workstation installs without requiring system Python or public package downloads; correct versions and signed pack verification.
- User selects an XLSX; agent analyzes it with Pandas, builds charts and creates a PPTX, with results and progress streamed to the original conversation; original file unchanged.
- Wrong-user/device/tenant requests, stale grants, replays, malformed schemas, spoofed result events, renderer IPC from unauthorized origins and local consent bypass fail.
- Adversarial sandbox tests for file traversal, links/junctions, credentials, local network/loopback, external egress, child processes, excessive allocations/output and attempts to write outside workspace.
- Sandbox absence, runtime integrity failure and incompatible OS all fail closed.
- Disconnect, restart, duplicate messages, cancellation, sleep/resume, logout and backend failover do not leave orphan workloads or silently duplicate side effects.
- Artifact policy blocks unauthorized upload; permitted outputs are scanned, size-bounded and scoped to the requester.
- Normal web frontend remains functional; no desktop-only tools offered when a device is offline.

Monitor connection availability, dispatch and sandbox startup p50/p95, time-to-first-output, execution duration, failures by category, cancellation latency, resource peaks, queue depth, pack size/install time and policy denials. Measure on representative managed devices; do not assume latency/resource numbers before pilot.

## 11. Remaining decisions

- Which Windows versions/patches and device-management policies are actually deployed?
- Can the existing client-tool transport carry durable requests/events, or is a separate broker channel needed?
- Does the chosen MXC release support required containment on those devices and integrate with the Electron/EDR stack?
- Which file classifications may be staged locally, and which outputs may be returned to the central model/backend?
- Is client execution allowed only while app is foreground, or while minimized with an active session?
- Does autonomous local Copilot justify adding second orchestration layer after MVP?

## 12. References

- Electron security: https://www.electronjs.org/docs/latest/tutorial/security/
- Electron process model: https://www.electronjs.org/docs/latest/tutorial/process-model
- Electron utility process: https://www.electronjs.org/docs/latest/api/utility-process
- electron-builder resources: https://www.electron.build/v26/docs/contents/
- Microsoft MXC: https://github.com/microsoft/mxc
- GitHub Copilot local sandbox threat model: https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-and-local-sandboxes
- Copilot SDK: https://github.com/github/copilot-sdk
- Bundled runtime: https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/bundled-cli
- BYOK: https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/byok
- Python venv portability: https://docs.python.org/3/library/venv.html
- uv: https://docs.astral.sh/uv/

**Summary:** Keep the existing backend agent runtime. Add a tightly scoped, authenticated, isolated execution worker to Electron. Use it for individual tools now, optionally delegate full tasks to a local Copilot agent later, and keep the provider contract compatible with future microVMs.
