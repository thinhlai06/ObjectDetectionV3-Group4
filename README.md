# README - Dự án Object Detection (Group 4)

## 1. Đầu bài
**Cung cấp API và sử dụng API từ các nguồn khác.**

## 2. Giới thiệu dự án
Dự án **Object Detection** được xây dựng nhằm phát hiện và nhận diện đối tượng trong ảnh, đồng thời triển khai API để các hệ thống khác có thể gọi và sử dụng kết quả nhận diện.

Ngoài API nội bộ của nhóm, dự án cũng định hướng tích hợp và sử dụng API từ các nguồn bên ngoài để mở rộng khả năng xử lý và kết nối dữ liệu.

## 3. Thành viên nhóm và vai trò

| STT | Họ và tên | Mã sinh viên | Vai trò |
|---|---|---|---|
| 1 | Lại Văn Thịnh | DTC245340002 | Cung cấp API cho dự án(Web app API) |
| 2 | Nguyễn Văn Tuân | DTC235180186 | Huấn luyện mô hình object detection với YOLOv8n để gọi/ trả về ảnh qua API từ ASP .NET qua model nhận diện |
| 3 | Trần Thùy Duyên | DTC235210012 | Sử dụng API bên ngoài cho dự án( Roboflow API) |
| 4 | Lưu Hồng Sơn | DTC235210050 | Sử dụng API bên ngoài cho dự án (Fruityvice API) |

## 4. Công nghệ sử dụng
- C#
- .NET
- API

## 5. Cấu trúc chính của dự án
- `Object-Detection.Api/`: Dự án API
- `train/`: Dữ liệu huấn luyện
- `test/`: Dữ liệu kiểm thử
- `model/`: Mô hình đã lưu

## 6. Hướng dẫn chạy nhanh
1. Mở solution `Object-Detection.sln` bằng Visual Studio.
2. Build toàn bộ solution.
3. Chạy project API trong thư mục `Object-Detection.Api`.
