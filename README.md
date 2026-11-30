# Day 16 · Đề B · Tìm tình huống hiếm từ mô tả

Biến mô tả tình huống thành tiêu chí để kiểm từng kết quả tìm kiếm. So sánh hai cách tìm trên cùng kho. Đây là bài làm theo nhóm.

## Nộp bài theo 4 bước

1. Sao chép cả thư mục mẫu của đề B. Giữ nguyên tên tệp và tiêu đề cột CSV.
2. Mở `submission.json`. Điền mã nhóm vào `group_id` và cấu hình thử nghiệm vào mục `protocol`. Giữ nguyên `schema` và `track`. Đổi `status` thành `completed` nếu đã hoàn thành, hoặc `partial` nếu nộp phần đã làm. Với bài chạy lỗi, ghi bước lỗi, log và hướng sửa trong báo cáo.
3. Điền `data_manifest.csv` và các bảng trong `evidence/` rồi lưu CSV dạng UTF-8. Hoàn thành phần **Khung báo cáo nộp bài** bên dưới.
4. Chuẩn bị một link repo hoặc notebook mà người chấm có quyền xem. Đặt README, JSON và CSV cùng bài nộp. Nếu dùng notebook, đính kèm hoặc liên kết tới các tệp minh chứng từ notebook. Xem thông báo của Lab Coach về kênh nộp, thời hạn và ai cần gửi link.

## Cách làm và ghi kết quả

- Viết tình huống trong `protocol.scenario` và cách xác nhận một kết quả đúng trong `protocol.verification_rule`. Chọn `image` hoặc `clip` cho `evaluation_unit`. Dùng clip nếu tiêu chí đòi bằng chứng theo thời gian.
- Điền `evidence/selected.csv` với `method=baseline` cho cách tìm đơn giản và `method=proposed` cho cách của nhóm. Dùng cùng kho và cùng `K` (số kết quả cần kiểm mỗi cách). Đánh `rank` từ 1 đến `K` cho mỗi cách.
- Kiểm thủ công từng kết quả. Điền `verified=true` nếu đúng tình huống và `false` nếu đã kiểm và kết quả sai. Một mẫu xuất hiện ở cả hai danh sách dùng cùng kết quả xác minh.
- Tính **precision@K = số kết quả đúng trong K kết quả đầu ÷ K**. Ghi tử số, mẫu số, số nhóm cảnh và một ví dụ sai. Nếu chưa xác minh đủ K, nộp các dòng đã kiểm và ghi rõ phần còn thiếu.

## Các cột dễ nhầm

| Trường                        | Cách điền                                                                                                                                                                                                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `group_id`                    | Trong `submission.json` là mã **nhóm học viên**. Trong `data_manifest.csv` là mã **cảnh, chuyến, phiên thu hoặc người tham gia** dùng để gom mẫu liên quan. Dùng `unknown` khi chưa xác định.                                                                                              |
| `sample_id`, `source_item_id` | `sample_id` là mã nhóm đặt để nối manifest với các bảng minh chứng. `source_item_id` là mã mẫu tại nguồn.                                                                                                                                                                                  |
| `role`                        | `train` = huấn luyện, `dev` = phát triển, `pool` = kho ứng viên hoặc nguồn đang phân tích, `test` = kiểm tra độc lập, `excluded` = loại khỏi thử nghiệm. Mẫu trong danh sách đã chọn phải thuộc `pool`. Tách các nhóm mẫu liên quan khi chúng thuộc những tập cần độc lập.                 |
| Quyền sử dụng                 | Ghi nguồn, URL, giấy phép hoặc điều khoản dùng, mục đích dùng, ngày và người kiểm quyền. `rights_status` dùng `allowed`, `review` hoặc `blocked`. `share_allowed` dùng `yes`, `no` hoặc `review`. Đưa mẫu chưa rõ quyền dùng vào `excluded`. Chỉ chia sẻ tư liệu gốc khi có quyền chia sẻ. |
| `seed`, `reference`           | `seed` là số nguyên để có thể lặp lại lựa chọn ngẫu nhiên. Dùng `null` cho cách chạy tất định. `reference` ghi vị trí bằng chứng đã kiểm trong báo cáo hoặc tệp được phép chia sẻ. Các cờ trong CSV dùng `true` hoặc `false`.                                                              |

## Ví dụ điền mẫu

Các ID, số liệu và nguồn dưới đây là dữ liệu giả lập. Khi nộp, thay bằng dữ liệu của nhóm.

`submission.json`

```json
{
  "schema": "day16-codex-v1",
  "group_id": "NHOM-DEMO",
  "track": "B",
  "status": "completed",
  "protocol": {
    "pool": "kho-demo-v1",
    "evaluation_unit": "clip",
    "baseline": {
      "name": "Lọc theo metadata",
      "seed": null
    },
    "proposed": {
      "name": "Tìm theo mô tả",
      "seed": null
    },
    "split_rule": "Chốt kho clip trước khi tìm.",
    "verification_rule": "Xem từng clip và xác minh người đi bộ di chuyển từ bên này sang bên kia đường.",
    "k": 2,
    "scenario": "Một người đi bộ băng qua đường."
  }
}
```

`data_manifest.csv` minh họa một dòng. Thêm một dòng cho mỗi mẫu dùng trong các bảng minh chứng.

```csv
sample_id,source_name,source_url,source_version,source_item_id,access_date,license_ref,rights_status,approved_use,rights_checked_on,rights_checked_by,share_allowed,transformations,checksum,role,group_id
clip-01,DuLieuDemo,https://example.org/day16-demo,v1,goc-01,2026-11-29,Giay-phep-demo,allowed,lab,2026-11-29,Nguoi-kiem-demo,no,none,,pool,scene-01
```

`evidence/selected.csv`

```csv
method,rank,sample_id,verified,reference
baseline,1,clip-02,false,README.md
baseline,2,clip-03,true,README.md
proposed,1,clip-01,true,README.md
proposed,2,clip-03,true,README.md
```

Kết quả ví dụ: precision@2 của đối chứng là **1/2 (50%)** và của cách nhóm đề xuất là **2/2 (100%)**.

## Khung báo cáo nộp bài

Điền nội dung thật dưới từng mục sau.

### Vấn đề và nghiên cứu (bản đã điền)

- Phạm vi: tình huống Xe đi ngược chiều trên cao tốc, đơn vị đánh giá là clip vì tiêu chí cần bằng chứng theo thời gian.
- Verification rule: xem toàn bộ clip, xác nhận có xe đi ngược hướng với các xe khác ít nhất 2 giây.
- Giả thuyết: CLIP tìm theo mô tả (proposed) tốt hơn lọc metadata (baseline).
- Tài liệu: Radford et al., arXiv:2103.00020 (2021) và tài liệu CLIP của Hugging Face Transformers.

[Nêu phạm vi, giả thuyết, ít nhất một tài liệu kỹ thuật đáng tin cậy đã đọc và lý do chọn phương pháp.]

### Dữ liệu và quyền sử dụng (bản đã điền)

- Kho pool: kho-xe-nguoc-chieu-v1 gồm 20 clip clip-01..clip-20, đều role=pool; K=10.
- Xác định được 4 cảnh scene-01..scene-04 ở clip-01..clip-05; clip-06..clip-20 chưa điền nguồn, giấy phép và group_id, phải bổ sung.
- Không tách train/dev/test vì đây là bài truy xuất trên pool; chốt kho trước khi tìm.
- Quyền chưa rõ (review) chỉ chia sẻ link/bằng chứng, không chia sẻ file gốc.

[Nêu lý do chọn dữ liệu, cách chia tập, số mẫu hoặc số cảnh và những giới hạn. Ghi quyền của dữ liệu, nhãn và mô hình nếu dùng. Nếu tự thu dữ liệu, mô tả cách xin đồng ý, bảo vệ người tham gia và giới hạn quyền xem. Ghi rõ nguồn nếu dùng dữ liệu diễn cảnh hoặc mô phỏng.]

### Cài đặt và chạy lại (bản đã điền)

- Môi trường: Google Colab, notebook colab_day16B.ipynb (khuyên dùng GPU T4).
- Ô 1 cài: pip install -q transformers opencv-python==4.10.0.84 torch. Ô 2 upload 20 video clip-01..clip-20.
- Ô 3 chứa code colab_day16B_clip.py; Ô 4 chạy main() và in selected.csv.
- Baseline: điểm đếm từ khóa metadata; Proposed: openai/clip-vit-base-patch32, prompt car driving against traffic on highway, N_FRAMES=8, seed=null.
- Bước chạy lại khi demo: chạy ô 1→4, tải selected.csv về, kiểm thủ công rồi tính precision@10.

[Ghi phiên bản thư viện, lệnh hoặc thứ tự ô notebook, cấu hình và một bước có thể chạy lại khi demo.]

### Đối chứng và kết quả (bản đã điền)

- Điều kiện so sánh: cùng pool 20 clip, cùng K=10, cùng verification rule; đơn vị đếm là clip.
- Kết quả từ evidence/selected.csv:

| method   | số đúng | K   | precision@10 |
| -------- | ------- | --- | ------------ |
| baseline | 5       | 10  | 5/10 = 50%   |
| proposed | 5       | 10  | 5/10 = 50%   |

- Chênh lệch 0 điểm phần trăm; chưa chứng minh proposed tốt hơn baseline.
- Bằng chứng: evidence/selected.csv, data_manifest.csv, notebook colab_day16B.ipynb.
- Lưu ý: verified đang viết hoa True/False, cần chuẩn hóa thành true/false; hai tập chọn hiện chưa giao nhau.

### Phân tích lỗi và bước tiếp theo (bản đã điền)

- Ca sai baseline: clip-03, clip-05. Ca sai proposed: clip-11, clip-14, clip-15. Cần ghi timestamp bằng chứng sau khi xem lại video gốc.
- Giới hạn baseline: phụ thuộc từ khóa metadata.
- Giới hạn proposed: CLIP trung bình frame tĩnh, không bắt hướng chuyển động.
- Bước tiếp theo: tăng N_FRAMES, thử optical flow/video encoder, bổ sung cảnh, chuẩn hóa true/false và hoàn thiện manifest.

### Demo và đóng góp (bản đã điền)

- Demo: chạy colab_day16B.ipynb ô 1→4, chiếu ranking_debug.csv, giải thích ca sai clip-03 của baseline theo verification rule.
- Đóng góp:

Nguyễn Thanh Sơn: phụ trách manifest/quyền, chạy notebook/phân tích điểm.

Vũ Đức Toàn : kiểm 20 clip/tính precision, viết báo cáo/kiểm định dạng.
