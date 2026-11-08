# vn-if.github.io

Trang công khai của **Hội Sinh viên Việt Nam tại INSA Lyon (AVI)**, phục vụ GitHub Pages.

🔗 https://vn-if.github.io/

## Repo này để làm gì

Chứa các tài liệu **bắt buộc phải công khai** của ứng dụng AVI Connect. Hiện tại là một trang chính sách bảo mật, có ba ngôn ngữ:

| Đường dẫn | Nội dung |
|---|---|
| `/privacy/` | Chính sách bảo mật dữ liệu cá nhân — tiếng Việt (bản tham chiếu, URL mà app mở) + résumé tiếng Pháp |
| `/privacy/fr/` | Bản dịch tiếng Pháp đầy đủ |
| `/privacy/en/` | Bản dịch tiếng Anh đầy đủ |

## Vì sao nó tách khỏi `aviconnect-mobile`

Ba repo mã nguồn của dự án đều **private**, và org đang ở gói GitHub **free** — mà GitHub Pages chỉ publish được từ repo public. Chính sách bảo mật thì bắt buộc phải có URL công khai để nộp App Store và Google Play, nên nó ở đây.

## ⚠️ Trước khi sửa hay xoá bất cứ thứ gì

**Ứng dụng đang trỏ thẳng vào các URL này.** Đổi đường dẫn hay xoá file sẽ khiến người dùng bấm "Chính sách bảo mật" trong app và nhận trang 404 — đúng tình trạng đã xảy ra trước tháng 09/2026.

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

Sửa HTML rồi push lên `main`. GitHub Pages tự deploy trong 1–2 phút. File `.nojekyll` tắt Jekyll nên HTML được phục vụ nguyên trạng — không có bước build nào để hỏng.

Khi sửa chính sách bảo mật, nhớ cập nhật **ngày hiệu lực** ở đầu trang và ở footer (hai chỗ), và giữ cho bản tiếng Việt, résumé tiếng Pháp và hai bản dịch đầy đủ `fr/`, `en/` không nói khác nhau (bản tiếng Việt là bản tham chiếu). Ngày hiệu lực xuất hiện ở hai chỗ trên **mỗi** trang, tức sáu chỗ cả thảy.

## Nội dung phải khớp với sản phẩm thật

Chính sách mô tả chính xác dữ liệu mà hệ thống thu thập. Khi thêm tính năng chạm vào dữ liệu cá nhân — một loại sự kiện đo lường mới, một nhà cung cấp mới, một trường hồ sơ mới — **phải cập nhật trang này cùng lúc**. Một chính sách bảo mật nói sai còn tệ hơn không có.
