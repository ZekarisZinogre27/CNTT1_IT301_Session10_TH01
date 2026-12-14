# Phân tích và thiết kế: soạn tin Zalo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem tin nhắn | Không có | Tin nhắn: <nội dung> | Chưa có từ nào: nội dung là (trống) |
| 2. Gõ một từ | Một từ (str), 1 đến 20 ký tự, không chứa khoảng trắng | Tin nhắn: <nội dung> | Lỗi: Mỗi lần gõ một từ, 1 đến 20 ký tự |
| 3. Xóa từ cuối | Không có | Đã xóa "<từ>". Tin nhắn: <nội dung> | Lỗi: Tin nhắn đang trống |
| 4. Hoàn tác | Không có | Đã hoàn tác (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung> | Lỗi: Không có thao tác để hoàn tác |
| 5. Làm lại | Không có | Đã làm lại (<gõ/xóa> "<từ>"). Tin nhắn: <nội dung> | Lỗi: Không có thao tác để làm lại |
| 6. Thoát | Không có | Đã lưu bản nháp. Tạm biệt! | Không có |
| Chọn menu | Lựa chọn (str) từ "1" đến "6" | Chạy chức năng tương ứng | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6. |

## 2. Luồng chương trình

Tạo tin mẫu "Chào anh Hùng" -> lặp: in menu, đọc lựa chọn, gọi hàm, in kết quả hoặc lỗi -> chọn 6 thì thoát.

## 3. Hai ngăn xếp sau từng thao tác

| Thao tác | Tin nhắn | Ngăn xếp hoàn tác (đáy -> đỉnh) | Ngăn xếp làm lại (đáy -> đỉnh) |
|---|---|---|---|
| Tin mẫu | Chào anh Hùng | [gõ Chào, gõ anh, gõ Hùng] | [] |
| Xóa từ cuối | Chào anh | [gõ Chào, gõ anh, gõ Hùng, xóa Hùng] | [] |
| Hoàn tác | Chào anh Hùng | [gõ Chào, gõ anh, gõ Hùng] | [xóa Hùng] |
| Làm lại | Chào anh | [gõ Chào, gõ anh, gõ Hùng, xóa Hùng] | [] |
| Hoàn tác | Chào anh Hùng | [gõ Chào, gõ anh, gõ Hùng] | [xóa Hùng] |
| Gõ ơi | Chào anh Hùng ơi | [gõ Chào, gõ anh, gõ Hùng, gõ ơi] | [] |

## 4. Đỉnh ở cuối hay ở đầu list

Chọn cuối list: append/pop là O(1). Ở đầu list, insert(0)/pop(0) phải dời phần tử nên tốn O(n).
