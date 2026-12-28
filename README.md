# 🪷 Tích Phước Cực Lạc

Website tự ghi nhận việc thiện, việc cần tránh, theo dõi điểm Phước Đức và Công Đức/Phép. Giao diện được tối ưu cho điện thoại Android và iOS.

## Tính năng

- Danh sách việc thiện và việc cần tránh, có tìm kiếm và ghi nhận theo từng mục.
- Mỗi mục có thể được ghi nhận tối đa 100 lần trên từng hồ sơ.
- Hồ sơ cá nhân riêng, lưu tiến độ và số dư trên trình duyệt.
- Bảng điểm cao nhất có khóa truy cập ở phía trình duyệt.
- Chỉnh sửa tên hồ sơ, Công Phước và Phước Đức.
- Cộng/trừ Phước Đức cho hồ sơ; số dư có thể âm.
- Quy đổi hiển thị: 1.000 Phước Đức = 1 Công Đức/Phép.
- Shop vật phẩm, nhật ký giao dịch, quà tặng và vòng quay mỗi ngày.
- Sao lưu và khôi phục dữ liệu JSON.
- Giao diện responsive cho Android Chrome và iOS Safari.

### Mục việc cần tránh mới

Đã thêm mục **“Chơi Mang Tiếng - Cả Trái Đất Điều Nghe Thấy”** với mô tả về việc nhái hoặc lặp lại lời nói, câu chuyện của người khác, hoặc tự nói theo ý mình khiến câu chuyện bị lan truyền hay gây mang tiếng.

Mức trừ được khai báo trong mã nguồn là `-9999999999999999999999`. JavaScript `Number` không thể biểu diễn chính xác mọi số nguyên lớn như vậy; giá trị khi tính toán có thể được làm tròn. Không dùng điểm mô phỏng này như một khoản tiền hay nghĩa vụ thực tế.

## Triển khai GitHub Pages

1. Đặt file website chính `index.html` tại thư mục gốc repository.
2. Đặt `README.md` tại thư mục gốc.
3. Đặt workflow tại `.github/workflows/deploy.yml`.
4. Đẩy các thay đổi lên nhánh `main`.
5. Trong GitHub, mở **Settings → Pages** và chọn **GitHub Actions** nếu cần.
6. Theo dõi quá trình xuất bản tại tab **Actions**.

## Cấu trúc repository

```text
.
├── index.html
├── README.md
└── .github/
    └── workflows/
        └── deploy.yml
```

## Dữ liệu và bảo mật

- Dữ liệu được lưu trong `localStorage` của trình duyệt trên thiết bị hiện tại; không tự đồng bộ giữa các thiết bị.
- Hãy xuất JSON dự phòng trước khi xóa dữ liệu trình duyệt hoặc đổi thiết bị.
- Khóa bảng điểm được kiểm tra ở phía trình duyệt, không phải bảo mật máy chủ.
- Website là công cụ tự ghi nhật ký và nhắc nhở. Website không thể xác minh hành động ngoài đời hoặc xác nhận công đức, phước đức hay kết quả tâm linh.
- Điểm số, vật phẩm và Phép là giá trị mô phỏng nội bộ, không đại diện cho tiền thật hoặc giá trị tâm linh được xác nhận.

## Công nghệ

HTML, CSS responsive, JavaScript và GitHub Pages Actions.

---

🪷 **TÍCH PHƯỚC CỰC LẠC · ULTIMATE 2027-2029 · An nhiên trong từng việc thiện**
