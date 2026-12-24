# Trả lời bài N1

## 1. Số dòng của danh sách điều hướng và danh sách nhãn

- **Ở bề rộng 390 px:**
  - Danh sách điều hướng (`.site-nav ul`): **2 dòng** (dòng 1 có 3 liên kết, dòng 2 có 1 liên kết).
  - Danh sách nhãn giống hoa (`.variety-list`): **7 dòng** (dòng 1 có 2 nhãn, 6 dòng sau mỗi dòng 1 nhãn).
- **Ở bề rộng 1280 px:**
  - Danh sách điều hướng (`.site-nav ul`): **1 dòng** (cả 4 liên kết nằm trên cùng 1 hàng).
  - Danh sách nhãn giống hoa (`.variety-list`): **2 dòng** (dòng 1 có 6 nhãn, dòng 2 có 2 nhãn).

## 2. Vì sao danh sách nhãn lúc đầu làm trang cuộn ngang

Vì `.variety-list` sử dụng `display: flex` nhưng thiếu `flex-wrap: wrap` (mặc định `flex-wrap: nowrap`), nên cả 8 nhãn bị ép nằm trên một hàng ngang duy nhất và tràn khỏi bề rộng màn hình, làm trang bị cuộn ngang.
