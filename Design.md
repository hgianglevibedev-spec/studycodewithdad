# Design Document: Học Code Cùng Bố

## 1. Triết Lý Thiết Kế

**"Kể chuyện, không giảng dạy."**

Mọi yếu tố thiết kế đều phải phục vụ mục tiêu dẫn dắt người dùng qua một câu chuyện hấp dẫn. Chúng ta muốn tạo ra một trải nghiệm khám phá, nơi kiến thức được "hé lộ" một cách tự nhiên thay vì bị "nhồi nhét".

## 2. Cảm Hứng

*   **Growth.design:** Học hỏi cách họ sử dụng hình ảnh, bong bóng thoại và các yếu tố đồ họa để tạo nên một câu chuyện liền mạch.
*   **Truyện tranh/Comic:** Sử dụng bố cục và cách sắp xếp các khung hình để tạo nhịp điệu cho câu chuyện.

## 3. Giao Diện Người Dùng (UI)

*   **Bố cục (Layout):**
    *   Toàn màn hình (Full-screen).
    *   Mỗi "cảnh" sẽ chiếm trọn màn hình.
    *   Nội dung được căn giữa để tập trung sự chú ý.
*   **Bảng màu (Color Palette):**
    *   **Nền:** Một màu nền ấm, nhẹ nhàng, không gây mỏi mắt (ví dụ: `#FDF6E3` - màu giấy cũ).
    *   **Màu chính:** Một màu sắc tươi sáng, thân thiện để tạo điểm nhấn (ví dụ: `#4A90E2` - màu xanh dương).
    *   **Màu chữ:** Màu tối, độ tương phản cao trên nền (ví dụ: `#333333`).
*   **Kiểu chữ (Typography):**
    *   Sử dụng một font chữ không chân (sans-serif) dễ đọc, có hỗ trợ Tiếng Việt tốt.
    *   **Gợi ý:** *Be Vietnam Pro*, *Inter*, hoặc *Lexend*.
    *   Kích thước chữ đủ lớn để đọc thoải mái.
*   **Icon và Hình ảnh:**
    *   Sử dụng các icon đơn giản, dễ hiểu.
    *   Hình ảnh minh họa theo phong cách vẽ tay (hand-drawn) hoặc vector đơn giản để tạo cảm giác thân thiện, gần gũi.

## 4. Trải Nghiệm Người Dùng (UX)

*   **Tương tác chính:**
    *   Nhấn phím `→` để đi tiếp.
    *   Nhấn phím `←` để quay lại.
*   **Hiệu ứng chuyển cảnh (Transitions):**
    *   Sử dụng hiệu ứng trượt ngang (slide) mượt mà, tốc độ vừa phải.
    *   Tránh các hiệu ứng phức tạp, gây mất tập trung.
*   **Phản hồi (Feedback):**
    *   Khi người dùng nhấn phím, cần có một phản hồi tức thì (ví dụ: hiệu ứng chuyển cảnh bắt đầu ngay lập tức).
*   **Sự đơn giản:**
    *   Giao diện không có các yếu tố thừa như menu, footer, hay sidebar ở màn hình chính. Sự tập trung là tuyệt đối.

## 5. Wireframe/Mockup Sơ Khởi

*   **Cảnh 1: Màn hình chào mừng**
    *   Dòng chữ lớn: "Bố ơi, mình cùng học code nhé?"
    *   Một hình ảnh minh họa đơn giản (ví dụ: hai nhân vật, một già một trẻ, ngồi cạnh nhau).
    *   Hướng dẫn nhỏ ở góc dưới: "Nhấn phím `→` để bắt đầu".
*   **Cảnh 2: Giới thiệu khái niệm**
    *   Bong bóng thoại xuất hiện bên cạnh một nhân vật.
    *   Nội dung: "Code giống như một công thức nấu ăn vậy..."
*   **Cảnh 3: Ví dụ về code**
    *   Một khung chứa đoạn code đơn giản.
    *   Các dòng code được highlight để giải thích từng phần.
