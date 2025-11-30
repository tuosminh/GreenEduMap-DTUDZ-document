# 🚀 Hướng dẫn Setup Repository Mới - Chi Tiết Từng Bước

Hướng dẫn đầy đủ để setup và deploy dự án lên GitHub repository mới (repo rỗng).

## 📋 Tình huống

- Bạn đã tạo repo mới trên GitHub: `https://github.com/tuosminh/GreenEduMap-DTUDZ-document`
- Repo này rỗng (chưa có file nào)
- Bạn đã clone repo về máy và copy toàn bộ dự án vào thư mục đó

## 🔧 Các bước thực hiện

### Bước 1: Kiểm tra trạng thái Git

Mở terminal/PowerShell trong thư mục dự án và chạy:

```bash
# Kiểm tra xem đã có git repository chưa
git status
```

**Nếu báo lỗi "not a git repository":**
```bash
# Khởi tạo git repository
git init
```

**Nếu đã có git repository:** Bỏ qua bước init.

### Bước 2: Kiểm tra remote repository

```bash
# Kiểm tra remote hiện tại
git remote -v
```

**Nếu chưa có remote hoặc remote sai:**

```bash
# Xóa remote cũ (nếu có)
git remote remove origin

# Thêm remote mới (repo của bạn)
git remote add origin https://github.com/tuosminh/GreenEduMap-DTUDZ-document.git

# Kiểm tra lại
git remote -v
```

**Kết quả mong đợi:**
```
origin  https://github.com/tuosminh/GreenEduMap-DTUDZ-document.git (fetch)
origin  https://github.com/tuosminh/GreenEduMap-DTUDZ-document.git (push)
```

### Bước 3: Tạo file .gitignore (nếu chưa có)

Kiểm tra xem có file `.gitignore` chưa:

```bash
# Kiểm tra file .gitignore
dir .gitignore
# hoặc trên Linux/Mac: ls -la .gitignore
```

**Nếu chưa có, tạo file `.gitignore`** với nội dung cơ bản:

```
# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
.venv

# Node
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.next/
out/
dist/

# MkDocs
site/
.cache/

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# OS
.DS_Store
Thumbs.db

# Environment
.env
.env.local
.env.*.local

# Build
build/
*.egg-info/
```

### Bước 4: Thêm tất cả file vào Git

```bash
# Xem các file sẽ được thêm
git status

# Thêm tất cả file vào staging area
git add .

# Kiểm tra lại
git status
```

### Bước 5: Commit lần đầu

```bash
# Commit với message rõ ràng
git commit -m "Initial commit: Setup GreenEduMap documentation with MkDocs"

# Hoặc nếu muốn commit message dài hơn
git commit -m "Initial commit: Setup GreenEduMap documentation

- Add MkDocs configuration
- Add documentation pages (intro, overview, architecture)
- Setup GitHub Actions for auto-deployment
- Add deployment guide"
```

### Bước 6: Đặt branch chính là main (nếu cần)

```bash
# Kiểm tra branch hiện tại
git branch

# Nếu đang ở branch khác (như master), đổi sang main
git branch -M main

# Hoặc nếu chưa có branch nào, tạo branch main
git checkout -b main
```

### Bước 7: Push code lên GitHub

```bash
# Push lên GitHub (lần đầu cần set upstream)
git push -u origin main
```

**Nếu gặp lỗi authentication:**
- GitHub đã bỏ hỗ trợ password, cần dùng Personal Access Token
- Xem hướng dẫn ở phần "Xử lý lỗi" bên dưới

### Bước 8: Bật GitHub Pages

1. **Vào repository trên GitHub:**
   - Mở: `https://github.com/tuosminh/GreenEduMap-DTUDZ-document`

2. **Vào Settings:**
   - Click vào tab **Settings** ở thanh menu trên cùng

3. **Vào phần Pages:**
   - Trong menu bên trái, scroll xuống tìm và click **Pages**

4. **Cấu hình Source:**
   - Trong phần **Source**, chọn:
     - **Source**: `GitHub Actions` (không phải "Deploy from a branch")
   - Click **Save**

### Bước 9: Kiểm tra GitHub Actions

1. **Vào tab Actions:**
   - Click vào tab **Actions** trên GitHub repository

2. **Kiểm tra workflow:**
   - Bạn sẽ thấy workflow **"Deploy MkDocs to GitHub Pages"** xuất hiện
   - Workflow sẽ tự động chạy sau khi bạn push code

3. **Đợi workflow hoàn thành:**
   - Thời gian: 2-5 phút (lần đầu có thể lâu hơn)
   - Khi thành công, sẽ có dấu tích xanh ✅

### Bước 10: Kiểm tra website

Sau khi workflow thành công:

1. **Vào lại Settings → Pages:**
   - Bạn sẽ thấy URL của website: `https://tuosminh.github.io/GreenEduMap-DTUDZ-document/`

2. **Truy cập website:**
   - Mở URL trên trình duyệt
   - Đợi 5-10 phút nếu chưa thấy (DNS propagation)

## 🔄 Quy trình sau này

Sau khi setup xong, mỗi khi bạn:

1. **Sửa file trong thư mục `docs/`**
2. **Commit và push:**
   ```bash
   git add docs/
   git commit -m "Update documentation"
   git push
   ```
3. **GitHub Actions tự động deploy** (2-3 phút)

## 🐛 Xử lý lỗi thường gặp

### Lỗi 1: Authentication failed khi push

**Nguyên nhân:** GitHub không còn hỗ trợ password

**Giải pháp:** Dùng Personal Access Token

1. **Tạo Personal Access Token:**
   - Vào GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
   - Click "Generate new token (classic)"
   - Đặt tên: `GreenEduMap-Deploy`
   - Chọn quyền: `repo` (full control)
   - Click "Generate token"
   - **Copy token ngay** (chỉ hiện 1 lần)

2. **Dùng token khi push:**
   ```bash
   # Khi được hỏi username: nhập username GitHub
   # Khi được hỏi password: paste token vừa copy
   git push -u origin main
   ```

   Hoặc cấu hình credential helper:
   ```bash
   git config --global credential.helper wincred  # Windows
   # hoặc
   git config --global credential.helper osxkeychain  # Mac
   ```

### Lỗi 2: "refusing to merge unrelated histories"

**Nguyên nhân:** Repo local và remote có lịch sử khác nhau

**Giải pháp:**
```bash
git pull origin main --allow-unrelated-histories
# Giải quyết conflict nếu có
git push -u origin main
```

### Lỗi 3: Workflow không chạy

**Kiểm tra:**
1. Vào **Settings** → **Actions** → **General**
2. Đảm bảo **Workflow permissions** là **Read and write permissions**
3. Click **Save**

### Lỗi 4: Pages build failed

**Kiểm tra:**
1. Vào tab **Actions** → Click vào workflow failed
2. Xem log để tìm lỗi cụ thể
3. Thường gặp:
   - File `mkdocs.yml` có lỗi syntax
   - Thiếu file markdown được reference
   - Đường dẫn ảnh sai

### Lỗi 5: Website không hiển thị

**Giải pháp:**
1. Đợi 5-10 phút (DNS propagation)
2. Xóa cache trình duyệt
3. Thử URL: `https://tuosminh.github.io/GreenEduMap-DTUDZ-document/`
4. Kiểm tra lại Settings → Pages xem đã bật chưa

## ✅ Checklist hoàn chỉnh

- [ ] Đã clone repo về máy
- [ ] Đã copy toàn bộ dự án vào thư mục repo
- [ ] Đã init git (nếu cần): `git init`
- [ ] Đã set remote: `git remote add origin https://github.com/tuosminh/GreenEduMap-DTUDZ-document.git`
- [ ] Đã tạo file `.gitignore`
- [ ] Đã add file: `git add .`
- [ ] Đã commit: `git commit -m "Initial commit"`
- [ ] Đã push: `git push -u origin main`
- [ ] Đã bật GitHub Pages (Settings → Pages → Source: GitHub Actions)
- [ ] Workflow chạy thành công (tab Actions)
- [ ] Website có thể truy cập: `https://tuosminh.github.io/GreenEduMap-DTUDZ-document/`

## 📝 Lệnh tóm tắt (Copy & Paste)

Nếu bạn muốn làm nhanh, chạy các lệnh sau theo thứ tự:

```bash
# 1. Kiểm tra và init git
git status || git init

# 2. Set remote
git remote remove origin 2>$null
git remote add origin https://github.com/tuosminh/GreenEduMap-DTUDZ-document.git

# 3. Set branch main
git branch -M main

# 4. Add và commit
git add .
git commit -m "Initial commit: Setup GreenEduMap documentation with MkDocs"

# 5. Push lên GitHub
git push -u origin main
```

Sau đó vào GitHub để bật Pages (Bước 8 ở trên).

---

**Lưu ý:** Nếu bạn dùng SSH thay vì HTTPS, thay URL remote bằng:
```bash
git remote add origin git@github.com:tuosminh/GreenEduMap-DTUDZ-document.git
```

