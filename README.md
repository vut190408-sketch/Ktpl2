# 📚 English Studio PWA - Ứng dụng học tiếng Anh

## 🎯 Tính năng

### ✅ Đã hoàn thành:
- ✅ **Nhập JSON** - Parse dữ liệu EN/VI
- ✅ **Text-to-Speech** - 2 chế độ (Web TTS & Google TTS)
- ✅ **Player đầy đủ** - Play/Pause/Skip/Loop
- ✅ **Điều chỉnh tốc độ** - 0.5x - 2.0x
- ✅ **Delay tùy chỉnh** - Giữa câu và giữa bài
- ✅ **Hiển thị lyrics** - Song ngữ EN/VI
- ✅ **Lưu/Load projects** - IndexedDB
- ✅ **Export** - JSON config & Audio files
- ✅ **Progressive Web App** - Cài đặt như native app
- ✅ **Offline mode** - Hoạt động không cần internet
- ✅ **Responsive** - Tối ưu mobile

### 🎨 Giao diện:
- Material Design 3
- Dark/Light theme tự động
- Animation mượt mà
- Touch-friendly controls

## 🚀 Cách sử dụng

### Option 1: Chạy trực tiếp (Đơn giản nhất)
1. Mở file `index.html` bằng browser (Chrome/Edge/Firefox)
2. Nhập JSON theo format
3. Click "Tạo âm thanh"
4. Enjoy!

### Option 2: Deploy lên GitHub Pages (Khuyến nghị)
```bash
# 1. Tạo repo mới trên GitHub

# 2. Upload 3 files:
- index.html
- sw.js
- manifest.json

# 3. Vào Settings → Pages → Source: main branch

# 4. Truy cập: https://username.github.io/repo-name
```

### Option 3: Deploy lên Netlify
1. Kéo thả folder vào https://app.netlify.com/drop
2. Xong! Có link ngay

## 📝 Format JSON

```json
{
  "data": [
    {"text": "Hello friend", "lang": "en"},
    {"text": "Chào bạn", "lang": "vi"},
    {"text": "How are you?", "lang": "en"},
    {"text": "Bạn khỏe không?", "lang": "vi"}
  ]
}
```

## 🎤 TTS Modes

### Web TTS (Mặc định)
- ✅ Miễn phí 100%
- ✅ Offline
- ✅ Không cần API key
- ❌ Giọng robot
- ❌ Chất lượng trung bình

### Google TTS
- ✅ Giọng tự nhiên
- ✅ Chất lượng cao
- ❌ Cần API key
- ❌ Cần internet
- ❌ Có hạn mức miễn phí

## 📱 Cài đặt như App Native

### Android:
1. Mở web bằng Chrome
2. Menu (⋮) → "Add to Home screen"
3. Xác nhận → Có icon trên màn hình chính

### iOS:
1. Mở web bằng Safari
2. Share button → "Add to Home Screen"
3. Xác nhận → Có icon trên màn hình chính

### Desktop (Chrome/Edge):
1. Click icon ⊕ trên thanh địa chỉ
2. "Install" → Có app riêng

## 🔧 Tùy chỉnh

### Thay đổi màu sắc:
```css
/* Trong file index.html, tìm dòng: */
:root {
    --primary: #2563eb;  /* Màu chính */
    --secondary: #22c55e; /* Màu phụ */
    /* ... */
}
```

### Thêm Google TTS API:
```javascript
// Trong hàm googleTTS(), thêm:
const API_KEY = 'YOUR_API_KEY';
const url = `https://texttospeech.googleapis.com/v1/text:synthesize?key=${API_KEY}`;
// ... rest of implementation
```

## 🐛 Troubleshooting

### TTS không hoạt động?
- **Firefox**: Cần cài extension TTS
- **iOS Safari**: Giới hạn TTS, dùng Chrome iOS
- **Android WebView**: Cần enable TTS trong settings

### Không lưu được projects?
- Kiểm tra IndexedDB có bật không
- Clear cache và thử lại
- Dùng Incognito mode có thể bị chặn

### Audio không phát?
- Check permissions microphone (cho Web TTS)
- Thử refresh page
- Dùng headphones nếu speaker lỗi

## 📊 So sánh với Python version

| Tính năng | Python (Flask) | PWA (HTML/JS) |
|-----------|----------------|---------------|
| TTS Quality | ⭐⭐⭐⭐⭐ (gTTS) | ⭐⭐⭐ (Web Speech) |
| Offline | ❌ | ✅ |
| Cross-platform | ❌ (cần server) | ✅ |
| Cài đặt | ⭐⭐ (phức tạp) | ⭐⭐⭐⭐⭐ (dễ) |
| Merge audio | ✅ | ❌ |
| File size | Lớn | Nhỏ (~100KB) |
| Deploy | Cần server | Static hosting |

## 🎁 Tính năng nâng cao (TODO)

- [ ] Merge audio thành 1 file
- [ ] Google Cloud TTS integration
- [ ] Import từ file .txt
- [ ] Chia sẻ projects qua link
- [ ] Sync giữa devices
- [ ] Waveform visualization
- [ ] Custom voices
- [ ] Speech recognition
- [ ] Gamification

## 📄 License

MIT License - Tự do sử dụng cho mọi mục đích

## 💬 Support

Gặp vấn đề? Tạo issue hoặc liên hệ!

---

Made with ❤️ by Claude & You
