# Giải pháp sử dụng chữ ký điện tử

### 2. Khái niệm chữ ký điện tử
- _“Chữ ký điện tử”_ là thông tin đi kèm theo dữ liệu (văn bản, hình ảnh, video...) nhằm mục đích xác định người chủ của dữ liệu đó.
- Chữ ký điện tử được sử dụng trong các giao dịch điện tử. Xuất phát từ thực tế, chữ ký điện tử cũng cần đảm bảo các chức năng: xác định được người chủ của một dữ liệu nào đó: văn bản, ảnh, video, ... dữ liệu đó có bị thay đổi hay không.

### 3. Tạo chữ ký điện tử
- Sử dụng các ứng dụng hỗ trợ tạo chữ ký điện tử từ khóa bí mật, khóa bí mật do nhà cung cấp dịch vụ chứng thức chữ ký số công cộng cấp được lưu giữ dưới dạng tệp tin (có mật khẩu khi sử dụng).
- Để an toàn và chống copy khóa bí mật một số nhà cung cấp dịch vụ lưu trữ khóa bí mật trong một thiết bị phần cứng chuyên dụng là USB Token hoặc SmartCard. Thiết bị này sẽ đảm bảo khóa bí mật được lưu trữ an toàn, không thể sao chép hay nhân bản được và cũng không thể bị virus phá hỏng.

### 4. Áp dụng ký điện tử vào Oracle
- Về mặt cơ bản thì Oracle không tích hợp loại mã hóa bất đối xứng (ví dụ như cơ chế RSA). Muốn sử dụng ta có thể cài đặt thêm package OraRSA giúp cho Oracle có thể áp dụng mã hóa RSA.
- Ta có thể download bản xài thử tại https://www.didisoft.com/ora-rsa/

 ### 4.1 Cài đặt
 - Ta sử dụng file loadjava.bat trong thư mục BIN của Oracle database instance:

  `loadjava.bat -r -v – u user/pass [extraction folder]\SetupFiles\jce-jdk13-152.jar`

  `loadjava.bat -r -v – u user/pass [extraction folder]\SetupFiles\ora-rsa-1.1.0.jar`
 - Ta phải đăng ký ORA_RSA PL/SQL Package cho Oracle thông qua SQL plus hoặc SQL Developer:

  `[extraction folder]/SetupFiles/Ora_RSA_Pack age.sql`

  `[extraction folder]/SetupFiles/Ora_RSA_Pack age_Body.sql` 
 - Ta cho user/schema cụ thể thực thi để có thể chạy được cơ chế đó:

  `CALL dbms_java.grant_permission( 'user', 'SYS:java.security.SecurityPermission', 'putProviderProperty.BC', '' );`

  `CALL dbms_java.grant_permission( 'user', 'SYS:java.security.SecurityPermission', 'insertProvider.BC', '' );  `

 ### 4.2 Tạo chữ ký điện tử 
 - Để tạo chữ ký điện tử cho một trường cụ thể thì ta càn có một RSA private key. 
 - ORA RSA sẽ cast private key này thành dạng RAW và ghép vào dữ liệu cũng đã chuyển thành RAW.
 - Sau đó ORA RSA sẽ áp dụng phương pháp hash cụ thể để biến đổi thông tin.

 ### 4.3 Xác thực chữ ký điện tử 
 - Để xác thực rằng chữ ký điện tử có chính xác hay không thì ta cần 3 thứ: dữ liệu input, chữ ký điện tử và RSA public key tương ứng dùng để giả mã.
 - ORA RSA sẽ load dữ liệu của public key và tiến hành dùng key này để giải mã dữ liệu gửi đến, nếu giả mã được thì chứng thực được đúng do A gửi.
   

