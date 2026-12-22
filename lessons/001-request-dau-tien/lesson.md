# Buổi 1: Endpoint đầu tiên và đường đi của một request

**Thời gian đọc:** 25-30 phút. **Sau buổi này, bạn giải thích được** chuyện gì xảy ra từ lúc client gửi request đến lúc nhận response, và chọn đúng chỗ để đặt code dùng chung.

## 1. Khởi động

Chưa có bài cũ để ôn. Hãy thử trả lời trước khi đọc, sai cũng không sao:

1. `builder.Services.Add...` và `app.Use...` khác nhau thế nào?
2. Nếu gọi một URL không tồn tại, code của bạn có chạy dòng nào không?
3. Muốn đo thời gian của **mọi** endpoint, bạn đặt code ở đâu?

## 2. Vấn đề

SmartDesk sẽ có hàng chục endpoint. Một ngày khách báo "hệ thống chậm". Bạn cần biết request nào chậm, mất bao lâu, trả về mã gì.

Cách đầu tiên nhiều người nghĩ tới là thêm `Stopwatch` vào từng action. Cách này có ba vấn đề: lặp code ở mọi nơi, dễ quên ở endpoint mới, và không thấy những request chưa kịp vào action, như 404.

ASP.NET Core có sẵn chỗ dành cho loại việc này: **middleware**.

## 3. Bài giảng

### 3.1. Program.cs có hai nửa

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();   // Nửa 1: đăng ký những thứ ứng dụng CẦN

var app = builder.Build();           // ranh giới

app.UseAuthorization();              // Nửa 2: khai báo request ĐI QUA đâu
app.MapControllers();
app.Run();
```

- **Trước `Build()`:** đăng ký service. Thứ tự thường không quan trọng.
- **Sau `Build()`:** lắp đường ống xử lý request. Thứ tự **rất** quan trọng.

### 3.2. Middleware là các lớp lồng nhau

Mỗi middleware nhận request, có thể làm gì đó, gọi lớp kế tiếp bằng `next`, rồi làm tiếp khi lớp trong đã xong.

```csharp
app.Use(async (context, next) =>
{
    Console.WriteLine("A vào");
    await next(context);
    Console.WriteLine("A ra");
});

app.Use(async (context, next) =>
{
    Console.WriteLine("B vào");
    await next(context);
    Console.WriteLine("B ra");
});
```

Một request in ra:

```text
A vào
B vào
B ra
A ra
```

Lớp khai báo trước nằm ngoài cùng: vào trước, ra sau. Vì vậy một lớp chỉ nhìn thấy những gì diễn ra **bên trong** nó.

```text
Client → [ A → [ B → [ endpoint ] ← B ] ← A ] → Client
```

### 3.3. Một lớp có thể dừng request

Không gọi `next` thì request không đi sâu hơn. Đây gọi là **short-circuit**:

```csharp
var maintenance = app.Configuration.GetValue<bool>("Maintenance");

app.Use(async (context, next) =>
{
    if (maintenance)
    {
        context.Response.StatusCode = StatusCodes.Status503ServiceUnavailable;
        return;              // không gọi next: endpoint không chạy
    }
    await next(context);
});
```

Xác thực, cache và giới hạn tần suất đều dùng ý tưởng này.

### 3.4. Viết middleware thành class

Khi logic dài hơn vài dòng, hãy tách thành class. Ví dụ này gắn tên máy chủ vào mọi response:

```csharp
public class ServerNameMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        context.Response.Headers["X-Server-Name"] = Environment.MachineName;
        await next(context);
    }
}

// Program.cs
app.UseMiddleware<ServerNameMiddleware>();
```

`RequestDelegate next` là lớp kế tiếp. ASP.NET Core tự truyền nó vào constructor, và cũng truyền được các service khác như `ILogger<T>`.

Header được đặt **trước** `next` là có chủ ý. Khi body đã bắt đầu gửi đi thì không sửa header hay status code được nữa.

### 3.5. Từ URL đến action

```csharp
[ApiController]
[Route("api/tickets")]
public class TicketsController : ControllerBase
{
    [HttpGet("count")]
    public ActionResult<int> Count() => 42;
}
```

**Routing** so khớp cả đường dẫn lẫn HTTP method:

| Request | Kết quả |
|---|---|
| `GET /api/tickets/count` | 200 |
| `POST /api/tickets/count` | 405: đường dẫn đúng, method sai |
| `GET /api/khong-co` | 404: không có đường dẫn này |

Cả ba request đều đi qua middleware, dù chỉ request đầu chạy vào action. Đó là lý do đo thời gian ở middleware cho bạn bức tranh đầy đủ hơn.

## 4. Lỗi thường gặp

- **Đặt middleware sai thứ tự.** Lớp đo thời gian đặt cuối sẽ bỏ sót thời gian của các lớp trước nó.
- **Quên `await` trước `next(context)`.** Code phía sau chạy khi endpoint chưa xong, số đo sai.
- **Cho rằng code sau `next` luôn chạy.** Hãy nghĩ xem điều gì xảy ra khi endpoint ném exception. Bạn sẽ gặp nó trong bài tập.
- **Nối chuỗi khi ghi log.** Dùng `logger.LogInformation("Xử lý {Path}", path)` thay vì `$"Xử lý {path}"`, để sau này lọc được log theo `Path`.

## 5. Khi nào không nên dùng middleware

Middleware hợp với việc áp dụng cho **mọi** request và không cần biết nghiệp vụ: log, đo thời gian, xử lý lỗi, xác thực. Quy tắc như "chỉ chủ ticket mới được sửa" cần hiểu ticket là gì, nên thuộc về tầng nghiệp vụ.

## 6. Từ khóa

| Tiếng Anh | Tiếng Việt | Giải thích |
|---|---|---|
| Request pipeline | Đường ống xử lý request | Chuỗi các lớp mà request đi qua |
| Middleware | Lớp trung gian | Một lớp trong đường ống, bọc quanh các lớp sau nó |
| Endpoint | Điểm cuối | Đoạn code xử lý một đường dẫn và method cụ thể |
| Routing | Định tuyến | Tìm endpoint khớp với request |
| Short-circuit | Ngắt sớm | Trả response mà không gọi lớp kế tiếp |
| Cross-cutting concern | Mối quan tâm xuyên suốt | Việc nhiều phần cùng cần, như log hay bảo mật |
| Structured logging | Log có cấu trúc | Ghi log kèm trường dữ liệu để tìm kiếm được |

## 7. Đọc thêm

- [ASP.NET Core Middleware](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Routing in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/routing)

Tiếp theo: [exercise.md](exercise.md)
