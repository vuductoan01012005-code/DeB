# Hướng dẫn điền `data_manifest.csv` — Đề B

File gốc: `c:\Users\Asus\Downloads\K5-L2-Day16-Mau-Nop-Bai-A-E-v02\B\data_manifest.csv`
Khung sẵn **20 dòng `clip-01` đến `clip-20`**, trong đó:
- `clip-01` đến `clip-05`: đã điền mẫu hoàn chỉnh (dữ liệu giả lập) để bạn copy cách điền
- `clip-06` đến `clip-20`: đã điền sẵn `role=pool`, còn lại trống — bạn chỉ việc điền thông tin thật

> Lưu ý: Giữ nguyên tiêu đề cột (dòng 1), không đổi tên cột, không đổi thứ tự cột. Lưu file dạng UTF-8. Muốn thêm dòng thì copy nguyên dòng lên xuống.

## Các cột và cách điền

| Cột | Ý nghĩa | Cách điền | Ví dụ |
|---|---|---|---|
| `sample_id` | Mã nhóm tự đặt | `clip-01`, `clip-02`... | `clip-01` |
| `source_name` | Tên nguồn | Tên kênh, dataset hoặc ghi `VideoTuQuay` | `VideoDashcamDemo` |
| `source_url` | Link nguồn | URL đầy đủ | `https://www.youtube.com/watch?v=...` |
| `source_version` | Phiên bản nguồn | `v1` hoặc ngày phiên bản | `v1` |
| `source_item_id` | Mã gốc tại nguồn | ID của video/clip | `demo-01` |
| `access_date` | Ngày truy cập | `YYYY-MM-DD` | `2026-11-29` |
| `license_ref` | Giấy phép / điều khoản | Tên giấy phép hoặc `Tu-quay-co-dong-y` | `Giay-phep-mau` |
| `rights_status` | Trạng thái quyền | Chỉ dùng `allowed` / `review` / `blocked` | `review` |
| `approved_use` | Mục đích dùng | `lab` hoặc `research` | `lab` |
| `rights_checked_on` | Ngày kiểm quyền | `YYYY-MM-DD` | `2026-11-29` |
| `rights_checked_by` | Người kiểm quyền | Tên thành viên nhóm | `Thanh-vien-1` |
| `share_allowed` | Có được chia sẻ file gốc | Chỉ dùng `yes` / `no` / `review` | `review` |
| `transformations` | Biến đổi đã làm | `none` nếu không biến đổi, hoặc mô tả | `none` / `Cat-3-giay-dau` |
| `checksum` | Hash file | Để trống nếu không biết | (trống) |
| `role` | Vai trò trong thử nghiệm | Mẫu trong pool để `pool`; mẫu chưa rõ quyền để `excluded`; `test` chỉ dùng cho tập kiểm tra độc lập | `pool` |
| `group_id` (CSV) | Mã cảnh / phiên thu | `scene-01`...; `unknown` nếu chưa xác định | `scene-01` |

## Quy tắc quan trọng

1. **Mẫu trong `evidence/selected.csv` phải có `role=pool`.** Mẫu `excluded` không được đưa vào danh sách đã chọn.
2. **Cột `group_id` trong CSV khác `group_id` trong `submission.json`:** CSV là mã cảnh/phiên thu, JSON là mã nhóm học viên.
3. **`rights_status`:** `allowed` = đã rõ được phép dùng; `review` = chưa chắc, cần kiểm thêm; `blocked` = không được dùng -> đặt `excluded`.
4. **`share_allowed`:** Chỉ để `yes` khi chắc chắn được chia sẻ file gốc. `no` = chỉ chia sẻ link/bằng chứng mô tả. `review` = chưa kiểm xong.
5. **Dữ liệu diễn cảnh / mô phỏng / tự quay:** Ghi rõ trong `source_name` và báo cáo ở `README.md`.
6. **Tách nhóm mẫu liên quan:** Các clip cùng 1 cảnh/phiên thu nên dùng cùng `group_id` để tránh rò rỉ (leakage).

## Checklist cho bạn

- [ ] Điền đầy đủ thông tin thật cho `clip-06` đến `clip-20`, sửa lại `clip-01` đến `clip-05` thành dữ liệu thật
- [ ] Sửa `rights_status = review` -> `allowed` sau khi đã kiểm quyền
- [ ] Kiểm tra: số dòng trong manifest ≥ số `sample_id` xuất hiện trong `selected.csv`
- [ ] Lưu CSV dạng UTF-8 trước khi nộp

## Ví dụ 1 dòng đã điền

```csv
clip-01,VideoDashcamDemo,https://www.youtube.com/watch?v=demo01,v1,demo-01,2026-11-29,Giay-phep-mau,review,lab,2026-11-29,Thanh-vien-1,review,none,,pool,scene-01
```
