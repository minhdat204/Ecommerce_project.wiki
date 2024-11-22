# Quy tắc đóng góp code

## 🌿 Branches
- `main`: Production code
- `develop`: Development code
- `feature/tên-bạn/chức-năng`: Branch cá nhân

## 💻 Quy trình làm việc
1. Checkout code mới
```bash
git checkout develop
git pull origin develop
git checkout -b feature/tên-bạn/chức-năng
```

2. Commit code
```bash
git add .
git commit -m "type(scope): nội dung"
git push origin feature/tên-bạn/chức-năng
```

3. Tạo Pull Request
- Base: develop
- Compare: feature branch của bạn

## ✅ Quy tắc Commit
- feat: Tính năng mới
- fix: Sửa lỗi
- docs: Sửa documentation
- style: Format code
- refactor: Tối ưu code

## ⚠️ Lưu ý quan trọng
1. KHÔNG commit trực tiếp vào main/develop
2. LUÔN tạo Pull Request để merge code
3. Code PHẢI được review trước khi merge
4. Update code develop mỗi ngày

## 🆘 Xử lý vấn đề
Khi gặp khó khăn:
1. Tạo issue trên GitHub
2. Tag team lead vào issue
3. Chờ phản hồi trước khi tiếp tục

## 📅 Timeline
- Đợt 1: 22/11/2024
  + Homepage (Đạt)
  + Contact (Tú)
  + Cart (Nam)
  + Profile + Comment management (Nhi)
  + Product management phase 1 (Minh)
  + Category management phase 1 (Khoa)
- Đợt 2: 26/11/2024
  + Product (Đạt)
  + Blog (Tú)
  + order management (Nam)
  + Contact management (Nhi)
  + Product Management phase 2 (Minh)
  + Category management phase 2 (Khoa)