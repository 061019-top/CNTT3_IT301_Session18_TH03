# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem lịch theo tiêu chí** | Tiêu chí `text` (`str`: `"1"`, `"2"`, `"3"`, không phân biệt khoảng trắng hai đầu) | Danh sách **mới** tất cả suất chiếu theo thứ tự đã chọn (dạng `<stt>. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế`), giữ nguyên danh sách `shows` gốc (Bẫy 1, 2, 3) | Nhập ngoài `"1"`, `"2"`, `"3"` (ví dụ `"5"`, `"0"`, `""`, `"giờ"`): `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| **2. Đặt vé** | Mã suất `code` (`str`, không phân biệt hoa thường) và số vé `seats_text` (`str` chứa số nguyên từ `1` đến số ghế trống hiện có) | Trừ số ghế trống của suất tương ứng và in: `Đã đặt vé suất <mã>, còn <n> ghế` | - Mã không tồn tại: `Lỗi: Không có suất <MÃ>`<br>- Suất có `0` ghế trống (Bẫy 4): `Lỗi: Suất <mã> đã hết vé`<br>- Số vé `<= 0`, `> ghế trống`, số thực hoặc chuỗi rỗng/chữ: `Lỗi: Số vé phải từ 1 đến <ghế trống>` |
| **3. Xem suất còn vé** | Không cần nhập thêm | Lọc các suất có `ghế trống > 0`, sắp xếp theo tiêu chí `"1"` (giờ tăng, cùng giờ phòng tăng) và in từng dòng; suất đã về `0` ghế không xuất hiện (Bẫy 4) | Nếu mọi suất đều hết vé: `Không còn suất nào có vé.` |
| **4. Thoát** | Chọn `"4"` | In `Tạm biệt!` và kết thúc vòng lặp chương trình | Nhập lựa chọn menu chính ngoài `"1"`–`"4"`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

```text
Khởi tạo shows = make_shows()   # giữ nguyên thứ tự lên lịch gốc

LẶP VÔ HẠN:
    In menu chính (1–4)
    Đọc choice = input("Chọn chức năng (1-4): ").strip()

    NẾU choice == "1":
        In menu phụ (1. Theo giờ chiếu / 2. Nhiều ghế trống nhất / 3. Theo tên phim)
        Đọc criterion = input("Chọn tiêu chí (1-3): ")
        THỬ:
            rows = sort_shows(shows, criterion)   # trả list mới bằng sorted(...)
            In danh sách rows bằng show_rows(rows)
        NẾU ValueError e:
            In "Lỗi: " + e

    NGƯỢC LẠI NẾU choice == "2":
        Đọc code = input("Mã suất: ")
        Đọc seats_text = input("Số vé: ")
        THỬ:
            (booked_code, remaining) = book(shows, code, seats_text)
            In f"Đã đặt vé suất {booked_code}, còn {remaining} ghế"
        NẾU ValueError e:
            In "Lỗi: " + e

    NGƯỢC LẠI NẾU choice == "3":
        rows = still_open(shows)   # lọc ghế > 0 rồi sort_shows(..., "1")
        NẾU rows rỗng: In "Không còn suất nào có vé."
        NGƯỢC LẠI: In danh sách rows bằng show_rows(rows)

    NGƯỢC LẠI NẾU choice == "4":
        In "Tạm biệt!"
        THOÁT VÒNG LẶP

    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Mỗi phần tử suất chiếu có dạng `show = [mã, phim, giờ, phòng, ghế_trống]` (chỉ số `0, 1, 2, 3, 4`).

- **Khóa tuple cho từng tiêu chí:**
  - Tiêu chí `"1"` (giờ tăng, cùng giờ phòng tăng): `(show[2], show[3])` — tức `(giờ, phòng)`.
  - Tiêu chí `"2"` (ghế trống giảm, cùng ghế giờ tăng, rồi phòng tăng): `(-show[4], show[2], show[3])` — tức `(-ghế_trống, giờ, phòng)`.
  - Tiêu chí `"3"` (tên phim A-Z, cùng phim giờ tăng): `(show[1], show[2])` — tức `(phim, giờ)`.

- **Cách Python so sánh hai tuple (thứ tự từ điển - lexicographical order):**
  Khi so sánh hai tuple `(a0, a1, a2)` và `(b0, b1, b2)`:
  1. Python so sánh phần tử đầu tiên `a0` và `b0`. Nếu `a0 != b0`, phần tử nào nhỏ hơn thì tuple đó đứng trước (kết luận ngay, không xét tiếp).
  2. Nếu `a0 == b0`, Python tiếp tục so sánh cặp kế tiếp `a1` và `b1` (tiêu chí phụ thứ nhất).
  3. Nếu `a1 == b1`, Python tiếp tục so sánh `a2` và `b2` (tiêu chí phụ thứ hai).
  4. Chuỗi giờ `"HH:MM"` định dạng đủ 2 chữ số (ví dụ `"09:15"`, `"19:30"`) nên so sánh chuỗi tăng dần trùng khớp hoàn toàn với thứ tự thời gian sớm đến muộn; phòng là số nguyên nên so sánh trực tiếp; số ghế đổi dấu `-show[4]` nên số ghế càng nhiều thì `-show[4]` càng âm (càng nhỏ) và được xếp lên trước.

- **Chạy tay tiêu chí 2 trên 6 suất mẫu `make_shows()`:**

| Suất gốc | Dữ liệu `[mã, phim, giờ, phòng, ghế]` | Khóa `(-ghế, giờ, phòng)` |
|---|---|---|
| `S01` | `["S01", "Lật Mặt 8", "19:30", 3, 42]` | `(-42, "19:30", 3)` |
| `S02` | `["S02", "Doraemon", "09:15", 1, 120]` | `(-120, "09:15", 1)` |
| `S03` | `["S03", "Lật Mặt 8", "09:15", 2, 42]` | `(-42, "09:15", 2)` |
| `S04` | `["S04", "Mai", "21:50", 1, 0]` | `(0, "21:50", 1)` |
| `S05` | `["S05", "Doraemon", "14:00", 2, 80]` | `(-80, "14:00", 2)` |
| `S06` | `["S06", "Mai", "19:30", 1, 42]` | `(-42, "19:30", 1)` |

Sắp xếp tăng dần các khóa tuple trên:
1. `(-120, "09:15", 1)` → **`S02`**
2. `(-80, "14:00", 2)` → **`S05`**
3. Trong ba suất có phần tử đầu `-42`, so phần tử thứ hai (giờ): `"09:15" < "19:30"` → **`S03`**
4. Hai suất còn lại cùng `-42` và cùng giờ `"19:30"`, so phần tử thứ ba (phòng): `1 < 3` → **`S06`** rồi tới **`S01`**
5. `(0, "21:50", 1)` → **`S04`**

Thứ tự kết quả tiêu chí 2: `S02 → S05 → S03 → S06 → S01 → S04`.

## 4. Vì sao reverse=True sai

Nếu dùng khóa `(ghế_trống, giờ, phòng)` cùng `reverse=True`, cờ `reverse=True` đảo ngược **toàn bộ** phép so sánh trên cả 3 thành phần của tuple (không chỉ riêng `ghế_trống`, mà đảo luôn cả `giờ` và `phòng` từ tăng dần thành giảm dần):

- `S02` `(120, "09:15", 1)` và `S05` `(80, "14:00", 2)` vẫn đứng đầu.
- Ở nhóm cùng `42` ghế trống, khi đảo ngược hoàn toàn:
  - `S01` `(42, "19:30", 3)` lớn nhất nên bị đẩy lên trước,
  - rồi tới `S06` `(42, "19:30", 1)`,
  - cuối cùng mới tới `S03` `(42, "09:15", 2)`.
- Kết quả sai cụ thể là: **`['S02', 'S05', 'S01', 'S06', 'S03', 'S04']`** (nhóm 42 ghế bị ngược hoàn toàn: suất tối `19:30` phòng `3` lại hiện trước suất sáng `09:15`, trái với yêu cầu đúng `['S02', 'S05', 'S03', 'S06', 'S01', 'S04']`).

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows(shows, criterion)` với $n$ suất chiếu:**
  - **Thời gian:** $O(n \log n)$ vì gọi `sorted()` một lần (sử dụng thuật toán Timsort trong Python; tốt nhất $O(n)$ khi dữ liệu gần như đã có thứ tự, trung bình và xấu nhất $O(n \log n)$). Với $n = 20.000$, chỉ tốn vài chục mili-giây, dễ dàng đạt dưới 2 giây.
  - **Bộ nhớ phụ:** $O(n)$ để tạo danh sách mới chứa $n$ phần tử, các tuple khóa tạm khi sắp xếp và bộ nhớ tạm của Timsort.
- **Vì sao `sorted()` trả về list mới còn `list.sort()` trả về `None`:**
  - `sorted(iterable, ...)` là hàm dựng sẵn nhận bất kỳ đối tượng khả duyệt nào (list, tuple, set, dict...), không làm biến đổi dữ liệu đầu vào mà tạo và trả về một `list` **mới** đã sắp xếp — nhờ đó bảo toàn hoàn toàn thứ tự lên lịch gốc của `shows` (Bẫy 3).
  - `list.sort(...)` là phương thức chỉ có trên `list`, sắp xếp **tại chỗ (in-place)** trực tiếp trên danh sách đang có (làm mất thứ tự ban đầu của `shows`). Theo quy ước thiết kế của Python cho các phương thức thay đổi trạng thái tại chỗ, `list.sort()` trả về `None` để nhắc lập trình viên rằng danh sách gốc vừa bị sửa trực tiếp chứ không phải tạo bản sao mới.
