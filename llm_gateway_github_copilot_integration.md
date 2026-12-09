# GitHub Copilot integration into an enterprise LLM gateway

**Status:** Proposed architecture, pending feasibility and contractual validation  
**Date:** 2026-12-09

Related designs: [Gateway API compatibility](llm_gateway_openai_anthropic_api_compatibility_testing.md), [k6 testing](agent_portal_k6_load_and_workflow_testing.md), [Cache-aware local routing](llm_d_cache_aware_vllm_routing.md), [A2A interoperability](agent_to_agent_interoperability.md), [Runtime isolation](agent_runtime_isolation_and_remote_workers.md), [PII service](agent_portal_pii_detection_redaction_service.md), [Copilot agent automation](openclaw_copilot_agents_automation_architecture.md).

## 1. Executive summary

Extend the existing LLM gateway (GW) with a provider-agnostic credential manager, Copilot integration, hierarchical budget enforcement and usage accounting. Preserve its OpenAI and Anthropic-compatible interfaces, existing authentication, and local inference routing.

There are three separate problems:

1. **Copilot as a client:** official VS Code custom model endpoints (BYOK) allow supported chat/agent model requests to call the GW. Local inference does not consume Copilot model credits.
2. **Copilot as an upstream:** the GW forwards inference to Copilot-backed models, potentially using existing user entitlements or an organization-attributed service identity. This is conditional on technical and contractual approval. The documented Copilot SDK is an agent runtime, not automatically a general-purpose stateless model API. Third-party adapters implementing direct inference endpoints are not proof that such use is supported or licensed.
3. **Native Copilot traffic:** a corporate forward proxy can control network destinations but ordinarily cannot inspect encrypted inference payloads or enforce token-level budgets. BYOK does not intercept all native Copilot features.

**Recommendation:** begin with official BYOK and a small approved LiteLLM feasibility experiment. Build generic credential and budget components independently. If direct inference is not approved, expose the official Copilot SDK as a distinct agent backend and use approved commercial APIs for stateless inference. Do not rely on undocumented debug proxy overrides for production.

## 2. Objectives and constraints

- Reuse corporate Copilot entitlements where the provider and contract permit.
- Preserve individual identity, model access, organization attribution and corporate ACLs.
- Support developers, generic inference clients and explicitly authorized autonomous workloads.
- Enforce budgets per tenant, team, user, application, API key, model, agent and execution.
- Preserve streaming, cancellation, tool calling, reasoning and native protocol semantics.
- Separate local GPU accounting from provider credits and incremental charges.
- Keep the control plane self-hosted and external destinations explicitly approved.
- Keep MCP services self-hosted; prohibit unapproved remote tools and arbitrary provider URLs.

Non-goals: sharing a user's subscription, bypassing provider controls, replacing the existing GW or llm-d, intercepting every native Copilot feature through BYOK, or automatically sending confidential workloads to cloud models during local saturation.

## 3. Alternatives

| Approach | Subscription-backed inference | Identity | Benefits | Limitations |
|---|---|---|---|---|
| Official VS Code BYOK to GW | Only if an approved subscription-backed upstream is available | GW key | Supported client integration, local models | Not all native Copilot surfaces |
| GW to private LiteLLM adapter | Conditional | Delegated user or approved app | Rapid PoC, protocol support | Validate direct APIs, license, version, edition and token isolation |
| Native GW adapter | Conditional | Same as above | Greater control and fewer service hops | Maintenance and upstream compatibility burden |
| Official Copilot SDK | Subject to entitlement and billing policy | Documented SDK auth modes | Documented agent integration | Agent loops, session state and multiple model calls |
| GitHub Models or commercial inference APIs | Separate billing | Scoped API credentials | Explicit inference API | Not necessarily covered by Copilot seats |
| Corporate HTTPS forward proxy | Existing native billing | Native GitHub auth | Network access control | No token accounting through ordinary encrypted tunnels |
| Native debug endpoint overrides | Uncertain | Native Copilot credentials | Research only | Fragile, unsupported production contract |

### Decision gates

1. Obtain written confirmation of allowed general inference usage, third-party clients, supported routes and applicable licensing.
2. Verify two distinct user identities, one approved service identity, model entitlements and actual billing.
3. Evaluate protocol compatibility and limitations against pinned versions.
4. Choose a private LiteLLM adapter initially if it meets requirements. Migrate to native transport only if justified.
5. If direct inference is unsupported, use official SDK functionality for agent workloads and approved inference APIs for stateless calls.

## 4. Architecture

```mermaid
flowchart TD
    VS[VS Code custom endpoint] --> GW[Corporate LLM Gateway]
    CLI[CLI and API consumers] --> GW
    AP[Agents Portal / LangGraph] --> GW
    GW --> AUTH[Identity and ACL]
    AUTH --> POLICY[Data and model policy]
    POLICY --> BUDGET[Budget reservation]
    BUDGET --> ROUTER[Provider router]
    ROUTER --> LOCAL[Local vLLM / llm-d]
    ROUTER --> COP[Approved Copilot inference adapter]
    ROUTER --> CLOUD[Other approved model APIs]
    COP --> GITHUB[GitHub upstream]
    AUTH --> VAULT[Credential manager and vault]
    COP --> VAULT
    BUDGET --> DB[Durable usage ledger]
    BUDGET --> REDIS[Optional Redis acceleration]
    DB --> REC[Billing reconciliation]
    AP --> SDK[Separate Copilot SDK agent backend]
    SDK --> GITHUB
```

All external model calls, including SDK-backed workloads, must receive equivalent authorization, policy and accounting controls. The SDK backend must not become an unmetered bypass.

### Deployment options

Deploy a private LiteLLM service solely as an adapter during the PoC, on an approved host or isolated workload. Only the GW should reach it, using service authentication (e.g. mTLS), restricted egress, and verified identity propagation. Employees must not be able to call it directly. Avoid duplicate independent budget authorities.

A native adapter instead implements transport, token resolution, model discovery, streaming and error normalization within the existing GW. Maintain adapter-specific regression tests and pin versions. The existing gateway need not migrate to LiteLLM.

### Responsibility boundaries

The GW chooses a provider/model and applies corporate policy. llm-d chooses the appropriate local replica based on load and cache awareness. Copilot integration does not require modifying the local routing layer.

## 5. Authentication and authorization

### 5.1. Downstream versus upstream credentials

A GW API key or corporate SSO token identifies an internal principal; it is not a GitHub access token. Resolve tenant, user, team, workload, application, agent and delegation identifiers from trusted authentication context. Never select upstream credentials based on arbitrary client-provided identity headers or GitHub usernames.

Illustrative internal context:

```json
{
  "principal_id": "employee-123",
  "principal_type": "user",
  "tenant_id": "corporate",
  "team_id": "engineering",
  "allowed_providers": ["vllm", "github_copilot"],
  "allowed_models": ["qwen-local", "corporate-copilot-model"],
  "upstream_auth_mode": "delegated_user"
}
```

### 5.2. Delegated user OAuth

Preferred approach for interactive developers: an organization-approved GitHub App with delegated user authorization, if the selected interface supports those tokens.

```mermaid
sequenceDiagram
    participant U as Employee
    participant GW as Gateway management API
    participant GH as GitHub
    participant V as Vault
    U->>GW: Corporate SSO; connect GitHub
    GW->>GH: Authorization request
    GH->>U: Authenticate and authorize
    GH->>GW: Callback with authorization code
    GW->>GH: Validate and exchange code
    GW->>GH: Verify identity and available entitlement
    GW->>V: Store encrypted credentials
    GW-->>U: Connection active
    U->>GW: Inference using GW credentials
    GW->>V: Resolve authorized upstream token
    GW->>GH: Approved model request
    GH-->>GW: Response and usage
    GW-->>U: Normalized response
```

Requirements:

- OAuth state, short-lived one-time transactions, PKCE where supported, exact redirect URIs and secure callback handling.
- Bind the transaction to the initiating corporate session and tenant.
- Verify immutable GitHub subject ID, host, organization membership and relevant entitlement.
- Determine the intended billing entity where the user belongs to multiple organizations.
- Encrypt access/refresh tokens and honor actual expiry and refresh semantics.
- Implement single-flight renewal per connection, versioned compare-and-swap updates and bounded retries.
- Treat missing consent, revoked credentials, suspended accounts and lost entitlement distinctly.
- Provide user-visible connection management and explicit disconnect/revocation.
- Revoke internal credentials and invalidate caches immediately on offboarding.

Authentication alternatives include an OAuth App, documented device authorization flow for CLI onboarding, and supported fine-grained PATs for controlled tests. PATs are not the preferred production onboarding mechanism. Never collect native Copilot client credentials or share an employee account.

### 5.3. Service authentication

For organization-owned workloads, investigate documented Copilot SDK GitHub App installation authentication, required Copilot permissions and any organization enablement. Installation tokens normally expire after one hour; generate them programmatically using a vault-protected private key, and cache until shortly before expiry.

Use dedicated applications for developer delegation and organization-owned workloads. Verify actual billing and whether installation-authenticated usage draws from seat allowances or separate metered billing. Do not assume both are equivalent.

Every autonomous workload needs an internal identity, provider/model ACL and per-run budget. Never silently fall back from invalid delegated credentials to organization-wide credentials.

| Request origin | Upstream identity |
|---|---|
| Interactive VS Code or CLI user | Linked delegated user |
| Agent launched by a user | Explicitly authorized delegation |
| Organization-owned scheduled agent | Approved installation/service identity |
| Agent acting for another user | Explicit scoped delegation |
| User without valid connection | Copilot unavailable |

### 5.4. Generic credential manager

Use an existing corporate secret store, OpenBao, HashiCorp Vault or equivalent. An encrypted PostgreSQL implementation can be an interim option with independently managed keys. Tokens should not live in plaintext metadata, logs or agent prompts.

Illustrative schema:

```sql
CREATE TABLE provider_connections (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    principal_id UUID NOT NULL,
    provider TEXT NOT NULL,
    provider_host TEXT NOT NULL,
    external_subject_id TEXT NOT NULL,
    credential_ref TEXT NOT NULL,
    auth_mode TEXT NOT NULL CHECK (
        auth_mode IN ('delegated_oauth', 'personal_access_token', 'installation')
    ),
    status TEXT NOT NULL CHECK (
        status IN ('active', 'expired', 'revoked', 'reauth_required', 'disabled')
    ),
    credential_version BIGINT NOT NULL DEFAULT 1,
    expires_at TIMESTAMPTZ,
    last_verified_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (tenant_id, principal_id, provider, provider_host)
);
```

This assumes one connection per principal/provider/host. Extend uniqueness to an account/connection identifier if multiple accounts are required. Additional tables cover OAuth transactions, installations, entitlements, delegation grants and credential audit events. Store tokens in the vault, referenced by credential_ref.

Concurrent refresh must not create refresh-token rotation races. Use distributed locks or an equivalent versioned single-flight mechanism. Keep installation tokens ephemeral and scope credential caches by tenant, principal, provider, host and credential version.

## 6. API changes and provider abstraction

Keep the existing inference endpoints: GET /v1/models, POST /v1/chat/completions, POST /v1/responses, POST /v1/messages, POST /v1/messages/count_tokens and POST /v1/embeddings where supported.

Expose only supported model/protocol combinations; reject unsupported parameters rather than silently discarding them.

| Method | Proposed management path | Purpose |
|---|---|---|
| GET | /management/providers | Eligible providers |
| GET | /management/connections | Principal's linked accounts |
| POST | /management/connections/github/start | Create OAuth transaction |
| GET | /management/connections/github/callback | Complete OAuth |
| GET | /management/connections/{id}/status | Credential health |
| DELETE | /management/connections/{id} | Disconnect |
| GET | /management/usage | Authorized usage reporting |
| GET | /management/budgets | Effective limits |
| PUT | /management/budgets/{id} | Admin budget changes |

The provider adapter should expose discover_models, validate_entitlement, resolve_credentials, estimate_usage, execute, execute_stream, normalize_usage, cancel and health_check. Prefer native protocol forwarding where possible. Translation through a single canonical Chat Completions format risks losing reasoning, cache controls, tool IDs, stop reasons and response state.

Illustrative internal capability registry:

```yaml
models:
  - id: corporate-copilot-model
    provider: github_copilot
    upstream_model: discovered-approved-model-id
    auth_modes:
      - delegated_oauth
    capabilities:
      chat_completions: true
      responses: false
      anthropic_messages: false
      streaming: true
      tools: true
    policy:
      external_provider: true
      confidential_data_allowed: false
      requires_connection: true
    accounting:
      unit: github_ai_credit
      pricing_source: verified_provider_registry
```

This is a proposed GW configuration, not a standardized GitHub or LiteLLM configuration. Actual capabilities must come from verified model discovery and integration tests. Invalidate stale discovery on entitlement/model errors. Model aliases should not imply upstream availability.

For stateful Responses, persist response ownership (tenant, principal, credential identity, provider, model, expiration) and validate every continuation. Do not resume another user's session with a different credential. Prefer explicit stateless support for the MVP if state semantics cannot be guaranteed.

## 7. Budgets and billing

### 7.1. Separate accounting domains

GitHub's AI-credit billing documentation describes usage-based token categories, subscription allowances and metered charges. Verify the currently applicable pricing, included allowances, pooling and service-identity treatment against the organization plan. Do not hard-code assumed monthly seat allocations.

Maintain separately:
- Provider billing: credits, gross cost, included allowance, metered charges and billed entity.
- GW accounting: internally admitted spend and quotas by principal, team, application and agent.
- Local infrastructure accounting: GPU time, throughput, utilization and estimated infrastructure cost.

The GW cannot enforce a real-time global user limit on requests made directly through native Copilot outside the GW. Configure GitHub-side spending/consumption controls, reconcile periodically and reserve headroom for outside usage. An internal budget allocation does not create a separate GitHub entitlement.

### 7.2. Hierarchical budget model

Every applicable limit must admit the request: tenant, cost center/team, user/workload, application/API key, provider/model, agent, execution, RPM, TPM, concurrency and session duration.

Example (illustrative): tenant $5,000/month, engineering $3,000/month, developer $15/month, VS Code key $10/month. An agent may have a $200/month and $2/run cap. A request can be rejected despite the user's own remaining budget if a parent scope is exhausted.

Use fixed precision or integer micro-units for all financial values. Do not use floating-point counters for settlement.

### 7.3. Estimating maximum cost

```text
estimated_cost =
    (uncached_input_tokens * input_price_per_million
     + output_tokens * output_price_per_million
     + cache_read_tokens * read_price_per_million
     + cache_write_tokens * write_price_per_million) / 1_000_000
```

Include image, reasoning, long-context pricing and other categories only as documented. Avoid counting reasoning tokens twice if they are already part of output tokens. Every pricing entry requires model, unit, source, effective timestamp and version.

For admission, assume no cache hit unless a discount is guaranteed, and use an enforceable maximum output limit. If billable usage cannot be bounded, do not claim a strict hard cap. Reject unbounded requests or apply an explicitly limited policy with conservative estimates.

### 7.4. Reservation and settlement

A correctness-first implementation can use PostgreSQL transactions and row-level locks in deterministic order for budget admission, reservations and settlement. Redis can accelerate counters and atomic multi-budget checks using Lua/transactions where justified, but requires a durability/recovery protocol. Redis Cluster multi-key atomicity needs careful hash-slot design.

```mermaid
flowchart TD
    A[Authenticate and authorize] --> B[Estimate maximum cost]
    B --> C[Atomically check all effective limits]
    C -->|Insufficient| D[Reject or approved explicit fallback]
    C -->|Sufficient| E[Persist reservation and idempotency key]
    E --> F[Forward upstream]
    F --> G{Final usage known?}
    G -->|Yes| H[Settle actual cost and release remainder]
    G -->|No| I[Mark uncertain; retain conservative charge]
    H --> J[Durable usage ledger]
    I --> J
    J --> K[Reconcile with provider billing]
```

Implementation requirements:
- Reserve all applicable budgets or none; avoid partial admission.
- Use unique request IDs, idempotent settlement and durable state transitions.
- Record reserved, dispatched, settled, cancelled-before-dispatch and uncertain states.
- Persist dispatch intent before network execution. A crash after dispatch cannot be assumed free.
- Release only when non-dispatch or final settlement is established; never blindly refund on TTL expiry.
- Do not retry after possible upstream acceptance unless documented idempotency guarantees apply.
- Fail closed for external spend if the budget system is unavailable.
- Bind reservations to the accounting period at admission and reconcile cross-period calls according to provider billing.
- SDK agent turns may invoke several models. Enforce iteration/token/time limits and account for individual billable calls when usage events permit.

### 7.5. Ledger

Record request_id, trace_id, parent_execution_id, tenant_id, principal_id, team_id, application_id, agent_id, api_key_id, provider, provider_identity_id, billing_entity, upstream_request_id, requested_model, resolved_model, input/output/cache/reasoning counters, pricing_version, estimated_cost, reported_cost, billing_unit, reservation_id, settlement_status, request_status and timestamps.

Do not store prompts or credentials by default. Keep audit metadata and payload retention separate.

### 7.6. Reconciliation

Investigate the documented AI-credit usage reports, including the organization endpoint:

```http
GET /organizations/{org}/settings/billing/ai_credit/usage
```

Verify endpoint availability, version, required permissions, reporting latency, grouping and whether individual requests can actually be matched. Use a separate least-privilege reporting identity rather than granting billing admin permissions to inference credentials.

Periodically compare GW consumption to official reports by model, date, billing entity and user where available. Distinguish usage outside the GW from unexplained divergence. If only aggregate reporting is available, do not claim exact request-level reconciliation. Alert on material differences and uncertain settlements.

## 8. Client integration

### 8.1. VS Code

Use official Custom Endpoint / BYOK first. Configure the relevant GW endpoint URL/path, employee GW credential, model IDs and capabilities. Confirm the organization enables BYOK and verify compatibility with the chosen chat/agent harness.

Example catalogue: qwen-local (local inference), corporate-copilot-model (approved subscription-backed upstream, conditional), corporate-api-model (separately billed API), corporate-auto (opt-in policy-based routing).

Test chat, agent mode, tools, images, context limits, streaming, cancellation and utility calls. Native inline completions, built-in models selected directly, native embeddings/search and other service operations are not automatically routed through BYOK.

Evaluate centrally managed custom models as an alternative to building a corporate extension. Determine whether GitHub requires an externally reachable endpoint, cloud mediation or shared credentials, and whether verifiable individual identity is preserved. Prefer client-side BYOK if the internal-only GW cannot safely support these requirements.

A lightweight extension could eventually provide corporate SSO, short-lived GW credentials, model discovery and usage displays. Build only if existing provisioning options are inadequate.

### 8.2. Native Copilot network traffic

Ordinary HTTPS forward proxies offer destination access control and connection metadata, not request-level token budgets. Native debug proxy overrides are not a stable production contract. Do not rely on TLS interception, credential extraction or client impersonation.

If the actual requirement is that every native Copilot request pass through an inference gateway, obtain supported enterprise options from GitHub. BYOK alone is insufficient.

### 8.3. Claude Code and other clients

Use existing GW authentication and the appropriate native Anthropic/OpenAI-compatible interface. Validate streaming event schemas, thinking/tool support, token counting, cancellation and context limits. This remains conditional on support and permission for upstream usage.

### 8.4. Agents Portal

LangGraph remains the orchestrator when using stateless inference. If using the official Copilot SDK, expose a distinct agent backend (potentially A2A), with explicit session lifecycle, tool allowlists, workload credentials, runtime isolation, cancellation and execution budget. Avoid nesting uncontrolled agent loops.

## 9. Provider routing

Apply policy in order:
1. Corporate principal and delegation authorization.
2. Data classification and allowed provider destinations.
3. Requested model or opt-in auto-routing eligibility.
4. Model capabilities, context window and user entitlement.
5. Budget, upstream quota and local capacity.
6. Predicted latency, cost and availability.
7. Approved fallback or rejection.

An explicit model selection should normally be honored. Never escalate local workloads to an external provider merely because GPUs are saturated. Confidential workloads with no eligible local capacity must queue or fail, not leak externally.

## 10. Security, reliability and observability

| Risk | Mitigation |
|---|---|
| Credential theft | Vault, least privilege, encrypted transport, header redaction |
| Cross-user token leakage | Immutable identity mapping, isolated caches, negative tests |
| Confused deputy | Explicit delegation scopes and audience checks |
| OAuth linking/CSRF | State, PKCE where supported, session binding |
| Data exfiltration | Data classification, approved egress, deny-by-default |
| Agent tools and remote MCP | Isolated runtime, self-hosted approved MCP only, tool allowlists |
| SSRF | Fixed upstream destinations; no arbitrary client-controlled URL |
| Offboarding | Immediate internal revocation and upstream disconnect where supported |
| Credential exposure through diagnostics | No tokens, prompts or raw auth headers in logs |
| Provider retention/training | Review enterprise agreement, DPA, residency and retention |
| Unapproved subscription usage | Contractual review and explicit production approval |
| SDK agent spending | Iteration/time/token caps and per-run budgets |
| Uncertain billing after timeouts | Conservative settlement, no blind retries, reconciliation |
| Direct endpoint changes | Isolated adapter, pinned versions, regression tests and kill switch |

PII redaction does not replace classification of confidential code, intellectual property or regulated data. Restrict SDK filesystem and network access. Keep administrative billing credentials separate from inference credentials.

Normalize 401, 403, 429 and 5xx to actionable errors; distinguish reauthorization, model denied, budget exhausted, upstream throttle and outage. Honor Retry-After, use circuit breakers, bounded queues and provider-aware concurrency controls. Propagate cancellation where supported.

Suggested Prometheus metrics:

- gw_provider_requests_total, gw_provider_errors_total
- gw_provider_ttft_seconds, gw_provider_request_duration_seconds
- gw_provider_input_tokens_total, gw_provider_output_tokens_total, gw_provider_cached_tokens_total
- gw_provider_cost_total, gw_provider_rate_limits_total
- gw_budget_rejections_total, gw_budget_unsettled_reservations
- gw_credential_refresh_total, gw_active_streams
- gw_billing_reconciliation_difference

Use bounded labels such as provider, model alias, protocol and error category. Avoid user IDs, API keys and request IDs as labels. Store per-principal reporting in the durable ledger and correlate traces without recording secrets or sensitive payloads by default.

## 11. Implementation roadmap

### Phase 0: feasibility and permissions

- [ ] Obtain GitHub support/contract confirmation for general inference use, third-party clients and authentication.
- [ ] Confirm applicable seat/credit rules, organization attribution and installation-token treatment.
- [ ] Determine required organization enablement and app permissions.
- [ ] Pin candidate LiteLLM/SDK versions and verify edition-specific capabilities.
- [ ] Create approved dedicated test app and two distinct user identities.
- [ ] Test BYOK with existing GW and local model.
- [ ] Perform minimal approved upstream tests for identity, model availability, streaming and billing.
- [ ] Record unsupported API surfaces and contractual limitations.

**Exit gate:** approved integration route with reproducible identity and billing evidence. If direct inference is not approved, use official SDK or commercial inference APIs instead.

### Phase 1: minimum viable provider

- [ ] Implement private adapter or native transport.
- [ ] Add model capability registry and ACL filtering.
- [ ] Implement streaming/non-streaming, error mapping and cancellation.
- [ ] Validate Chat Completions, Messages and Responses for supported models.
- [ ] Add timeouts, rate limits, circuit breaker and telemetry.

**Exit gate:** supported inference calls work through the existing GW using approved test credentials.

### Phase 2: identity and credentials

- [ ] Implement OAuth onboarding/callback, vault and immutable identity mapping.
- [ ] Verify entitlement and organization attribution.
- [ ] Implement rotation, single-flight refresh, revoke and disconnect.
- [ ] Test cross-tenant access, offboarding and account linking.
- [ ] Separate service credentials and delegated user credentials.

**Exit gate:** distinct users cannot access each other's credentials, usage or model entitlements.

### Phase 3: accounting and budgets

- [ ] Create pricing registry, hierarchical budgets, reservations and ledger.
- [ ] Implement atomic admission and idempotent settlement.
- [ ] Implement uncertain usage recovery and fail-closed behavior.
- [ ] Add administrative usage reporting.
- [ ] Implement provider reconciliation and outside-GW usage reporting.
- [ ] Test concurrency, crash recovery and duplicate settlement.

**Exit gate:** concurrent admission respects conservative GW reservation limits; residual provider uncertainty documented.

### Phase 4: workload identity and client rollout

- [ ] Enable approved installation/service authentication where required.
- [ ] Add agent/run budgets, scoped delegation and isolated SDK backend if applicable.
- [ ] Test VS Code and CLI configuration, native protocols and tools.
- [ ] Evaluate managed configuration versus a custom corporate extension.
- [ ] Validate DLP, MCP restrictions and approved egress.
- [ ] Add feature flags and provider kill switch.

**Exit gate:** supported clients and autonomous workloads use independent, attributable identities with no budget bypass.

### Phase 5: pilot and production

- [ ] Start with a small opt-in cohort, then expand progressively.
- [ ] Compare GW versus official provider usage.
- [ ] Measure latency, throughput, errors, token estimates and cancellation.
- [ ] Expand only after security, support and billing sign-off.
- [ ] Prepare runbooks for revocation, provider outage, reconciliation discrepancies and rollback.

Indicative planning estimate: five to eight engineering weeks assuming reusable GW auth/provider abstractions and one or two engineers. Provider approvals and existing architecture can change scope materially; this is not a committed schedule.

## 12. Test matrix

Extend the existing API compatibility and k6 workflow/load plans. Mock external inference for most tests and run bounded approved live tests for actual protocol behavior and billing.

| Test | Expected outcome |
|---|---|
| Two users with different entitlements | Correct model visibility and billing attribution |
| Revoked or expired credential | Fail closed; actionable reconnect error |
| Concurrent refresh | One refresh per credential version |
| Missing user connection | No silent service-token fallback |
| Cross-tenant response continuation | Rejected |
| 100 requests sharing one budget | All accepted reservations fit conservative limits |
| Duplicate settlement | No double debit |
| GW crash before dispatch | Recover and release when non-dispatch is established |
| GW crash after dispatch | Mark uncertain; do not automatically refund |
| Provider timeout after acceptance | No blind retries; reconcile |
| Client disconnect | Cancel upstream where possible; preserve accounting |
| Redis or ledger unavailable | External spending fails closed |
| Native usage outside GW | Reconciliation reports unmatched usage |
| Billing period rollover | Correct accounting period |
| Unsupported protocol/tool/reasoning field | Explicit error, not silent downgrade |
| Confidential request with local overload | No external fallback |
| Mixed local/external load | No unnecessary contention between providers |

Pilot acceptance criteria: zero cross-user credential leaks, zero unauthorized external routing, no oversubscription of conservative reservation limits in tests, correct entitlement and billing identity, and documented supported/unsupported client capabilities. Set latency and reconciliation tolerances after measuring a baseline.

## 13. Open questions and blockers

- Is general-purpose inference through Copilot direct endpoints supported under the applicable organization agreement?
- Which authentication modes, hosts, permissions and model APIs are officially supported for this account?
- Does installation-authenticated usage draw from a shared allowance or separate metered billing?
- How are users with multiple organization memberships billed?
- What usage detail, pricing metadata and reporting delay are actually available?
- Can the selected VS Code harness use a custom endpoint for all intended model operations?
- Do any native operations require separate provider-side controls?
- Can the existing GW reuse its current auth, budget and persistence abstractions?
- What external data policy and isolation mechanisms are approved?

No live inference/billing experiment, production deployment or inspection of the actual gateway source has been performed for this proposal. Example routes, schemas, budgets and model aliases are design suggestions. PostgreSQL-first correctness, optional Redis acceleration and private adapter deployment are architectural choices to validate against the existing implementation.

## 14. References

- [GitHub Copilot SDK authentication](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/authenticate)
- [GitHub Copilot SDK delegated OAuth](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/github-oauth)
- [GitHub Copilot SDK server-to-server authentication](https://docs.github.com/en/copilot/how-tos/copilot-sdk/auth/server-to-server-tokens)
- [GitHub Copilot SDK multi-tenancy](https://docs.github.com/en/copilot/how-tos/copilot-sdk/setup/multi-tenancy)
- [GitHub Copilot SDK usage and billing](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/usage-and-billing)
- [GitHub Copilot budgets](https://docs.github.com/en/copilot/concepts/billing-and-usage/organizations-and-enterprises/budgets)
- [GitHub billing REST API](https://docs.github.com/en/rest/billing/usage)
- [LiteLLM GitHub Copilot provider](https://docs.litellm.ai/docs/providers/github_copilot)
- [LiteLLM source](https://github.com/BerriAI/litellm)
- [VS Code custom model providers](https://code.visualstudio.com/docs/agent-customization/model-providers)

These references are starting points for the feasibility phase. Confirm their current availability, actual provider capabilities and contractual applicability before relying on them.
