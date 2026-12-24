# Trắc nghiệm Chủ nghĩa Xã hội Khoa học (SP1035)

Trang web luyện thi trắc nghiệm môn **Chủ nghĩa xã hội khoa học (SP1035)** được đóng gói gọn trong một file HTML duy nhất. Không cần cài đặt môi trường, không cần kết nối mạng (trừ tải font chữ), mở lên là ôn thi được ngay.

## ✨ Tính năng chính

- **70 câu hỏi trắc nghiệm** chia làm 4 phần bám sát đề cương ôn tập:
  - **Phần 1:** Cách thức đánh giá môn học (10 câu)
  - **Phần 2:** Sứ mệnh lịch sử của giai cấp công nhân (20 câu)
  - **Phần 3:** Dân chủ XHCN, Nhà nước pháp quyền & Cơ cấu XH-GC (20 câu)
  - **Phần 4:** Gia đình, Dân tộc & Tôn giáo (20 câu)
- **Chấm điểm tức thì:** Chọn đáp án là biết ngay đúng/sai, kèm phần **Giải thích chi tiết** bên dưới.
- **Bộ lọc thông minh:** Lọc câu hỏi theo từng Phần, hoặc lọc theo trạng thái (*Tất cả*, *Chưa làm*, *Câu làm sai*, *Câu đã đánh dấu*).
- **Đánh dấu xem lại:** Ghi chú các câu hay nhầm lẫn (hiển thị gạch cam nổi bật ở bảng danh sách câu).
- **Trộn thứ tự & Làm lại:** Hỗ trợ xáo trộn ngẫu nhiên toàn bộ câu hỏi hoặc làm lại từng câu / làm lại từ đầu.
- **Thống kê trực quan:** Theo dõi tổng số câu đã làm, số câu đúng/sai, thanh tiến độ và tỉ lệ đúng theo từng phần.
- **Tự động lưu tiến độ:** Mọi câu trả lời và câu đánh dấu đều được lưu tự động trên `localStorage` của trình duyệt.
- **Giao diện Sáng / Tối:** Có nút chuyển đổi Dark/Light Mode ở góc trên bên phải.

## 🚀 Cách sử dụng

1. Tải file `Trac_nghiem_CNXHKH_SP1035.html` về máy tính hoặc điện thoại.
2. Nhấp đúp chuột vào file để mở trực tiếp bằng trình duyệt bất kỳ (Chrome, Edge, Safari, Firefox...).
3. Bắt đầu làm bài và ôn tập.

## ⌨️ Phím tắt hỗ trợ

| Phím | Chức năng |
| :--- | :--- |
| `A`, `B`, `C`, `D` | Chọn nhanh đáp án tương ứng |
| `←` / `→` | Chuyển sang câu trước / câu tiếp theo |
| `M` | Đánh dấu / Bỏ đánh dấu câu hỏi hiện tại |

## 🛠️ Tùy chỉnh & Thêm câu hỏi

Toàn bộ dữ liệu câu hỏi nằm trong mảng `const Q = [...]` bên trong thẻ `<script>` của file `Trac_nghiem_CNXHKH_SP1035.html`.

Để thêm câu hỏi mới, bạn chỉ cần mở file bằng trình soạn thảo (VS Code, Notepad...) và thêm một object theo định dạng sau:

```js
{
  id: "P4#21",
  part: 4,
  num: "21",
  stem: "Nội dung câu hỏi...",
  opts: [
    ["A", "Đáp án A"],
    ["B", "Đáp án B"],
    ["C", "Đáp án C"],
    ["D", "Đáp án D"]
  ],
  ans: "A",
  exp: "Giải thích chi tiết cho đáp án đúng."
}
```

## 📄 Cấu trúc thư mục

```text
.
├── Trac_nghiem_CNXHKH_SP1035.html   # Toàn bộ giao diện, logic và dữ liệu 70 câu hỏi
└── README.md                        # Tài liệu hướng dẫn sử dụng
```
