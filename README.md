# vn-if.github.io

Trang công khai của **AVI — Association des Vietnamiens à l'INSA de Lyon** (Hội Sinh viên Việt Nam tại INSA Lyon), phục vụ bằng GitHub Pages.

🔗 https://vn-if.github.io/ — sắp chuyển sang tên miền riêng **https://avi-insalyon.fr/** (xem mục cuối)

## Repo này để làm gì

Hai việc:

1. **Website chính thức của hội.** Apple và Google đòi một website trên tên miền riêng của tổ chức thì mới chấp nhận tài khoản developer dạng tổ chức. Trang chủ vì vậy phải ghi đúng tên pháp lý, số RNA/SIREN, trụ sở và email liên hệ.
2. **Các tài liệu bắt buộc phải công khai của ứng dụng AVI Connect**, hiện là chính sách bảo mật.

| Đường dẫn | Nội dung |
|---|---|
| `/` | Trang chủ của hội, tiếng Pháp (bản chính) |
| `/en/`, `/vi/` | Trang chủ bằng tiếng Anh, tiếng Việt |
| `/mentions-legales/` | Mentions légales — luật Pháp (LCEN) bắt buộc với website của một tổ chức. Chỉ có tiếng Pháp |
| `/privacy/` | Chính sách bảo mật của app — tiếng Việt (bản tham chiếu, URL mà app mở) + résumé tiếng Pháp |
| `/privacy/fr/`, `/privacy/en/` | Bản dịch đầy đủ tiếng Pháp, tiếng Anh |
| `/assets/` | `site.css` dùng chung cho trang chủ và mentions légales; logo, favicon. Các trang `privacy/` có style riêng nằm trong file |

## Thông tin pháp lý phải giống hệt nhau ở mọi nơi

Tên pháp lý là **ASSOCIATION DES VIETNAMIENS A L'INSA DE LYON** — không có chữ "Étudiants". RNA `W691068232`, SIREN `133353151`, D-U-N-S `290088999`. Trụ sở: BDE INSA de Lyon, 20 avenue Albert Einstein, 69100 Villeurbanne.

Người duyệt của Apple và Google đối chiếu tên trên website, trong chính sách bảo mật và trong hồ sơ D-U-N-S. Đổi tên, địa chỉ hay email thì sửa **cùng lúc** ở: footer ba trang chủ, `mentions-legales/`, và mục "ai chịu trách nhiệm dữ liệu" của ba trang `privacy/`.

Mỗi đời chủ tịch cũng phải kiểm tra lại: email `contact@avi-insalyon.fr` còn người đọc không, và link Facebook/Instagram còn đúng không.

## Vì sao nó tách khỏi `aviconnect-mobile`

Ba repo mã nguồn của dự án đều **private**, và org đang ở gói GitHub **free** — mà GitHub Pages chỉ publish được từ repo public. Website và chính sách bảo mật thì bắt buộc phải công khai, nên chúng ở đây.

## ⚠️ Trước khi sửa hay xoá bất cứ thứ gì

**Ứng dụng đang trỏ thẳng vào các URL `privacy/`.** Đổi đường dẫn hay xoá file sẽ khiến người dùng bấm "Chính sách bảo mật" trong app và nhận trang 404 — đúng tình trạng đã xảy ra trước tháng 09/2026.

URL được cấu hình ở hai nơi, **phải sửa cả hai**:

1. `aviconnect-mobile/src/config/env.ts` → hằng số `DEFAULT_PRIVACY_URL`
2. Biến môi trường trên EAS, ở **cả hai** environment `preview` và `production`:
   ```bash
   npx eas-cli env:list preview
   npx eas-cli env:update preview --name EXPO_PUBLIC_PRIVACY_URL
   ```
   Biến trên EAS **ghi đè** giá trị mặc định trong code, nên sửa mỗi code là không đủ.

Sau khi đổi phải ship lại OTA thì app mới nhận URL mới.

## Cách sửa nội dung

Sửa HTML rồi push lên `main`. GitHub Pages tự deploy trong 1–2 phút. File `.nojekyll` tắt Jekyll nên HTML được phục vụ nguyên trạng — không có bước build nào để hỏng. Xem thử trên máy: `python -m http.server` ở thư mục gốc repo (các đường dẫn bắt đầu bằng `/` nên phải chạy từ gốc, không mở file trực tiếp).

Trang chủ có ba bản ngôn ngữ: sửa một bản thì sửa cả ba.

Khi sửa chính sách bảo mật, nhớ cập nhật **ngày hiệu lực** ở đầu trang và ở footer (hai chỗ), và giữ cho bản tiếng Việt, résumé tiếng Pháp và hai bản dịch đầy đủ `fr/`, `en/` không nói khác nhau (bản tiếng Việt là bản tham chiếu). Ngày hiệu lực xuất hiện ở hai chỗ trên **mỗi** trang, tức sáu chỗ cả thảy. Sửa lỗi chính tả hay thông tin nhận dạng của hội (như lần sửa tên ngày 02/12/2026) thì không phải thay đổi về nội dung chính sách, không cần đổi ngày.

## Nội dung phải khớp với sản phẩm thật

Chính sách mô tả chính xác dữ liệu mà hệ thống thu thập. Khi thêm tính năng chạm vào dữ liệu cá nhân — một loại sự kiện đo lường mới, một nhà cung cấp mới, một trường hồ sơ mới — **phải cập nhật trang này cùng lúc**. Một chính sách bảo mật nói sai còn tệ hơn không có.

Tương tự, phần giới thiệu AVI Connect trên trang chủ phải mô tả đúng tính năng app đang có. Khi app lên App Store / Google Play, thay câu "bientôt disponible" bằng link tải.

Mentions légales khẳng định trang **không có cookie, không đo lường, không form, không tải tài nguyên của site khác**. Thêm Google Fonts, Google Analytics, nhúng bài Facebook… là câu đó thành sai: phải sửa mentions légales cùng lúc.

## Tên miền avi-insalyon.fr

Mua ở OVHcloud ngày 02/12/2026, đứng tên hội, trả trước đến **tháng 12/2029**. Tài khoản OVH tạo bằng Gmail của hội. Cùng đơn hàng có một hộp mail Zimbra Starter (dùng cho `contact@avi-insalyon.fr`) và một gói hosting 100 MB miễn phí **không dùng** — website chạy trên GitHub Pages.

Gắn tên miền vào trang này theo **đúng thứ tự**. Đặt tên miền trên GitHub trước khi DNS trỏ về GitHub thì `vn-if.github.io/privacy/` sẽ chuyển hướng sang một tên miền chưa chạy, và link chính sách bảo mật trong app chết theo.

1. Trong OVH → *Noms de domaine* → `avi-insalyon.fr` → *Zone DNS*: xoá các bản ghi `A`/`AAAA` của tên miền gốc và bản ghi của `www` mà OVH tự tạo cho gói hosting, rồi thêm:
   - `A` cho tên miền gốc → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` cho tên miền gốc → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `CNAME` cho `www` → `vn-if.github.io.`
   - **Không đụng** các bản ghi `MX`, `SPF`/`TXT` của email.
2. Xác minh tên miền cho org VN-IF: *Settings của org → Pages → Add a domain*, rồi thêm bản ghi `TXT` mà GitHub đưa vào Zone DNS ở OVH. Bước này để không ai khác gắn được tên miền này vào repo của họ.
3. Chờ `nslookup avi-insalyon.fr` trả về đúng các IP trên, rồi mới vào *Settings → Pages* của repo này, đặt *Custom domain* = `avi-insalyon.fr`, chờ chứng chỉ HTTPS rồi bật *Enforce HTTPS*.
4. Kiểm tra `https://vn-if.github.io/privacy/` chuyển đúng sang `https://avi-insalyon.fr/privacy/`.
