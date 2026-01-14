# PRD: Học Code Cùng Bố

## 1. Tổng Quan

**Tên dự án:** Học Code Cùng Bố
**Tầm nhìn:** Xây dựng một trang web kể chuyện, tương tác cao để giúp người mới bắt đầu (cụ thể là Bố) học lập trình một cách trực quan, vui vẻ và không hề đáng sợ.
**Mục tiêu:** Truyền đạt các khái niệm lập trình cơ bản thông qua một câu chuyện dẫn dắt, nơi người dùng chủ yếu tương tác bằng bàn phím thay vì cuộn chuột, lấy cảm hứng từ `growth.design`.

## 2. Đối Tượng Người Dùng

**Người dùng chính:** Bố - người chưa có kinh nghiệm về lập trình.
**Đặc điểm:**
*   Không quen thuộc với các thuật ngữ kỹ thuật.
*   Thích các hướng dẫn đơn giản, đi thẳng vào vấn đề.
*   Cần một không khí gần gũi, khích lệ và kiên nhẫn.

## 3. Các Tính Năng Cốt Lõi (MVP)

*   **Giao diện kể chuyện (Storytelling Interface):**
    *   Trải nghiệm toàn màn hình, nội dung được trình bày dưới dạng các "slide" hoặc "cảnh" nối tiếp nhau.
*   **Điều hướng bằng bàn phím (Keyboard Navigation):**
    *   Người dùng sử dụng phím mũi tên phải (`→`) để đi tới cảnh tiếp theo.
    *   Sử dụng phím mũi tên trái (`←`) để quay lại cảnh trước đó.
    *   Loại bỏ hoàn toàn việc cuộn trang.
*   **Nội dung được chia thành các chương nhỏ:**
    *   Mỗi chương là một câu chuyện nhỏ, giải thích một khái niệm lập trình.
    *   **Ví dụ:**
        *   *Chương 1: Code là gì?* (Dùng các ví dụ đời thường để giải thích).
        *   *Chương 2: "Vibe" đầu tiên* (Bài học "Hello, World!" được làm mới lại cho thú vị hơn).
        *   *Chương 3: Những viên gạch đầu tiên* (Giải thích về biến, kiểu dữ liệu qua hình ảnh ẩn dụ).
*   **Minh họa bằng code:**
    *   Các đoạn code được trình bày sạch sẽ, dễ đọc, có highlight cú pháp.
*   **Ngôn ngữ 100% Tiếng Việt:**
    *   Toàn bộ nội dung trên trang web sẽ sử dụng Tiếng Việt.

## 4. Luồng Người Dùng (User Flow)

1.  Người dùng truy cập vào trang web.
2.  Màn hình chào mừng xuất hiện, mời gọi bắt đầu hành trình.
3.  Người dùng nhấn phím `→`.
4.  Màn hình chuyển cảnh mượt mà sang slide tiếp theo.
5.  Câu chuyện tiếp tục được hé lộ qua từng cảnh, kiến thức được giới thiệu tuần tự.
6.  Người dùng có thể quay lại bằng phím `←` bất cứ lúc nào.

## 5. Yêu Cầu Phi Chức Năng

*   **Hiệu năng:** Tốc độ tải trang nhanh, hiệu ứng chuyển cảnh mượt mà.
*   **Tương thích:** Ưu tiên hiển thị tốt trên màn hình máy tính/laptop.
