# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the **NICEPAY Manual Wiki** repository containing comprehensive documentation for NICEPAY's payment platform integration. The repository is a GitHub Wiki for merchant integration guides, API specifications, and payment service documentation written primarily in Korean.

## Documentation Structure

### Core Payment Concepts
- **Authentication (인증)**: Payment window process where customer payment information is validated
- **Authorization (승인)**: Actual payment approval process that charges the customer's account
- **1 Transaction**: Combined auth+approval in single request (simplified integration)
- **2 Transaction**: Separate auth and approval steps (standard flow with basic authentication)

### Environment Separation
- **Sandbox (샌드박스)**: Testing environment
  - ClientId prefix: `S1_` (1transaction) or `S2_` (2transaction)
  - Payment window: 샌드박스 결제창.md
  - API docs: 샌드박스 API.md

- **Production (운영)**: Live environment
  - ClientId prefix: `R1_` (1transaction) or `R2_` (2transaction)
  - Payment window: 운영 결제창.md
  - API docs: 운영 API.md

### Key Integration Patterns
- **sandbox-1transaction.md** / **real-1transaction.md**: Single-step payment integration
- **sandbox-2transaction.md** / **real-2transaction.md**: Two-step auth/approval flow
- **subscribe-concept.md** / **subscribe-integration.md**: Recurring payment (빌링 결제창 호출/빌키 확정/승인/삭제)
- **webhook-concept.md**: Webhook concepts, necessity, and FAQ (mandatory for virtual accounts & 1-transaction)
- **webhook-management.md**: Webhook URL registration, modification, and deletion via API
- **webhook-test.md**: Testing webhook with actual payment scenarios
- **webhook-1transaction.md**: Dual-flow implementation for 1-transaction reliability (returnUrl + webhook)
- **app-webview.md**: WebView integration for mobile apps

### API Categories
- Payment Window (결제창): Client/Server approval models
- Access Token: `/v1/access-token`
- Approval: `/v1/payments/{tid}`
- Cancel: `/v1/payments/{tid}/cancel`
- Net Cancel: `/v1/payments/netcancel`
- Transaction Query: `/v1/payments/{tid}` or `/v1/payments/find/{orderId}`
- Amount Validation: `/v1/check-amount/{tid}` (for 1-transaction reliability)
- Subscribe (Billing): billing payment window (`isBill: "Y"`, `amount: 0`, 2transaction only), `/v1/subscribe/{tid}/issue` (POST 빌키 확정, GET 빌키 확정 결과 조회). Flow: 빌링 결제창 호출 -> 빌키 확정 -> 빌키 승인 -> 빌키 삭제, `/v1/subscribe/{bid}/payments`, `/v1/subscribe/{bid}/expire`
- Cash Receipt: `/v1/receipt`
- Webhook: POST `/v1/webhook`, GET `/v1/webhook`, POST `/v1/webhook/{method}/update`, POST `/v1/webhook/{method}/delete`

## Documentation Conventions

### File Naming
- Korean filenames use URL-encoded format in links (e.g., `%EC%83%8C%EB%93%9C%EB%B0%95%EC%8A%A4-API`)
- Actual files use Korean characters (e.g., `샌드박스 API.md`)
- Integration guides use descriptive English names (e.g., `sandbox-1transaction.md`, `real-checkout-1transaction.md`)

### Content Patterns
- All integration guides start with concept explanation followed by step-by-step implementation
- Code examples use numbered comments like `// (1)` with explanations below
- F&Q sections use `<details>` HTML tags for collapsible content
- API specs reference external files in `/api/` directory (not in this wiki repo)

### Special Sections
- **중요한 고려사항**: Critical considerations for implementation
- **F&Q**: Frequently asked questions with troubleshooting
- **주의해야 할 사항**: Important warnings and limitations

## Key Technical Details

### Payment Flow Differences
- **1 Transaction**: NICEPAY handles both auth+approval, returns final result to `returnUrl`
  - Pros: Simpler integration
  - Cons: Network timeout risk, requires webhook for reliability
  - Required: Webhook registration + amount validation endpoint (`/v1/check-amount/{tid}`)
  - Dual-flow pattern: returnUrl (primary) + webhook (backup) for redundancy

- **2 Transaction**: Merchant receives auth result, then calls approval API
  - Pros: Better control, easier error handling
  - Cons: More complex implementation
  - Webhook optional but recommended for cancel notifications

### Security Requirements
- Signature validation: `hex(sha256(tid + amount + ediDate + SecretKey))`
- Webhook response must be: `HttpStatus: 200`, `Content-Type: text/html`, body: `OK`
- Payment window JS SDK: `https://pay.nicepay.co.kr/v1/js/`

### Virtual Account (가상계좌) Flow
Virtual accounts require webhook (mandatory) and receive **2 webhook notifications**:
1. **Issuance** (`status: "ready"`): When virtual account number is generated
   - Store account info, send deposit instructions to customer
2. **Deposit** (`status: "paid"`): When payment is completed
   - Update order status, proceed with fulfillment

### Webhook Requirements
- **Response format** (critical): `HTTP 200`, `Content-Type: text/html`, body: `"OK"`
- **Timeout**: Must respond within 30 seconds
- **Retry policy**: Up to 5 retries (30s, 1m, 5m, 30m, 1h intervals)
- **Deduplication**: Implement idempotency for simultaneous returnUrl + webhook in 1-transaction
- **Best practice**: Respond immediately with "OK", process asynchronously

### Common Integration Errors
- `[P006] clientId가 유효하지 않습니다`: Wrong environment clientId (S1/S2 vs R1/R2)
- Webhook "HTTP response body에 'OK' 문자열을 응답해주세요": Wrong Content-Type (must be text/html, not application/json)
- Webhook retry loop: Not responding with proper format or timeout > 30 seconds
- Duplicate processing: Missing deduplication logic for returnUrl + webhook in 1-transaction

## Editing Guidelines

### When Updating Documentation
- Maintain parallel structure between sandbox and production docs
- Keep Korean terminology consistent across files
- Update both Home.md and _Sidebar.md when adding new pages
- Ensure API links reference correct paths in main repo: `https://github.com/nicepayments/nicepay-manual/blob/main/api/`

### Content Style
- Use collapsible `<details>` sections for F&Q and long explanations
- Include code examples with inline numbered comments
- Provide both concept explanation and practical implementation steps
- Link to official API specifications rather than duplicating them

### Cross-References
- Internal wiki links: `https://github.com/nicepayments/nicepay-manual/wiki/{page-name}`
- API specs: `https://github.com/nicepayments/nicepay-manual/blob/main/api/{file-name}.md`
- Anchor links use URL-encoded Korean where needed

### Reference Files
- **AGENTS.md**: 5-step doc maintenance workflow (feature define → structure design → content write → Home/Sidebar update → validate & commit); follow this when creating or updating guides
- **IMPROVEMENTS.md**: Backlog of pending documentation improvements — check before starting new doc work to avoid overlap
- **Markdown linting**: `.markdownlint-cli2.jsonc` defines lint rules for this repo

## Navigation Structure

The wiki uses:
- **Home.md**: Main landing page with categorized links
- **_Sidebar.md**: Collapsible navigation menu (HTML format with `<details>` tags)
- **_Footer.md**: Footer content
- **diagrams/**: PlantUML/Mermaid diagrams for flow visualization
- **claudedocs/**: Claude-generated analysis and specifications (not for end users)

All major sections follow this hierarchy:
1. Concept/Overview
2. Sandbox Integration
3. Production Integration
4. API Specifications
5. F&Q / Troubleshooting

### Documentation Workflow Pattern
Many integration guides follow a 4-step learning flow:
1. **Concept** (개념): Understanding the feature (e.g., webhook-concept.md)
2. **Setup** (등록/관리): Configuration and registration (e.g., webhook-management.md)
3. **Testing** (테스트): Verification with actual scenarios (e.g., webhook-test.md)
4. **Advanced** (이중화/고급): Production-grade patterns (e.g., webhook-1transaction.md)

Each guide clearly indicates the next step and recommended learning path.

## Webhook Integration Path

Recommended reading order by integration type:
- **2-transaction**: webhook-concept → webhook-management → webhook-test (optional but recommended)
- **1-transaction**: above 3 + webhook-1transaction (mandatory for reliability; dual returnUrl + webhook flow)
- **Virtual account**: above 3 (mandatory; expect 2 notifications — issuance `status: "ready"` + deposit `status: "paid"`)
