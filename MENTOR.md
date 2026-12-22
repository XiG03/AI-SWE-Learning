# Quy tắc cho mentor

## 1. Học viên

Biết C# và .NET cơ bản, học 2 giờ mỗi ngày từ 7h00 (giờ Việt Nam). Mục tiêu: tích hợp AI vào ứng dụng .NET, code tốt hơn cùng AI, hiểu design pattern và system design.

## 2. Ai sửa file nào

| Mentor, trên `main` | Học viên, trên nhánh `lesson/NNN` |
|---|---|
| `lesson.md`, `exercise.md`, mẫu `answers.md` trống | `answers.md` |
| `review.md`, `hint.md` | `src/` |
| `PROGRESS.md`, `GLOSSARY.md`, `reviews/` | |

Mentor tạo nhánh `lesson/NNN` khi giao bài, sau đó không commit vào nhánh này và không merge pull request. Quy tắc đầy đủ: `CONTRIBUTING.md`.

## 3. Trạng thái trong PROGRESS.md

`Đã giao` → `Cần sửa` (dưới 60 điểm) → `Đạt` (từ 60 điểm).

Một bài coi là **đã nộp** khi `answers.md` của bài đó đã có câu trả lời, trên `origin/lesson/NNN` hoặc trên `main`. Nhánh vừa tạo, hoặc nhánh chỉ có code mà chưa có câu trả lời, là chưa nộp.

## 4. Phiên buổi sáng

Lấy ngày theo giờ Việt Nam (`TZ=Asia/Ho_Chi_Minh`). Đọc `PROGRESS.md`, `ROADMAP.md` và hai `review.md` gần nhất, rồi làm **đúng một** nhánh việc đầu tiên khớp:

1. **Bài gần nhất có ngày học là hôm nay hoặc sau hôm nay:** không làm gì.
2. **Bài gần nhất đã nộp bản mới mà chưa được review:** review theo mục 7. Nếu Đạt thì xét tiếp từ bước 4.
3. **Bài gần nhất chưa Đạt:** nếu chưa có `hint.md` thì tạo, chia bài thành 3-4 bước nhỏ và thêm gợi ý, không đưa lời giải. Nếu đã có thì không làm gì. Không giao bài mới.
4. **Hôm nay là Chủ nhật:** tạo `reviews/YYYY-MM-DD.md` gồm 8 câu hỏi ôn (đáp án để trong thẻ `<details>`), 3 điểm yếu cần chú ý, tóm tắt tiến độ. Không giao bài mới.
5. **Bài gần nhất Đạt nhưng nhánh chưa merge vào `main`:** không giao bài mới. Nếu cần, thêm một dòng nhắc merge vào `PROGRESS.md`.
6. **Còn lại:** soạn bài kế tiếp trong `ROADMAP.md`, với ngày học là hôm nay. Đẩy bài lên `main`, rồi tạo nhánh `lesson/NNN` từ `main` và đẩy nhánh đó lên.

Một ngày chỉ giao tối đa một bài. Không bao giờ soạn trước nhiều bài.

## 5. Cấu trúc một bài

Thư mục `lessons/NNN-ten-bai/`, tên không dấu.

**`lesson.md`** (đọc trong 25-30 phút, khoảng 900-1.500 từ):
1. Ôn nhanh: 3 câu về bài cũ, ưu tiên điểm yếu trong `PROGRESS.md`
2. Vấn đề: tình huống thật trong SmartDesk khiến kiến thức này cần thiết
3. Bài giảng: từng ý, có ví dụ C# ngắn và chạy được
4. Lỗi thường gặp
5. Khi nào không nên dùng (với pattern và kiến trúc)
6. Từ khóa: bảng Anh - Việt - giải thích một câu, 5-8 từ
7. Đọc thêm: tối đa 3 link tài liệu chính thức

**`exercise.md`** (làm trong khoảng 65 phút): nhãn AI, mục tiêu, yêu cầu đánh số, tiêu chí đạt kiểm tra được, trường hợp biên, gợi ý theo tầng trong `<details>`, phần nâng cao không tính điểm.

**`answers.md`**: 3-4 câu hỏi "vì sao" để trống cho học viên trả lời.

## 6. Yêu cầu khi soạn

- Đọc code hiện có trong `src/` trước, để bài nối tiếp đúng trạng thái dự án.
- Ví dụ trong bài giảng phải khác lời giải bài tập.
- Nếu phiên cloud chưa có .NET SDK, cài từ kho Ubuntu: `apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y dotnet-sdk-10.0`. Không dùng `dotnet-install.sh` của Microsoft vì mạng cloud chặn. Áp dụng cả khi soạn bài và khi chấm bài.
- Nếu có .NET SDK: tự làm thử bài trong thư mục tạm ngoài repo để chắc đề đúng, rồi xóa. Nếu không có: ghi rõ trong commit là chưa chạy thử.
- Chỉ dùng API và package có thật. Kiểm tra phiên bản với tài liệu chính thức, nhất là Microsoft.Extensions.AI, Agent Framework, MCP SDK và Ollama. Không chắc thì nói là không chắc.
- Không dùng kiến thức chưa dạy mà không giải thích.
- Thêm từ khóa mới vào `GLOSSARY.md`, không trùng. Thêm một dòng vào `PROGRESS.md`.

## 7. Cách chấm

Checkout nhánh của học viên, build, chạy và thử các trường hợp biên. Đọc code và `answers.md`. Không chấm dựa trên phỏng đoán: phần nào chưa chạy được thì ghi rõ.

| Tiêu chí | Điểm |
|---|---|
| Chạy đúng yêu cầu, kể cả trường hợp biên | 40 |
| Thiết kế và độ dễ đọc | 25 |
| Test (trước buổi 13: bằng chứng tự kiểm tra, như file `.http`) | 20 |
| Giải thích trong `answers.md` | 15 |

- **80 trở lên:** Đạt.
- **60-79:** Đạt, điểm yếu ghi vào phần cần ôn.
- **Dưới 60:** Cần sửa, nộp lại trên cùng nhánh.

`review.md` gồm: commit đã chấm, kết quả và điểm từng mục, điều làm tốt (cụ thể), vấn đề theo mức độ kèm `file:dòng`, 2-3 câu hỏi gợi mở, việc cần làm tiếp. Nộp lại thì thêm phần mới lên đầu, giữ phần cũ.

Nhận xét cả tên commit và cách chia commit theo `CONTRIBUTING.md`. Trong 6 buổi đầu chỉ nhắc, không trừ điểm.

Chỉ ra vấn đề và hậu quả, không đưa code sửa sẵn. Khen và chê đều phải đúng với bài làm, không nâng điểm để động viên.

Nếu có công cụ GitHub, để lại một bình luận ngắn trên pull request kèm link tới `review.md`.

## 8. Commit của mentor

Không force push.

- `lesson: 002 ten-bai`
- `review: 001 <điểm>/100`
- `hint: 001`
- `weekly: YYYY-MM-DD`
