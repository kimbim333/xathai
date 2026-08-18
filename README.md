# Bản đồ điểm xả thải & điểm đổ rác – Xí nghiệp Thủy lợi Thanh Trì

Bản đồ tương tác hiển thị:
- **53 điểm xả thải** (sinh hoạt / công nghiệp) dọc các tuyến kênh Tô Lịch, Vĩnh Quỳnh - Tả Thanh Oai, Siêu Quần, Hữu Hòa, Lách Gara...
- **12 điểm đổ rác / tập kết rác** dọc sông Tô Lịch và sông Hòa Bình

Có nút **"Vị trí của tôi"** dùng GPS điện thoại để định vị trực tiếp trên bản đồ, và nút **"Chỉ đường đến đây"** ở mỗi điểm để mở Google Maps chỉ đường — rất tiện khi đi rà soát thực địa.

## Cách đưa lên GitHub Pages để có link chia sẻ (miễn phí, 5 phút)

### Bước 1: Tạo tài khoản GitHub (nếu chưa có)
Vào https://github.com và đăng ký miễn phí.

### Bước 2: Tạo repository mới
1. Bấm nút **"+"** góc trên bên phải → **New repository**
2. Đặt tên, ví dụ: `ban-do-xa-thai-thanh-tri`
3. Chọn **Public**
4. Bấm **Create repository**

### Bước 3: Upload file
1. Trong repo vừa tạo, bấm **"Add file" → "Upload files"**
2. Kéo thả file `index.html` (và `README.md` nếu muốn) vào
3. Bấm **Commit changes**

### Bước 4: Bật GitHub Pages
1. Vào tab **Settings** của repo
2. Menu bên trái chọn **Pages**
3. Ở mục **Source**, chọn nhánh **main**, thư mục **/ (root)** → **Save**
4. Đợi khoảng 1 phút, GitHub sẽ hiện link dạng:
   ```
   https://<tên-tài-khoản>.github.io/ban-do-xa-thai-thanh-tri/
   ```

### Bước 5: Gửi link cho mọi người
Copy link ở Bước 4, gửi qua Zalo/Email — ai bấm vào trên điện thoại đều mở được ngay bằng trình duyệt, không cần cài app, không cần đăng nhập.

## Lưu ý khi dùng ngoài thực địa

- Cần bật **định vị (GPS)** và **cho phép trình duyệt truy cập vị trí** khi được hỏi
- Trên iPhone nên dùng Safari, Android dùng Chrome để định vị chính xác nhất
- Nút "Chỉ đường đến đây" sẽ mở app Google Maps/Apple Maps có sẵn trên máy để dẫn đường

## Cập nhật dữ liệu sau này

Dữ liệu 2 lớp điểm nằm trong file `index.html`, ở 2 biến JavaScript `DATA` (điểm xả thải) và `RAC_DATA` (điểm đổ rác). Nếu có thêm điểm mới, gửi lại file Excel gốc để cập nhật, rồi upload đè file `index.html` mới lên GitHub (Add file → Upload files, chọn "Commit changes") là link cũ sẽ tự cập nhật nội dung mới.
