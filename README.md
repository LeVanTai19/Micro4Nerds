# 🛍️ Ứng dụng Thương mại điện tử Android (Offline-First)

> Ứng dụng mua sắm trực tuyến (Native Android) được xây dựng bằng **Java**, áp dụng kiến trúc **MVVM** và cơ chế đồng bộ dữ liệu **Offline**.

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=Firebase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

## 📱 Screenshots (Ảnh minh họa)

| Đang nhập & đăng ký | Màn hình chính | Chi tiết sản phẩm | Giỏ hàng |
|:-------------------:|:--------------:|:-----------------:|:--------:|
| <img src="https://github.com/user-attachments/assets/ac095a88-a8d3-4d18-acee-a748df38165c" width="200"> | <img src="https://github.com/user-attachments/assets/3f4478d8-99e7-43f3-ae96-89ba5060d013" width="200"> | <img src="https://github.com/user-attachments/assets/c2d13d03-7d20-412c-98c4-a963a153da8c"  width="200"> | <img src="https://github.com/user-attachments/assets/6b90387c-268c-4c7f-b734-bbef168d525e" width="200"> |

*(Lưu ý: Thay thế `LINK_ANH_CUA_BAN` bằng link ảnh thực tế của bạn)*

## 📖 Giới thiệu dự án

Dự án này là Đồ án môn học Phát triển Ứng dụng Di động. Mục tiêu chính là xây dựng một ứng dụng Client E-commerce giải quyết vấn đề kết nối mạng không ổn định, mang lại trải nghiệm mua sắm liền mạch.

**Điểm nổi bật (Key Highlight):** Ứng dụng tuân thủ chiến lược **Offline-First**. Sử dụng SQLite làm "Single Source of Truth" (Nguồn dữ liệu duy nhất) để đảm bảo người dùng có thể lướt sản phẩm và quản lý giỏ hàng với độ trễ bằng 0 (zero latency), đồng thời đồng bộ ngầm (background sync) với Firebase Firestore.

## 🛠️ Công nghệ & Kiến trúc

*   **Ngôn ngữ:** Java
*   **Kiến trúc:** MVVM (Model - View - ViewModel) + Repository Pattern
*   **Local Database:** SQLite (Custom DAO & Helper)
*   **Backend:** Firebase Authentication (Google Sign-In), Firebase Firestore
*   **UI/UX:** ConstraintLayout, RecyclerView, Glide (Image Loading), Material Design
*   **Version Control:** Git/GitHub (Feature Branch Workflow)

## 👨‍💻 Đóng góp của tôi (Vai trò: Team Leader)

Dự án này là nỗ lực hợp tác của nhóm 4 thành viên. Với vai trò **Team Leader**, tôi chịu trách nhiệm thiết kế cấu trúc dự án, triển khai UI cốt lõi và tích hợp các module logic quan trọng.

**Các nhiệm vụ cụ thể tôi đảm nhận:**

*   **Project Management (Quản lý dự án):**
    *   Thiết kế Project Structure và lựa chọn Tech Stack (MVVM, SQLite).
    *   Vẽ các sơ đồ: Use Case, Workflow, Class Diagram.
    *   Xây dựng tài liệu kỹ thuật và timeline phát triển.
*   **Frontend Development (UI):**
    *   Implement màn hình **Home** (Sử dụng RecyclerView với Grid Layout).
    *   Implement màn hình **Product Detail** (Xử lý các trạng thái UI phức tạp).
    *   Xử lý **Responsive Design** (Tối ưu hóa layout cho chế độ xoay ngang - Landscape mode).
*   **Backend Logic Integration:**
    *   Phát triển `ProductViewModel` để kết nối UI với tầng Repository.
    *   Xử lý logic **Search** (Lọc sản phẩm tại local).
    *   Tích hợp logic "Offline-First" vào tầng View (thông qua quan sát LiveData).

## 🚀 Tính năng chính

*   **Authentication:** Đăng nhập/Đăng ký bằng Email & **Google Sign-In**.
*   **Browsing:** Xem danh sách sản phẩm, tìm kiếm (Search), xem chi tiết.
*   **Offline Synchronization (Đồng bộ Offline):**
    *   Dữ liệu được cache vào SQLite local.
    *   App hoạt động mượt mà ngay cả khi mất Internet.
    *   Tự động Sync khi có mạng trở lại.
*   **Cart System:** Thêm vào giỏ, cập nhật số lượng, xóa sản phẩm (Lưu trữ Local).
*   **Checkout:** Đặt hàng và đồng bộ đơn hàng lên Firebase Firestore.
*   **Order History:** Xem lịch sử mua hàng.

## 📂 Cấu trúc thư mục

Dự án tuân thủ nguyên lý Clean Architecture cơ bản:

# Folder Structure
```text
com.ueh.edu.vn.md.micro4nerds
└── data
    ├── local                     # Xử lý dữ liệu Offline (SQLite)
    │   ├── SQLiteHelper.java      # CRUD Cache & Cart
    │   ├── SharedPrefManager.java # Lưu session, token
    │   └── dao/                   # (Tùy chọn) DAO nếu dùng Room
    │
    ├── remote                    # Firebase / API
    │   ├── FirebaseAuthDataSource.java
    │   ├── ProductRemoteDataSource.java
    │   └── OrderRemoteDataSource.java
    │
    ├── repository                # Điều phối Local & Remote
    │   ├── AuthRepository.java
    │   ├── ProductRepository.java
    │   ├── CartRepository.java
    │   └── OrderRepository.java
    │
    └── model                     # POJO Models
        ├── User.java
        ├── Product.java
        ├── CartItem.java
        └── Order.java

└── ui
    ├── viewmodel
    │   ├── AuthViewModel.java
    │   ├── ProductViewModel.java
    │   ├── CartViewModel.java
    │   └── OrderViewModel.java
    │
    ├── adapter
    │   ├── ProductAdapter.java
    │   ├── CartAdapter.java
    │   └── OrderAdapter.java
    │
    ├── auth
    │   ├── LoginActivity.java
    │   └── RegisterActivity.java
    │
    └── user                     # Các màn hình chính
        ├── HomeActivity.java
        ├── ProductDetailActivity.java
        ├── CartActivity.java
        ├── CheckoutActivity.java
        ├── OrderHistoryActivity.java
        └── ProfileActivity.java

└── utils
    ├── Constants.java
    ├── FormatUtils.java
    └── SystemUtils.java

MyApplication.java
```
## 🔧 Cài đặt (Installation)

1.  Clone repo về máy:
    ```bash
    git clone https://github.com/LeVanTai19/Micro4Nerds.git
    ```
2.  Mở dự án bằng **Android Studio**.
3.  Thêm file `google-services.json` của bạn (Cấu hình Firebase) vào thư mục `app/`.
4.  Build và Run.

---
*Phát triển bởi Lê Văn Tài và nhóm.*
