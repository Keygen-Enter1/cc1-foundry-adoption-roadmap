# Bước 2 · Govern and secure agents — Quản trị và bảo mật AI agent

> Trả lời: chuẩn tối thiểu nào mọi agent phải đạt trước khi được chạy, và môi trường nào cưỡng chế chuẩn đó.
> Lộ trình: [microsoft-foundry-adoption-roadmap.md](microsoft-foundry-adoption-roadmap.md) · Trước: [01-plan-for-agents.md](01-plan-for-agents.md) · Tiếp: [03-build-agents.md](03-build-agents.md)

| | |
|---|---|
| **Trạng thái** | Draft — phần Microsoft đã tóm tắt; phần CC1: B1 đối chiếu hiện trạng, B2 đề xuất chi tiết (2026-12-10) chờ user duyệt |
| **Nguồn** | Trang Govern & secure của Microsoft CAF (link ở cuối), kiểm 2026-10-28 |

## Phần A · Khung Microsoft

Khuyến nghị cốt lõi: **một baseline quản trị + bảo mật tập trung, cưỡng chế được, cho mọi agent**, gắn vào identity, data governance và security hiện có, không dựng mô hình quản trị song song.

### A1 · Responsible AI policies
Chính sách RAI (công bằng, tin cậy & an toàn, riêng tư & bảo mật, bao trùm, minh bạch, trách nhiệm) phải có trước; governance và security xây trên đó, không trùng lặp hay mâu thuẫn.

### A2 · Governance & security — 4 miền

**2.1 Control plane** — mọi agent phải quan sát được, quản trị được, bảo mật được.
1. Gán trách nhiệm quản trị agent cho đúng người đang chịu trách nhiệm cloud governance/security/compliance.
2. **Agent registry**: mọi agent ghi vào một inventory duy nhất (owner, mục đích, platform, phạm vi truy cập). Có Agent 365 thì dùng registry sẵn; chưa có thì Microsoft Entra Agent ID là nguồn sự thật về danh tính và owner.
3. **Mỗi agent một identity riêng** (Entra Agent ID), gắn với chính sách identity của tổ chức.
4. Chính sách áp nhất quán mọi nền tảng (first-party, custom, third-party).
5. Quan sát hoạt động và tool liên tục; dùng dữ liệu quan sát để chỉnh guardrail.
6. **Theo dõi & phân bổ chi phí**: tag theo agent/use case/cost center, cảnh báo ngưỡng, giới hạn ai được tạo/deploy/scale.

Không có Agent 365 thì ghép: Entra (identity) + Purview (data governance) + Defender (security) + Azure Monitor (giám sát). Có accelerator tự động hoá: Data and Agent Governance and Security Accelerator (GitHub Microsoft).

**2.2 Data governance & compliance**
- *Regulatory*: riêng tư dữ liệu (tối thiểu hoá, rà dataset RAG/fine-tune, ẩn danh, quyền xoá) · data residency (vị trí nguồn, runtime, output; log không giữ nội dung nhạy cảm) · retention (log, memory, training data; tự động purge).
- *Corporate*: cô lập dữ liệu mật khỏi agent công khai (landing zone "corp" vs "online") · least-privilege data access, agent kế thừa quyền người dùng, Purview DLP + sensitivity label · chuẩn hoá tích hợp knowledge/tool qua API/connector chính thức · minh bạch (công bố có AI, thông báo khi dùng dữ liệu) · công bằng & trách nhiệm (owner kết quả, người duyệt deploy).
- Công cụ: Purview Compliance Manager, Purview API, Azure Policy cho Foundry (cấu hình hạ tầng, model deployment policy).

**2.3 Security** — 10 yêu cầu baseline
1. Đào tạo security cho đội dev/security (jailbreak, data poisoning, credential theft).
2. Bật AI threat protection (Defender for Cloud).
3. Hạ tầng agent theo baseline như hệ thống khách hàng.
4. Red teaming trước prod và sau thay đổi lớn (AI Red Teaming Agent).
5. Lọc input/output; coi mọi đầu vào là thù địch.
6. Managed identity cho xác thực, không secret.
7. Least privilege cho tool; DLP giới hạn đầu ra.
8. Alert chảy vào SOC (Azure Monitor → Log Analytics → Sentinel).
9. Quản trị tích hợp ngoài: chỉ MCP server tin cậy, A2A với entity được duyệt.
10. Kế hoạch sự cố: tắt agent nhanh, giữ log, truyền thông, DR, diễn tập.

**2.4 Development standards**: chuẩn hoá framework/SDK (Microsoft Agent Framework, Foundry SDK) và giao thức (MCP cho tool/data, A2A cho agent-agent).

### A3 · Prepare environment
1. Thoả thuận chiến lược cưỡng chế với workload team: bắt đầu bằng audit/giám sát, siết dần.
2. Quản trị môi trường: Azure platform → workload landing zone có governance nhất quán (không cần landing zone riêng cho AI); SaaS → cấu hình identity, access, data governance.
3. Mẫu tham chiếu: Foundry chat baseline architecture, AI Landing Zones (GitHub Azure), Well-Architected AI workloads.

## Phần B · Áp dụng tại CC1

_B1 đối chiếu thứ CC1 đã có với khung Microsoft. B2 đề xuất việc CC1 nên làm cho từng yêu cầu của khung. B3 là việc cần user quyết._


### B1 · Đối chiếu với tài liệu nền

Cột "CC1 đã có" ghi nội dung cụ thể; phần lớn mới là quy ước trên giấy (plan), chưa cấu hình trên Azure. Tên tài liệu và mục nguồn ghi trong ngoặc. Tài liệu nền viết tháng 10/2026; chỗ nào lệch với quyết định ở [bước 1, mục B2](01-plan-for-agents.md#b2--technology-plan-cc1) thì bước 1 đúng.

| Miền Microsoft | CC1 đã có | Khoảng trống cần nghiên cứu |
|---|---|---|
| Responsible AI policies | Task FDY-0002 (đang Planning): nghĩa vụ theo Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15 và Luật Trí tuệ nhân tạo số 134/2025/QH15. Đã xác định: phân loại rủi ro từng hệ thống AI trước khi vận hành; mọi giao diện hiện câu "Bạn đang trao đổi với trợ lý AI"; báo sự cố trong 72 giờ (Tổng quát, mục "Dữ liệu, knowledge & tuân thủ") | [ ] Chính sách AI có trách nhiệm thành văn của CC1 |
| 2.1 Control plane (danh tính, tag, sổ đăng ký) | **Danh tính**: quyền chỉ gán cho nhóm Entra và managed identity, không gán cho cá nhân; mỗi use case hai nhóm `sg-cc1-ai-<usecase>-members` (đội làm) và `-users` (người dùng), trưởng dự án quản thành viên; pipeline đăng nhập bằng GitHub OIDC, không dùng secret (Tổng quát, mục "Danh tính, nhóm & secret"). **Tag bắt buộc**: `env`, `workload`, `owner` (là nhóm, không là người), `costcenter`, `confidentiality` (lớp dữ liệu cao nhất), `managedby`, `usecase` (mục "Tag bắt buộc"). **Sổ đăng ký**: mỗi asset có chủ sở hữu, mã task, trạng thái, chỉ đổi qua PR; dự kiến 7 file YAML (models, usecases, agents, connections, knowledge, identities, exceptions), chưa tạo (mục "Registry vận hành"; Sổ tay, phần "Registry & ngoại lệ") | [ ] Entra Agent ID cho từng agent · [ ] Agent 365 có dùng không · [ ] cảnh báo chi phí theo tag |
| 2.2 Data governance (quản trị dữ liệu) | **Phân lớp dữ liệu** c0 công khai · c1 nội bộ · c2 mật kinh doanh · c3 dữ liệu cá nhân (chỉ prd, sau khi có hồ sơ đánh giá tác động và DPO ký) · c4 dữ liệu cá nhân nhạy cảm (không bao giờ gửi tới model); PoC chỉ c0–c1 (Tổng quát, mục "Dữ liệu, knowledge & tuân thủ"). **Phân quyền**: đội làm có role Foundry User ở dev, người dùng có role Agent Consumer (chỉ gọi agent) ở uat và prd (mục "Ma trận phân quyền"; Sổ tay, phần "Phân quyền chi tiết"). **Tool theo lớp dữ liệu**: bảng tool nào được dùng với lớp nào, ví dụ Web Search chỉ c0 (Sổ tay, phần "Dữ liệu & tuân thủ chi tiết"). **Nơi lưu**: dữ liệu lưu tại Singapore, xử lý trong vùng Châu Á - Thái Bình Dương; không viết "dữ liệu ở lại Việt Nam" (cùng phần, câu chữ chờ DPO duyệt). **Thời gian lưu log** (đề xuất): nội dung hội thoại 30 ngày, metadata 90 ngày. **Phía Fabric**: tính năng AI dựng sẵn của Fabric xử lý ngoài vùng nên tắt đến khi có quyết định riêng (Tích hợp Fabric, mục "Ràng buộc & tenant setting phía Fabric") | [ ] nơi lưu Southeast Asia và kiểu deployment Data Zone APAC đã đủ chưa · [ ] chốt thời gian lưu log và memory · [ ] Purview DLP |
| 2.3 Security (bảo mật) | **Mười luật cứng F1–F10**: không ghi secret; không sửa tay ở uat / prd; không đổi tên, xoá, tạo lại asset ở uat / prd; mọi thay đổi qua PR, uat / prd chỉ từ tag do pipeline; chỉ model trong danh mục và tính năng GA; không copy dữ liệu qua stage; asset mới phải có dòng sổ đăng ký; AI coding assistant không tag, không promote (Tổng quát, mục "Luật cứng F1–F10"). **Rủi ro đã ghi nhận**: guardrail chưa huấn luyện cho tiếng Việt; người dùng có thể tự gõ dữ liệu c4 qua Teams; Lead là Owner thường trực (mục "Rủi ro & lưu ý"). **Kiểm soát repo**: PR cần 1 người duyệt và CODEOWNERS, chỉ Lead tạo tag `v*`; chưa cấu hình (Sổ tay, phần "GitHub hardening"). **Runbook sự cố**: 13 runbook, gồm RB-04 nội dung độc hại / sự cố guardrail (Sổ tay, phần "Runbook") | [ ] red teaming · [ ] Defender AI threat protection · [ ] SOC / Sentinel · [ ] kế hoạch sự cố tắt agent |
| 2.4 Dev standards (chuẩn phát triển) | **Thư mục**: nền tảng ở `projects/foundry/`, mỗi agent một thư mục `projects/cc1-ai/agents/agt-NNNN/` (Tổng quát, mục "Cấu trúc thư mục"). **Git**: nhánh `<user>/<type>/foundry-<slug>`, một dòng `main`, tag release `vYYYY.MM.N` (mục "Branching, tag & promote"). **Phát hành**: merge → dev tự động → tag → uat, qua cổng chấm tự động (trả lời đúng ≥85 % bộ golden, bộ safety đạt ngưỡng) → prd do Lead chạy từ tag; lùi bản bằng cách ghim lại version trước, trong 15 phút (mục "Luồng CI/CD"). Workflow GitHub Actions chưa tạo | [ ] chuẩn framework (Agent Framework / Foundry SDK) · [ ] chuẩn MCP / A2A |
| Prepare environment (chuẩn bị môi trường) | **Ba stage dev / uat / prd**, mỗi stage một Foundry resource; prd dự kiến có khoá chống xoá (Tổng quát, mục "Topology"; tên và subscription theo bước 1, mục B2). **Tạo bằng code**: Bicep cho resource, project, model deployment; `azd deploy` cho agent; Python cho ghim version, knowledge, evaluation (mục "Provisioning tự động") | [ ] landing zone / Azure Policy · [ ] kiểm tra (audit) trước, siết sau |

### B2 · Đề xuất cho CC1 theo từng yêu cầu của khung

_Đề xuất ngày 2026-12-10, chờ user xem và duyệt; chưa điều nào được thực hiện trừ khi ghi "đã có". Cột "Khi nào": **PoC** = phải có ngay khi chạy thử ở dev / uat · **Trước prd** = điều kiện để agent đầu tiên lên prd · **Sau** = làm khi có nhu cầu thật. Nguyên tắc chọn: ít thủ tục, dùng lại thứ CC1 đang có, không dựng thêm công cụ khi chưa cần. Tên dịch vụ Microsoft lấy từ Phần A; tính năng và trạng thái GA / preview phải kiểm lại trên Microsoft Learn trước khi làm._

**A1 · Chính sách AI có trách nhiệm**

| Yêu cầu khung | Đề xuất CC1 | Khi nào |
|---|---|---|
| Có chính sách thành văn trước khi làm quản trị và bảo mật | Một trang "Nguyên tắc dùng AI agent tại CC1", sáu điều: (1) agent chỉ đọc, gợi ý, soạn nháp; mọi thao tác ghi vào hệ thống nghiệp vụ phải có người bấm duyệt; (2) mọi giao diện hiện câu "Bạn đang trao đổi với trợ lý AI"; (3) câu trả lời có số liệu phải nêu nguồn; (4) không đưa dữ liệu cá nhân nhạy cảm (lớp c4) vào agent; (5) mỗi agent có một chủ nghiệp vụ chịu trách nhiệm về kết quả; (6) người dùng có kênh báo câu trả lời sai. AI Center of Excellence soạn, Pháp chế và người phụ trách bảo vệ dữ liệu cá nhân (DPO) góp ý, lãnh đạo ký | Trước prd |

**A2 · Miền 2.1 · Control plane (quan sát, quản trị, bảo mật được mọi agent)**

| Yêu cầu khung | Đề xuất CC1 | Khi nào |
|---|---|---|
| 1. Gán trách nhiệm quản trị agent | Foundry admin (Nghĩa, Chức) chịu trách nhiệm quản trị và bảo mật nền tảng; AI Center of Excellence (Nghĩa, Thủy, Phương Anh) duyệt agent trước khi lên prd; chủ nghiệp vụ chịu trách nhiệm kết quả của agent mình. Không lập hội đồng riêng | PoC |
| 2. Sổ đăng ký agent duy nhất | Một file `registry/agents.yaml` trong `projects/foundry`, chỉ đổi qua PR. Mỗi agent một mục với các trường bắt buộc: mã `agt-NNNN`, tên, mục đích, chủ nghiệp vụ, người build, lớp dữ liệu (c0–c4), nguồn dữ liệu, tool và quyền (đọc / ghi), model, stage đang chạy, mã task. Bắt đầu chỉ với file này thay cho bảy file dự kiến ở Tổng quát; thêm file khác khi có nhu cầu | PoC |
| 3. Mỗi agent một danh tính riêng | Agent chỉ đọc số liệu: dùng danh tính của người hỏi, để quyền xem theo từng người (RLS / OLS) của semantic model tự áp. Agent có ghi: một danh tính riêng cho từng agent, chỉ có quyền trên đúng tool cần dùng, không dùng chung danh tính giữa các agent. Kiểm cách Foundry cấp danh tính cho agent (Entra Agent ID) ở dev với agent có ghi đầu tiên | PoC (đọc) · Trước prd (ghi) |
| 4. Chính sách nhất quán mọi nền tảng | CC1 chỉ build agent trên Foundry (bước 1, mục B2) nên chỉ cần một bộ chính sách. Agent ngoài Foundry (nếu phát sinh) phải qua AI Center of Excellence duyệt và vẫn ghi vào sổ đăng ký | PoC |
| 5. Quan sát hoạt động và tool liên tục | Bật ghi vết (trace) về Application Insights của từng stage cho mọi agent. Foundry admin xem hằng tuần: số lượt dùng, lỗi, lượt bị guardrail chặn, lượt gọi tool ghi. Kết quả dùng để chỉnh guardrail và chỉ dẫn của agent | PoC |
| 6. Theo dõi và phân bổ chi phí | Đã có: theo dõi chi phí theo agent và model (bước 4). Bổ sung: tag `usecase` và `costcenter` trên resource; cảnh báo ngân sách ở 50 %, 80 %, 100 % cho từng stage; chỉ Foundry admin được tạo model deployment và đổi capacity | PoC (cảnh báo) · Trước prd (tag) |

**A2 · Miền 2.2 · Quản trị dữ liệu và tuân thủ**

| Yêu cầu khung | Đề xuất CC1 | Khi nào |
|---|---|---|
| Riêng tư dữ liệu | Mỗi agent khai lớp dữ liệu cao nhất trong bản mô tả agent. PoC chỉ c0–c1. Agent c2 (mật kinh doanh) chạy ở project tách riêng. Agent c3 (dữ liệu cá nhân) chỉ làm sau khi có hồ sơ đánh giá tác động và DPO ký (FDY-0002). Lớp c4 không bao giờ đưa vào agent. Tài liệu đưa vào knowledge phải được chủ nghiệp vụ rà trước, bỏ thông tin cá nhân | PoC |
| Nơi lưu dữ liệu | Resource đặt ở Southeast Asia (Singapore). Chốt kiểu deployment của model (toàn cầu hay vùng Châu Á - Thái Bình Dương) theo ý kiến DPO, vì kiểu toàn cầu xử lý ngoài vùng. Văn bản gửi người dùng không viết "dữ liệu ở lại Việt Nam" | Trước prd |
| Thời gian lưu | Nội dung hội thoại trong log 30 ngày, metadata (ai hỏi, lúc nào, tốn bao nhiêu) 90 ngày, tự xoá khi hết hạn. Chưa bật memory của agent | Trước prd |
| Cô lập dữ liệu mật | Không có agent công khai ra ngoài CC1. Tách project riêng cho agent dùng dữ liệu từ c2 trở lên hoặc có ghi vào Odoo (bước 1, mục B2) | Khi có agent c2 đầu tiên |
| Quyền tối thiểu, agent kế thừa quyền người dùng | Số liệu chỉ lấy qua semantic model đã phân quyền; không cho agent đọc thẳng bảng Data Warehouse. Knowledge: mỗi nhóm người dùng cùng quyền đọc dùng một knowledge base. Nhãn nhạy cảm và chống thất thoát dữ liệu (Purview): chưa làm, xét khi có agent c3 | PoC · Sau (Purview) |
| Tích hợp qua API, connector chính thức | Odoo: chỉ qua MCP server đã có, dùng API chính thức, bật quyền đọc trước. Fabric: chỉ qua Fabric data agent trên semantic model. Không cho agent tự ghép chuỗi kết nối hay gọi thẳng cơ sở dữ liệu | PoC |
| Minh bạch | Câu "Bạn đang trao đổi với trợ lý AI" trong lời chào của mọi agent; thông báo hội thoại được ghi log và thời gian lưu | PoC |
| Công bằng và trách nhiệm | Mỗi agent ghi rõ chủ nghiệp vụ và người duyệt lên prd trong sổ đăng ký | PoC |

**A2 · Miền 2.3 · Bảo mật (10 yêu cầu)**

| Yêu cầu khung | Đề xuất CC1 | Khi nào |
|---|---|---|
| 1. Đào tạo bảo mật | Một buổi 2 giờ cho Foundry admin và Foundry builder: tấn công qua prompt (jailbreak), cài nội dung độc vào tài liệu, lộ khoá; kèm bài thử trên agent của chính CC1 | Trước prd |
| 2. Bật bảo vệ khỏi mối đe doạ AI (Defender for Cloud) | Bật trên subscription prd, sau khi kiểm chi phí và vùng hỗ trợ. dev / uat chưa bật | Trước prd |
| 3. Hạ tầng theo chuẩn như hệ thống cho khách hàng | Tạo hạ tầng bằng Bicep; khoá chống xoá ở prd; tắt khoá API ở uat / prd (chỉ đăng nhập bằng Entra ID); không sửa tay ở uat / prd (luật F2) | Trước prd |
| 4. Red teaming (thử tấn công) | Bộ câu hỏi tấn công tiếng Việt chạy trước khi agent lên prd và sau mỗi lần đổi model hoặc đổi tool; ngưỡng: từ chối 100 % nhóm nghiêm trọng, ≥95 % tổng. Chi tiết: [đánh giá liên tục và red teaming](03-build-agents/03-continuous-eval-redteam-cc1.md) | Trước prd |
| 5. Lọc đầu vào và đầu ra | Guardrail gán cho mọi agent, chặn ở bốn điểm (đầu vào, lời gọi tool, kết quả tool, đầu ra) và blocklist tiếng Việt. Chi tiết: [guardrail 4 điểm](03-build-agents/03-guardrail-trace-cc1.md), [blocklist](03-build-agents/03-blocklist-cc1.md) | PoC |
| 6. Xác thực bằng managed identity, không secret | Pipeline đăng nhập bằng GitHub OIDC; kết nối giữa các dịch vụ dùng managed identity. Trường hợp buộc phải có secret thì cất trong Key Vault của stage, có hạn và có dòng ngoại lệ (luật F1) | PoC |
| 7. Quyền tối thiểu cho tool | Mỗi agent chỉ gắn tool có trong bản mô tả agent đã duyệt. Tool ghi phải qua bước người duyệt ([human-in-the-loop](03-build-agents/03-human-in-the-loop-cc1.md)). Không gắn Web Search cho agent dùng dữ liệu từ c1 trở lên | PoC |
| 8. Cảnh báo về trung tâm giám sát an ninh | CC1 chưa có trung tâm giám sát an ninh riêng. Cảnh báo (guardrail chặn tăng bất thường, chi phí vọt, thay đổi tay ở prd) gửi vào kênh Teams của Foundry admin và e-mail phòng Công nghệ thông tin. Sentinel: chưa dùng | Trước prd |
| 9. Quản trị tích hợp ngoài | Danh sách MCP server được phép do Foundry admin giữ; hiện chỉ có MCP Odoo nội bộ. Không dùng MCP server công cộng. Kết nối agent với agent (A2A) chỉ giữa các agent trong sổ đăng ký | PoC |
| 10. Kế hoạch sự cố | Runbook "tắt agent" một trang: ai được tắt (Foundry admin), tắt bằng cách nào (gỡ agent khỏi kênh Teams, rồi ghim về version trước hoặc vô hiệu agent), giữ log, báo chủ nghiệp vụ trong 1 giờ; sự cố dữ liệu cá nhân báo DPO ngay, hạn 72 giờ theo luật. Diễn tập một lần ở uat trước khi lên prd | Trước prd |

**A2 · Miền 2.4 · Chuẩn phát triển**

| Yêu cầu khung | Đề xuất CC1 | Khi nào |
|---|---|---|
| Chuẩn framework và SDK | Agent đơn giản, chỉ đọc: agent khai báo (declarative). Agent có logic riêng hoặc có ghi: Microsoft Agent Framework chạy dạng hosted agent trên Foundry (đã chốt ở [bước 3, mục B0](03-build-agents.md)). Không dùng framework khác khi chưa được AI Center of Excellence duyệt | PoC |
| Chuẩn giao thức | Tool và dữ liệu ngoài Foundry nối qua MCP. A2A chưa dùng; xét khi có agent điều phối nhiều agent | PoC · Sau (A2A) |

**A3 · Chuẩn bị môi trường**

| Yêu cầu khung | Đề xuất CC1 | Khi nào |
|---|---|---|
| 1. Cưỡng chế từ nhẹ đến chặt | Ba nấc. dev: tự do thử, chỉ kiểm tra và báo cáo. uat: pipeline kiểm tự động (tên đúng quy ước, có mục sổ đăng ký, đạt cổng chấm), sai thì không phát hành. prd: thêm Azure Policy ở chế độ chặn (model ngoài danh mục, bật khoá API) sau khi đã chạy chế độ chỉ báo cáo ít nhất một tháng | PoC (dev, uat) · Trước prd |
| 2. Quản trị môi trường | Không dựng landing zone riêng cho AI. Giữ hai subscription, ba Foundry resource như bước 1, mục B2; quyền gán ở phạm vi resource group cho nhóm Entra | Đã có |
| 3. Mẫu tham chiếu | Dùng kiến trúc mẫu "Foundry chat baseline" của Microsoft để đối chiếu một lần trước khi lên prd, ghi điểm lệch và lý do. Không áp nguyên mẫu vì CC1 không dùng mạng riêng | Trước prd |

### B3 · Việc cần user quyết

- [ ] Duyệt, sửa hoặc bỏ từng dòng đề xuất ở B2.
- [ ] Sổ đăng ký bắt đầu bằng một file `agents.yaml` thay cho bảy file ở Tổng quát: đồng ý thì sửa Tổng quát trong cùng PR.
- [ ] Ai soạn và ai ký trang "Nguyên tắc dùng AI agent tại CC1".
- [ ] Bật Defender for Cloud ở prd: cần báo giá trước.

## Nguồn

- https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ai-agents/governance-security-across-organization
- Responsible AI policies (CAF AI scenario): https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/scenarios/ai/responsible-ai-policies
- Accelerator: https://github.com/microsoft/Data-and-Agent-Governance-and-Security-Accelerator
