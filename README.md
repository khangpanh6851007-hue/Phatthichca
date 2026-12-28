# 🪷 Tích Phước Cực Lạc

Website ghi nhận việc thiện, việc cần tránh, theo dõi điểm Phước Đức và Công Đức/Phép. Giao diện được tối ưu cho điện thoại Android và iPhone/iPad.

## Tính năng chính

- **Việc thiện:** ghi nhận các việc thiện và theo dõi tiến độ.
- **Việc cần tránh:** ghi nhận những hành vi cần tránh và theo dõi số lần.
- **Giới hạn ghi nhận:** mỗi mục có thể được ghi nhận tối đa 100 lần trên từng hồ sơ.
- **Hồ sơ cá nhân:** dữ liệu và điểm số được lưu riêng theo từng hồ sơ trên trình duyệt.
- **Bảng điểm cao nhất:** xem thứ hạng hồ sơ; khu vực bảng điểm có khóa truy cập.
- **Chỉnh sửa hồ sơ:** sửa tên, sửa Công Phước và sửa Phước Đức.
- **Cộng/trừ điểm:** cộng hoặc trừ Phước Đức cho từng hồ sơ; số dư có thể âm và không đặt trần 100 tỷ.
- **Quy đổi điểm:** Công Đức/Phép được hiển thị theo tỷ lệ 1.000 Phước Đức = 1 đơn vị.
- **Shop và nhật ký:** theo dõi giao dịch, điểm đã sử dụng và lịch sử thay đổi.
- **Sao lưu:** hỗ trợ xuất dữ liệu JSON để người dùng tự lưu trữ.
- **Tương thích di động:** bố cục responsive cho Android Chrome và iOS Safari; nút bấm thân thiện cảm ứng, menu có thể vuốt ngang, hỗ trợ vùng an toàn màn hình.

## Triển khai GitHub Pages

1. Tạo repository GitHub.
2. Đặt file website chính tại thư mục gốc repository với tên `index.html`.
3. Thêm file workflow tại `.github/workflows/deploy.yml`.
4. Đẩy các thay đổi lên nhánh `main`.
5. Mở **Settings → Pages** và chọn **GitHub Actions** nếu GitHub yêu cầu cấu hình nguồn triển khai.
6. Theo dõi trạng thái tại tab **Actions**. Khi workflow hoàn tất, website sẽ được xuất bản bằng GitHub Pages.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Lưu ý về dữ liệu và bảo mật

- Dữ liệu hồ sơ được lưu trong `localStorage` của trình duyệt trên thiết bị hiện tại; dữ liệu không tự đồng bộ giữa các thiết bị hoặc trình duyệt.
- Hãy xuất bản sao lưu JSON trước khi xóa dữ liệu trình duyệt hoặc đổi thiết bị.
- Khóa mở bảng điểm được kiểm tra ở phía trình duyệt. Đây chỉ là khóa giao diện, không phải cơ chế bảo mật máy chủ; người có quyền truy cập mã nguồn có thể kiểm tra được.
- Các điểm số, vật phẩm và Công Đức/Phép là giá trị mô phỏng nội bộ của website. Website không xác minh việc thiện ngoài đời thực và không thể xác nhận công đức hay kết quả tâm linh thực tế.

## Công nghệ

- HTML
- CSS responsive
- JavaScript
- GitHub Pages và GitHub Actions

---

🪷 **TÍCH PHƯỚC CỰC LẠC · ULTIMATE 2027-2029 · An nhiên trong từng việc thiện**
