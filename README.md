# vn-if.github.io

Trang công khai của **AVI — Association des Vietnamiens à l'INSA de Lyon** (Hội Sinh viên Việt Nam tại INSA Lyon), phục vụ bằng GitHub Pages.

🔗 **https://avi-insalyon.fr/** — địa chỉ cũ `https://vn-if.github.io/...` tự chuyển hướng sang (xem mục cuối)

## Repo này để làm gì

Hai việc:

1. **Website chính thức của hội.** Apple và Google đòi một website trên tên miền riêng của tổ chức thì mới chấp nhận tài khoản developer dạng tổ chức. Trang chủ vì vậy phải ghi đúng tên pháp lý, số RNA/SIREN, trụ sở và email liên hệ.
2. **Các tài liệu bắt buộc phải công khai của ứng dụng AVI Connect**, hiện là chính sách bảo mật và điều khoản sử dụng.

| Đường dẫn | Nội dung |
|---|---|
| `/` | Trang chủ của hội, tiếng Pháp (bản chính) |
| `/en/`, `/vi/` | Trang chủ bằng tiếng Anh, tiếng Việt |
| `/mentions-legales/` | Mentions légales — luật Pháp (LCEN) bắt buộc với website của một tổ chức. Chỉ có tiếng Pháp |
| `/privacy/` | Chính sách bảo mật của app — tiếng Việt (bản tham chiếu, URL mà app mở) + résumé tiếng Pháp |
| `/privacy/fr/`, `/privacy/en/` | Bản dịch đầy đủ tiếng Pháp, tiếng Anh |
| `/terms/`, `/terms/fr/`, `/terms/en/` | Điều khoản sử dụng của app — tiếng Việt (bản gốc) và hai bản dịch. App mở thẳng các URL này |
| `/delete-account/`, `/delete-account/fr/`, `/delete-account/en/` | Cách xin xóa tài khoản khi không còn app. Google Play bắt buộc có, và URL `…/en/` được khai trong Play Console. Cách xử lý một yêu cầu nằm trong `MAINTENANCE.md` |
| `/assets/` | `site.css` dùng chung cho trang chủ và mentions légales; logo, favicon. Các trang `privacy/` và `terms/` có style riêng nằm trong file |

## Thông tin pháp lý phải giống hệt nhau ở mọi nơi

Tên pháp lý là **ASSOCIATION DES VIETNAMIENS A L'INSA DE LYON** — không có chữ "Étudiants". RNA `W691068232`, SIREN `133353151`, D-U-N-S `290088999`. Trụ sở: BDE INSA de Lyon, 20 avenue Albert Einstein, 69100 Villeurbanne. Điện thoại: `06 14 06 32 86` (SIM riêng của hội, có từ 12/2026). Email: `contact@avi-insalyon.fr`.

Người duyệt của Apple và Google đối chiếu tên trên website, trong chính sách bảo mật và trong hồ sơ D-U-N-S. Đổi tên, địa chỉ, email hay số điện thoại thì sửa **cùng lúc** ở: mục Contact và footer của ba trang chủ, `mentions-legales/`, và mục "ai chịu trách nhiệm dữ liệu" của ba trang `privacy/` (mục này chưa ghi số điện thoại). Số điện thoại và email còn hiện công khai trên Google Play, nên đổi ở đây thì đổi cả trong Play Console.

Mỗi đời chủ tịch cũng phải kiểm tra lại: email `contact@avi-insalyon.fr` còn người đọc không, SIM của hội còn hoạt động và đã được bàn giao không, và link Facebook/Instagram còn đúng không. SIM trả trước bỏ lâu không nạp có thể bị nhà mạng cắt rồi cấp số cho người khác, mà số này nhận mã xác minh của các tài khoản của hội.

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

Từ 03/12/2026, app vẫn mở `https://vn-if.github.io/privacy/` và GitHub chuyển hướng sang `https://avi-insalyon.fr/privacy/`. Đổi URL trong app sang tên miền mới là việc nên làm, không gấp. Nhưng chừng nào app còn dùng địa chỉ cũ, link chỉ chạy khi tên miền còn sống (xem mục cuối).

## Cách sửa nội dung

Sửa HTML rồi push lên `main`. GitHub Pages tự deploy trong 1–2 phút. File `.nojekyll` tắt Jekyll nên HTML được phục vụ nguyên trạng — không có bước build nào để hỏng. Xem thử trên máy: `python -m http.server` ở thư mục gốc repo (các đường dẫn bắt đầu bằng `/` nên phải chạy từ gốc, không mở file trực tiếp).

Trang chủ có ba bản ngôn ngữ: sửa một bản thì sửa cả ba.

**Khi sửa điều khoản sử dụng**, sửa cả ba bản `terms/` cùng số phiên bản và ngày hiệu lực (đầu trang và footer). Nếu thay đổi đủ quan trọng để hội viên phải đồng ý lại: push trang này **trước**, rồi mới tăng `TERMS_VERSION` trong `aviconnect-mobile/src/features/terms/terms.ts` và ship OTA. Tăng số đó là mọi hội viên thấy lại màn hình điều khoản ở lần mở app kế tiếp. Điều khoản và chính sách bảo mật cùng nói về cách xử lý báo cáo: sửa một bên thì đọc lại bên kia.

Khi sửa chính sách bảo mật, nhớ cập nhật **ngày hiệu lực** ở đầu trang và ở footer (hai chỗ), và giữ cho bản tiếng Việt, résumé tiếng Pháp và hai bản dịch đầy đủ `fr/`, `en/` không nói khác nhau (bản tiếng Việt là bản tham chiếu). Ngày hiệu lực xuất hiện ở hai chỗ trên **mỗi** trang, tức sáu chỗ cả thảy. Sửa lỗi chính tả hay thông tin nhận dạng của hội (như lần sửa tên ngày 02/12/2026) thì không phải thay đổi về nội dung chính sách, không cần đổi ngày.

## Nội dung phải khớp với sản phẩm thật

Chính sách mô tả chính xác dữ liệu mà hệ thống thu thập. Khi thêm tính năng chạm vào dữ liệu cá nhân — một loại sự kiện đo lường mới, một nhà cung cấp mới, một trường hồ sơ mới — **phải cập nhật trang này cùng lúc**. Một chính sách bảo mật nói sai còn tệ hơn không có.

Tương tự, phần giới thiệu AVI Connect trên trang chủ phải mô tả đúng tính năng app đang có. Khi app lên App Store / Google Play, thay câu "bientôt disponible" bằng link tải.

Mentions légales khẳng định trang **không có cookie, không đo lường, không form, không tải tài nguyên của site khác**. Thêm Google Fonts, Google Analytics, nhúng bài Facebook… là câu đó thành sai: phải sửa mentions légales cùng lúc.

## Tên miền avi-insalyon.fr

Mua ở OVHcloud ngày 02/12/2026, đứng tên hội, trả trước đến **tháng 12/2029**. Tài khoản OVH tạo bằng Gmail của hội. Gắn vào trang này ngày 03/12/2026.

Đơn hàng ở OVH có ba thứ:

- **Tên miền.** DNS do OVH quản lý, DNSSEC đang bật.
- **Gói hosting 100 MB miễn phí** (`hosting-free-100m`). Website không chạy ở đây, nhưng hộp mail `contact@avi-insalyon.fr` nằm trong gói email MX Plan đi kèm gói này. **Không bao giờ xoá gói hosting**: xoá nó là mất email. OVH có thể báo rằng tên miền không trỏ về gói hosting, cứ bỏ qua.
- **Một hộp mail Zimbra Starter**, để trống. Email dùng MX Plan, vì chạy cả MX Plan lẫn Zimbra trên cùng một tên miền đòi cấu hình phức tạp hơn nhiều.

### Cấu hình hiện tại

Zone DNS ở OVH (*Noms de domaine* → `avi-insalyon.fr` → *Zone DNS*):

| Tên | Loại | Giá trị | Dùng cho |
|---|---|---|---|
| (để trống) | `A` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` | Website (GitHub Pages) |
| (để trống) | `AAAA` | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` | Website (GitHub Pages) |
| `www` | `CNAME` | `vn-if.github.io.` | Website — GitHub chuyển `www` về tên miền gốc |
| `_github-pages-challenge-vn-if` | `TXT` | mã GitHub cấp | Xác minh tên miền cho org VN-IF, để không ai khác gắn được nó vào repo của họ |
| (để trống) | `MX` | `mx1`, `mx2`, `mx3.mail.ovh.net` | Email |
| (để trống) | `TXT` | `v=spf1 include:mx.ovh.com -all` | Email (chống giả mạo người gửi) |

Các dòng khác do OVH tự tạo (như `TXT 1|www.avi-insalyon.fr`, các bản ghi phục vụ email) cứ để nguyên.

Trên GitHub: *Settings → Pages* của repo này có *Custom domain* = `avi-insalyon.fr` và *Enforce HTTPS* bật. File `CNAME` ở gốc repo do GitHub tạo ra khi đặt tên miền: **đừng xoá**, xoá là trang mất tên miền.

### ⚠️ Những việc dễ làm hỏng

- **Gia hạn tên miền trước tháng 12/2029.** Mọi địa chỉ `vn-if.github.io/...` đều chuyển hướng sang `avi-insalyon.fr`, nên tên miền hết hạn là chết luôn cả link chính sách bảo mật mà app đang mở. Nếu hội quyết định bỏ tên miền, phải gỡ *Custom domain* trong *Settings → Pages* **trước** ngày hết hạn, để `vn-if.github.io` chạy lại như cũ.
- **Sửa Zone DNS:** chỉ đụng các dòng của website. Tên `www` chỉ được có đúng một bản ghi `CNAME`, không thêm gì khác.
- **Chuyển DNS khỏi OVH** (sang Cloudflare chẳng hạn): tắt DNSSEC ở OVH trước, chờ 24 giờ rồi mới đổi máy chủ DNS. Làm ngược lại là tên miền không phân giải được nữa, mất cả website lẫn email. Nhớ chép sang đủ các bản ghi email.

### Nếu phải gắn lại từ đầu

Làm theo **đúng thứ tự**. Đặt tên miền trên GitHub trước khi DNS trỏ về GitHub thì `vn-if.github.io/privacy/` sẽ chuyển hướng sang một tên miền chưa chạy, và link chính sách bảo mật trong app chết theo.

1. Trong Zone DNS ở OVH, đưa các dòng của website về đúng bảng trên. Xoá hết các bản ghi khác của `www` trước khi thêm `CNAME`. Không đụng bản ghi email.
2. Xác minh tên miền cho org VN-IF: *Settings của org → Pages → Add a domain*, rồi thêm bản ghi `TXT` GitHub đưa vào Zone DNS.
3. Chờ `nslookup avi-insalyon.fr` trả về đúng các IP của GitHub, rồi mới vào *Settings → Pages* của repo này, đặt *Custom domain* = `avi-insalyon.fr`. Chờ chứng chỉ HTTPS (vài phút đến vài giờ) rồi bật *Enforce HTTPS*.
4. Kiểm tra `https://vn-if.github.io/privacy/` chuyển đúng sang `https://avi-insalyon.fr/privacy/`.
