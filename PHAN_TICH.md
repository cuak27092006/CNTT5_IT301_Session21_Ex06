# Phân tích lỗi: trung bình trượt lượt tìm kiếm

Dữ liệu mẫu: `counts = [40, 55, 70, 120, 90, 60, 30, 85]` (`n = 8` giờ, chỉ số `0..7`).

## 1. Chạy tay mã hiện tại (k = 3)

Ban đầu: `total = sum(counts[:3]) = 40 + 55 + 70 = 165` (cửa sổ giờ 0..2).

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| 3 | 120 | `165 + 120 = 285` (`95.0`) | `55 + 70 + 120 = 245` (`81.7`) |
| 4 | 90 | `285 + 90 = 375` (`125.0`) | `70 + 120 + 90 = 280` (`93.3`) |
| 5 | 60 | `375 + 60 = 435` (`145.0`) | `120 + 90 + 60 = 270` (`90.0`) |
| 6 | 30 | `435 + 30 = 465` (`155.0`) | `90 + 60 + 30 = 180` (`60.0`) |
| 7 | 85 | `465 + 85 = 550` (`183.3`) | `60 + 30 + 85 = 175` (`58.3`) |

## 2. Lỗi làm tổng chỉ tăng

- Dòng làm tổng chỉ tăng nằm trong vòng lặp `for` của `window_sums`:
  ```python
  total += counts[i]
  ```
  Dòng này thiếu thao tác trừ phần tử vừa rời khỏi cửa sổ là `counts[i - k]`. Đúng phải là:
  ```python
  total += counts[i] - counts[i - k]
  ```
- Lỗi trái với **bước B3** của giải thuật: *"còn giờ kế tiếp thì cộng giờ mới và trừ giờ vừa ra khỏi cửa sổ"*.
- Ở vòng `i = 3`, giờ vừa ra khỏi cửa sổ là `counts[3 - 3] = counts[0] = 40`.

## 3. Vì sao k = 8 vẫn đúng

- Với `k = 8` và `len(counts) = 8`, tổng ban đầu `sum(counts[:8]) = 550` đúng là tổng của cả dãy.
- Vòng lặp `for i in range(8, 8):` **không chạy lần nào**, nên dòng lỗi `total += counts[i]` không bao giờ được thực thi → kết quả `[550]` và trung bình `550 / 8 = 68.75` (in `68.8`) tình cờ đúng.
- Điều này cho thấy **chỉ kiểm thử trường hợp đặc biệt không trượt cửa sổ (`k = n`) là không đủ**: cần kiểm thử nhiều giá trị `k` nhỏ hơn `n` (ví dụ `k = 1`, `k = 3`), giá trị biên (`k = n + 1`, dãy rỗng) và giá trị không hợp lệ (`k <= 0`).

## 4. k lớn hơn số giờ

- Với `k = 9` trên dãy 8 phần tử, mã hiện tại trả về `[550]` (vì `counts[:9]` trong Python cắt gọn thành toàn bộ 8 phần tử có tổng `550`, còn `range(9, 8)` không chạy). Sau đó `moving_average` chia `550 / 9 = 61.111...`, nên biểu đồ vẫn vẽ điểm `61.1`.
- Theo đặc tả (bước B1), khi `k > len(counts)`, `window_sums` phải trả về `[]` (không có cửa sổ nào).
- Trả về `[]` hợp lý hơn báo lỗi vì dữ liệu đầu vào hoàn toàn hợp lệ (chỉ là số giờ hiện có chưa đủ `k` giờ để tạo một cửa sổ), nhờ đó tầng hiển thị (`average_line`) có thể xử lý nhẹ nhàng bằng thông báo `(không đủ dữ liệu)` mà không làm gián đoạn chương trình.

## 5. k = 0

- Trong mã hiện tại, lỗi `ZeroDivisionError: division by zero` phát sinh ở hàm `moving_average` tại dòng:
  ```python
  return [total / k for total in window_sums(counts, k)]
  ```
  (lúc này `window_sums(counts, 0)` không kiểm tra nên trả `[0]`, rồi `0 / 0` gây lỗi chia cho 0).
- Nên kiểm tra `if k <= 0: raise ValueError("k phải lớn hơn 0")` **ngay trong `window_sums`** vì `k <= 0` là đầu vào sai nghĩa ngay từ tầng tính toán cửa sổ (kích thước cửa sổ không thể bằng 0 hay âm). Chặn sớm ở `window_sums` giúp mọi nơi gọi trực tiếp `window_sums` lẫn `moving_average` đều nhận cùng một lỗi rõ nghĩa, đúng đặc tả.

## 6. Chạy tay sau khi sửa (k = 3)

Ban đầu: `total = 40 + 55 + 70 = 165` (giờ 0, 1, 2) → TB `165 / 3 = 55.0`.

- `i = 3`: `165 + counts[3] - counts[0] = 165 + 120 - 40 = 245` (giờ 1, 2, 3) → TB `81.7`
- `i = 4`: `245 + counts[4] - counts[1] = 245 + 90 - 55 = 280` (giờ 2, 3, 4) → TB `93.3`
- `i = 5`: `280 + counts[5] - counts[2] = 280 + 60 - 70 = 270` (giờ 3, 4, 5) → TB `90.0`
- `i = 6`: `270 + counts[6] - counts[3] = 270 + 30 - 120 = 180` (giờ 4, 5, 6) → TB `60.0`
- `i = 7`: `180 + counts[7] - counts[4] = 180 + 85 - 90 = 175` (giờ 5, 6, 7) → TB `58.3`

Sáu tổng: `[165, 245, 280, 270, 180, 175]`.
Trung bình 3 giờ **cao nhất là `93.3`** (chính xác `280/3 = 93.333...`), rơi vào **ba giờ 2, 3, 4** (lượt tìm kiếm lần lượt là `70, 120, 90`).

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` giờ và `k = 50.000`: có `n - k + 1 = 150.001` cửa sổ.

- **Cách tính lại từ đầu (`sum(counts[i:i + k])` cho từng cửa sổ):**
  - Mỗi cửa sổ tốn ~`50.000` phép cộng (chính xác `49.999` phép cộng nhị phân, hoặc `50.000` nếu khởi tạo tổng từ `0`).
  - Tổng: `150.001 × 50.000 = 7.500.050.000` (**~7,5 tỷ phép cộng**; nếu tính `k - 1` là `7.499.899.999`).
  - Độ phức tạp thời gian: $O((n - k + 1) \cdot k)$ (trường hợp xấu nhất $O(n^2)$ khi $k \approx n / 2$).
- **Kỹ thuật cửa sổ trượt:**
  - Cửa sổ đầu tiên: `50.000` phép cộng (hoặc `49.999`).
  - `150.000` bước trượt sau: mỗi bước đúng `1` phép cộng + `1` phép trừ → `150.000` phép cộng + `150.000` phép trừ.
  - Tổng cộng: **`200.000` phép cộng + `150.000` phép trừ = `350.000` phép toán** (nhanh hơn khoảng **21.400 lần**).
  - Độ phức tạp thời gian: $O(n)$ (không phụ thuộc `k`). Bộ nhớ phụ cho mảng kết quả là $O(n - k + 1)$, phần trạng thái trượt chỉ dùng $O(1)$.

## 8. Bộ dữ liệu thử

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]` (`n = 8`):

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `counts, k = 1` | `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` | `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` |
| `counts, k = n = 8` | `TB 8 giờ: 68.8` | `TB 8 giờ: 68.8` |
| `counts, k = n + 1 = 9` | `TB 9 giờ: (không đủ dữ liệu)` (`window_sums` → `[]`) | `TB 9 giờ: (không đủ dữ liệu)` (`window_sums` → `[]`) |
| `[], k = 3` (dãy rỗng) | `TB 3 giờ: (không đủ dữ liệu)` (`window_sums` → `[]`) | `TB 3 giờ: (không đủ dữ liệu)` (`window_sums` → `[]`) |
| `counts, k = 0` | Báo `ValueError("k phải lớn hơn 0")` → `Lỗi: k phải lớn hơn 0` | Báo `ValueError("k phải lớn hơn 0")` → `Lỗi: k phải lớn hơn 0` |
