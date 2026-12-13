# Tìm kiếm tuyến tính trong mảng một chiều (Linear Search) – Cách 2: viết kiểu for từ A đến Z

## Thông tin bài tập
- **Trường:** UIT – Đại học Công nghệ Thông tin.
- **Học kỳ:** HK1.
- **Môn học:** Nhập môn lập trình.
- **Ngày thực hành:** 09/12/2026.
- **Ngôn ngữ:** C.

## Yêu cầu bài toán
- Nhập và xuất mảng một chiều gồm n phần tử.
- Nhập giá trị x cần tìm.
- Sử dụng vòng lặp for để tìm kiếm phần tử.
- Nếu tìm thấy, xuất chỉ số xuất hiện đầu tiên của x.
- Nếu không tìm thấy, thông báo "Khong co".

## Kiến thức áp dụng
- Mảng một chiều (Array).
- Vòng lặp `for`.
- Câu lệnh điều kiện `if...else`.
- Biến cờ `bool` (`true`, `false`).
- Câu lệnh `break`.
- Phạm vi biến (Variable Scope).
- Thuật toán tìm kiếm tuyến tính (Linear Search).

## Thuật toán tìm kiếm tuyến tính

```c
for (i = 0; i < n; i++)
{
    if (a[i] == x)
    {
        timthay = true;
        break;
    }
}
```

## Độ phức tạp thuật toán tìm kiếm
- Trường hợp tốt nhất: O(1).
- Trường hợp trung bình: O(n).
- Trường hợp xấu nhất: O(n).

## Lưu ý
- Sử dụng `break` để thoát vòng lặp ngay khi tìm thấy.
- Sử dụng `for (i = 0; ...)` thay vì `for (int i = 0; ...)` để tránh lỗi che khuất biến (Variable Shadowing).
- Cần kiểm tra giới hạn số lượng phần tử từ 1 đến 100.
