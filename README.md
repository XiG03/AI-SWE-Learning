# AI-SWE-Learning

Nhật ký học từ .NET Developer thành AI Software Engineer: 96 buổi, một dự án xuyên suốt tên **SmartDesk**.

| File | Nội dung |
|---|---|
| [ROADMAP.md](ROADMAP.md) | Lộ trình và danh sách 96 buổi |
| [PROGRESS.md](PROGRESS.md) | Tiến độ và phần cần ôn |
| [GLOSSARY.md](GLOSSARY.md) | Từ khóa Anh-Việt đã học |
| [MENTOR.md](MENTOR.md) | Quy tắc soạn bài và chấm bài cho mentor AI |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Quy tắc nhánh và commit |
| `lessons/NNN-ten-bai/` | Bài giảng, bài tập, câu trả lời, nhận xét |
| `reviews/` | Phiếu ôn Chủ nhật |
| `src/SmartDesk/` | Code của dự án |

## Làm một buổi học

```powershell
git fetch
git switch lesson/001
```

Mentor đã tạo sẵn nhánh cho mỗi buổi. Làm bài, commit, rồi nộp:

```powershell
git push
gh pr create --fill
```

Nhắn mentor "review buổi 1". Khi `review.md` ghi **Đạt**, merge pull request rồi sang bài mới.
