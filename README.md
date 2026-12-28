# 🪷 Tích Phước Cực Lạc

Website tĩnh hỗ trợ tự ghi nhật ký việc thiện, việc cần tránh, theo dõi điểm mô phỏng và lưu tiến độ theo từng hồ sơ cá nhân.

## Tính năng chính

- **124 việc thiện** và **111 việc cần tránh**.
- Mỗi mục việc thiện có thể được ghi nhận tối đa **100 lần**; mỗi lần ghi nhận cộng điểm theo mức của mục đó.
- Mỗi mục việc cần tránh có thể được ghi nhận tối đa **100 lần**; mỗi lần ghi nhận trừ điểm theo mức của mục đó.
- Hiển thị số lượt đã ghi nhận theo dạng `3/100 lần`; tự khóa nút khi đạt `100/100`.
- Tiến độ và số lượt ghi nhận được lưu riêng theo hồ sơ cá nhân đang chọn.
- Điều kiện xét cấp tính theo **số mục việc thiện khác nhau đã thực hiện**, không tính các lượt ghi lặp thành nhiều việc khác nhau.
- Theo dõi điểm Phước, Công Đức/Phép quy đổi, vật phẩm, giao dịch và nhật ký.
- Có tính năng sao lưu và khôi phục dữ liệu JSON.
- Có quà tặng mỗi ngày, vòng quay mô phỏng và khu vực lời nguyện.
- Có website liên kết **Sổ Công Đức Và Phước Đức**.

## Điều kiện tiến độ việc thiện

- Các cấp dưới 10 tỷ điểm: cần hoàn thành ít nhất **62/124 việc thiện**.
- Từ cấp 10 tỷ điểm trở lên: cần hoàn thành đủ **124/124 việc thiện**.
- Một việc được ghi nhận nhiều lần vẫn chỉ tính là một mục khác nhau khi xét điều kiện số việc thiện.

## Cấu trúc triển khai

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

Đặt file `index.html` của website ở thư mục gốc repository GitHub. Hai file cấu hình được cung cấp trong gói này là `README.md` và `.github/workflows/deploy.yml`.

## Triển khai GitHub Pages

1. Tạo repository trên GitHub.
2. Tải `index.html` lên thư mục gốc.
3. Tải `README.md` lên thư mục gốc.
4. Tạo đúng đường dẫn `.github/workflows/deploy.yml` và đặt file workflow vào đó.
5. Vào **Settings → Pages** và chọn **GitHub Actions** làm Build and deployment source.
6. Push các thay đổi lên nhánh `main`, hoặc chạy workflow thủ công trong tab **Actions**.

Workflow sử dụng GitHub Pages Actions để xuất bản nội dung của repository.

## Lưu trữ dữ liệu và lưu ý

- Dữ liệu hồ sơ được lưu trong `localStorage` của trình duyệt trên thiết bị đang sử dụng.
- Dữ liệu không tự động đồng bộ giữa các thiết bị hoặc trình duyệt. Hãy sao lưu JSON định kỳ.
- Xóa dữ liệu trình duyệt hoặc đổi thiết bị có thể làm mất dữ liệu chưa sao lưu.

## Tuyên bố minh bạch

Website là công cụ tự ghi nhật ký và nhắc nhở sống tích cực. Website không thể xác minh hành động ngoài đời thực hoặc xác nhận việc ghi nhận trong sổ tâm linh. Điểm số, vật phẩm và Phép quy đổi chỉ là cơ chế mô phỏng nội bộ, không đại diện hoặc bảo đảm công đức, phước đức hay kết quả tôn giáo ngoài đời thực.
