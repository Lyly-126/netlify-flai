# 🚀 Hướng dẫn Deploy Landing Page cho Flai Deep Links

## 📁 Cấu trúc thư mục

```
flai-links/
├── index.html              # Trang chủ giới thiệu app
├── join/
│   └── index.html          # Landing page cho /join/{inviteCode}
├── category/
│   └── index.html          # Landing page cho /category/{shareToken}
├── _redirects              # Cấu hình routing (Netlify)
└── RENDER_DEPLOY.md        # Hướng dẫn deploy Render
```

## 🌐 Các tùy chọn hosting (Miễn phí)

### Option 1: Netlify (Khuyến nghị - Dễ nhất)

1. **Tạo GitHub repo mới:**
   ```bash
   cd flai-links
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR_USERNAME/flai-links.git
   git push -u origin main
   ```

2. **Deploy trên Netlify:**
   - Vào [netlify.com](https://netlify.com) → Sign up/Login
   - Click **"Add new site"** → **"Import an existing project"**
   - Chọn GitHub repo `flai-links`
   - Build settings:
     - Build command: (để trống)
     - Publish directory: `.`
   - Click **Deploy**

3. **Custom domain (Optional):**
   - Sau khi deploy, bạn có URL dạng: `https://flai-links.netlify.app`
   - Có thể thêm custom domain: `link.flai.vn`

### Option 2: Render Static Site

1. Push code lên GitHub (như trên)

2. Vào [render.com](https://render.com):
   - **New** → **Static Site**
   - Connect GitHub repo
   - Settings:
     - Build Command: (để trống)
     - Publish Directory: `.`
   - Click **Create Static Site**

3. **QUAN TRỌNG - Thêm Rewrite Rules:**
   - Vào **Settings** → **Redirects/Rewrites**
   - Thêm rule:
     ```
     Source: /join/*
     Destination: /join/index.html
     Action: Rewrite
     
     Source: /category/*
     Destination: /category/index.html
     Action: Rewrite
     ```

### Option 3: GitHub Pages

1. Push code lên GitHub

2. Vào repo Settings → Pages:
   - Source: Deploy from a branch
   - Branch: main / root
   - Save

3. **Lưu ý:** GitHub Pages không hỗ trợ rewrite rules tốt.
   Cần dùng URL dạng: `https://username.github.io/flai-links/join/?code=ABC123`

### Option 4: Vercel

1. Vào [vercel.com](https://vercel.com)
2. Import GitHub repo
3. Deploy (tự động detect static site)
4. Thêm `vercel.json` cho routing:
   ```json
   {
     "rewrites": [
       { "source": "/join/:code", "destination": "/join/index.html" },
       { "source": "/category/:token", "destination": "/category/index.html" }
     ]
   }
   ```

---

## 📱 Cập nhật Flutter App

Sau khi có URL landing page (ví dụ: `https://flai-links.netlify.app`), cập nhật `share_link_service.dart`:

```dart
// lib/services/share_link_service.dart

class ShareLinkService {
  // ✅ URL landing page - THAY ĐỔI SAU KHI DEPLOY
  static const String _landingPageUrl = 'https://flai-links.netlify.app';
  
  // Tạo link chia sẻ lớp học
  static String generateClassShareLink(String inviteCode) {
    return '$_landingPageUrl/join/$inviteCode';
  }

  // Tạo link chia sẻ category
  static String generateCategoryShareLink(String shareToken) {
    return '$_landingPageUrl/category/$shareToken';
  }
  
  // ... rest of the code
}
```

---

## 🔧 Cấu hình Android Deep Links

Để app có thể nhận deep links từ landing page, cần cấu hình `AndroidManifest.xml`:

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<manifest>
    <application>
        <activity android:name=".MainActivity">
            
            <!-- Custom scheme: flai:// -->
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="flai" />
            </intent-filter>
            
            <!-- App Links (HTTPS) - Optional nhưng tốt hơn -->
            <intent-filter android:autoVerify="true">
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data 
                    android:scheme="https"
                    android:host="flai-links.netlify.app" />
            </intent-filter>
            
        </activity>
    </application>
</manifest>
```

---

## 🧪 Test Deep Links

### Test trên Android Emulator:
```bash
# Test join class
adb shell am start -a android.intent.action.VIEW -d "flai://join/ABC123"

# Test category
adb shell am start -a android.intent.action.VIEW -d "flai://category/xyz789"
```

### Test trên thiết bị thật:
1. Gửi link qua Messenger/Zalo cho chính mình
2. Click vào link
3. Nếu app đã cài → Mở app và navigate đến màn hình tương ứng
4. Nếu chưa cài → Hiện trang landing với hướng dẫn tải app

---

## 📊 Flow hoạt động

```
User A chia sẻ Category
        ↓
Link: https://flai-links.netlify.app/category/abc123
        ↓
User B click link
        ↓
    ┌─────────────────────────────────┐
    │  Landing Page (category.html)   │
    │  - Hiển thị thông tin bộ thẻ    │
    │  - Nút "Mở trong app"           │
    └─────────────────────────────────┘
        ↓
    Redirect: flai://category/abc123
        ↓
    ┌─────────────────────────────────┐
    │  App nhận deep link             │
    │  DeepLinkService xử lý          │
    │  Navigate → CategoryByToken     │
    └─────────────────────────────────┘
```

---

## ❓ Troubleshooting

### 1. Link không mở app
- Kiểm tra `AndroidManifest.xml` có intent-filter đúng không
- Kiểm tra scheme `flai://` đã được đăng ký chưa
- Thử clear cache app và cài lại

### 2. Landing page 404
- Kiểm tra rewrite rules đã được cấu hình đúng chưa
- Với Netlify: kiểm tra file `_redirects`
- Với Render: kiểm tra Redirects/Rewrites trong dashboard

### 3. App mở nhưng không navigate
- Kiểm tra `DeepLinkService.init()` được gọi trong `main.dart`
- Kiểm tra logs để debug
- Đảm bảo route `categoryByToken` đã được định nghĩa trong `AppRoutes`

---

## 📝 Checklist

- [ ] Deploy landing page lên hosting
- [ ] Cập nhật URL trong `share_link_service.dart`
- [ ] Cấu hình `AndroidManifest.xml` với intent-filters
- [ ] Test deep links với adb
- [ ] Test share link thực tế qua Messenger/Zalo
- [ ] (Optional) Setup App Links với assetlinks.json cho HTTPS links

---

Chúc bạn deploy thành công! 🎉
