# Bước 1 · Plan for agents — Lập kế hoạch cho AI agent

> Trả lời: nên làm agent cho việc gì, bằng công nghệ nào, ai làm, dữ liệu lấy từ đâu.
> Lộ trình: [microsoft-foundry-adoption-roadmap.md](microsoft-foundry-adoption-roadmap.md) · Bước tiếp: [02-govern-and-secure-agents.md](02-govern-and-secure-agents.md)

| | |
|---|---|
| **Trạng thái** | Draft v0.7 — B2 đã chốt; B1, B3, B4 là đề xuất chờ chủ nghiệp vụ duyệt. Lịch sử thay đổi: FDY-0004 |
| **Nguồn** | 4 trang Plan của Microsoft CAF (link ở cuối), kiểm 2026-10-28 |
| **Phạm vi công nghệ** | Chỉ Microsoft Foundry (B2) |

## Phần A · Khung Microsoft (rút gọn theo Foundry)

### A1 · Business plan

**Khi nào không dùng agent**
- Tác vụ có cấu trúc, lặp lại, quy tắc rõ → code thường, pipeline, hoặc mô hình ML không sinh.
- Chỉ hỏi đáp / tóm tắt trên tập tài liệu cố định, không cần tool hay suy luận nhiều bước → RAG thường là đủ.

**Khi nào dùng agent**: cần quyết định nhiều bước · dùng nhiều tool/hệ thống theo thứ tự linh hoạt · đầu vào mơ hồ cần diễn giải.

**Chấm điểm ưu tiên** (mỗi trục 1–5)
- **Tác động nghiệp vụ**: khớp chiến lược công ty đến đâu, giá trị mang lại (tiết kiệm thời gian, chi phí, giảm sai sót), mất bao lâu để người dùng đổi cách làm việc.
- **Khả thi kỹ thuật**: rủi ro có gọi tên được không, biện pháp phòng ngừa đã đủ chưa, có khớp hạ tầng và dữ liệu đang có không.
- **Mong muốn của người dùng**: nhóm người dùng có xác định rõ không, lợi ích với họ có rõ không, họ có sẵn sàng dùng hay còn e ngại.
- Thực hành: không gọi tên được rủi ro thì chưa làm; thí điểm ở bước khó nhất trước.

**Chỉ số thành công**: KPI nền + baseline → KPI làm cổng go/no-go từng giai đoạn → đo tiếp sau go-live, định kỳ rà để sửa / nghỉ hưu / chuyển nguồn lực.

### A2 · Technology plan — Foundry

Microsoft Foundry (PaaS): nơi build và chạy agent, không quản lý VM/Kubernetes.
- **Hai kiểu agent**: declarative (prompt-based, cập nhật/version dễ) và hosted (code-first, framework tuỳ chọn, runtime được quản lý).
- **Workflows**: điều phối nhiều agent, logic tuần tự / rẽ nhánh / trạng thái.
- **Model**: Foundry Models (OpenAI, Anthropic, Meta, Mistral, ...), Model Router.
- **Memory**: managed hoặc bring-your-own (yêu cầu chủ quyền dữ liệu).
- **Knowledge** (tri thức để agent trả lời có căn cứ): Foundry IQ gồm *knowledge base* (định nghĩa hỏi những nguồn nào, tham số truy xuất) và *knowledge source* (kết nối tới nội dung: Blob Storage, SharePoint, OneLake, web công khai). Quyền đọc của người hỏi được áp lúc truy vấn (đồng bộ ACL ở nguồn có hỗ trợ, theo nhãn Purview). Một phần tính năng đã GA, một phần còn preview ([What is Foundry IQ](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq), kiểm 2026-12-10).
- **Guardrails** (lớp kiểm soát nội dung vào và ra): một guardrail là một bộ kiểm soát có tên; mỗi kiểm soát gồm loại rủi ro (thù ghét, tình dục, tự hại, bạo lực, tấn công qua prompt trực tiếp và gián tiếp, nội dung có bản quyền; dữ liệu cá nhân và bám sát nhiệm vụ còn preview), điểm chặn (đầu vào người dùng, đầu ra; lời gọi tool và kết quả tool còn preview, chỉ cho agent) và hành động (ghi chú, hoặc ghi chú và chặn). Gán cho model deployment hoặc agent; agent có guardrail riêng thì thay hẳn guardrail của model, không có thì kế thừa. Guardrail cho agent còn preview ([Guardrails and controls overview](https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview), kiểm 2026-12-10).
- **Tools**: tool catalog, MCP, OpenAPI, Logic Apps, Functions; A2A; publish lên M365 / Agent 365.
- **Setup**: *basic* (prototype nhanh, không cô lập mạng) · *standard* (kiểm soát dữ liệu/mạng; public networking cho workload không mật, private networking cho workload mật).
- **Kiểm chứng**: thí nghiệm ngắn, ghi tài liệu, stakeholder duyệt, rồi quyết single hay multi-agent (xem [03-build-agents.md](03-build-agents.md)).

### A3 · Tổ chức team

Ba vai, mỗi vai kèm nhiệm vụ, kỹ năng và cách đào tạo:

| Vai | Nhiệm vụ | Kỹ năng cần có | Đào tạo |
|---|---|---|---|
| **Foundry admin** | Dựng và giữ nền tảng dùng chung: resource, mạng, phân quyền, guardrail, kiểm tra việc tuân thủ chính sách, giám sát và chi phí | Quản trị Azure, bảo mật cho AI, hạ tầng dưới dạng code, giám sát | Microsoft Learn và chứng chỉ quản trị, bảo mật; học từ đối tác triển khai |
| **Foundry builder** | Sở hữu vòng đời từng agent: yêu cầu nghiệp vụ, dữ liệu của miền nghiệp vụ, build, kiểm thử, tích hợp vào quy trình làm việc | Viết chỉ dẫn cho agent (prompt), tối ưu và đánh giá agent, chuẩn bị dữ liệu cho AI (RAG, vector index) | Microsoft Learn và chứng chỉ AI; workshop, hackathon nội bộ; người đi trước kèm người mới |
| **AI Center of Excellence** (nhóm chuyên trách chuẩn AI) | Đặt chuẩn chung, tư vấn và duyệt kiến trúc, đào tạo nội bộ, đưa nguyên tắc AI có trách nhiệm vào chính sách; nói sớm với người dùng agent làm được và không làm được gì | Đạo đức và quản trị AI, kiến trúc agent, truyền thông thay đổi | Tài liệu AI có trách nhiệm của Microsoft; cộng đồng chia sẻ nội bộ |

### A4 · Data architecture

- Nền tảng hợp nhất: Fabric OneLake là hồ trung tâm; data domain tạo data product; agent tiêu thụ qua Fabric IQ / Foundry IQ.
- Truy xuất cho custom agent: mặc định dùng tính năng có sẵn (Foundry IQ, Fabric IQ, Fabric data agent tool, MCP server, SharePoint tool, Azure AI Search, OneLake indexer); chỉ custom khi có yêu cầu vượt giới hạn và được ghi nhận.
- MCP server khi agent cần hành động hoặc dữ liệu thời gian thực; định read-only / read-write từ đầu; mọi tool call xác thực; RBAC hai phía.
- Ghi lại quyết định truy xuất theo data domain: search / API / MCP; nguồn chứng nhận; permission.

## Phần B · Áp dụng tại CC1

_Chỉ ghi trạng thái hiện tại. Lý do, phương án đã loại và lịch sử quyết định nằm ở FDY-0004._

### B1 · Quy tắc chọn và ưu tiên use case

Áp cho mọi use case, có trong catalog hay đề xuất mới. Mục này chỉ ghi quy tắc; kết quả áp lên từng use case ghi trong phiếu đề xuất (intake) và bản mô tả agent (charter) của task FDY, theo quy trình ở Tổng quát §25.

**1 · Phân loại trước khi chấm điểm.** Mỗi use case xếp vào đúng một loại; chỉ hai loại đầu cần agent riêng trên Foundry.

| Loại | Dấu hiệu | Làm bằng |
|---|---|---|
| Agent | Nhiều bước, nhiều tool hoặc hệ thống, đầu vào mơ hồ, hoặc có ghi cần người duyệt | Agent trên Foundry |
| Data agent | Hỏi số liệu trên dữ liệu đã mô hình, không cần logic riêng | Fabric data agent trên semantic model, gắn làm tool trong Foundry |
| RAG | Hỏi đáp, tóm tắt trên tập tài liệu cố định, không cần tool | Knowledge base hoặc vector store |
| Code/ML | Quy tắc rõ, lịch, đối chiếu, dự báo | dbt, pipeline, Power BI, rule trong Odoo, mô hình ML |

Use case trùng mục tiêu hoặc trùng nguồn dữ liệu với use case khác thì gộp trước khi chấm. Loại Code/ML trả về đội Data / ERP, không chiếm nguồn lực Foundry.

**2 · Chấm điểm.** Điểm = 0,40 × tác động + 0,35 × khả thi + 0,25 × dữ liệu sẵn, mỗi trục 1–5.

| Trục | Cách chấm |
|---|---|
| Tác động | Theo mức ưu tiên nghiệp vụ: P1 = 5 · P2 = 3 · P3 = 1 |
| Khả thi | Chỉ đọc = 5 · có ghi cần duyệt = 2; data agent trên semantic model đã có +1; agent có ghi mà tool ghi chưa có −1 |
| Dữ liệu sẵn | Đã có trên semantic model / Data Warehouse = 4–5 · có nguồn nhưng chưa mô hình = 3 · chưa lên Fabric = 2; use case thí điểm +1 |

Nhóm: **A** ≥ 4,0 làm trước · **B** 3,2–3,99 làm sau khi nhóm A chạy ổn · **C** < 3,2 đợt sau · **D** = Code/ML hoặc RAG thường, không làm agent riêng trên Foundry.

**3 · Thứ tự đưa vào đợt.**
- Chỉ đọc trước, có ghi sau. Agent ghi vào hệ thống nghiệp vụ chỉ vào đợt khi tool ghi qua cổng người duyệt (human-in-the-loop) đã sẵn sàng.
- Dữ liệu đã có trên semantic model đi trước; dữ liệu chưa lên Fabric chờ đến khi có data product (B4).
- Không gọi tên được rủi ro thì chưa làm. Mỗi đợt có thí điểm, thí điểm ở bước khó nhất.
- Mong muốn của người dùng (trục thứ ba của Microsoft) dùng làm điều kiện: chưa có chủ nghiệp vụ nhận đồng sở hữu và nhóm người dùng xác định thì chưa vào đợt.

**4 · Điều kiện để bắt đầu build** (kiểm ở cổng G1, Tổng quát §25): loại và nhóm đã duyệt · chủ nghiệp vụ ký bản mô tả agent · KPI có baseline và ngưỡng go/no-go · nguồn dữ liệu và quyền đã có dòng trong bảng B4.

**5 · Sau go-live.** Đo KPI định kỳ; mỗi quý rà để sửa, nghỉ hưu hoặc chuyển nguồn lực (dừng khi người dùng hoạt động dưới 20 % trong 2 tháng, Tổng quát §25).

### B2 · Technology plan CC1

Quyết định đã chốt (lý do và lịch sử: FDY-0004; hiện thực IaC: FDY-0003):

| Hạng mục | Quyết định |
|---|---|
| Nền tảng | **Microsoft Foundry** là nơi build và chạy mọi agent. Fabric là nguồn dữ liệu; M365/Teams/Power BI là kênh tiêu thụ. Không dùng Copilot Studio, M365 Copilot agent, GPU/container tự host |
| Topology | Cách bố trí tài nguyên theo từng tầng: subscription → resource group → Foundry resource → project → asset. **Giữ tên tạo tay** (chốt 2026-10-29): RG `foundry_dev` (dev + uat chung) và `foundry` (prd), resource `cc1-ai-<env>-resource`; Bicep FDY-0003 nhận quản lý resource có sẵn và tạo thêm log/appi/kv/diag. Sơ đồ: mục "Mô hình dev → uat → prd" bên dưới |
| Project | **Một project cho mọi agent trong mỗi resource**: `cc1-ai-dev` · `cc1-ai-uat` · `cc1-ai-prd` (đã có). Tách project riêng `cc1-ai-<nhóm>-<env>` khi agent cần dữ liệu từ lớp c2 trở lên hoặc có ghi vào Odoo. Lớp c2 là dữ liệu mật kinh doanh (giá trị hợp đồng, tài chính dự án, dòng tiền) trong thang phân lớp dữ liệu c0–c4 của Tổng quát §08: c0 công khai, c1 nội bộ không có dữ liệu cá nhân, c2 mật kinh doanh, c3 dữ liệu cá nhân, c4 dữ liệu cá nhân nhạy cảm. Lý do tách: project là ranh giới phân quyền (RBAC) duy nhất trong resource. Asset bên trong: bảng "Asset trong Foundry" bên dưới |
| Subscription | dev + uat: sub tài trợ Microsoft (Sponsored, 5.000 USD; tên thật trong `infra/README.md`). prd: sub trả phí (CSP; tên thật trong `infra/README.md`) ngay từ đầu. Foundry resource không move được giữa subscription, nên subscription là tham số trong `infra/config/<env>.json`; hết credit thì tạo lại dev/uat ở sub mới bằng Bicep |
| Mạng | Không private networking. Public networking ở cả ba stage; `disableLocalAuth` (chỉ Entra ID) ở uat/prd. Hiện cả ba resource còn bật API key |
| Model | `gpt-5`, `gpt-5.4-mini`, `text-embedding-3-large`; thêm sau. Chưa stage nào có deployment. Kiểu deployment (GlobalStandard hay Data Zone APAC) và capacity từng stage chưa chốt |
| Code | Mọi thành phần (agent, workflow, tool, IaC, config) nằm trong `ai-workspace/projects/foundry`; portal chỉ để xem |

**Asset trong Foundry và quy tắc đặt tên** (quy ước §14 Tổng quát, điều chỉnh tên project theo quyết định trên; **chưa asset nào được tạo**)

Asset ở **cấp resource** dùng chung cho mọi project trong resource đó; asset ở **cấp project** là nơi agent sống. Tên asset không mang env/region, giống hệt ở ba stage; chữ thường, số, `-`, bắt đầu bằng chữ, ≤64 ký tự.

| Cấp | Asset | Mã | Ví dụ (§14) | Ghi chú |
|---|---|---|---|---|
| Resource | Model deployment | tên model; `<model>-next` (ứng viên, chỉ dev); `<model>-strict` (c3) | `gpt-5.4-mini`, `gpt-5.4-mini-next` | Quota, capacity ở đây; chỉ Lead tạo |
| Resource | Connection | `conn-<kind>[-<target>]`, kind ∈ `kv` `appi` `srch` `kb` `mcp` | `conn-kv`, `conn-appi`, `conn-kb-catalog` | Target đổi theo stage, tên không đổi |
| Resource | Guardrail / blocklist | `rai-<profile>` / `bl-<topic>[-vi]` | `rai-standard`, `bl-profanity-vi` | Áp cho deployment hoặc agent |
| Resource | Project | `cc1-ai-<env>`; tách `cc1-ai-<nhóm>-<env>` | `cc1-ai-dev` | Ngoại lệ duy nhất mang env; nằm trong URL endpoint, bất biến |
| Project | Agent | `agt-NNNN`, NNNN = ID catalog 4 chữ số (chốt 2026-10-29) | `agt-0100` | Tên agent trên Foundry **không đổi được sau khi tạo**, tối đa 63 ký tự (Learn [Agent development lifecycle](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/development-lifecycle), [Configure agent](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/configure-agent), kiểm 2026-10-29); mô tả ngắn đặt ở trường description (đổi được), tên cho người dùng đặt ở tên hiển thị Teams |
| Project | Knowledge base (Foundry IQ) | `kb-<usecase>[-<scope>]` | `kb-catalog`, `kb-sop-antoan` | Một kb cho mỗi nhóm người dùng cùng quyền đọc |
| Project | Knowledge source | `ks-<kind>-<content>`, kind ∈ `blob` `web` `idx` `onelake` `sp` | `ks-blob-catalog`, `ks-sp-quytrinh` | Index/indexer tự sinh giữ tên tự sinh |
| Project | Vector store (File Search) | `vs-<usecase>[-<content>]` | `vs-catalog` | Dựng lại ở mỗi stage từ corpus trong Git |
| Project | Toolbox / routine | `tbx-<usecase>` / `rtn-<usecase>-<purpose>` | `tbx-catalog`, `rtn-catalog-smoke` | |
| Project | Dataset / evaluation | `ds-<usecase hoặc shared>-<suite>` / `eval-<usecase>-<suite>` | `ds-catalog-golden`, `eval-catalog-golden` | Version dataset = git tag |
| Kênh | Tên hiển thị Teams | `CC1 · <tên nghiệp vụ>` (+ "(UAT)") | "CC1 · Tra cứu dữ liệu" | Bot Service nằm ngoài Foundry, tên theo §13 |

Asset thuộc một agent dùng cùng số: `agt-0100` → `vs-0100`, `kb-0100`, `ds-0100-golden`. Agent ngoài catalog lấy số tiếp theo từ 0131.

**Mô hình dev → uat → prd**

Sơ đồ pipeline dev → uat → prd. Ký hiệu: không dấu = có trên Azure · `[B]` = trong Bicep, chưa apply · `[Q]` = quy ước §14, chưa có code tạo:

```
Tenant Entra ID CC1 · Sub tài trợ (dev, uat) · Sub CSP (prd)

                ┌─ DEV (sandbox) ──────┐ ┌─ UAT (pre-prod) ─────┐ ┌─ PRD (deploy-only) ──┐
                │ sub tài trợ          │ │ sub tài trợ          │ │ sub CSP              │
                │ RG foundry_dev       │ │ RG foundry_dev       │ │ RG foundry           │
FOUNDRY         │ ┌──────────────────┐ │ │ ┌──────────────────┐ │ │ ┌──────────────────┐ │
(resource)      │ │ cc1-ai-dev-      │ │ │ │ cc1-ai-uat-      │ │ │ │ cc1-ai-prd-      │ │
                │ │ resource         │ │ │ │ resource         │ │ │ │ resource         │ │
                │ └──────────────────┘ │ │ └──────────────────┘ │ │ └──────────────────┘ │
                │  deployment [B]      │ │  deployment [B]      │ │  deployment [B]      │
                │  · gpt-5             │ │  ← same              │ │  ← same              │
                │  · gpt-5.4-mini      │ │    capacity uat      │ │    capacity prd      │
                │  · text-embedding-3- │ │                      │ │                      │
                │    large             │ │                      │ │                      │
                │  conn-kv · conn-appi │ │  ← same [Q]          │ │  ← same [Q]          │
                │  [Q]                 │ │                      │ │                      │
                └──────────────────────┘ └──────────────────────┘ └──────────────────────┘

                ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
PROJECT         │ ┌──────────────────┐ │ │ ┌──────────────────┐ │ │ ┌──────────────────┐ │
(agent + asset) │ │   cc1-ai-dev     │ │ │ │   cc1-ai-uat     │ │ │ │   cc1-ai-prd     │ │
                │ └──────────────────┘ │ │ └──────────────────┘ │ │ └──────────────────┘ │
                │  asset [Q]           │ │  asset [Q]           │ │  asset [Q]           │
                │  · agt-NNNN          │ │  ← same items        │ │  ← same items        │
                │    (NNNN = ID)       │ │    (cùng tên)        │ │    (cùng tên)        │
                │  · kb-* · ks-* · vs-*│ │                      │ │                      │
                │  · ds-*-golden       │ │                      │ │  → Teams             │
                │  · eval-* · rai-*    │ │                      │ │                      │
                └──────────────────────┘ └──────────────────────┘ └──────────────────────┘

                  deploy ───── golden test → tag ───── approve ──────────────→ promote
                  (PR merge)                           (chủ nghiệp vụ)        (chỉ pipeline)

Khác biệt:  API key    bật (hiện có) │  bật, sẽ tắt [B]      │  bật, sẽ tắt [B]
            lock       không         │  không                │  lock-nodelete [B]
            sửa tay    được          │  không                │  không
            kênh       playground    │  Teams "(UAT)" [Q]    │  Teams [Q]
```

Hiện trạng theo tầng (tên thật) và đích (`[B]` Bicep `infra/config/<env>.json`, `[Q]` quy ước §14):

| Tầng | dev hiện có | uat hiện có | prd hiện có | Đích (chưa tạo) |
|---|---|---|---|---|
| Subscription | sub tài trợ (Sponsored) | cùng dev | sub trả phí (CSP) | giữ nguyên |
| Resource group | `foundry_dev` | `foundry_dev` | `foundry` | giữ nguyên |
| Foundry resource | `cc1-ai-dev-resource` | `cc1-ai-uat-resource` | `cc1-ai-prd-resource` | giữ nguyên, thêm tag [B] |
| Log / App Insights | không có | `cc1-ai-uat-resource-logs`, `-appinsights` (portal tự sinh) | `cc1-ai-prd-resource-logs`, `-appinsights` (portal tự sinh) | dev: tạo `cc1-ai-dev-resource-logs`, `-appinsights`; uat/prd: Bicep nhận quản lý cái có [B] |
| Key Vault | không có | không có | không có | `kv-cc1-ai-<env>-sea` [B] |
| API key | bật | bật | bật | tắt ở uat/prd [B] |
| Lock | không | không | không | `lock-nodelete` ở prd [B] |
| Deployment | không có | không có | không có | gpt-5 · gpt-5.4-mini · text-embedding-3-large [B], đang `deployModels=false` |
| Connection | không có | không có | không có | `conn-kv` · `conn-appi` [Q] |
| Project | `cc1-ai-dev` | `cc1-ai-uat` | `cc1-ai-prd` | giữ nguyên |
| Asset trong project | không có | không có | không có | `agt-* kb-* vs-* ds-* eval-*` [Q] |

**Promote** (GitHub Actions, một pipeline; chưa có workflow): PR merge → deploy DEV → golden test → tag → deploy UAT → approve → deploy PRD. Bicep lo resource · project · deployment; `azd deploy <agent> -e <stage>` trong [projects/cc1-ai](../../../cc1-ai/README.md) đẩy agent (mỗi agent một dự án `azd` riêng, mỗi stage một môi trường `azd` của agent; chốt 2026-12-03); Python lo kb · eval · ghim version · publish.

**Luồng dữ liệu và kênh** (plan, chưa nối gì):

```
Fabric bi_<env> (semantic model, RLS/OLS)  ── Fabric data agent tool ──→  Foundry resource <env>  (data agent, chỉ đọc)
Fabric ai_<env> (lh_ai_docs, lh_ai_output) ── OneLake indexer / Blob ──→  kb-* · vs-*             (RAG, c0–c1)
Odoo (API chính thức)                      ── MCP server đã có ────────→  agt-* có ghi            (đọc trước, ghi qua cổng duyệt)
Project cc1-ai-prd                         ── Bot Service ─────────────→  Teams "CC1 · <tên nghiệp vụ>"
Foundry resource <env> (trace, metric)     ── diag ────────────────────→  Log Analytics / App Insights của stage
```

Stage của Foundry khớp stage của Fabric: `cc1-ai-dev` đọc `ai_dev`/`bi_dev`, `cc1-ai-prd` đọc `ai_prd`/`bi_prd`; không chéo stage.

**Lưu ý:**
- Deployment, quota, connection, mạng ở **cấp resource**; agent, knowledge, evaluation, trace ở **cấp project**. Ba resource nên quota tách hẳn.
- Sub tài trợ hết credit: tạo lại dev/uat ở sub mới bằng cùng Bicep; prd không bị ảnh hưởng.
- DR prd (cold, Japan East) là quy ước Tổng quát §02, chưa có code tạo.

Lệch với tài liệu nền cần sửa khi cập nhật phiên bản Tổng quát: §02/§13 (subscription không còn là một sub có sẵn; giữ tên tạo tay `foundry_dev`/`foundry`, `cc1-ai-<env>-resource`, log/appi `<foundry>-logs`/`-appinsights` thay cho `rg-/aif-/log-/appi-cc1-ai-<env>-sea`), §14 (tên project `cc1-ai-<env>` thay `proj-<usecase>`, điều kiện tách project; mã agent `agt-NNNN` thay `agt-<usecase>`, asset con cùng số), §07 (kiểu deployment).

Việc còn mở:
- [ ] Chốt kiểu deployment và capacity theo stage, rồi bật `deployModels` trong config (FDY-0003 Q4).
- [ ] Hỏi Pacisoft: sub tài trợ có đổi offer sang Pay-As-You-Go được không (FDY-0003 Q6).
- [ ] Ghi kết quả thí nghiệm đã chạy trên `foundry-cc1` và `ai001`–`ai004` (cái gì chạy được, hạn chế).

### B3 · Sẵn sàng tổ chức CC1

**Ba vai và người đảm nhận** (phân vai 2026-12-10):

| Vai | Người đảm nhận | Nhiệm vụ chính | Đầu ra sở hữu |
|---|---|---|---|
| **Foundry admin** | Nghĩa, Chức | Dựng và giữ 3 Foundry resource, project, IaC, CI/CD, identity/RBAC, mạng, quota, giám sát, chi phí; cưỡng chế luật F1–F10 và guardrail; vận hành runbook | Repo hạ tầng, pipeline, dashboard giám sát, registry agent |
| **Foundry builder** | Nam, Linh, Phương Anh, Thủy, Trân, Toàn | Mỗi agent/nhóm agent: viết yêu cầu nghiệp vụ, instructions, chọn tool/knowledge, golden test, UAT với chủ nghiệp vụ, tích hợp vào kênh dùng, theo dõi chất lượng sau go-live | Thư mục agent trong repo, bộ test, tài liệu use case |
| **AI Center of Excellence** | Nghĩa, Thủy, Phương Anh | Chuẩn chung (template agent, instruction, evaluator), review kiến trúc trước khi lên prd, chính sách RAI, đào tạo nội bộ, đầu mối với chủ nghiệp vụ và Pháp chế/DPO | Bộ chuẩn, lịch đào tạo, quyết định kiến trúc |

Ánh xạ vào RACI hiện có (Tổng quát §20): [ ] cần đối chiếu từng dòng RACI với 3 vai; dự kiến Foundry admin = "Platform Owner/Operator", Foundry builder = "Agent Owner", AI Center of Excellence = "Architect/Reviewer".

**Change management** — gợi ý khung đơn giản, phù hợp quy mô team nhỏ và use case trải nhiều phòng ban:

1. **Thông điệp một trang** từ lãnh đạo: vì sao làm, agent *không* thay người duyệt (nguyên tắc "agent chỉ đọc, gợi ý, soạn nháp; mọi ghi vào Odoo phải có người bấm duyệt" đã có trong catalog), lộ trình theo đợt.
2. **Chủ nghiệp vụ là đồng sở hữu**: mỗi agent có 1 người nghiệp vụ ký tên trong charter (xem bước 3), tham gia UAT, nhận báo cáo KPI.
3. **Kênh Teams "AI agent CC1"**: thông báo release, hỏi đáp, thu feedback; 1 buổi demo 30 phút mỗi đợt.
4. **Đào tạo người dùng cuối theo đợt**: 1 giờ/nhóm nghiệp vụ, nội dung: hỏi thế nào, agent làm được/không làm được gì, cách báo lỗi.
5. **Đo và công bố**: mỗi quý công bố KPI (số lượt dùng, thời gian tiết kiệm, tỷ lệ trả lời đúng) và ghi nhận phòng ban dùng tốt.
6. **Lo ngại thường gặp**: mất việc, sai số liệu, lộ dữ liệu. Trả lời sẵn bằng: nguyên tắc human-in-the-loop, golden test và citation bắt buộc, phân quyền kế thừa từ semantic model (B4).

Microsoft có bộ "Agent Success Kit" trên adoption.microsoft.com, dùng làm mẫu truyền thông và khảo sát; nhưng nó viết cho M365 Copilot, chỉ lấy phần change management.

### B4 · Kiến trúc dữ liệu CC1

**Hiện trạng** (đã chốt): dữ liệu lịch sử ERP đã nằm trọn trên Data Warehouse Fabric; **giai đoạn đầu chỉ cung cấp cho agent qua semantic model** vì đã được xử lý, mô tả và phân quyền. Khớp Microsoft: agent chỉ đọc data product đã quản trị; semantic model là data product gần nhất CC1 đang có. Tham chiếu: Tích hợp Fabric §3–§6, Tổng quát §08.

**Bảng quyết định truy xuất theo data domain** (đề xuất, điền tiếp theo từng đợt):

| Data domain | Nhóm agent dùng | Cách truy xuất | Nguồn chứng nhận | Permission | Trạng thái |
|---|---|---|---|---|---|
| Số liệu ERP đã mô hình (dự án, tồn kho, tài chính, mua sắm, kinh doanh, bê tông) | Data agent và agent chỉ đọc số liệu | **Fabric data agent trên semantic model** làm tool trong Foundry (search bằng ngôn ngữ tự nhiên → DAX/SQL) | Semantic model đã publish, có mô tả measure, DA duyệt | Kế thừa RLS/OLS của semantic model; identity passthrough người hỏi | Đề xuất |
| Giao dịch thời gian thực và ghi vào Odoo | Agent có ghi | **MCP server Odoo đã có** (truy vấn + ghi). Agent dùng read-only trước; bật ghi sau khi có cổng duyệt | API Odoo chính thức | Agent identity riêng + human-in-the-loop | Có MCP, chưa nối vào Foundry |

## Nguồn

- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/business-strategy-plan
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/technology-solutions-plan-strategy
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/organization-people-readiness-plan
- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/data-architecture-plan
- Foundry IQ: https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/what-is-foundry-iq (kiểm 2026-12-10)
- Guardrails: https://learn.microsoft.com/en-us/azure/foundry/guardrails/guardrails-overview (kiểm 2026-12-10)
- Agent Success Kit: https://adoption.microsoft.com/ai-agents/success-kit/
