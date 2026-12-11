# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức | Đầu vào | Trả về / tác dụng | Trong các bẫy |
|---|---|---|---|
| `RecentlyViewed(limit)` | `limit` (`int >= 1`) | Khởi tạo `deque(maxlen=limit)` rỗng | Bẫy 5: `0`, `-1`, `2.5`, `"3"`, `True` báo `ValueError("Giới hạn phải là số nguyên dương")` |
| `view(product)` | `product` (`str`) | Chuẩn hóa (`.strip().upper()`), bỏ bản cũ nếu trùng rồi đẩy vào đầu trái | Bẫy 1: đưa lên đầu không trùng; Bẫy 2: `"sp01"` và `" SP01 "` gộp thành `"SP01"`, `"   "`/`""` bị bỏ qua; Bẫy 3: `limit=1` luôn chỉ giữ 1 mã mới nhất |
| `items()` | Không có tham số | `list[str]` theo thứ tự mới nhất trước | Khi rỗng trả `[]` |
| `set_limit(limit)`, `clear()` | `limit` (`int >= 1`) / không có tham số | `set_limit` đổi giới hạn (giảm thì giữ `limit` mã mới nhất, tăng giữ nguyên để thêm tiếp); `clear` làm rỗng lịch sử và giữ nguyên `maxlen` | Bẫy 4/5: đổi sang giới hạn sai báo `ValueError` và **giữ nguyên** danh sách hiện có |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- Chọn **đầu bên trái** (`appendleft`) của `deque` làm vị trí **mới nhất**, nên đầu bên phải là **cũ nhất**.
- Khi `deque(maxlen=N)` đã đầy và gọi `appendleft(code)`, Python tự động đẩy và loại bỏ phần tử ở **đầu đối diện (bên phải)** — đúng là sản phẩm cũ nhất cần bỏ. Nếu thêm nhầm bằng `append()` trong khi đầu trái là mới nhất thì `maxlen` sẽ loại nhầm sản phẩm mới nhất ở bên trái.

## 3. Các bước của view; chạy tay

Khi sản phẩm đã chuẩn hóa (`code` khác rỗng):
1. Kiểm tra nếu `code in self._items` thì gọi `self._items.remove(code)` để gỡ bản cũ ở vị trí hiện tại.
2. Gọi `self._items.appendleft(code)` để đưa `code` lên đầu bên trái (nếu chưa có và đang đầy thì `maxlen` tự bỏ phần tử cũ nhất bên phải).

Chạy tay ví dụ mục 2.3 với `limit = 3`:

| Lượt xem | Mã sau chuẩn hóa | Thao tác trên `deque` | Danh sách `items()` sau lượt |
|---|---|---|---|
| `"SP01"` | `"SP01"` | Chưa có $\rightarrow$ `appendleft("SP01")` | `['SP01']` |
| `"sp02"` | `"SP02"` | Chưa có $\rightarrow$ `appendleft("SP02")` | `['SP02', 'SP01']` |
| `" SP03 "` | `"SP03"` | Chưa có $\rightarrow$ `appendleft("SP03")` | `['SP03', 'SP02', 'SP01']` |
| `"SP04"` | `"SP04"` | Chưa có, đầy 3 $\rightarrow$ `appendleft("SP04")` (tự bỏ `"SP01"` bên phải) | `['SP04', 'SP03', 'SP02']` |
| `"SP02"` | `"SP02"` | Đã có $\rightarrow$ `remove("SP02")` rồi `appendleft("SP02")` | `['SP02', 'SP04', 'SP03']` |

## 4. set_limit

- Thuộc tính `maxlen` của `collections.deque` chỉ đọc (không gán trực tiếp lại được sau khi khởi tạo).
- Vì vậy `set_limit(limit)` kiểm tra `type(limit) is int and limit >= 1` trước, sau đó tạo một `new_items = deque(maxlen=limit)` và duyệt `self._items` từ trái sang phải (tức từ mới nhất đến cũ nhất), `append` tối đa `limit` phần tử đầu tiên rồi gán `self._items = new_items`. Lưu ý không dùng trực tiếp `deque(self._items, maxlen=limit)` vì khi thu nhỏ giới hạn, hàm tạo đó sẽ `append` hết phần tử cũ và vô tình loại nhầm các mã mới nhất ở bên trái.

## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| `RecentlyViewed(3)` xem `A, B, C, D` | `['D', 'C', 'B']` | `['D', 'C', 'B']` |
| `RecentlyViewed(3)` xem `A, B, C, A` (Bẫy 1) | `['A', 'C', 'B']` | `['A', 'C', 'B']` |
| `RecentlyViewed(3)` xem `"sp01", " SP01 ", "   ", ""` (Bẫy 2) | `['SP01']` | `['SP01']` |
| `RecentlyViewed(1)` xem `"A"`, rồi `"B"` (Bẫy 3) | `['B']` | `['B']` |
| `RecentlyViewed(4)` xem `A,B,C,D` $\rightarrow$ `set_limit(2)` $\rightarrow$ `set_limit(3)` xem `E,F` (Bẫy 4) | Sau giảm: `['D', 'C']`; sau tăng+xem: `['F', 'E', 'D']` | `['D', 'C']`; `['F', 'E', 'D']` |
| `RecentlyViewed(0)` / `set_limit(0)` / `200.000` lượt với `limit=20` (Bẫy 5) | Báo `ValueError`; `200.000` lượt ra `['SP49', 'SP48']` `< 2s` | Báo `ValueError`; đạt `['SP49', 'SP48']` dưới `2s` |

## 6. Độ phức tạp

- **Kiểm tra "sản phẩm đã có" trên `deque`:** Phép kiểm tra `code in self._items` và `remove(code)` duyệt tối đa **$N$ phép so sánh** ($N$ là `limit`). Với `limit = 20`, `200.000` lượt xem chỉ tốn tối đa khoảng $200.000 \times 20 = 4.000.000$ phép so sánh ngắn nên hoàn thành rất nhanh trong dưới 2 giây.
- **So với `list` và `insert(0, ...)`:** Nếu dùng `list`, mỗi lần thêm mới ở đầu `insert(0, code)` hay xóa `pop(0)` đều phải **dịch chuyển toàn bộ $N$ phần tử** trong bộ nhớ, tốn $O(N)$ kể cả khi sản phẩm chưa tồn tại. Với `deque`, thao tác thêm/bỏ ở hai đầu (`appendleft`, `pop` tự động của `maxlen`) chỉ tốn **$O(1)$**.
- **Big-O thời gian theo $N$ (`limit`):**
  - `view(product)`: **$O(N)$** (do kiểm tra trùng và `remove`; thực tế khi $N$ nhỏ và cố định như `20` thì chi phí gần như hằng số $O(1)$).
  - `items()`: **$O(N)$** (chép $N$ mã sang list trả về).
  - `set_limit(limit)`: **$O(\min(N_{\text{cũ}}, N_{\text{mới}})) = O(N)$**.
  - `clear()`: **$O(N)$**.
