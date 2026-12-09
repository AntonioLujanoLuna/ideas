# External Agent Mentions via an A2A Integration Bridge

**Status:** Design proposal; direct A2A and MCP-based access are already implemented according to the portal owner. Bridge not implemented or tested.
**Updated:** 2026-12-09
**Scope:** Microsoft Teams, Slack, GitHub and GitLab as additional interfaces to existing portal agents.

## 1. Decision

Implement a thin, deterministic **Integration Bridge** acting as a client of the existing direct A2A API. No new execution engine, orchestrator, agent registry, memory system, tool protocol or independent inference budget manager is needed.

Use direct A2A for the bridge because we control both ends. Retain the MCP exposure for MCP-only clients and retain MCP/native tools for agent tool execution. Platform-specific APIs are unavoidable at the external boundary: neither A2A nor MCP registers native bot identities, receives Slack/Teams mentions or posts GitHub comments.

Related proposals:
- [A2A interoperability](agent_to_agent_interoperability.md)
- [Agent runtime isolation](agent_runtime_isolation_and_remote_workers.md)
- [Tool execution architecture](portal_agent_tool_execution_architecture.md)
- [MicroVM sandboxes](ultralight_microvm_agent_tool_sandboxes_poc.md)
- [Workflow and load testing](agent_portal_k6_load_and_workflow_testing.md)
- [Copilot gateway integration](llm_gateway_github_copilot_integration.md)

The Copilot gateway proposal concerns inference traffic; this proposal concerns invoking portal agents from external applications.

## 2. Target architecture

~~~mermaid
flowchart TB
    T[Teams App] --> B
    S[Slack App] --> B
    G[GitHub App] --> B
    L[GitLab webhook / bot] --> B
    subgraph BR[Integration Bridge]
        B[Authenticated provider adapters] --> I[Identity mapping and policy]
        I --> Q[(Durable inbox / dispatch)]
        Q --> C[A2A client]
        R[Task event consumer] --> D[(Delivery outbox)]
        D --> P[Provider response adapters]
        M[(Session and task correlations)] --- C
        M --- R
    end
    C --> A[Existing private A2A server]
    A --> E[Existing portal runtime / LangGraph]
    E --> K[Existing tools / MCP / isolated workers]
    E --> W[Existing LLM Gateway]
    A --> R
    P --> T
    P --> S
    P --> G
    P --> L
~~~

Prefer a separately deployable lightweight bridge for ingress isolation, but a module inside the portal is sufficient for a proof of concept. Reuse shared libraries, PostgreSQL, existing event infrastructure and authorization services. Do not expose the A2A server or inference gateway directly to the Internet merely to receive webhooks.

## 3. Reuse versus implement

| Concern | Existing A2A / portal | Bridge responsibility |
| --- | --- | --- |
| Agent discovery | Agent Cards, registry | Authorized aliases and publication policy |
| Invocation | Direct A2A message operations | Convert external events to A2A Parts |
| Multi-turn context | contextId and portal session | Map external conversation and actor to context |
| Long-running work | A2A Task lifecycle | Persist task correlation and acknowledge promptly |
| Streaming | SSE if supported | Throttle and render supported platform updates |
| Async updates | Push notifications if supported | Authenticate, reconcile and deliver |
| Artifacts | A2A artifacts / portal storage | Safe uploads or authenticated links |
| Human input | Interrupted tasks / input requests | Cards, replies and verified approval controls |
| Cancellation | A2A cancel operation if supported | Map commands to authorized task cancellation |
| Authentication | Existing security schemes | Verify external events and federate actor identity |
| Authorization / budgets | Existing portal policy | Preserve actor and destination; no independent budget engine |
| Native mentions / bot identity | Not covered | Provider application registration and routing |
| Reliable delivery | Not covered end-to-end | Inbox, deduplication, outbox, retries |

Audit the existing server and client before implementing anything redundant. Use the actual deployed A2A version and transport binding; operation names and payload shapes must follow that version. A2A support by itself does not establish that push notifications, cancellation, resumable streaming or delegated identity are implemented.

## 4. Platform integration details

| Platform | Ingress | Response | Registration / permissions |
| --- | --- | --- | --- |
| Slack | Events API app_mention; message.im for opted-in DMs | chat.postMessage, thread_ts, message updates | Slack App, app_mentions:read and chat:write; history scopes only where needed |
| Teams | Agent/bot messaging Activity with mention entities or personal message | Reply and proactive messaging using stored conversation reference | Entra and Teams app/agent registration, manifest scopes, tenant admin approval |
| GitHub | issue_comment (PR conversations too), pull_request_review_comment; optional issues/pull_request events | Issue comments, review replies, optionally PR reviews or checks | GitHub App installed on selected repos, least-privilege permissions |
| GitLab | Project/group note webhooks on issues and merge requests | Notes/discussions API | Scoped bot/project token and project/group webhook |

**Slack:** Verify signing secret against raw HTTP body and timestamp; acknowledge within three seconds after durable acceptance. Socket Mode provides outbound WebSocket connectivity if public webhook ingress is disallowed. Store workspace, channel and root message timestamp. Use user/bot IDs rather than displayed names. Do not subscribe to every channel message by default.

**Teams:** Verify incoming activity tokens through the supported SDK, validate tenant/app audience and installation. Resolve Entra object ID plus tenant; use personal, team and groupchat scopes as approved. Store conversation references for proactive replies. Do not request broad RSC permissions simply to support mentions. Teams SSO / Graph delegated access is separate from permission to mention a bot. Use a private portal link for sensitive mailbox or document results.

**GitHub:** Verify X-Hub-Signature-256 over raw body; use X-GitHub-Delivery for deduplication. Process creation events initially, explicitly define edit/deletion policy. Parse the configured app mention from comment text; do not assume arbitrary portal agents are native mentionable identities. Ignore bot-authored/self-generated events and authorize actor and repository. Use GitHub App installation tokens for bot replies; use user access tokens or explicit verified actor authorization for data reads/writes. An installation token is not limited by the invoking user's rights. Failed GitHub webhook deliveries require explicit recovery/reconciliation. Pin PR head SHA when reviewing or coding.

**GitLab:** Verify configured webhook authentication according to the deployed instance version, validate project and bot identity, and use stable note/event IDs. Use scoped bot credentials; confirm user/project authorization independently. A self-hosted GitLab integration may remain entirely within the corporate network.

Git itself has no mention mechanism; GitHub, GitLab, Bitbucket and Azure DevOps are separate hosting-platform integrations.

## 5. Agent publication model

Start with one application per platform:

~~~text
@AgentsPortal /research summarise the attached document
@AgentsPortal /security review this PR
@AgentsPortal /agents
@AgentsPortal /cancel run-123
~~~

The portal registry stores an alias, agent ID/version, enabled integrations/installations, allowed users/groups, permitted conversation types, output classification and write/approval policy. Discovery must only return authorized agents. Routing uses deterministic aliases and explicit defaults, not arbitrary URLs supplied by a model or external comment.

Dedicated native bot identities may later be provisioned for high-value agents. They require separate platform-specific registration/installation and credential management; dynamically adding an internal agent does not create an external mentionable identity. One shared bot is the least operationally expensive option.

## 6. End-to-end invocation

~~~mermaid
sequenceDiagram
    participant U as External platform
    participant B as Integration Bridge
    participant P as Portal policy service
    participant A as Existing A2A server
    U->>B: Mention / signed event
    B->>B: Verify, deduplicate, durably accept
    B-->>U: Transport acknowledgement
    B->>P: Resolve actor, agent, destination and policy
    P-->>B: Scoped execution credential
    B->>A: A2A message with messageId, optional contextId
    A-->>B: Message or Task with taskId
    B->>B: Persist task and conversation correlation
    B-->>U: Accepted / working (if appropriate)
    A-->>B: Authenticated task update / artifact
    B->>P: Recheck delivery authorization
    B-->>U: Reply, safe artifact or private link
~~~

A transport acknowledgement is distinct from a user-facing acceptance message. Some A2A invocations can return an immediate Message rather than a Task; support both. Register push notification configuration using the existing protocol when supported, otherwise use SSE or polling. Handle callbacks arriving before task mapping is committed by buffering them durably and reconciling later.

## 7. Normalized event contract

Illustrative internal schema (not the A2A wire format):

~~~json
{
  "schema_version": "1",
  "provider": "github",
  "provider_event_id": "delivery-uuid",
  "installation_id": "installation-123",
  "actor": {
    "external_id": "12345",
    "portal_user_id": "user-uuid"
  },
  "conversation": {
    "type": "pull_request",
    "resource_id": "repo-id:pr-number",
    "message_id": "comment-id",
    "visibility": "shared"
  },
  "invocation": {
    "agent_alias": "security",
    "text": "Review this PR",
    "attachment_refs": []
  }
}
~~~

Derive identity, destination and installation from verified provider payloads and server-side mappings. Do not trust caller-supplied internal user IDs, scopes or agent destinations. Fetch only approved context, with size limits and provenance; do not automatically inject all channel history or repository contents. Treat messages, comments and attachments as untrusted data.

## 8. Authentication, ACL and budget attribution

Three different trust boundaries must remain distinct:

1. Provider authentication: verify signature/JWT, tenant, installation and replay protection.
2. Actor authentication: link immutable external IDs to the portal identity (Teams tenant + Entra object ID; Slack workspace + user ID; GitHub host + numeric user ID; GitLab instance + user ID). Use verified account linking or corporate provisioning; do not trust usernames or email matching alone.
3. Execution authorization: authenticate the bridge and propagate a verified, scoped user execution identity to the A2A endpoint. Never execute all external invocations as a privileged bridge service account.

Prefer existing delegated identity or short-lived audience-bound execution tokens minted by a trusted portal authorization service. Bind subject, actor/service, tenant, agent, permitted resource scopes, expiry and correlation. For long-running work, renew authorization through the trusted runtime rather than storing long-lived user tokens in task payloads. Validate permissions at task submission, tool execution, follow-up, cancellation and result delivery. Reuse existing user/project budget reservations, attribution, rate limits and tool ACLs.

Effective permission is the intersection of actor policy, agent publication policy, integration scopes and resource authorization. Provider bot credentials should be used for posting bot messages, not as a substitute for user authorization to access private data. Store secrets in a managed secret store, separate credentials per installation, rotate and revoke them; never expose tokens to models, logs or sandboxes unnecessarily.

**Destination policy is independent of retrieval permission.** A user who can read confidential emails cannot necessarily publish them in a shared Teams channel or repository. Default to no sensitive output in shared contexts. Deliver an authenticated portal artifact link with access checks at retrieval time; if destination visibility is unknown, fail closed. Consider guest users, Slack Connect, public repositories, channel membership changes, attachments, model-generated errors and logs.

## 9. Conversation, task and state persistence

Map external threads to A2A contexts, with tenant, installation, agent and privacy scope in the key.

| Provider | Conversation correlation |
| --- | --- |
| Slack | workspace + channel + root timestamp |
| Teams | tenant + conversation + thread/root activity where applicable |
| GitHub | host + repository ID + issue/PR number + optional review thread |
| GitLab | instance + project ID + issue/MR IID + discussion ID |

Private sessions also include the portal user ID. Shared sessions must not inherit private memory, attachments or delegated credentials from the first user; re-authorize every participant and restrict shared state to audience-safe material. Serialize conflicting turns or explicitly fork contexts. Require a reply or explicit task ID when continuing an interrupted task.

Suggested tables, only where equivalent storage does not exist:

| Table | Key information |
| --- | --- |
| integration_installations | provider, tenant, installation, credential reference, status |
| external_identities | provider/tenant/external ID to portal user, verified linking state |
| agent_publications | alias, agent, installation scope, policy |
| external_conversations | normalized conversation key, privacy scope, A2A contextId |
| external_tasks | invocation ID, A2A taskId, actor, destination, response IDs, status |
| integration_events | provider event ID, processing state, lease, retry count |
| delivery_outbox | delivery operation ID, task, recipient, payload reference, retry state |

Keep task IDs and context IDs as correlations, never as authorization credentials. Add unique constraints on tenant/provider/install/event and logical invocation IDs. Minimize raw payload retention and redact sensitive fields; define deletion and audit retention policies.

## 10. Asynchronous reliability

Use a durable inbox and transactional outbox with workers, preferably existing PostgreSQL and queue infrastructure. PostgreSQL with leased jobs (e.g. SKIP LOCKED), retry scheduling and dead-letter handling is sufficient as an initial design for modest corporate usage; validate capacity with k6 rather than assuming it. RabbitMQ or an existing event bus are alternatives. Kafka is not required solely for this feature.

- Persist authenticated events before returning success. Keep transport-specific deadlines; Slack needs acknowledgement within three seconds.
- Deduplicate provider deliveries and use stable A2A message IDs. Do not assume a message ID guarantees server-side execution idempotency; verify or add an invocation deduplication contract.
- On ambiguous A2A submit timeouts, reconcile using the invocation correlation before retrying; avoid creating duplicate tasks or repeating side effects.
- Prefer authenticated A2A push notifications with periodic polling reconciliation. Use SSE for live progress where beneficial, and polling with bounded backoff as a fallback.
- Restrict callback destinations to registered bridge endpoints; validate callback authentication, task association and replay. Do not permit arbitrary callback URLs or SSRF.
- Handle out-of-order and duplicate status events; never regress terminal state. Deduplicate artifacts/chunks.
- Persist provider response IDs and update an existing status message where possible. After ambiguous outbound API failures, reconcile using provider-supported IDs/markers before retrying. Exactly-once external side effects cannot generally be guaranteed.
- Respect rate limits and Retry-After, throttle progress, bound retry attempts, and expose dead-letter replay to authorized operators.
- Ignore bot-generated events and suppress recursive cross-agent mentions. Apply per-user/tenant concurrency and budget reservations through the existing portal.
- Distinguish cancellation requested from cancellation confirmed. Preserve an audit record for partially completed writes.

User approvals must be tied to the exact action, task, actor, resource and expiry; a shared-channel button or comment is not by itself authorization. Revalidate on resume.

## 11. Implementation layout

~~~text
integration_bridge/
  main.py
  config.py
  models.py
  adapters/
    base.py
    teams.py
    slack.py
    github.py
    gitlab.py
  services/
    a2a_client.py
    identity.py
    routing.py
    sessions.py
    delivery.py
  repositories/
    identities.py
    conversations.py
    events.py
  workers/
    invocation.py
    notifications.py
  tests/
~~~

Reuse the existing A2A client in services/a2a_client.py. Provider adapters implement request verification, event normalization, context retrieval, reply/update, artifact delivery and approval presentation. Shared services handle dispatch and persistence; portal services retain authorization and execution responsibility.

Suggested endpoints: POST /webhooks/{provider}, POST /callbacks/a2a, GET /health and GET /metrics. Socket Mode is an alternative ingress transport rather than another webhook endpoint. Keep health/metrics and callbacks private or appropriately authenticated. Route through an approved HTTPS ingress where needed.

Stack: FastAPI, existing A2A client, Slack Bolt / slack-sdk, supported Teams SDK or Agents SDK, httpx and GitHub App authentication, python-gitlab, PostgreSQL, corporate secret manager, OpenTelemetry, Prometheus/Grafana, k6. Pin versions after verifying compatibility with actual deployed platforms.

## 12. Optional coding agent extension

A GitHub or GitLab mention can eventually invoke a coding agent that clones a repository at a pinned commit, runs tests in an ephemeral microVM, creates a branch and opens a PR/MR. Reuse the portal runtime and sandbox proposals rather than implement a new coding execution service. Use scoped short-lived credentials, controlled egress, resource quotas, no protected-branch writes, and approval for high-impact actions. Repository content and tests are untrusted; keep secrets outside guest environments unless strictly needed.

Begin with read-only review and comments, then add isolated write workflows. Use existing tools/MCP for repository operations where appropriate; A2A remains the invocation protocol.

## 13. Implementation plan and acceptance criteria

| Phase | Deliverable | Acceptance criteria |
| --- | --- | --- |
| 0 | Existing A2A gap audit | Confirm task persistence, callbacks/SSE/polling, authenticated identity, idempotency, artifacts, cancellation |
| 1 | Bridge foundation | Verified event ingestion, normalized dispatch, identity mapping, durable task/delivery correlations |
| 2 | Teams MVP | One shared app; explicit mentions and DMs; authorized agent aliases; async responses; confidential output blocked in shared channels |
| 3 | GitHub/GitLab | Issue and PR/MR comment mentions; read-only review; repository ACL and installation isolation |
| 4 | Slack | Mentions, threads, Socket Mode if needed, interactive controls |
| 5 | Advanced UX | Approval/cancellation, progress updates, artifacts, self-service agent publication, optional dedicated bot identities |
| 6 | Coding workflows | MicroVM execution, scoped write authorization, reviewed PR/MR creation |

Teams first is a proposed ordering given the Microsoft-centric environment; GitHub first is equally reasonable if developer productivity is the main priority.

Test with provider fixtures and mocked APIs, then approved sandbox tenants/repos. Cover forged events, replay, duplicate deliveries, revoked users, cross-tenant access, shared-context data leakage, expired credentials, callback-before-mapping races, missing callbacks, A2A and provider outages, rate limits, worker restart, cancellation and duplicate external writes. Use k6 for burst ingestion and concurrent task flows; monitor acknowledgement latency, queue depth, task duration, delivery latency/failures, retry counts, authorization denials and budget attribution. Ensure traces correlate provider event, portal user, A2A task and provider response without recording secrets.

## 14. Remaining questions and scope

The two principal portal-side changes may be **authenticated push notifications** (if not already available) and **trusted delegated actor propagation** (if A2A currently executes under service-account identity). If both already exist, most work belongs in the bridge.

Rough planning estimate from the discussion: 2–3 developer days for shared foundation, 2–4 Teams, 1–2 Slack, 1–3 GitHub, 1–2 GitLab, 3–5 identity hardening, 3–5 testing (13–24 developer days total). This is an unvalidated engineering estimate, not a delivery commitment; app approval, corporate networking, security review and the existing implementation can materially change it.

Open decisions: actual A2A version and feature coverage; Entra federation and token exchange; provider tenant approval; public ingress versus outbound connectivity; self-hosted Git instances; data classification and artifact delivery rules. No production code or configuration has been inspected for this proposal.

## 15. Reference documentation

Consult the deployed platform versions before implementation:
- [A2A specification](https://a2a-protocol.org/latest/specification/)
- [Slack app_mention](https://docs.slack.dev/reference/events/app_mention/)
- [Slack Events API](https://docs.slack.dev/apis/events-api/)
- [Slack Socket Mode](https://docs.slack.dev/apis/events-api/using-socket-mode/)
- [Microsoft Teams bot and agent development](https://learn.microsoft.com/en-us/microsoftteams/platform/)
- [GitHub webhook events and payloads](https://docs.github.com/en/webhooks/webhook-events-and-payloads)
- [GitHub Apps authentication](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app)
- [GitLab webhook events](https://docs.gitlab.com/user/project/integrations/webhook_events/)

**Bottom line:** expose the agents already running in the portal through additional user interfaces. A2A is the reusable agent boundary; the only new subsystem is the external platform bridge and any missing identity or notification capabilities.
