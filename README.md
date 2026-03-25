# 🚀 Marketing AI Skills

Bộ **26 skill marketing** dành cho AI Agent (Antigravity, Claude, ChatGPT...), giúp nhân viên áp dụng ngay vào công việc.

---

## 📂 Danh sách Skill

| Skill | Mô tả |
|-------|-------|
| `marketing-app-store-optimizer` | Tối ưu hóa App Store (ASO) |
| `marketing-baidu-seo-specialist` | SEO chuyên sâu cho Baidu |
| `marketing-bilibili-content-strategist` | Chiến lược nội dung Bilibili |
| `marketing-book-co-author` | Đồng tác giả sách marketing |
| `marketing-carousel-growth-engine` | Tăng trưởng qua Carousel content |
| `marketing-china-ecommerce-operator` | Vận hành TMĐT Trung Quốc |
| `marketing-content-creator` | Tạo nội dung marketing tổng quát |
| `marketing-cross-border-ecommerce` | Thương mại điện tử xuyên biên giới |
| `marketing-douyin-strategist` | Chiến lược Douyin / TikTok CN |
| `marketing-growth-hacker` | Growth Hacking |
| `marketing-instagram-curator` | Quản lý & phát triển Instagram |
| `marketing-kuaishou-strategist` | Chiến lược Kuaishou |
| `marketing-linkedin-content-creator` | Nội dung LinkedIn |
| `marketing-livestream-commerce-coach` | Huấn luyện bán hàng Livestream |
| `marketing-podcast-strategist` | Chiến lược Podcast |
| `marketing-private-domain-operator` | Vận hành Private Domain |
| `marketing-reddit-community-builder` | Xây dựng cộng đồng Reddit |
| `marketing-seo-specialist` | SEO chuyên sâu |
| `marketing-short-video-editing-coach` | Huấn luyện dựng video ngắn |
| `marketing-social-media-strategist` | Chiến lược mạng xã hội |
| `marketing-tiktok-strategist` | Chiến lược TikTok |
| `marketing-twitter-engager` | Tương tác & phát triển Twitter/X |
| `marketing-wechat-official-account` | Quản lý WeChat Official Account |
| `marketing-weibo-strategist` | Chiến lược Weibo |
| `marketing-xiaohongshu-specialist` | Chuyên gia Xiaohongshu (RED) |
| `marketing-zhihu-strategist` | Chiến lược Zhihu |

---

## 🛠️ Cách sử dụng

### 1. Kéo repo về máy
```bash
git clone https://github.com/hoangtruongforwork-pixel/marketing-skills.git
cd marketing-skills
```

### 2. Cập nhật khi có skill mới
```bash
git pull origin main
```

### 3. Cài đặt vào Antigravity (Gemini)

Mỗi file `.md` là một skill. Copy vào thư mục skills của Antigravity:
```bash
# Tạo thư mục skill (thay marketing-seo-specialist bằng tên skill bạn muốn dùng)
mkdir -p ~/.gemini/antigravity/skills/marketing-seo-specialist/

# Copy file skill
cp marketing-seo-specialist.md ~/.gemini/antigravity/skills/marketing-seo-specialist/SKILL.md
```

Sau đó trong Antigravity, gọi skill:
```
Hãy áp dụng skill marketing-seo-specialist để phân tích website của tôi
```

### 4. Cài toàn bộ skill vào Antigravity (1 lệnh)
```bash
for f in *.md; do
  name="${f%.md}"
  dir=~/.gemini/antigravity/skills/$name
  mkdir -p "$dir"
  cp "$f" "$dir/SKILL.md"
done
echo "✅ Đã cài xong $(ls *.md | wc -l | tr -d ' ') skills!"
```

---

## 📬 Liên hệ
Nếu cần thêm skill mới, liên hệ team Marketing.
