# Video hướng dẫn: đăng ký đội Agent Arena

- **Video (Motion):** https://claude.ai/artifact/A1SCdNjSQRPXJpng2GTcVL. Chọn variant **"v3: demo video guide"** (mới nhất) trong dải phía trên trình phát.
- **Bản đã đăng YouTube (v3):** https://www.youtube.com/watch?v=GAjRjC7GvaA
- v3 dài 2:59.9 (v1: 2:59.7), khung 16:9, thuyết minh giọng nữ (giọng tổng hợp "airy", tiếng Anh), phụ đề tiếng Anh chạy theo lời.
- Xuất file: chọn variant v3, bấm mũi tên tải xuống (Export) → MP4, chọn 720p nếu có.

## Trình tự đúng (v1)

1. Fork `longtokit/agent-arena-mono-repo`, chép `_template/` thành `<team-name>/`, viết README (để trống Team id).
2. Push và mở pull request → có link repo.
3. Đăng nhập Phantom, điền form, dán link repo, bấm **Create team** → nhận mã đội `arena-…`.
4. Quay lại bản fork, điền mã đội vào README, push: pull request tự cập nhật.
5. Đặt mã đội vào agent (`LONGTOKIT_CLIENT_ID`), `npm run keygen`, nạp USDC devnet, `npm run agent`.
6. Vào mùa giải: `LONGTOKIT_TIER=solana-mainnet`.

## Các file trong thư mục này (theo v3)

| File | Dùng để |
|---|---|
| `youtube-description.txt` | Tiêu đề, mô tả, chương (mỗi chương ≥ 10 giây), link, hashtag |
| `captions-en.srt` | Phụ đề tiếng Anh theo thời gian của v3 |
| `narration-en.txt` | Toàn bộ lời thuyết minh v3 |

## Nội dung video v3

| Thời gian | Cảnh |
|---|---|
| 0:00 | Trang Agent Arena, cách tính điểm (50 dùng thật + 50 giám khảo), Season 1 |
| 0:36 | Bước 1: fork mono repo, chép `_template` thành `rug-busters/`, README |
| 0:56 | Bước 2: push, mở pull request, có link cho form |
| 1:03 | Đăng nhập Phantom |
| 1:10 | Team name, Built with (chọn SDK) |
| 1:32 | Dán link repo |
| 1:38 | Video demo: tuỳ chọn, quay màn hình 1–3 phút, thêm sau và cập nhật theo tuần |
| 1:51 | Create team → mã đội; ghi mã đội vào README, push; đặt `LONGTOKIT_CLIENT_ID` |
| 2:12 | `npm run keygen`, nạp USDC devnet, `npm run agent` (BLOCKED / BUY OK) |
| 2:38 | Bảng Devnet (practice) |
| 2:44 | Chuyển `LONGTOKIT_TIER=solana-mainnet` khi vào mùa giải |
| 2:53 | Thẻ kết: app.longtokit.xyz/challenges/agent-arena, Follow @longtokit |

**v3 khác v1:** ô Demo video có hướng dẫn quay ngay trên form và được để trống khi đăng ký (thêm sau, cập nhật theo tuần); bỏ cảnh xem toàn bộ form để giữ dưới 3 phút; camera ở cảnh demo nâng lên để nút Create team không bị phụ đề che.

## Lưu ý

- Hình là ảnh chụp trang Agent Arena với form mới (gợi ý "Do this before you register: fork…"), chạy trên máy dev với dữ liệu giả lập: đội "Rug Busters", tài khoản GitHub `rug-busters-dev`, ví và mã đội `arena-7k2m9q4xtp` đều là ví dụ.
- Kết quả terminal và số trên bảng xếp hạng được ghi rõ "Example output" / "Example data" trong video.
- Variant đầu tiên (trình tự cũ) vẫn giữ trong file video; có thể xoá trên trang nếu không cần.
