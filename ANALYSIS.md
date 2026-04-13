# Phân Tích Lỗi: Data Binding RestaurantProfile

## Tổng Quan Vấn Đề

Khi submit form cập nhật hồ sơ nhà hàng, có 2 lỗi chính:
1. **Tên cửa hàng (name) luôn bị NULL**
2. **Checkbox trạng thái Active không hoạt động đúng**

---

## Phân Tích Chi Tiết

### **Vấn Đề 1: Tên Cửa Hàng Bị NULL**

#### **Nguyên Nhân Root Cause:**

**Mã HTML hiện tại (Sai):**
```html
<input type="text" name="restaurantName" />
```

**Mã Java Model (RestaurantProfile):**
```java
private String name;
```

#### **Giải Thích Luồng Data Binding:**

Spring Data Binding hoạt động dựa trên **Property Binding by Name**:
- Form gửi dữ liệu: `restaurantName=Tên cửa hàng`
- Spring tìm trong Java object một property có tên **chính xác** là: `restaurantName`
- Nhưng Java object chỉ có property: `name` (không phải `restaurantName`)
- Kết quả: **Spring không tìm thấy property khớp** → dữ liệu bị bỏ qua → `name` vẫn là `null`

#### **Giải Pháp:**
HTML phải dùng `name="name"` để khớp với property `name` trong Java:
```html
<input type="text" name="name" />
```

---

### **Vấn Đề 2: Checkbox Active Không Hoạt Động**

#### **Nguyên Nhân Root Cause:**

**Mã HTML hiện tại (Sai):**
```html
<input type="checkbox" name="active" value="MỞ_CỬA" />
```

**Mã Java Model (RestaurantProfile):**
```java
private boolean active;
```

#### **Giải Thích Luồng Data Binding:**

**Vấn đề 1 - Checkbox không gửi dữ liệu khi unchecked:**
- Checkbox HTML chỉ gửi dữ liệu **khi được checked**
- Nếu unchecked → form **không gửi giá trị nào** cho `name="active"`
- Backend nhận được: **không có key "active"** trong request
- Kết quả: `active` vẫn giữ giá trị cũ (hoặc default)

**Vấn đề 2 - Kiểu dữ liệu không khớp:**
- HTML gửi: `active=MỞ_CỬA` (String)
- Java property: `private boolean active` (boolean)
- Spring cần convert String → boolean, nhưng `"MỞ_CỬA"` **không phải là giá trị boolean hợp lệ** (chỉ `"true"`, `"false"`, `"on"`, `"yes"`, `""` mới được convert)
- Kết quả: **Conversion error hoặc giá trị sai**

#### **Giải Pháp HTML Thuần:**

**Cách 1: Checkbox + Hidden Field (Đơn giản, an toàn nhất)**
```html
<!-- Hidden field luôn gửi false -->
<input type="hidden" name="active" value="false" />
<!-- Checkbox override với true khi checked -->
<input type="checkbox" name="active" value="true" />
```

**Cách 2: Checkbox với value="true" (Phổ biến trong Spring)**
```html
<input type="checkbox" name="active" value="true" />
```
Spring tự động convert `"true"` → `true` (boolean)

**Cách 3: Sử dụng `type="hidden"` và `type="checkbox"` kép (Thymeleaf style)**
```html
<input type="hidden" name="_active" value="on" />
<input type="checkbox" name="active" value="on" />
```

---

## Tóm Tắt Sai Lầm & Cách Sửa

| Vấn Đề | Nguyên Nhân | Sửa Lại |
|--------|-----------|--------|
| **name bị NULL** | HTML dùng `name="restaurantName"`<br/>nhưng Java chỉ có `name` | Đổi thành `name="name"` |
| **checkbox không gửi false** | Checkbox HTML không gửi gì khi unchecked | Thêm `<input type="hidden" name="active" value="false" />` |
| **checkbox value sai kiểu** | HTML gửi `"MỞ_CỬA"`<br/>nhưng Java cần boolean | Dùng `value="true"` hoặc bỏ value đi |

---

## Reference: Spring Data Binding Rules

1. **Property Naming**: Form field name phải **khớp chính xác** với Java property name (case-sensitive)
2. **Checkbox Behavior**: 
   - Checked ✓ → gửi value
   - Unchecked ✗ → không gửi gì → property giữ giá trị cũ
3. **Type Conversion**: Spring tự convert String → targeted type, nhưng value phải hợp lệ
4. **Boolean Convention**: Checkbox thường dùng `value="true"` hoặc không có value để Spring tự convert

