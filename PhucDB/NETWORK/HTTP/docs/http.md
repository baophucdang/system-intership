# 1.HTTP là gì?
HTTP (HyperText Transfer Protocol), hay còn gọi là Giao thức Truyền tải Siêu văn bản, là một giao thức được sử dụng trên World Wide Web (WWW) để trao đổi dữ liệu giữa máy khách (client) và máy chủ (server).

HTTP là nền tảng cho các trang web, giúp truyền tải các tài liệu siêu văn bản như HTML, hình ảnh, video và các tài nguyên khác từ máy chủ đến trình duyệt web của người dùng. Giao thức này giúp trang web hoạt động trơn tru, đảm bảo người dùng có thể truy cập nội dung nhanh chóng, đồng thời cải thiện trải nghiệm người dùng.

Khi nhập một URL (địa chỉ trang web) vào thanh địa chỉ của trình duyệt và nhấn Enter, trình duyệt sẽ gửi một yêu cầu HTTP đến máy chủ của trang web đó. Máy chủ sau đó xử lý yêu cầu và trả về một phản hồi HTTP, bao gồm mã trạng thái và nội dung của trang web để hiển thị.

# 2.Đặc điểm của HTTP
## Thiết kế đơn giản
Giao thức sử dụng các phương thức cơ bản như GET, POST, PUT và DELETE để máy khách có thể yêu cầu hoặc gửi tin tới máy chủ
- GET: Truy xuất tài nguyên từ máy chủ 
- POST: Gửi dữ liệu đến máy chủ để xử lý
- PUT: Cập nhật tài nguyên hiện có trên máy chủ
- DELETE: Xóa tài nguyên khỏi máy chủ
## Giao thức phi trạng thái
HTTP là một giao thức phi trạng thái, nghĩa là mỗi yêu cầu HTTP từ máy khách đến máy chủ là độc lập và không liên quan đến những yêu cầu trước đó. Điều này giúp máy chủ không cần phải lưu trạng thái của phiên làm việc, giảm tải cho máy chủ và cải thiện hiệu suất.
VD: khi tải một trang web, sau đó truy cập một liên kết đến trang đó, yêu cầu mới sẽ không "nhớ" các yêu cầu trước đó. Tất cả thông tin cần thiết phải được gửi lại từ đầu với mỗi yêu cầu mới
Tuy nhiên, tính phi trạng thái cũng có nhược điểm khi cần duy trì thông tin phiên làm việc, như trong trường hợp giỏ hàng của người dùng khi mua sắm trực tuyến. Để giải quyết vấn đề này, cookies và token phiên được sử dụng để duy trì trạng thái phiên làm việc giữa các yêu cầu HTTP
## Khả năng mở rộng
HTTP có khả năng mở rộng rất cao, giúp nó có thể thích ứng với các yêu cầu mới và các công nghệ phát triển mà không làm gián đoạn tính tương thích ngược. Nhờ các thành phần như HTTP headers, người dùng và các nhà phát triển có thể mở rộng thêm các chức năng và trao đổi thêm thông tin giữa máy khách và máy chủ mà không cần thay đổi toàn bộ cấu trúc giao thức
Một số header quan trọng trong HTTP bao gồm:
- Header "Cache-Control": quản lý việc lưu trữ và kiểm soát bộ nhớ đệm
- Header "Cookie": Duy trì thông tin trạng thái phiên làm việc
- Header "Content-Type": Xác định loại nội dung của dữ liệu phản hồi
# 3.Cách HTTP hoạt động
Khi truy cập 1 trang web, trình duyệt (client) và máy chủ (server) sẽ trao đổi thông tin với nhau thông qua HTTP theo một quá trình đơn giản sau:
1. Trình duyệt gửi yêu cầu (Request): Khi nhập địa chỉ trang web (URL) vào trình duyệt và nhấn Enter, trình duyệt sẽ gửi một yêu cầu HTTP đến máy chủ của trang web đó. Yêu cầu này có thể bao gồm việc truy cập tài liệu, hình ảnh hoặc video từ trang web
2. Máy chủ xử lý yêu cầu: Sau khi nhận yêu cầu từ trình duyệt, máy chủ sẽ kiểm tra thông tin và tìm tài nguyên mà bạn yêu cầu (như trang HTML, hình ảnh, video,...)
3. Máy chủ gửi phản hồi (Response): Khi đã xử lý xong, máy chủ gửi một phản hồi HTTP trở lại cho trình duyệt. Phản hồi này sẽ bao gồm: 
- Mã trạng thái (Ví dụ: 200 OK nếu thành công, 404 Not Found nếu không tìm thấy tài nguyên,...)
- Dữ liệu nội dung của trang web (như HTML, hình ảnh, video...)
4. Trình duyệt hiển thị nội dung: Sau khi nhận phản hồi từ máy chủ, trình duyệt sẽ đọc và hiển thị nội dung trang web

VD:Khi truy cập “https://example.com”, trình duyệt sẽ gửi một yêu cầu GET đến máy chủ của example.com. Máy chủ sẽ trả lại mã HTML của trang web và trình duyệt sẽ hiển thị trang đó.

HTTP giúp trình duyệt và máy chủ giao tiếp với nhau, cho phép truy cập và xem nội dung trang web nhanh chóng.

Cả yêu cầu và phản hồi đều tuân theo một cấu trúc cụ thể để 2 bên hiểu nhau. Dưới đây là các phần chính trong cấu trúc của HTTP:
- Cấu trúc yêu cầu HTTP (HTTP Request)
- Cấu trúc phản hồi HTTP (HTTP response)

VD:
1. Yêu cầu HTTP
```
GET /index.html HTTP/1.1
HOST: www.example.com
User-Agent: Mozilla/5.0
```
2. Phản hồi HTTP
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1234

<html>
    <body>
        <h1>Welcome to Example.com</h1>
    </body>
</html>
```
# 4. Cách kết nối HTTP
Kết nối HTTP là quá trình mà máy khách (trình duyệt) và máy chủ giao tiếp với nhau để trao đổi dữ liệu. Có 2 loại kết nối chính trong HTTP: Kết nối không liên tục và kết nối liên tục
## Kết nối không liên tục (Non-Persistent Connection)
Trong các phiên bản HTTP cũ (như HTTP/1.0), mỗi khi máy khách gửi một yêu cầu (như yêu cầu tải một hình ảnh hoặc một tài liệu), một kết nối TCP mới được tạo ra và sẽ bị đóng sau khi phản hồi được trả về. Điều này được gọi là kết nối không liên tục.

Ví dụ: Nếu tải một trang web có nhiều hình ảnh và tài liệu, trình duyệt sẽ phải thiết lập nhiều kết nối TCP cho từng yêu cầu, điều này có thể làm chậm quá trình tải trang.
## Kết nối liên tục (Persistent Connection)
Trong HTTP/1.1 và các phiên bản sau này, kết nối liên tục đã được giới thiệu để cải thiện hiệu suất. Với kết nối liên tục, một kết nối TCP có thể được sử dụng cho nhiều yêu cầu và phản hồi, giúp tiết kiệm thời gian thiết lập kết nối mới cho mỗi tài nguyên.

Ví dụ: Khi bạn truy cập một trang web có nhiều tài nguyên (hình ảnh, CSS, JavaScript), tất cả các yêu cầu cho các tài nguyên đó có thể sử dụng cùng một kết nối TCP duy nhất. Điều này giúp trang tải nhanh hơn và giảm tải cho máy chủ.

Trước khi truyền tải dữ liệu HTTP, trình duyệt và máy chủ phải thiết lập một kết nối TCP. Kết nối này đảm bảo rằng dữ liệu được truyền tải một cách an toàn và tuần tự từ máy khách đến máy chủ và ngược lại. Quá trình này bao gồm 3 bước gọi là “bắt tay ba bước”:
1. SYN: Máy khách gửi yêu cầu kết nối đến máy chủ
2. SYN-ACK: Máy chủ xác nhận yêu cầu và trả lời máy khách
3. ACK: Máy khách xác nhận lại và kết nối TCP được thiết lập

Sau khi kết nối TCP được thiết lập, quá trình truyền dữ liệu HTTP mới có thể diễn ra.

Để cải thiện hiệu quả, HTTP sử dụng tính năng Keep-Alive. Tính năng này cho phép nhiều yêu cầu HTTP được gửi qua cùng một kết nối, mà không cần phải đóng và mở lại kết nối TCP cho mỗi yêu cầu mới. Keep-Alive đặc biệt hữu ích cho các trang web có nhiều tài nguyên (như hình ảnh, CSS, JavaScript) cần tải, vì nó giảm đáng kể thời gian tải trang tổng thể.

# 5. Các lỗi thường gặp
## 404 Not Found
- Ý nghĩa: xảy ra khi máy chủ không tìm thấy trang hoặc tài nguyên mà bạn yêu cầu
- Nguyên nhân: Trang đã bị xóa, liên kết bị hỏng, hoặc URL được nhập sai
- Giải pháp: Kiểm tra lại URL hoặc truy cập trang chủ của trang web để tìm đúng liên kết|
## 500 Internal server Error 
- Ý nghĩa: Đây là lỗi chung báo hiệu có vấn đề xảy ra ở phía máy chủ mà không rõ nguyên nhân cụ thể
- Nguyên nhân: Có thể do lỗi trong mã của trang web, cấu hình máy chủ không đúng hoặc quá tải
- Giải pháp: không thể khắc phục trực tiếp, nhưng có thể thử tải lại trang hoặc đợi máy chủ sửa lỗi
## 403 Forbidden
- Ý nghĩa: Máy chủ hiểu yêu cầu của bạn nhưng từ chối cho phép truy cập
- Nguyên nhân: Bạn không có quyền truy cập vào tài nguyên này (ví dụ: trang yêu cầu quyền đăng nhập)
- Giải pháp: Đăng nhập nếu cần thiết, hoặc liên hệ với quản trị viên trang web nếu bạn nghĩ rằng đây là nhầm lẫn
## 400 Bad Request 
- Ý nghĩa: Máy chủ không thể bị xử lý yêu cầu do yêu cầu có cú pháp không đúng hoặc bị hỏng
- Nguyên nhân: Thường xảy ra khi URL không hợp lệ hoặc yêu cầu gửi đi có lỗi
- Giải pháp: Kiểm tra lại URL, làm mới trang, hoặc kiểm tra dữ liệu đầu vào
## 502 Bad Gateway
- Ý nghĩa: Máy chủ đang hoạt động như một cổng trung gian (gateway) và nhận phản hồi không hợp lệ từ máy chủ khác
- Nguyên nhân: Lỗi này thường do sự cố giữa máy chủ trung gian và máy chủ nguồn
- Giải pháp: Đợi một lúc và thử lại, vì đây có thể là lỗi tạm thời của hệ thống