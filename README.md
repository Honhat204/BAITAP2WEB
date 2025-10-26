# BAITAP2WEB
Bài tập 02: Lập trình web.
==============================
NGÀY GIAO: 19/10/2025
==============================
DEADLINE: 26/10/2025
==============================
1. Sử dụng github để ghi lại quá trình làm, tạo repo mới, để truy cập public, edit file `readme.md`:
   chụp ảnh màn hình (CTRL+Prtsc) lúc đang làm, paste vào file `readme.md`, thêm mô tả cho ảnh.
2. NỘI DUNG BÀI TẬP:
2.1. Cài đặt Apache web server:
- Vô hiệu hoá IIS: nếu iis đang chạy thì mở cmd quyền admin để chạy lệnh: iisreset /stop
- Download apache server, giải nén ra ổ D, cấu hình các file:
  + D:\Apache24\conf\httpd.conf
  + D:Apache24\conf\extra\httpd-vhosts.conf
  để tạo website với domain: fullname.com
  code web sẽ đặt tại thư mục: `D:\Apache24\fullname` (fullname ko dấu, liền nhau)
- sử dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain này
  ví dụ sv tên là: `Đỗ Duy Cốp` thì tạo website với domain là fullname ko dấu, liền nhau: `doduycop.com`
- thao tác dòng lệnh trên file `D:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache.
2.2. Cài đặt nodejs và nodered => Dùng làm backend:
- Cài đặt nodejs:
  + download file `https://nodejs.org/dist/v20.19.5/node-v20.19.5-x64.msi`  (đây ko phải bản mới nhất, nhưng ổn định)
  + cài đặt vào thư mục `D:\nodejs`
- Cài đặt nodered:
  + chạy cmd, vào thư mục `D:\nodejs`, chạy lệnh `npm install -g --unsafe-perm node-red --prefix "D:\nodejs\nodered"`
  + download file: https://nssm.cc/release/nssm-2.24.zip
    giải nén được file nssm.exe
    copy nssm.exe vào thư mục `D:\nodejs\nodered\`
  + tạo file "D:\nodejs\nodered\run-nodered.cmd" với nội dung (5 dòng sau):
@echo off
REM fix path
set PATH=D:\nodejs;%PATH%
REM Run Node-RED
node "D:\nodejs\nodered\node_modules\node-red\red.js" -u "D:\nodejs\nodered\work" %*
  + mở cmd, chuyển đến thư mục: `D:\nodejs\nodered`
  + cài đặt service `a1-nodered` bằng lệnh: nssm.exe install a1-nodered "D:\nodejs\nodered\run-nodered.cmd"
  + chạy service `a1-nodered` bằng lệnh: `nssm start a1-nodered`
2.3. Tạo csdl tuỳ ý trên mssql (sql server 2022), nhớ các thông số kết nối: ip, port, username, password, db_name, table_name
2.4. Cài đặt thư viện trên nodered:
- truy cập giao diện nodered bằng url: http://localhost:1880
- cài đặt các thư viện: node-red-contrib-mssql-plus, node-red-node-mysql, node-red-contrib-telegrambot, node-red-contrib-moment, node-red-contrib-influxdb, node-red-contrib-duckdns, node-red-contrib-cron-plus
- Sửa file `D:\nodejs\nodered\work\settings.js` : 
  tìm đến chỗ adminAuth, bỏ comment # ở đầu dòng (8 dòng), thay chuỗi mã hoá mật khẩu bằng chuỗi mới
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "chuỗi_mã_hoá_mật_khẩu",
            permissions: "*"
        }]
    },   
   với mã hoá mật khẩu có thể thiết lập bằng tool: https://tms.tnut.edu.vn/pw.php
- chạy lại nodered bằng cách: mở cmd, vào thư mục `D:\nodejs\nodered` và chạy lệnh `nssm restart a1-nodered`
  khi đó nodered sẽ yêu cầu nhập mật khẩu mới vào được giao diện cho admin tại: http://localhost:1880
2.5. tạo api back-end bằng nodered:
- tại flow1 trên nodered, sử dụng node `http in` và `http response` để tạo api
- thêm node `MSSQL` để truy vấn tới cơ sở dữ liệu
- logic flow sẽ gồm 4 node theo thứ tự sau (thứ tự nối dây): 
  1. http in  : dùng GET cho đơn giản, URL đặt tuỳ ý, ví dụ: /timkiem
  2. function : để tiền xử lý dữ liệu gửi đến
  3. MSSQL: để truy vấn dữ liệu tới CSDL, nhận tham số từ node tiền xử lý
  4. http response: để phản hồi dữ liệu về client: Status Code=200, Header add : Content-Type = application/json
  có thể thêm node `debug` để quan sát giá trị trung gian.
- test api thông qua trình duyệt, ví dụ: http://localhost:1880/timkiem?q=thị
2.6. Tạo giao diện front-end:
- html form gồm các file : index.html, fullname.js, fullname.css
  cả 3 file này đặt trong thư mục: `D:\Apache24\fullname`
  nhớ thay fullname là tên của bạn, viết liền, ko dấu, chữ thường, vd tên là Đỗ Duy Cốp thì fullname là `doduycop`
  khi đó 3 file sẽ là: index.html, doduycop.js và doduycop.css
- index.html và fullname.css: trang trí tuỳ ý, có dấu ấn cá nhân, có form nhập được thông tin.
- fullname.js: lấy dữ liệu trên form, gửi đến api nodered đã làm ở bước 2.5, nhận về json, dùng json trả về để tạo giao diện phù hợp với kết quả truy vấn của bạn.
2.7. Nhận xét bài làm của mình:
- đã hiểu quá trình cài đặt các phần mềm và các thư viện như nào?
- đã hiểu cách sử dụng nodered để tạo api back-end như nào?
- đã hiểu cách frond-end tương tác với back-end ra sao?
==============================
TIÊU CHÍ CHẤM ĐIỂM:
1. y/c bắt buộc về thời gian: ko quá Deadline, quá: 0 điểm (ko có ngoại lệ)
2. cài đặt được apache và nodejs và nodered: 1đ
3. cài đặt được các thư viện của nodered: 1đ
4. nhập dữ liệu demo vào sql-server: 1đ
5. tạo được back-end api trên nodered, test qua url thành công: 1đ
6. tạo được front-end html css js, gọi được api, hiển thị kq: 1đ
7. trình bày độ hiểu về toàn bộ quá trình (mục 2.7): 5đ
==============================
GHI CHÚ:
1. yêu cầu trên cài đặt trên ổ D, nếu máy ko có ổ D có thể linh hoạt chuyển sang ổ khác, path khác.
2. có thể thực hiện trực tiếp trên máy tính windows, hoặc máy ảo
3. vì csdl là tuỳ ý: sv cần mô tả rõ db chứa dữ liệu gì, nhập nhiều dữ liệu test có nghĩa, json trả về sẽ có dạng như nào cũng cần mô tả rõ.
4. có thể xây dựng nhiều API cùng cơ chế, khác tính năng: như tìm kiếm, thêm, sửa, xoá dữ liệu trong DB.
5. bài làm phải có dấu ấn cá nhân, nghiêm cấm mọi hình thức sao chép, gian lận (sẽ cấm thi nếu bị phát hiện gian lận).
6. bài tập thực làm sẽ tốn nhiều thời gian, sv cần chứng minh quá trình làm: save file `readme.md` mỗi khoảng 15-30 phút làm : lịch sử sửa đổi sẽ thấy quá trình làm này!
7. nhắc nhẹ: github ko fake datetime được.
8. sv được sử dụng AI để tham khảo.
==============================
DEADLINE: 26/10/2025
==============================
## BÀI LÀM
2.1. Cài đặt Apache web server:

Truy cập trang chủ của apache để cài đặt
ấn download -> a number of third party vendors
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2025-10-26 215139" src="https://github.com/user-attachments/assets/612e5510-7008-4e39-82e2-db90eb6bb638" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0ea58337-0a3c-4cb1-a94f-d3e4aa3b4779" />
Chọn bộ xử lí phù hợp với máy để tải xuống
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fa3f9968-e874-443c-878d-1bff336505a4" />
- Giải nén tại ổ D
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7918c844-ec8b-4bb8-bf9c-9d2d975564ee" />
- Cấu hình file D:\Apache24\conf\httpd.conf .
- <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f0077768-1f8b-49f2-9faa-4d09007c8b60" />
SeverName www.example.com:80 thành ServerName localhost:80f
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/e14a554e-13d5-4510-bd32-65e3f4777eeb" />
đổi Define SRVROOT "c:/Apache24 thành Define SRVROOT "D:/Apache24"
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/333155b6-6735-4802-a1e0-e255d0331c85" />
xóa dấu # tại phần Include conf/extra/httpd-vhosts.conf
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8925f1ed-441d-41c4-8cdf-2b895d7b6293" />
Cấu hình D:Apache24\conf\extra\httpd-vhosts.conf
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f64f78b0-c6df-46e3-97bd-484a8a9a4834" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/30289f50-3a1c-4dfb-9da0-f87ab17abd38" />
dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b406050b-4043-4cc8-9497-17ff740ebcb0" />
ketqua
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2025-10-26 165502" src="https://github.com/user-attachments/assets/24705ccf-730c-46a4-979b-ce39e71716f4" />
đặt nodejs và nodered => Dùng làm backend: - Cài đặt nodejs:
<img width="768" height="606" alt="Ảnh chụp màn hình 2025-10-26 165658" src="https://github.com/user-attachments/assets/e972a552-3311-4e8f-9480-43ab37508cdf" />
<img width="769" height="593" alt="Ảnh chụp màn hình 2025-10-26 165708" src="https://github.com/user-attachments/assets/bb8417c9-343f-4ffd-9b51-8fcd610fe8ba" />
- Chọn tải xuống ở ổ D -
- <img width="770" height="600" alt="Ảnh chụp màn hình 2025-10-26 165725" src="https://github.com/user-attachments/assets/ae861ff5-62e5-4c7b-bcb0-fd08c11f1302" />
<img width="768" height="599" alt="Ảnh chụp màn hình 2025-10-26 165739" src="https://github.com/user-attachments/assets/6756de64-3548-4baf-8792-4e0f946c6990" />
<img width="774" height="593" alt="Ảnh chụp màn hình 2025-10-26 165807" src="https://github.com/user-attachments/assets/4e0e1587-c953-4063-9903-3b8577691a74" />
<img width="771" height="598" alt="Ảnh chụp màn hình 2025-10-26 165817" src="https://github.com/user-attachments/assets/72c543ec-58eb-4a87-8b08-2cb137d40bf0" />
- Thư mục được cài đặt vào ổ D
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f8c2c16b-73f1-47f3-9f5c-a43af43775c9" />
đặt nodered -
<img width="931" height="596" alt="Ảnh chụp màn hình 2025-10-26 170521" src="https://github.com/user-attachments/assets/ea88922d-da74-4211-b74d-e774b966d9cd" />
- khởi động nodered :
<img width="1026" height="709" alt="Ảnh chụp màn hình 2025-10-26 171339" src="https://github.com/user-attachments/assets/34572515-f026-4cbe-95d9-62b8dd5de445" />
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2025-10-26 171825" src="https://github.com/user-attachments/assets/4d71fad9-079e-4983-9ecd-0930b80f43b7" />
2.3. Tạo csdl tuỳ ý trên mssql (sql server 2022)
  <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/42fa2166-ff60-4c84-897a-4ec7ae6f2fc8" />
  2.4: Cài đặt thư viên trên nodered - truy cập giao diện nodered bằng url: http://localhost:1880
  <img width="1920" height="1080" alt="Ảnh chụp màn hình 2025-10-26 171825" src="https://github.com/user-attachments/assets/9bfb968f-75eb-4f40-b8ab-5653a660316b" />
 cài đặt các thư viện: node-red-contrib-mssql-plus, node-red-node-mysql, node-red-contrib-telegrambot, node-red-contrib-moment, node-red-contrib-influxdb, node-red-contrib-duckdns, node-red-contrib-cron-plus
<img width="751" height="770" alt="Ảnh chụp màn hình 2025-10-26 173605" src="https://github.com/user-attachments/assets/dfdb3b2e-793f-4634-8108-e09351d06b9e" />
<img width="768" height="776" alt="Ảnh chụp màn hình 2025-10-26 173630" src="https://github.com/user-attachments/assets/a3d12c2d-da5b-40c8-bfa4-a93611a48fdd" />
- Sửa file `D:\nodejs\nodered\work\settings.js` : tìm đến chỗ adminAuth, bỏ comment # ở đầu dòng (8 dòng), thay chuỗi mã hoá mật khẩu bằng chuỗi mới adminAuth: { type: "credentials", users: [{ username: "admin", password: "chuỗi_mã_hoá_mật_khẩu", permissions: "*" }] },

<img width="1774" height="590" alt="Ảnh chụp màn hình 2025-10-26 173816" src="https://github.com/user-attachments/assets/ca9a580c-86b6-492f-9440-025e581c40a9" />

<img width="947" height="793" alt="Ảnh chụp màn hình 2025-10-26 173848" src="https://github.com/user-attachments/assets/f2e1cf78-565e-46b8-a0c6-0d9c4a299c94" />

<img width="1325" height="519" alt="Ảnh chụp màn hình 2025-10-26 174037" src="https://github.com/user-attachments/assets/3d67b755-5db8-425c-9b9c-3e2fa4852d32" />

<img width="899" height="487" alt="Ảnh chụp màn hình 2025-10-26 174158" src="https://github.com/user-attachments/assets/c30d2535-9c89-45ef-8c4d-b193bd3f3167" />
tạo api back-end bằng nodered:

<img width="1920" height="1080" alt="Ảnh chụp màn hình 2025-10-26 183653" src="https://github.com/user-attachments/assets/40d3b869-77b9-4cfd-a7ac-288dad2dcb49" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b5125f6d-b428-4fa3-af9e-65e6c5955d0e" />
2.6. Tạo giao diện front-end - html form gồm các file : index.html, fullname.js, fullname.css

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/39504639-ef1d-4e4e-a020-d2cf6f78ce09" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/87d766f2-08e7-4b24-82e8-1ae07c76706b" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a7c572b4-9bbb-4f38-a192-3f1d817ccf92" />
- kết quả -

- <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a62362f4-6d1c-40fc-b686-d0bb7fc9afdc" />
2.7 Đã hiểu quá trình cài đặt các phần mềm và các thư viện:
Sau khi hoàn thành toàn bộ các bước cài đặt và cấu hình hệ thống, em đã hiểu rõ hơn quy trình hoạt động của một ứng dụng web đầy đủ từ front-end đến back-end, cũng như cách các thành phần này giao tiếp với nhau thông qua API.

Về phần cài đặt phần mềm và thư viện:
Ban đầu, em gặp một chút khó khăn khi cài đặt Apache và Node.js vì phải cấu hình nhiều đường dẫn và file khác nhau, nhưng sau khi thực hiện lại theo hướng dẫn, em đã nắm được quy trình khá rõ ràng.
Em hiểu được cách Apache web server hoạt động, cách chỉnh file httpd.conf và httpd-vhosts.conf để tạo website riêng theo tên miền của mình, đồng thời biết cách “fake IP” trong file hosts để truy cập bằng domain tự đặt.
Khi chuyển sang Node.js và Node-RED, em nhận ra Node.js là môi trường chạy JavaScript phía server, còn Node-RED là công cụ hỗ trợ thiết kế luồng xử lý dữ liệu bằng giao diện trực quan, giúp xây dựng API nhanh và dễ quan sát hơn.
Em cũng học được cách sử dụng nssm để chạy Node-RED như một service tự động, giúp hệ thống ổn định và tiện lợi hơn.

Về phần tạo API backend bằng Node-RED:
Em đã hiểu rõ cách tạo một API bằng việc sử dụng 4 node cơ bản gồm: HTTP In, Function, MSSQL Plus và HTTP Response.
Mỗi node đóng vai trò riêng biệt trong quy trình xử lý dữ liệu: node HTTP In tiếp nhận yêu cầu từ client, node Function dùng để xử lý logic hoặc tham số, node MSSQL Plus truy vấn cơ sở dữ liệu SQL Server, và cuối cùng node HTTP Response gửi kết quả trả về cho trình duyệt.
Qua phần này, em học được cách viết code trong node Function để tạo truy vấn động đến cơ sở dữ liệu.
Ban đầu em chỉ truy vấn được một hàng dữ liệu, nhưng sau khi điều chỉnh, em đã hiểu cách lấy toàn bộ kết quả và trả về dạng JSON cho client.
Nhờ vậy, em nắm được cách hoạt động của REST API trong Node-RED, cách kết nối CSDL MSSQL và cách debug luồng dữ liệu bằng node Debug.

Về phần giao diện front-end và kết nối với back-end:
Em đã tạo giao diện web gồm 3 file: index.html, nonghonhat.js và nonghonhat.css trong thư mục D:\Apache24\nonghonhat.
Giao diện này có form nhập dữ liệu để người dùng gửi yêu cầu lên API Node-RED.
Em dùng JavaScript để viết hàm fetch() gọi đến địa chỉ API, sau đó nhận phản hồi JSON và hiển thị lên trang web.
Khi chạy thử, em nhận thấy quá trình trao đổi dữ liệu giữa front-end và back-end hoạt động chính xác: khi người dùng nhập thông tin, API được gọi, Node-RED truy vấn CSDL và kết quả hiển thị lên giao diện.
Điều này giúp em hiểu rất rõ nguyên lý hoạt động của mô hình Client – Server trong thực tế.

Tổng kết lại:
Sau khi hoàn thành bài thực hành, em không chỉ nắm được các bước cài đặt phần mềm (Apache, Node.js, Node-RED, MSSQL) mà còn hiểu được cách các thành phần đó phối hợp với nhau trong một hệ thống hoàn chỉnh.
Em cảm thấy đây là một bài thực hành rất hữu ích, giúp em hình dung rõ ràng quy trình xây dựng một ứng dụng web thực tế — từ việc cấu hình server, viết API đến thiết kế giao diện người dùng.
Nếu có thời gian, em muốn mở rộng thêm phần front-end cho đẹp hơn và bổ sung thêm các API như thêm, sửa, xóa dữ liệu để hệ thống trở nên hoàn thiện và linh hoạt hơn.













./.
