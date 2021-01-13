# http-https
# **HTTP VÀ HTTPS**
## **1. HTTP**
- HTTP hoạt động theo mô hình Client– Server. 
- Khi truy cập một trang web qua giao thức HTTP, trình duyệt sẽ thực hiện các phiên kết nối đến server của trang web đó thông qua địa chỉ IP do hệ thống phân giải tên miền DNS cung cấp. 
- Server khi nhận được request, sẽ trả về lệnh tương ứng giúp hiển thị website, bao gồm các nội dung như: văn bản, ảnh, video, âm thanh,…
- Dữ liệu được gửi đi qua giao thức HTTP (IP, username, password nhập vào trang web để login) cũng không được mã hóa và bảo mật.
 
-> Dễ bị lộ thông tin khi bị nghe lén (VD bắt gói tin bằng Wireshark)

 <img width="387" alt="Screenshot_1" src="https://user-images.githubusercontent.com/68786130/104394101-82926200-5578-11eb-94da-390801fe4652.png">

- Là giao thức không lưu trạng thái stateless protocol (server không lưu bất cứ dữ liệu nào giữa các yêu cầu)
# # 
**Các thành phần chính của HTTP**

### **a. HTTP Requests**
- HTTP Request Method: là phương thức để chỉ ra hành động mong muốn được thực hiện trên tài nguyên đã xác định

 <img width="484" alt="Screenshot_2" src="https://user-images.githubusercontent.com/68786130/104394563-75c23e00-5579-11eb-86e3-6b5adbec1832.png">

-> Request sử dụng method GET: được sử dụng để lấy lại thông tin từ Server một tài nguyên xác định

   Request Version là HTTP 1.1

   Host là kenh14.vn và 1 số thông tin đi kèm được Wireshark bắt được trong gói tin như Language, Encoding, Connection,…
- Bên cạnh GET còn có các method khác như POST, PUT, DELETE,…
+ POST: yêu cầu server chấp nhận thực thể được đính kèm trong Request được xác định bởi URI, ví dụ, thông tin khách hàng, file upload,…
+ PUT: Nếu URI đề cập đến 1 tài nguyên đã có, nó  sẽ bị sửa đổi. Nếu URI không trỏ đến 1 tài nguyên hiện có, thì server có thể tạo ra tài nguyên với URI hiện có

### **b. HTTP Reponses**

<img width="485" alt="Screenshot_3" src="https://user-images.githubusercontent.com/68786130/104394771-dcdff280-5579-11eb-8182-f2d8fdbbf7db.png">

 
-> Server trả về cho Client với Status Code: 301 (tự động chuyển hướng user đến vị trí mới của file – redirect)

<img width="485" alt="Screenshot_4" src="https://user-images.githubusercontent.com/68786130/104394879-10228180-557a-11eb-8f20-a8f5347d8b48.png">

 
-> Hay với trang web khác hiển thị Status Code là 200 OK – đây là phản hồi tiêu chuẩn cho các yêu cầu HTTP thành công


### **c. HTTP Caching**
- Trong các ứng dụng Web hiện nay, đều có cache lại kết quả của các câu truy vấn để trả về kết quả nhanh hơn
- HTTP Caching là việc chuyển 1 bản coppy các tài nguyên tĩnh phía Server xuống lưu ở dưới Client -> giúp ứng dụng Web load nhanh hơn (giảm thời gian trễ), giảm băng thông sử dụng, giảm số lần truy cập lên Server

<img width="484" alt="Screenshot_5" src="https://user-images.githubusercontent.com/68786130/104394962-3f38f300-557a-11eb-8a5c-a592aa777a66.png">
 
-> **Expires** cho biết Cache có thời hạn lưu trữ là bao lâu. Sau thời điểm này nếu Client vẫn muốn sử dụng file thì phải lên Server để download lại cũng như cập nhật thông tin Expires mới, còn nếu chưa hết hạn thì chỉ việc lấy thông tin từ cache để sử dụng mà không cần hỏi lại Server

**Last-Modified**: Server có thể bao gồm Last-Modified header cho biết ngày và thời gian mà một số content được sửa đổi lần cuối

**Cache-Control** xác định thời gian và nội dung được lưu trong cache như thế nào

**private:** content sẽ không được lưu trong bất kỳ proxies nào và nó sẽ chỉ được cached ở client

**public:** ngoài việc lưu cache ở client, còn có thể được cache bởi proxies, phục vụ cho các user khác

**max-age:** seconds xác định số giây cho mỗi content sẽ được cache

**no-store:** xác định content sẽ không được lưu vào cache.

**no-cache:** cache có thể được duy trì nhưng content được lưu trong cache sẽ được validate lại từ server

**must-revalidate:** thỉnh thoảng xảy ra khi gặp vấn đề về network và content không thể lấy về từ server, browser có thể phục vụ content cũ mà không cần validation.

### **d. HTTP Cookies**

- Cookie là một đoạn văn bản mà một Web server có thể lưu trên ổ cứng của user. 
- Cookie cho phép một website lưu các thông tin trên máy tính của người dùng và sau đó lấy lại nó. Các mẩu thông tin sẽ được lưu dưới dạng cặp tên – giá trị (name-value)

<img width="484" alt="Screenshot_6" src="https://user-images.githubusercontent.com/68786130/104395126-a060c680-557a-11eb-8ddf-7ab8cd675430.png">
 
- Cookie được chia làm 2 loại:

+ Session Cookie: Được lưu tạm thời trong bộ nhớ máy tính trong lúc user đang truy cập Website đó và sẽ tự động xóa khi đóng trình duyệt

VD: Tắt laptop đột ngột và khi mở lên, trình duyệt sẽ tự động hỏi user có muốn load lại những trang web vừa truy cập không  Session Cookie

+ Persistant Cookie: lưu trên ổ cứng máy tính và không bị xóa khi đóng trình duyệt, được dùng để cung cấp những hành vi, hành động của bạn khi truy cập Website đó

<img width="487" alt="Screenshot_7" src="https://user-images.githubusercontent.com/68786130/104395196-c71efd00-557a-11eb-8b8a-b2a534ba2415.png">
 
-> Hai trường Secure hay HttpOnly đều không có giá trị xác định, được cho vào cookie để xác nhận cookie có sử dụng nó hay không.

Secure có tác dụng làm cho trình duyệt phải sử dụng kết nối secure/encrypted - kết nối bảo mật, được mã hóa. Hoạt động khi server có sử dụng SSL. 

HttpOnly có tác dụng làm cho cookie chỉ được thao tác bởi server mà không bị thao tác bởi các script phía người dùng.

### **e. CORS – Cross-Origin Resource Sharing**

Trước hiểu cần hiểu về SOP (Same-origin Policy)

- Là cơ chế bảo mật quan trọng trong trình duyệt

- Hạn chế Document hoặc script được tải từ một nguồn có thể tương tác với tài nguyên từ nguồn khác *Mục đích: Bảo vệ người dùng khi truy cập trang web độc hại

* Origin:  Host, Protocol, Port

Ví dụ: 

<img width="532" alt="Screenshot_8" src="https://user-images.githubusercontent.com/68786130/104395348-1f55ff00-557b-11eb-8ae0-6aff6dfa3a41.png">


- Nếu truy cập trang web có mã độc và trang web đó sử dụng Javascript để truy cập tin nhắn Facebook ở địa chỉ https://facebook.com/messages

- Giả sử đã đăng nhập Facebook từ trước, nếu không có SOP, trang web độc hại kia có thể thoải mái lấy dữ liệu và bất cứ điều gì chúng muốn

-> Tuy nhiên để có thể truy cập được đến domain khác cần dùng CORS 

- CORS sử dụng các HTTP header để “thông báo” cho trình duyệt rằng, một ứng dụng web chạy ở origin này (thường là domain này) có thể truy cập được các tài nguyên ở origin khác (domain khác).

- Một ứng dụng web sẽ thực hiện truy vấn HTTP cross-origin nếu nó yêu cầu đến các tài nguyên ở origin khác với origin nó đang chạy (khác giao thức, domain, port).

- VD: Một ứng dụng web chạy ở domain aaa.com và nó cần truy vấn đến bbb.com để lấy một vài dữ liệu (thường được thực hiện bởi JavaScript bằng cách sử dụng XMLHttpRequest).

-> Các trình duyệt đều cài đặt SOP và tuân thủ nó rất chặt chẽ. Cài đặt XMLHttpRequest và kể cả Fetch API cũng đều tuân thủ chính sách này. Do đó những truy vấn như ở trên sẽ không thu được kết quả gì, trừ khi máy chủ trả về response có các header CORS phù hợp.

-> Sử dụng CORS sẽ thúc đẩy việc giao tiếp trong ứng dụng web dễ dàng hơn

***Bắt gói tin HTTP**

<img width="483" alt="Screenshot_9" src="https://user-images.githubusercontent.com/68786130/104395685-d6eb1100-557b-11eb-982f-2caef89dcd23.png">
 
-> Truy cập trang web http://jeanshop.vn và đăng nhập 

<img width="484" alt="Screenshot_10" src="https://user-images.githubusercontent.com/68786130/104395720-f1bd8580-557b-11eb-94e5-86a31ba6207d.png">

 
-> Dữ liệu vừa nhập đã được Wireshark bắt được  Có thể đọc được Username và Password ở dạng Plaintext

# **2. HTTPS**

- HTTPS viết tắt của Hyper Text Transfer Protocol Secure (giao thức truyền tải siêu văn bản bảo mật) là phiên bản an toàn của HTTP. 

- Chữ 'S' ở cuối HTTPS là viết tắt của "Secure" (Bảo mật)  tất cả các giao tiếp giữa trình duyệt và trang web đều được mã hóa.

<img width="486" alt="Screenshot_11" src="https://user-images.githubusercontent.com/68786130/104395845-321d0380-557c-11eb-9d26-7106c0dd8a58.png">
 
- HTTPS thường sử dụng một trong hai giao thức bảo mật để mã hóa thông tin liên lạc - SSL (Secure Sockets Layer) hoặc TLS (Transport Layer Security). 

- Cả hai giao thức TLS và SSL đều sử dụng hệ thống PKI (Public Key Infrastructure - hạ tầng khóa công khai) không đối xứng.
 
- Sử dụng hai khóa để mã hóa thông tin liên lạc là Public Key và Private Key. 

- Bất cứ thứ gì được mã hóa bằng Public Key chỉ có thể được giải mã bởi Private Key và ngược lại.

***Lý do sử dụng HTTPS**

- HTTPS bảo mật tốt thông tin người dùng: các thông tin trao đổi giữa browser và server sẽ không bị nghe lén trên đường truyền nhờ phương thức mã hóa.
_*Nếu dùng HTTP có thể bị sniffing và attacker có thể lấy toàn bộ dữ liệu từ email, thẻ tín dụng, password…cùng các thông tin sẵn có trên web. Hoặc những thao tác trên website của người dùng có thể bị ghi lại mà không hề hay biết._

- Tránh bị lừa đảo bằng website giả mạo

- Tăng uy tín với người dùng

- Các browser hiện này đều có những cảnh báo đến người dùng về những trang web không được bảo mật – không có ổ khóa xanh 

**Sử dụng HTTPS**

- Để áp dụng HTTPS cho cấu hình web server, có thể dễ dàng tạo ra 1 SSL Certificate dành riêng cho website đó (Self-singed SSL Certificate)

- Self-singed SSL Certificate vẫn đảm bảo tính bí mật Confidentiality và tính toàn vẹn Intergirty nhưng không đảm bảo tính xác thực Authenticity, vì không có bên thứ 3 đáng tin cậy đứng ra xác thực  Cần bên thứ 3 là các Certificate Authority cung cấp các chứng chỉ Secure Sockets Layer SSL  cho trang web để chúng xác thực nội dung được gửi tới từ web server 

- SSL Certificate thường bao gồm:

+ Thông tin chủ sở hữu của certificate (tổ chức, tên cá nhân, tên miền)

+ Public Key của website

+ Thời gian hiệu lực ,…

**Cơ bản về mã hóa đối xứng và mã hóa bất đối xứng**

- Mã hóa đối xứng: đã xuất hiện từ lâu, ít phức tạp và thực thi nhanh hơn mã hóa bất đối xưng. 

Sử dụng 1 Priavate Key để mã hóa và giải mã khi truyền tin giữa A và B, tức A mã hóa message bằng Key này, B cũng sẽ dùng chính Key này để giải mã message -> Key phải được giữ bí mật tuyệt đối

- Mã hóa bất đối xứng: an toàn hơn mã hóa đối xứng, tốn nhiều thời gian thực hiện

Sử dụng 2 Key riêng biệt cho quá trình mã hóa và giải mã là Public Key và Private Key

Khi message được mã hóa bằng Public Key thì chỉ có thể được giải mã bằng Private Key

Và message được mã hóa bằng Private Key, có thể được giải mã bằng Public Key

**Cơ chế hoạt động của HTTPS**

B1: Client truy cập vào trang web HTTPS

B2: Server gửi về cho client Certificate của Server

B3: Client xác thực Certificate bằng cách chạy thuật toán kiểm tra chữ ký số (*)

B4: Sau khi kiểm chứng Client sẽ tự sinh 1 Key (session key) và sử dụng Public Key (lấy trong Certificate mà Server gửi) để mã hóa Session Key, và gửi Session Key này về cho Server

B5: Server dùng Private Key (ứng với Public Key trong Certificate đã gửi) để giải mã ra Session Key

B6: Server và Client sẽ sử dụng Session Key này để mã hóa và giải mã các thông điệp trong suốt phiên truyền thông -> Sử dụng thuật toán mã hóa đối xứng (Nếu dùng kiểu mã hóa bất đối xứng trong việc truyền dữ liệu thì sẽ rất tốn phí và mất thời gian)

(*) Bất cứ ai cũng có thể làm giả Certificate và Public Key. Để ngăn chặn cách tấn công Man in the Middle này, cách giải quyết là cần có CA Certificate Authority

CA bán dịch vụ chứng thực và có nhiệm vụ ký chứng minh rằng certificate của Server là thật

Certificate chứng thực cho Server sẽ được CA ký bằng Private Key của CA. Và chỉ có CA có Private Key đó nên chữ ký là an toàn. Nhưng chính CA cũng có thể bị giả mạo và vẫn cần ký chứng thực certificate do CA ký là thật

Cứ như thế tạo thành một dãy các CA và Public Key với Certificate sau khi được ký. Vì vậy sẽ cần đến Root Certificate – nơi có thể tin tưởng certificate mà được chứng thực bởi certificate này

Mỗi OS và Browser đều có 1 danh sách các Certificate mà OS và Browser đó tin tưởng

**Xem Cetificate Chain**

<img width="240" alt="Screenshot_12" src="https://user-images.githubusercontent.com/68786130/104430125-df157180-55b8-11eb-987c-8e9b709ae435.png">

<img width="235" alt="Screenshot_13" src="https://user-images.githubusercontent.com/68786130/104430193-f5233200-55b8-11eb-8a17-c1617b2d7d84.png">

# **3. SSL/TLS**
- Giao thức SSL (Secure Socket Layer) và TLS (Transport Layer Security) là những giao thức bảo mật tại tầng Transport được dùng chủ yếu trong thực tế
- SSL gồm 2 thành phần:
+ Record Protocol đặt trên đỉnh của các giao thức tầng Transport, xác định các định dạng dùng để truyền dữ liệu
+ Thành phần thứ 2 đặt giữa các giao thức tầng Application và Record Protocol, gồm các giao thức: Hanshake Protocol- trao đổi 1 số thông tin giữa Client và Server trong lần đầu tiên thiết lập kết nối SSL, Change-cipher-spec Protocol, Alert Protocol
- Cho phép truyền đạt thông tin một cách bảo mật và an toàn qua mạng
- SSL giúp mã hóa – đảm bảo các thông tin không bị nghe lén dưới dạng Plaintext khi truyền. Đảm bảo thông tin không bị sai lệch – Toàn vẹn dữ liệu. 

<img width="484" alt="Screenshot_14" src="https://user-images.githubusercontent.com/68786130/104430340-23087680-55b9-11eb-8830-427af7b4d7c9.png">


