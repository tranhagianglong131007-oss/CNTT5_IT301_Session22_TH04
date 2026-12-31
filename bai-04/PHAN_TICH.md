# Phân tích và thiết kế: nhập lô mã đơn Ahamove

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem mã đã nhập | "1" (str) | `<stt>. <mã>` và `Có <n> mã` | Sai menu: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| 2. Kiểm tra lô | "2" + chuỗi lô (str) | `Lô <n> mã: không có mã lặp` hoặc `Lô <n> mã: mã thứ <j> lặp lại mã thứ <i> (<mã>)` | Bẫy 1: chuẩn hóa trước khi so. Bẫy 2: báo lần lặp đầu tiên. Bẫy 4: `Lỗi: Lô không có mã nào` hoặc `Lỗi: Mã đơn không hợp lệ: <chuỗi>` |
| 3. Nhập lô | "3" + chuỗi lô (str) | `Đã nhập <a> mã, bỏ <b> mã trùng` (+ `Mã bị bỏ: ...` nếu b > 0) | Bẫy 1, 3: chuẩn hóa, bỏ trùng hệ thống và trùng trong lô theo thứ tự gặp. Bẫy 4: lô lỗi thì không nhập mã nào |
| 4. Tra một mã | "4" + mã đơn (str) | `Mã <mã> ở vị trí <i>` hoặc `Chưa có mã <mã>` | Bẫy 1: chuẩn hóa trước khi tra. Bẫy 4: `Lỗi: Mã đơn không hợp lệ: <chuỗi>`. Bẫy 5: tra bằng dict |
| 5. Thoát | "5" (str) | `Hệ thống có <n> mã. Tạm biệt!` | Không dừng vì lỗi ở các bước trước |

## 2. Luồng chương trình

1. Khởi tạo `stock = make_stock()`, `known = set(stock)`, `positions = {mã: stt}` (từ 1).
2. Lặp menu 1-5:
   - 1: Duyệt `stock`, in `<stt>. <mã>` và tổng số mã.
   - 2: `parse_batch` (bắt `ValueError` in `Lỗi: ...`) -> `first_duplicate` -> in kết quả.
   - 3: `parse_batch` (lỗi thì bỏ qua cả lô) -> `import_batch` -> cập nhật `positions` cho mã mới -> in số mã thêm/bỏ.
   - 4: `position_of` (bắt `ValueError` in `Lỗi: ...`) -> in vị trí hoặc báo chưa có.
   - 5: In tổng số mã, thoát vòng lặp. Khác 1-5: báo lựa chọn không hợp lệ.

## 3. Các bước, lưu đồ của first_duplicate; chạy tay

Các bước:
- B1: Tạo `seen = {}`.
- B2: Duyệt `(index, code)` trong `codes` từ 1.
- B3: Nếu `code in seen` thì trả `(seen[code], index)` (dừng ngay); ngược lại gán `seen[code] = index`.
- B4: Hết vòng lặp thì trả `None`.

```mermaid
flowchart TD
    A["seen = {}"] --> B["Duyệt (index, code) từ 1"]
    B --> C{"code in seen?"}
    C -- Có --> D["Trả (seen[code], index)"]
    C -- Không --> E["seen[code] = index"]
    E --> B
    B -. Hết lô .-> F["Trả None"]
```

Chạy tay lô `AH000201, AH000202, AH000203, AH000202, AH000201`:

| Mã thứ | Mã | Đã gặp chưa? | Từ điển sau bước |
|---|---|---|---|
| 1 | AH000201 | Chưa | {AH000201: 1} |
| 2 | AH000202 | Chưa | {AH000201: 1, AH000202: 2} |
| 3 | AH000203 | Chưa | {AH000201: 1, AH000202: 2, AH000203: 3} |
| 4 | AH000202 | Có (vị trí 2) | Dừng, trả (2, 4) |

## 4. Ba cấu trúc dữ liệu song song

- `stock` (list): Lưu mã đúng thứ tự nhập (chức năng 1); thêm vào cuối trong `import_batch`.
- `known` (set): Kiểm tra nhanh mã đã có chưa (chức năng 3); cập nhật cùng lúc với `stock` trong `import_batch`.
- `positions` (dict): Tra vị trí theo mã (chức năng 4, không duyệt list); cập nhật sau `import_batch` cho các mã mới.

## 5. Số phép so và Big-O

Với lô 200.000 mã không lặp, bản cũ tốn $\frac{200.000 \times 199.999}{2} = 19.999.900.000$ phép so.

| Thao tác | Cách cũ (list) | Cách mới (dict / set) |
|---|---|---|
| Kiểm tra lô | O(n²) | O(n) |
| Nhập lô | O(n · (m + n)) | O(n) |
| Tra một mã | O(m) | O(1) |
