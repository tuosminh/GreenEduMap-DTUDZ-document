# 🚀 Hướng dẫn Deploy MkDocs lên GitHub Pages

Hướng dẫn chi tiết để tự động deploy phần intro (documentation) lên GitHub Pages sau mỗi lần push code.

## 📋 Yêu cầu

1. Repository trên GitHub: `https://github.com/tuosminh/GreenEduMap-DTUDZ-document`
2. Đã có file `.github/workflows/deploy.yml` (đã được tạo sẵn)
3. Branch chính là `main`

## 🔧 Các bước setup

### Bước 1: Bật GitHub Pages trong repository

1. Vào repository trên GitHub: `https://github.com/tuosminh/GreenEduMap-DTUDZ-document`
2. Click vào **Settings** (cài đặt) ở thanh menu trên cùng
3. Trong menu bên trái, tìm và click vào **Pages**
4. Trong phần **Source**, chọn:
   - **Source**: `GitHub Actions`
5. Click **Save** để lưu

### Bước 2: Push code lên GitHub

Sau khi đã bật GitHub Pages, bạn chỉ cần push code lên branch `main`:

```bash
# Kiểm tra trạng thái
git status

# Thêm các file mới (nếu có)
git add .

# Commit
git commit -m "Setup GitHub Actions for MkDocs deployment"

# Push lên GitHub
git push origin main
```

### Bước 3: Kiểm tra quá trình deploy

1. Vào tab **Actions** trên GitHub repository
2. Bạn sẽ thấy workflow **"Deploy MkDocs to GitHub Pages"** đang chạy
3. Đợi workflow hoàn thành (thường mất 2-5 phút)
4. Khi workflow thành công, bạn sẽ thấy dấu tích xanh ✅

### Bước 4: Truy cập website

Sau khi deploy thành công, website sẽ có sẵn tại:
- **URL**: `https://tuosminh.github.io/GreenEduMap-DTUDZ-document/`

Lưu ý: Có thể mất vài phút để GitHub cập nhật DNS, nếu không thấy ngay thì đợi 5-10 phút.

## 🔄 Quy trình tự động

Sau khi setup xong, mỗi khi bạn:

1. **Push code lên branch `main`** và có thay đổi trong thư mục `docs/`
2. GitHub Actions sẽ **tự động**:
   - Build MkDocs site
   - Deploy lên GitHub Pages
   - Cập nhật website

## 📝 Cấu trúc workflow

Workflow được định nghĩa trong `.github/workflows/deploy.yml`:

- **Trigger**: Chạy khi push lên `main` branch và có thay đổi trong `docs/`
- **Build**: Cài đặt Python, dependencies, và build MkDocs site
- **Deploy**: Upload và deploy lên GitHub Pages

## 🐛 Xử lý lỗi

### Lỗi: "Pages build failed"

1. Kiểm tra tab **Actions** để xem log chi tiết
2. Đảm bảo file `docs/mkdocs.yml` hợp lệ
3. Kiểm tra các file markdown có lỗi syntax không

### Lỗi: "Permission denied"

1. Vào **Settings** → **Actions** → **General**
2. Đảm bảo **Workflow permissions** được set là **Read and write permissions**
3. Click **Save**

### Website không hiển thị

1. Đợi 5-10 phút sau khi deploy thành công
2. Xóa cache trình duyệt (Ctrl+Shift+Delete)
3. Kiểm tra URL: `https://tuosminh.github.io/GreenEduMap-DTUDZ-document/`

## 📚 Tài liệu tham khảo

- [MkDocs Documentation](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

## ✅ Checklist

- [ ] Đã bật GitHub Pages với source là "GitHub Actions"
- [ ] Đã push code lên GitHub
- [ ] Workflow chạy thành công trong tab Actions
- [ ] Website có thể truy cập tại `https://tuosminh.github.io/GreenEduMap-DTUDZ-document/`

---

**Lưu ý**: Lần đầu tiên deploy có thể mất 5-10 phút. Các lần sau sẽ nhanh hơn (2-3 phút).

