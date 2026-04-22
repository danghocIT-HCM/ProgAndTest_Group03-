# 🎓 EduMS v3 — Hệ thống Quản lý Sinh viên (MySQL + Docker)

---

## ⚡ Chạy với Docker (khuyến nghị)

### Yêu cầu
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) đã được cài đặt

### Khởi động
```bash
docker compose up --build
```

Sau khi build xong, truy cập: **http://localhost:5000**

### Dừng hệ thống
```bash
docker compose down
```

### Xóa toàn bộ dữ liệu (reset database)
```bash
docker compose down -v
```

---

## 👤 Tài khoản demo

| Vai trò | Email | Mật khẩu |
|---------|-------|-----------|
| Admin | admin@edums.edu | admin123 |
| Giảng viên | teacher1@edums.edu | teacher123 |
| Giảng viên | teacher2@edums.edu | teacher123 |
| Sinh viên | student1@edums.edu | student123 |
| Sinh viên | student2@edums.edu | student123 |
| Sinh viên | student3@edums.edu | student123 |

---

## 📁 Cấu trúc dự án

```
edums/
├── Dockerfile
├── docker-compose.yml
├── README.md
└── backend/
    ├── app.py              # Flask API + serve frontend
    ├── config.py           # Cấu hình DB từ env vars
    ├── requirements.txt
    └── frontend/
        ├── index.html      # Trang đăng nhập / đăng ký
        ├── css/
        │   └── style.css
        ├── js/
        │   └── app.js
        └── pages/
            ├── student.html
            ├── teacher.html
            └── admin.html
```

---

## ✅ Tính năng

### Sinh viên
- Dashboard với GPA, số môn đăng ký, thống kê điểm
- Duyệt & đăng ký môn học (kiểm tra sĩ số, trùng lặp)
- Hủy đăng ký môn học
- Xem bảng điểm & GPA tích lũy + tổng tín chỉ
- Cập nhật hồ sơ cá nhân & đổi mật khẩu

### Giảng viên
- Xem danh sách môn học được phân công
- Nhập/cập nhật điểm từng sinh viên
- Cập nhật hồ sơ cá nhân

### Quản trị viên (Admin)
- Dashboard tổng quan
- CRUD Sinh viên, Giảng viên, Môn học
- Quản lý đăng ký môn học

---

## 🗄️ Cấu trúc Database (MySQL)

```sql
users         (id, full_name, email, password, role, phone, address, created_at)
courses       (id, code, name, description, credits, max_students, teacher_id, semester)
enrollments   (id, student_id, course_id, enrolled_at, status)
grades        (id, student_id, course_id, grade, letter_grade, updated_at)
```
