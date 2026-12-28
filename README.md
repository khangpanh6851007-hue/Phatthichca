# Tích Phước Cực Lạc

Website tĩnh ghi nhật ký việc thiện, việc cần tránh, tiến trình cá nhân và điểm mô phỏng.

## Tính năng chính

- Danh sách việc thiện và việc cần tránh.
- Hồ sơ cá nhân, tiến độ, nhật ký hoạt động và sao lưu dữ liệu.
- Shop vật phẩm sử dụng Phép quy đổi từ điểm Phước.
- Số dư Phước có thể chuyển sang số âm khi mức phạt vượt quá số dư hiện tại.
- Công Đức/Phép quy đổi hiển thị âm tương ứng; điểm cộng sau đó bù vào số dư âm.
- Danh mục **“Chơi Có Tiếng, Chơi Lấy Tiếng”**: quy tắc nhắc nhở về lời nói xúc phạm hoặc bịa đặt đối với những người được nêu tên, hoặc lời nói bậy về tâm linh; mức phạt cấu hình là **−9.000.000.000.000 Phước** (phạt gấp đôi).
- Dữ liệu được lưu cục bộ trên trình duyệt bằng `localStorage`.

## Lưu ý

Website là công cụ tự ghi nhật ký và nhắc nhở. Website không thể xác minh hành vi ngoài đời thực, không xác nhận việc ghi nhận trong sổ tâm linh và không đo lường công đức/tội nghiệp. Điểm số, vật phẩm và Phép chỉ là dữ liệu mô phỏng nội bộ, không đại diện hoặc bảo đảm kết quả tôn giáo ngoài đời thực.

## Triển khai GitHub Pages

1. Đưa `index.html` vào thư mục gốc repository.
2. Đặt workflow tại `.github/workflows/deploy.yml`.
3. Push lên nhánh `main`.
4. Trong **Settings → Pages**, chọn **GitHub Actions** làm nguồn triển khai nếu cần.
5. Theo dõi tiến trình tại tab **Actions**.

Workflow tự chạy khi có push lên `main` và hỗ trợ chạy thủ công bằng `workflow_dispatch`.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```
