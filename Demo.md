# Giải pháp sử dụng chữ ký điện tử

### 1. Khái niệm chữ ký điện tử
- _“Chữ ký điện tử”_ là thông tin đi kèm theo dữ liệu (văn bản, hình ảnh, video...) nhằm mục đích xác định người chủ của dữ liệu đó.
- Chữ ký điện tử được sử dụng trong các giao dịch điện tử. Xuất phát từ thực tế, chữ ký điện tử cũng cần đảm bảo các chức năng: xác định được người chủ của một dữ liệu nào đó: văn bản, ảnh, video, ... dữ liệu đó có bị thay đổi hay không.

### 2. Tạo chữ ký điện tử
- Sử dụng các ứng dụng hỗ trợ tạo chữ ký điện tử từ khóa bí mật, khóa bí mật do nhà cung cấp dịch vụ chứng thức chữ ký số công cộng cấp được lưu giữ dưới dạng tệp tin (có mật khẩu khi sử dụng).
- Để an toàn và chống copy khóa bí mật một số nhà cung cấp dịch vụ lưu trữ khóa bí mật trong một thiết bị phần cứng chuyên dụng là USB Token hoặc SmartCard. Thiết bị này sẽ đảm bảo khóa bí mật được lưu trữ an toàn, không thể sao chép hay nhân bản được và cũng không thể bị virus phá hỏng.

### 3. Áp dụng ký điện tử vào Oracle
- Về mặt cơ bản thì Oracle không tích hợp loại mã hóa bất đối xứng (ví dụ như cơ chế RSA). Muốn sử dụng ta có thể cài đặt thêm package OraRSA giúp cho Oracle có thể áp dụng mã hóa RSA.
- Ta có thể download bản xài thử tại https://www.didisoft.com/ora-rsa/

 ### 3.1 Bối cảnh
 - Ta cần xác định thông tin lương của nhân viên có phải do trưởng dự án thiết lập hay không. 
 - Ta sẽ áp dụng mã hóa cho trường lương của nhân viên trong bảng Nhan Vien.  

 ### 4.2 Tạo chữ ký điện tử 
 - Để tạo chữ ký điện tử cho trường lương thì ta càn có một RSA private key và key này sẽ do trưởng dự án giữ.
 - Trưởng dự án sẽ đưa cho các nhân viên thuộc dự án mình quản lý các public key dùng cho việc giải mã. 
 - Ta tiến hành cast private key này thành dạng RAW và ghép vào dữ liệu cũng đã chuyển thành RAW.
 - Sau đó áp dụng phương pháp hash cụ thể cho thông tin lương.

 ### 4.3 Xác thực chữ ký điện tử 
 - Để xác thực rằng chữ ký điện tử có chính xác hay không thì ta cần 3 thứ: dữ liệu lương, chữ ký điện tử và RSA public key tương ứng dùng để giả mã.
 - Khi nhân viên truy cập vào trường lương thì họ sẽ dùng thông tin public key do trưởng dự án mà mình tham gia để tiến hành giải mã trường lương.
 - Nếu giả mã được thì chứng thực được lương đó do chính trưởng dự án mà họ tham gia thiết lập và xem được lương, ngược lại thì không thể xem được.
   

