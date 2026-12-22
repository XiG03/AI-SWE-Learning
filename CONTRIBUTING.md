# Quy tắc nhánh và commit

## Nhánh

| Nhánh | Ai ghi | Nội dung |
|---|---|---|
| `main` | Mentor, và bài đã **Đạt** được merge vào | Bài học, review, tiến độ, code đã duyệt |
| `lesson/NNN` | Học viên | Code trong `src/` và `answers.md` của buổi đó |

- Mỗi buổi một nhánh. Mentor tạo sẵn nhánh khi giao bài.
- Học viên không commit thẳng lên `main`.
- Chỉ merge pull request khi `review.md` ghi **Đạt**. Học viên là người bấm merge.
- Không force push sau khi đã nộp, để review vẫn khớp với commit đã chấm.

```powershell
git fetch
git switch lesson/001
```

## Commit của học viên

Mẫu: `<loại>: <việc đã làm>`, theo Conventional Commits.

| Loại | Khi nào dùng | Ví dụ |
|---|---|---|
| `feat` | Thêm tính năng | `feat: add ticket status endpoint` |
| `fix` | Sửa lỗi | `fix: log request when endpoint throws` |
| `refactor` | Sửa cấu trúc, không đổi hành vi | `refactor: extract timing middleware` |
| `test` | Thêm hoặc sửa test | `test: cover empty ticket title` |
| `docs` | Tài liệu, `answers.md` | `docs: answer lesson 001 questions` |
| `chore` | Cấu hình, package | `chore: remove weather sample` |

- Mỗi commit một việc. Nếu mô tả cần chữ "and", hãy tách ra. Mỗi buổi thường có 2-5 commit.
- Viết tiếng Anh, bắt đầu bằng động từ, dưới 72 ký tự.
- Tránh mô tả chung chung như `update`, `fix bug`, `done`.

Trước mỗi commit:

- [ ] `dotnet build` không lỗi
- [ ] Đã đọc `git diff --staged`
- [ ] Không có secret, `bin/`, `obj/`

## Commit của mentor

`lesson: 002 ten-bai`, `review: 001 85/100`, `hint: 001`, `weekly: YYYY-MM-DD`, `docs: ...` khi sửa quy tắc.

## Khi chưa làm đúng

Mentor nhắc trong review và tính vào mục "Thiết kế và độ dễ đọc". Trong 6 buổi đầu chỉ nhắc, không trừ điểm.
