FACESEO LANDING PAGE
====================

1. CÁCH MỞ WEBSITE
- Giải nén thư mục landing-page.
- Nhấp đúp file index.html để mở ngay trong trình duyệt.
- Website không cần framework, npm hoặc lệnh build.
- Khi kiểm tra form/API, nên chạy qua một local server (ví dụ VS Code Live Server) thay vì file://.

2. CẤU TRÚC
- index.html: nội dung và cấu trúc SEO.
- assets/css/style.css: toàn bộ giao diện responsive.
- assets/js/main.js: menu mobile, FAQ accordion và form.
- assets/images/: logo, favicon và ảnh WebP đã tối ưu.
- IMAGE-SOURCES.txt: nguồn và giấy phép ảnh.

3. ĐỔI SỐ ĐIỆN THOẠI
- Tìm toàn bộ chuỗi: 0772334449 và thay bằng số mới không có khoảng trắng trong các liên kết tel:.
- Tìm chuỗi hiển thị: 0772 334 449 và thay bằng định dạng dễ đọc.
- Cập nhật trường "telephone" trong JSON-LD ở phần <head> của index.html.
- Kiểm tra lại số trong main.js ở các thông báo form demo/lỗi.

4. ĐỔI ĐỊA CHỈ
- Tìm chuỗi: 36 Đường số A4, TP.HCM trong index.html và thay bằng địa chỉ mới.
- Cập nhật "streetAddress" và "addressLocality" trong JSON-LD.

5. THAY LOGO / FAVICON
- Thay file assets/images/logo.webp bằng file mới cùng tên.
- Nên giữ logo dạng ngang, nền sạch, chiều rộng khoảng 900px.
- Thay assets/images/favicon.png bằng ảnh vuông 192x192 hoặc lớn hơn.
- Nếu đổi kích thước tỷ lệ logo, cập nhật width/height trong các thẻ <img> để tránh layout shift.

6. THAY ẢNH
- Thay ảnh trong assets/images/ và giữ nguyên tên để không cần sửa HTML.
- Hoặc đổi tên file và cập nhật đường dẫn tương ứng trong index.html.
- Nên dùng WebP, ảnh hero tối thiểu 1200px ngang.
- Cập nhật alt text cho đúng nội dung ảnh và bổ sung nguồn vào IMAGE-SOURCES.txt.

7. CẤU HÌNH DOMAIN / SEO
Trước khi xuất bản, thay https://your-domain.example/ trong:
- canonical
- Open Graph URL và image
- Twitter image
- JSON-LD url và logo

8. KẾT NỐI GOOGLE SHEETS CHO FORM
- Website đã được kết nối với Google Apps Script Web App:
  https://script.google.com/macros/s/AKfycbx2GlTif9S1OsqWthzriUTHwLKmyiVRec5u0unG8CcIvk7EghM8UElWxblH97oQrm1xdg/exec
- Cấu hình nằm trong assets/js/main.js, tại hằng số FORM_CONFIG.
- Form gửi JSON POST gồm các trường:
  fullName, phone, need, submittedAt, source
- Nội dung JSON được gửi với Content-Type: text/plain;charset=UTF-8 để tránh yêu cầu CORS preflight. Trong Apps Script, dữ liệu có thể đọc bằng:
  JSON.parse(e.postData.contents)
- Endpoint chỉ cần hàm doPost(e). Khi mở URL trực tiếp bằng trình duyệt, thông báo thiếu doGet không ảnh hưởng đến việc nhận POST.
- Web App cần được triển khai với quyền truy cập phù hợp cho khách truy cập website. Sau khi sửa mã Apps Script, hãy tạo deployment mới hoặc cập nhật deployment hiện tại.
- Trình duyệt gửi yêu cầu ở chế độ no-cors. Vì vậy giao diện xác nhận yêu cầu đã được gửi, nhưng không đọc được nội dung phản hồi từ Apps Script.
- Trước khi xuất bản chính thức, hãy gửi một lượt thử từ website và kiểm tra Google Sheet. Xóa dòng thử sau khi xác nhận.
- Muốn đổi endpoint, thay giá trị endpoint trong FORM_CONFIG.

9. ĐƯA LÊN HOSTING
GitHub Pages:
- Tạo repository mới, tải toàn bộ nội dung trong thư mục landing-page lên nhánh main.
- Vào Settings > Pages > Deploy from a branch > main / root.

Netlify:
- Kéo thả nguyên thư mục landing-page vào Netlify Drop hoặc kết nối repository.

Vercel:
- Import repository và chọn framework preset "Other"; không cần build command.

Hosting thông thường:
- Upload toàn bộ file và thư mục vào public_html hoặc thư mục gốc của domain.

10. KIỂM TRA TRƯỚC KHI XUẤT BẢN
- Thử menu ở màn hình 360px và 390px.
- Thử các nút gọi điện trên điện thoại.
- Mở/đóng toàn bộ FAQ bằng chuột và bàn phím.
- Kiểm tra ảnh, canonical, OG image và JSON-LD sau khi đổi domain.
- Kết nối endpoint thật rồi gửi thử form.
- Chạy PageSpeed Insights/Lighthouse trên URL đã triển khai.
