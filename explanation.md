# Bài tập 1 (Session 9): Khắc phục sự cố Pipeline CI/CD trên GitLab

## 1. Phân tích nguyên nhân gây lỗi

File `.gitlab-ci.yml` ban đầu gặp 3 lỗi và thiếu sót nghiêm trọng khiến pipeline thất bại khi chạy trên GitLab Runner mặc định:

1. **Sai cú pháp khai báo mảng `stages`:**
   - Từ khóa `stages` trong GitLab CI bắt buộc phải là một danh sách (YAML Array/List) có dấu `-` ở đầu mỗi phần tử. Việc viết `build_app` không có dấu `-` khiến YAML nhận diện sai kiểu dữ liệu (String thay vì Array) và gây lỗi cú pháp pipeline.

2. **Thiếu khai báo `image` chứa môi trường Java (JDK 17) / Gradle:**
   - GitLab Shared Runner sử dụng Docker Executor. Khi không khai báo `image`, hệ thống dùng image mặc định không cài đặt sẵn Java Development Kit (JDK).
   - Công cụ Gradle Wrapper (`./gradlew`) bắt buộc phải có `java` để chạy. Việc thiếu JDK khiến hệ thống báo lỗi `command not found` ngay khi khởi chạy lệnh build.

3. **Thiếu cấp quyền thực thi cho `gradlew` (`chmod +x`):**
   - Trong môi trường phát triển đa nền tảng (đặc biệt khi commit từ Windows), file `gradlew` thường thiếu bit quyền thực thi (`+x`) trên Linux. Bổ sung `chmod +x ./gradlew` trong `before_script` giúp đảm bảo file luôn chạy được trên container Linux.

## 2. File `.gitlab-ci.yml` sau khi khắc phục

```yaml
image: gradle:8.5-jdk17

stages:
  - build_app

before_script:
  - chmod +x ./gradlew

build_job:
  stage: build_app
  script:
    - ./gradlew clean build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 1 day