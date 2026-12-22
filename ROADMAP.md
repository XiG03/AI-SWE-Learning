# Lộ trình .NET Developer → AI Software Engineer

- **Bắt đầu:** thứ Tư 23/12/2026
- **Nhịp học:** 2 giờ/ngày từ 7h00, thứ Hai đến thứ Bảy. Chủ nhật ôn nhẹ 30 phút.
- **Thời lượng:** 16 tuần học, 96 buổi, khoảng 190 giờ
- **Đầu vào:** đã biết C# và .NET cơ bản; máy có .NET SDK 10, Git, Docker
- **Model AI cho SmartDesk:** chạy local bằng Ollama, API trả phí là tùy chọn

"Tuần học" gồm 6 buổi, tính theo số buổi đã hoàn thành chứ không theo lịch. Nghỉ một ngày thì lộ trình lùi một ngày, không mất bài.

## 1. Đích đến

1. Tích hợp LLM vào ứng dụng .NET: chat, structured output, tool calling, RAG, agent.
2. Đo chất lượng, chi phí và độ an toàn của tính năng AI, không chỉ "chạy được".
3. Dùng AI để code nhanh hơn mà vẫn hiểu và chịu trách nhiệm về từng dòng.
4. Chọn design pattern đúng chỗ và giải thích được vì sao.
5. Trình bày một bài system design: yêu cầu, ước lượng, kiến trúc, đánh đổi.

## 2. Dự án xuyên suốt: SmartDesk

Hệ thống hỗ trợ khách hàng có AI, phát triển dần trong `src/SmartDesk`.

| Giai đoạn | Tuần | SmartDesk có thêm |
|---|---|---|
| 1. Nền tảng | 1-3 | API quản lý ticket, database, test |
| 2. Thiết kế | 4-6 | Kiến trúc phân lớp, pattern được refactor từ vấn đề thật |
| 3. LLM | 7-9 | AI phân loại, tóm tắt, gợi ý trả lời |
| 4. RAG | 10-11 | Hỏi đáp trên tài liệu nội bộ, có trích nguồn |
| 5. Agent | 12-13 | Agent xử lý ticket, có bước người duyệt |
| 6. Hệ thống | 14-16 | Cache, queue, giám sát, triển khai bằng Docker |

## 3. Danh sách buổi học

Nhãn: 🔴 tự làm, 🟡 có hỗ trợ, 🟢 cùng AI (xem mục 5).

### Giai đoạn 1: Nền tảng và cách code với AI

**Tuần 1: Web API**

| Buổi | Bài | Nhãn |
|---|---|---|
| 1 | Endpoint đầu tiên, middleware và đường đi của một request | 🔴 |
| 2 | Mô hình hóa Ticket, tách DTO và entity | 🔴 |
| 3 | Dependency Injection và service lifetime | 🔴 |
| 4 | Validation và ProblemDetails | 🟡 |
| 5 | Phân trang, lọc, thiết kế REST | 🟡 |
| 6 | Mini-project: hoàn thiện CRUD, rồi tìm lỗi trong một đoạn code AI | 🟢 |

**Tuần 2: Dữ liệu**

| Buổi | Bài | Nhãn |
|---|---|---|
| 7 | PostgreSQL trên Docker, EF Core, migration | 🔴 |
| 8 | Quan hệ, tracking, transaction | 🔴 |
| 9 | async/await và CancellationToken | 🔴 |
| 10 | Truy vấn N+1, projection, xem SQL do EF sinh ra | 🟡 |
| 11 | **SQL chuyên sâu:** index và đọc execution plan trên PostgreSQL | 🟡 |
| 12 | Mini-project: tạo 100.000 ticket, tìm và sửa truy vấn chậm | 🟢 |

**Tuần 3: Test và làm việc với AI**

| Buổi | Bài | Nhãn |
|---|---|---|
| 13 | Unit test với xUnit, test hành vi thay vì chi tiết cài đặt | 🔴 |
| 14 | Test double: khi nào dùng fake, khi nào dùng mock | 🔴 |
| 15 | Integration test với WebApplicationFactory và database thật | 🟡 |
| 16 | Viết đặc tả để AI code đúng, chia nhỏ yêu cầu | 🟢 |
| 17 | Review code AI: checklist, lỗi thường gặp, API không tồn tại | 🟢 |
| 18 | Mini-project: làm một tính năng theo quy trình đặc tả → test → AI → review | 🟢 |

**Cột mốc:** giải thích được mọi dòng code trong API mà không cần AI.

### Giai đoạn 2: SOLID, design pattern, kiến trúc

**Tuần 4: SOLID và refactor**

| Buổi | Bài | Nhãn |
|---|---|---|
| 19 | Code smell: nhận diện trong chính SmartDesk | 🔴 |
| 20 | SRP và OCP | 🔴 |
| 21 | LSP và ISP | 🔴 |
| 22 | DIP, và phân biệt với Dependency Injection | 🔴 |
| 23 | Refactor từng bước nhỏ dưới sự bảo vệ của test | 🟡 |
| 24 | System design nhỏ: rút gọn link | 🟡 |

**Tuần 5: Design pattern**

| Buổi | Bài | Nhãn |
|---|---|---|
| 25 | Strategy: quy tắc ưu tiên ticket | 🔴 |
| 26 | Factory và Builder | 🔴 |
| 27 | Decorator: thêm log và cache không sửa code cũ | 🔴 |
| 28 | Adapter và Facade: bọc dịch vụ bên ngoài | 🟡 |
| 29 | Observer và domain event | 🟡 |
| 30 | System design nhỏ: hệ thống thông báo | 🟡 |

**Tuần 6: Kiến trúc**

| Buổi | Bài | Nhãn |
|---|---|---|
| 31 | Clean Architecture: hướng phụ thuộc | 🔴 |
| 32 | Tách SmartDesk thành các lớp | 🟡 |
| 33 | CQRS, và khi nào không nên dùng | 🟡 |
| 34 | Result pattern và chiến lược xử lý lỗi | 🟡 |
| 35 | Viết ADR (biên bản quyết định kiến trúc) | 🔴 |
| 36 | Mini-project: bảo vệ kiến trúc trước mentor | 🔴 |

**Cột mốc:** viết một ADR và bảo vệ được nó.

### Giai đoạn 3: Tích hợp LLM

**Tuần 7: Làm quen với LLM**

| Buổi | Bài | Nhãn |
|---|---|---|
| 37 | Cài Ollama, đo tốc độ và khả năng tiếng Việt của vài model | 🟡 |
| 38 | Token, context window, và vì sao kết quả mỗi lần một khác | 🔴 |
| 39 | `IChatClient` và endpoint tóm tắt ticket | 🟡 |
| 40 | Viết prompt có cấu trúc, quản lý phiên bản prompt | 🟡 |
| 41 | Streaming từ model ra client | 🟡 |
| 42 | System design nhỏ: ứng dụng chat | 🟡 |

**Tuần 8: LLM trong ứng dụng thật**

| Buổi | Bài | Nhãn |
|---|---|---|
| 43 | Structured output: phân loại ticket theo schema | 🟡 |
| 44 | Kiểm tra đầu ra và retry khi sai định dạng | 🟡 |
| 45 | Tool calling: model gọi hàm C# | 🟡 |
| 46 | Timeout, retry, circuit breaker, fallback | 🟡 |
| 47 | Test code có AI bằng `IChatClient` giả | 🔴 |
| 48 | Mini-project: gợi ý trả lời ticket | 🟢 |

**Tuần 9: Chất lượng và an toàn**

| Buổi | Bài | Nhãn |
|---|---|---|
| 49 | Tạo bộ dữ liệu eval: chọn mẫu, gán nhãn, tránh rò rỉ | 🟡 |
| 50 | Chạy eval, đọc accuracy, precision, recall | 🟡 |
| 51 | Theo dõi token và độ trễ | 🟡 |
| 52 | Prompt injection: tấn công và phòng thủ | 🔴 |
| 53 | Dữ liệu nhạy cảm: che thông tin, log an toàn | 🟡 |
| 54 | Mini-project: so sánh hai model bằng số liệu | 🟢 |

**Cột mốc:** đổi model hoặc nhà cung cấp mà không sửa business logic, có số đo trước và sau.

### Giai đoạn 4: RAG

**Tuần 10: Đưa tài liệu vào hệ thống**

| Buổi | Bài | Nhãn |
|---|---|---|
| 55 | Embedding local và độ tương đồng | 🟡 |
| 56 | Vector search với pgvector | 🟡 |
| 57 | Đọc và làm sạch tài liệu, kiểm tra chất lượng dữ liệu | 🟡 |
| 58 | Chunking: so sánh các cách chia | 🟡 |
| 59 | **Pipeline nạp tài liệu:** đọc → làm sạch → chia → embedding → lưu, chỉ xử lý file đã đổi | 🟡 |
| 60 | Mini-project: hỏi đáp phiên bản đầu | 🟢 |

**Tuần 11: Nâng chất lượng RAG**

| Buổi | Bài | Nhãn |
|---|---|---|
| 61 | Đo retrieval: recall@k, MRR | 🔴 |
| 62 | Hybrid search: từ khóa kết hợp vector | 🟡 |
| 63 | Rerank và viết lại câu hỏi | 🟡 |
| 64 | Trích nguồn và biết nói "không tìm thấy" | 🟡 |
| 65 | Phân quyền tài liệu trong RAG | 🟡 |
| 66 | System design nhỏ: hệ thống tìm kiếm tài liệu | 🟡 |

**Cột mốc:** với một câu trả lời sai, chỉ ra được lỗi ở bước tìm kiếm hay bước sinh câu trả lời.

### Giai đoạn 5: Agent và MCP

**Tuần 12: Agent**

| Buổi | Bài | Nhãn |
|---|---|---|
| 67 | Workflow hay agent: thử model local và ra quyết định | 🟡 |
| 68 | Tự viết vòng lặp agent, có giới hạn số bước | 🔴 |
| 69 | Microsoft Agent Framework | 🟡 |
| 70 | Bộ nhớ và quản lý context | 🟡 |
| 71 | Quan sát và gỡ lỗi agent | 🟡 |
| 72 | Mini-project: agent tra cứu ticket | 🟢 |

**Tuần 13: MCP và an toàn**

| Buổi | Bài | Nhãn |
|---|---|---|
| 73 | MCP là gì, dùng một MCP server có sẵn | 🟡 |
| 74 | Viết MCP server bằng C# | 🟡 |
| 75 | Phân quyền tool và nguyên tắc quyền tối thiểu | 🔴 |
| 76 | Người duyệt trước khi ghi dữ liệu | 🟡 |
| 77 | Eval cho agent, gồm cả yêu cầu độc hại | 🟡 |
| 78 | System design nhỏ: nền tảng agent cho nhiều khách hàng | 🟡 |

**Điểm quyết định (buổi 67):** model local cỡ nhỏ thường yếu ở agent nhiều bước. Nếu thử không đạt, chọn thu nhỏ thành workflow có các bước cố định, hoặc dùng API trả phí cho riêng phần này.

**Cột mốc:** agent vượt qua bộ thử nghiệm gồm cả yêu cầu độc hại.

### Giai đoạn 6: System design và đồ án

**Tuần 14: Chịu tải**

| Buổi | Bài | Nhãn |
|---|---|---|
| 79 | Ước lượng tải và khung trả lời system design | 🔴 |
| 80 | Cache: chiến lược và cách làm mất hiệu lực | 🟡 |
| 81 | Queue và background worker cho tác vụ AI | 🟡 |
| 82 | Idempotency và outbox pattern | 🟡 |
| 83 | Rate limit và hạn mức theo người dùng | 🟡 |
| 84 | System design: nền tảng hỗ trợ khách hàng có AI | 🔴 |

**Tuần 15: Vận hành**

| Buổi | Bài | Nhãn |
|---|---|---|
| 85 | Nhất quán dữ liệu, replica, phân mảnh | 🔴 |
| 86 | OpenTelemetry: log, metric, trace | 🟡 |
| 87 | Xác thực, phân quyền, quản lý secret | 🟡 |
| 88 | Load test và tìm nút thắt | 🟡 |
| 89 | Đóng gói bằng Docker Compose, CI/CD | 🟡 |
| 90 | System design: phỏng vấn thử lần 1 | 🔴 |

**Tuần 16: Đồ án**

| Buổi | Bài | Nhãn |
|---|---|---|
| 91 | Chốt phạm vi và viết đặc tả đồ án | 🔴 |
| 92 | Hoàn thiện tính năng 1 | 🟢 |
| 93 | Hoàn thiện tính năng 2 | 🟢 |
| 94 | Kiểm tra bảo mật và chất lượng | 🟢 |
| 95 | Tài liệu, sơ đồ kiến trúc, video demo | 🟢 |
| 96 | Phỏng vấn thử lần 2 và tổng kết | 🔴 |

## 4. Một ngày học

| Giờ | Việc |
|---|---|
| 7h00-7h10 | `git fetch`, chuyển sang nhánh `lesson/NNN`, trả lời câu hỏi ôn bài cũ, không mở tài liệu |
| 7h10-7h40 | Đọc `lesson.md` và từ khóa |
| 7h40-8h45 | Làm `exercise.md` trên nhánh `lesson/NNN` |
| 8h45-9h00 | Trả lời `answers.md`, đẩy nhánh lên, mở pull request |

## 5. Quy tắc dùng AI khi học

| Nhãn | Được dùng AI thế nào |
|---|---|
| 🔴 Tự làm | Chỉ hỏi khái niệm, không nhờ viết code |
| 🟡 Có hỗ trợ | Tự làm 20 phút trước, sau đó xin gợi ý |
| 🟢 Cùng AI | AI viết, bạn viết đặc tả, review và tìm lỗi |

## 6. Model AI và chi phí

- **Tuần 1-6:** chưa cần cài gì thêm.
- **Từ tuần 7:** SmartDesk gọi model local qua Ollama, không tốn phí API. Mục tiêu là model chạy được với GPU 4 GB VRAM.
- **Test tự động:** dùng `IChatClient` giả để nhanh và ổn định.
- **API trả phí:** tùy chọn, chỉ xem xét ở phần agent hoặc khi muốn so sánh chất lượng.

| Vai trò | Model dự kiến | Dung lượng tải |
|---|---|---|
| Chat, phân loại, tool calling | `qwen3:4b` | 2,5 GB |
| So sánh khi đo chất lượng | `qwen3.5:4b` | 3,3-4,0 GB |
| Embedding cho RAG | `qwen3-embedding:0.6b` | 639 MB |

Danh sách này chưa chốt. Buổi 37 sẽ chạy thử và kiểm tra lại xem có lựa chọn tốt hơn không.
