# HỆ THỐNG QUẢN LÝ KHÁM BỆNH VÀ LỊCH SỬ ĐIỀU TRỊ

## Mô Tả Chương Trình
Một hệ thống quản lý bệnh nhân toàn diện tại bệnh viện sử dụng cấu trúc dữ liệu **Queue** để quản lý hàng đợi khám bệnh và **Stack** để quản lý lịch sử đơn thuốc/khám bệnh của từng bệnh nhân.

## Cấu Trúc Lớp (OOP)

### 1. **Interface IManagement**
- Định nghĩa các phương thức chung:
  - `add()`: Thêm bệnh nhân mới
  - `display()`: Hiển thị danh sách
  - `search()`: Tìm kiếm bệnh nhân
  - `sort()`: Sắp xếp danh sách

### 2. **Lớp Trừu Tượng Person**
```java
public abstract class Person {
    protected String id;
    protected String fullName;
    protected int age;
    
    public abstract void showInfo();
}
```
- Là lớp cha cho tất cả các nhân vật trong hệ thống

### 3. **Lớp Patient (Bệnh Nhân)**
```java
public class Patient extends Person {
    protected String medicalCondition;
    protected Stack<String> history;
    
    // Phương thức để thêm vào lịch sử và hiển thị lịch sử
}
```
- Kế thừa từ `Person`
- Có Stack lưu trữ lịch sử điều trị (LIFO)

### 4. **Lớp EmergencyPatient (Bệnh Nhân Cấp Cứu)**
```java
public class EmergencyPatient extends Patient {
    private int priorityLevel; // 1=Cao nhất, 2=Cao, 3=Trung bình, 4=Thấp
}
```
- Kế thừa từ `Patient`
- Có mức độ ưu tiên

### 5. **Lớp HospitalManagement**
- Quản lý toàn bộ hệ thống
- Sử dụng `PriorityQueue` để xếp hàng (bệnh nhân cấp cứu được ưu tiên)
- Sử dụng `ArrayList` lưu tất cả bệnh nhân để tìm kiếm lịch sử

## Chức Năng Chính

### Menu Điều Khiển:

1. **Đăng Ký Khám Bệnh (Create)**
   - Thêm bệnh nhân mới vào hàng đợi
   - Có tùy chọn đăng ký bệnh nhân cấp cứu với mức độ ưu tiên
   - Kiểm tra mã ID không trùng lặp

2. **Gọi Khám Bệnh (Delete/Update)**
   - Lấy bệnh nhân đầu tiên từ hàng đợi (dequeue)
   - Cập nhật chẩn đoán/tên thuốc
   - Thêm vào Stack lịch sử của bệnh nhân

3. **Xem Danh Sách Hàng Đợi (Read)**
   - Hiển thị tất cả bệnh nhân đang chờ khám
   - Hiển thị thông tin: ID, Tên, Tuổi, Tình trạng, Mức độ ưu tiên (nếu có)

4. **Tìm Kiếm Bệnh Nhân (Search)**
   - Tìm theo mã ID hoặc tên
   - Hiển thị thông tin bệnh nhân

5. **Sắp Xếp Hàng Đợi (Sort)**
   - Sắp xếp theo độ tuổi
   - Sắp xếp theo mức độ ưu tiên (cho bệnh nhân cấp cứu)

6. **Xem Lịch Sử Điều Trị**
   - Hiển thị Stack lịch sử của bệnh nhân (LIFO)
   - Các lần khám/dùng thuốc gần nhất hiện ra trước

7. **Thoát**
   - Kết thúc chương trình

## Cấu Trúc Dữ Liệu

### Queue (Hàng Đợi)
- **Loại**: PriorityQueue
- **Mục đích**: Quản lý hàng đợi khám bệnh
- **Ưu tiên**: 
  - Bệnh nhân cấp cứu được ưu tiên (priorityLevel = 1 ưu tiên nhất)
  - Bệnh nhân thường xếp sau

### Stack (Ngăn Xếp)
- **Loại**: Java Stack<String>
- **Mục đích**: Lưu trữ lịch sử điều trị của từng bệnh nhân
- **Đặc điểm**: LIFO (Last In First Out)

## Hướng Dẫn Sử Dụng

1. **Chạy chương trình**:
   ```bash
   java Main
   ```

2. **Ví dụ sử dụng**:
   - Chọn `1` để đăng ký bệnh nhân mới
   - Nhập thông tin bệnh nhân
   - Chọn `2` để gọi bệnh nhân khám
   - Chọn `6` để xem lịch sử điều trị

## Tính Năng Nổi Bật

✅ **Quản lý hàng đợi thông minh**: Bệnh nhân cấp cứu được ưu tiên dựa trên mức độ  
✅ **Lịch sử điều trị**: Mỗi bệnh nhân có Stack lưu trữ lịch sử  
✅ **Tìm kiếm nhanh**: Hỗ trợ tìm theo ID hoặc tên  
✅ **Sắp xếp linh hoạt**: Sắp xếp theo tuổi hoặc mức độ ưu tiên  
✅ **Giao diện thân thiện**: Menu rõ ràng với các biểu tượng trực quan  

## Lưu Ý Kỹ Thuật

- **Ngôn ngữ**: Java 17+ (sử dụng Switch Expression)
- **Cấu trúc dữ liệu**: Queue, Stack, List, Comparator
- **Lập trình hướng đối tượng**: Kế thừa, trừu tượng hóa, giao diện

---
**Tác giả**: Hệ thống quản lý bệnh viện  
**Ngày tạo**: 2026

