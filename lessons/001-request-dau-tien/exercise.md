# Bài tập buổi 1: Khung SmartDesk và middleware đo thời gian

**Nhãn:** 🔴 Tự làm. Bạn có thể hỏi AI về khái niệm, nhưng không nhờ viết code.
**Thời gian:** khoảng 65 phút

## Mục tiêu

Có một API chạy được, và mọi request đều được ghi lại thời gian xử lý.

## Chuẩn bị

Đọc [CONTRIBUTING.md](../../CONTRIBUTING.md) để biết quy tắc nhánh và commit. Nhánh `lesson/001` đã được tạo sẵn. Từ thư mục gốc của repo:

```powershell
git fetch
git switch lesson/001
```

## Yêu cầu

1. **Tạo solution** trong `src/SmartDesk`, gồm project `SmartDesk.Api` dùng controller:

   ```powershell
   cd src/SmartDesk
   dotnet new sln -n SmartDesk
   dotnet new webapi --use-controllers -n SmartDesk.Api
   dotnet sln add SmartDesk.Api
   ```

   Nếu chưa có thư mục `src/SmartDesk`, hãy tạo trước. Với .NET 10, file solution có đuôi `.slnx`.

2. **Dọn code mẫu:** xóa mọi thứ liên quan đến `WeatherForecast`, kể cả trong file `.http`.

3. **Endpoint `GET /api/status`** trả về JSON gồm ba trường:

   ```json
   {
     "service": "SmartDesk",
     "environment": "Development",
     "serverTimeUtc": "2026-12-23T00:30:00+00:00"
   }
   ```

   `environment` lấy từ môi trường đang chạy, không viết cứng.

4. **Middleware `RequestTimingMiddleware`** là một class riêng, ghi một dòng log cho mỗi request, gồm: method, đường dẫn, status code, số mili giây. Dùng structured logging.

5. **File `SmartDesk.Api.http`** chứa request cho từng tiêu chí đạt bên dưới.

6. **Trả lời** [answers.md](answers.md).

## Tiêu chí đạt

| # | Kiểm tra | Kết quả mong đợi |
|---|---|---|
| 1 | `dotnet build` | 0 lỗi, 0 cảnh báo |
| 2 | `GET /api/status` | 200, đủ ba trường, có dòng log |
| 3 | `POST /api/status` | 405, có dòng log |
| 4 | `GET /api/khong-co` | 404, có dòng log |
| 5 | Endpoint ném exception | **Vẫn có** dòng log của bạn |
| 6 | Đổi môi trường sang `Staging` | `environment` đổi theo mà không sửa code C# |

Để thử tiêu chí 5, tạo tạm một action ném exception. Xóa nó trước khi nộp và mô tả kết quả trong `answers.md`.

Khi chạy profile `http`, bạn sẽ thấy cảnh báo `Failed to determine the https port for redirect`. Đây không phải lỗi của bạn, và là nội dung của câu hỏi 4.

## Gợi ý

Thử ít nhất 15 phút trước khi mở.

<details>
<summary>Gợi ý 1: lấy tên môi trường</summary>

ASP.NET Core đã đăng ký sẵn một service mô tả môi trường chạy. Tìm từ khóa `IWebHostEnvironment`.

</details>

<details>
<summary>Gợi ý 2: log bị mất khi có exception</summary>

Khi `next` ném exception, các dòng sau nó không chạy. C# có cú pháp nào bảo đảm một đoạn code luôn chạy, dù có lỗi hay không?

</details>

<details>
<summary>Gợi ý 3: đổi môi trường</summary>

Xem biến `ASPNETCORE_ENVIRONMENT` trong `Properties/launchSettings.json`.

</details>

## Nâng cao (không tính điểm)

- Request chậm hơn 500 ms thì ghi log mức `Warning`. Ngưỡng lấy từ `appsettings.json`.

## Commit

Commit theo từng bước thay vì dồn vào cuối buổi. Một cách chia hợp lý:

```text
feat: create SmartDesk API solution
feat: add status endpoint
feat: log request duration
docs: answer lesson 001 questions
```

Trước mỗi `git add`, đọc kỹ `git status`: thư mục `bin/` và `obj/` không được xuất hiện.

## Nộp bài

```powershell
git push
gh pr create --fill
```

Sau đó nhắn mentor "review buổi 1".
