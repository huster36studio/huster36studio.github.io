# Huster36 Studio — Store Mini Website

Bộ trang web tĩnh dành cho **Isekai Summoner: Cursed World** (`com.huster36.isekaisummoner`) để triển khai miễn phí lên **GitHub Pages**.

## Danh sách file
- `index.html`: Trang chủ giới thiệu studio và game.
- `privacy.html`: Chính sách bảo mật tiếng Anh (dùng nộp Google Play Console).
- `privacy-vi.html`: Chính sách bảo mật tiếng Việt.
- `support.html`: Trang hỗ trợ người chơi, khôi phục gói mua và yêu cầu xóa dữ liệu (`#data-deletion`).
- `credits.html`: Ghi nhận bản quyền mã nguồn mở (MIT) và font chữ (SIL OFL 1.1 cho `Isekai Rowdies`).
- `app-ads.txt`: File chờ sẵn cho Google AdMob (chỉ cần điền Publisher ID khi gắn quảng cáo).
- `styles.css`: Giao diện tối Sapphire & Gold, không dùng cookie hay script theo dõi ngoài.

## 2 chỗ cần cập nhật trước khi phát hành chính thức
1. **Email hỗ trợ:** Tìm và thay `[PENDING_SUPPORT_EMAIL — update before Play Store launch]` (và bản tiếng Việt tương ứng) trong `privacy.html`, `privacy-vi.html`, `support.html` bằng email hỗ trợ công khai của bạn.
2. **AdMob (nếu có gắn quảng cáo):** Mở `app-ads.txt`, bỏ `#` và điền Publisher ID từ AdMob.

## Đường dẫn điền vào Google Play Console (khi triển khai ở tên miền gốc GitHub Pages)
- **Developer Website:** `https://<ten-repo-root>.github.io/`
- **Privacy Policy URL:** `https://<ten-repo-root>.github.io/privacy.html`
- **Data Deletion URL (nếu bật Cloud Save/tài khoản):** `https://<ten-repo-root>.github.io/support.html#data-deletion`
