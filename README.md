# AI-SWE-Learning

Nhật ký học từ .NET Developer thành AI Software Engineer: 96 buổi, một dự án xuyên suốt tên **SmartDesk**.

| File | Nội dung |
|---|---|
| [ROADMAP.md](ROADMAP.md) | Lộ trình và danh sách 96 buổi |
| [PROGRESS.md](PROGRESS.md) | Tiến độ và phần cần ôn |
| [GLOSSARY.md](GLOSSARY.md) | Từ khóa Anh-Việt đã học |
| [MENTOR.md](MENTOR.md) | Quy tắc soạn bài và chấm bài cho mentor AI |
| `lessons/NNN-ten-bai/` | Bài giảng, bài tập, câu trả lời, nhận xét |
| `reviews/` | Phiếu ôn Chủ nhật |
| `src/SmartDesk/` | Code của dự án |

## Làm một buổi học

```powershell
git switch main
git pull
git switch -c lesson/001
```

Làm bài, commit, rồi nộp:

```powershell
git push -u origin lesson/001
gh pr create --fill
```

Nhắn mentor "review buổi 1". Khi `review.md` ghi **Đạt**, merge pull request rồi sang bài mới.
