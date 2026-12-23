# Mô hình OSI (Open Systems Interconnection)

## 1. Tổng quan mô hình OSI

OSI là mô hình tham chiếu chuẩn hóa quá trình truyền thông giữa các thiết bị trong mạng máy tính thành **7 lớp (7 Layers)**. Mỗi lớp đảm nhận một nhóm chức năng riêng, sử dụng dịch vụ của lớp bên dưới và cung cấp dịch vụ cho lớp bên trên.

Mục đích của mô hình OSI:

- Chuẩn hóa quá trình giao tiếp giữa các thiết bị mạng.
- Cho phép các thiết bị, phần mềm của nhiều nhà cung cấp hoạt động với nhau.
- Phân chia chức năng để dễ dàng thiết kế, phát triển và quản trị hệ thống mạng.
- Hỗ trợ xác định nguyên nhân và xử lý sự cố mạng (Troubleshooting).

![Mô hình OSI 7 lớp](../image/01-osi-7-layers.png)

## 2. Chức năng của từng lớp

### Layer 1 – Physical Layer (Lớp vật lý)

Chịu trách nhiệm truyền các bit dữ liệu thông qua môi trường truyền dẫn vật lý.

- Chuyển đổi bit 0 và 1 thành tín hiệu điện, tín hiệu quang hoặc sóng điện từ và ngược lại.
- Quy định tốc độ truyền, phương thức truyền, đặc tính tín hiệu.
- Quy định các đặc tính vật lý của kết nối, đầu nối và môi trường truyền dẫn.

**Thiết bị:** Hub, Repeater, bộ thu phát quang.

**Môi trường truyền dẫn:** Cáp đồng, cáp quang, sóng vô tuyến.

**Đơn vị dữ liệu (PDU):** Bit.

![Các môi trường truyền dẫn vật lý](../image/02-physical-media.png)

### Layer 2 – Data Link Layer (Lớp liên kết dữ liệu)

Chịu trách nhiệm truyền dữ liệu giữa các thiết bị trong cùng một liên kết mạng.

- Đóng gói Packet từ Layer 3 thành Frame.
- Sử dụng địa chỉ MAC để xác định nguồn và đích trên liên kết Ethernet.
- Điều khiển truy cập môi trường truyền dẫn.
- Phát hiện lỗi trong Frame thông qua FCS/CRC.
- Thực hiện chuyển mạch (Switching).
- Hỗ trợ phân chia mạng logic bằng VLAN.

**Giao thức, tiêu chuẩn:** Ethernet, IEEE 802.1Q, STP, PPP.

**Thiết bị:** Switch Layer 2, Bridge.

**Đơn vị dữ liệu:** Frame.

![Chuyển mạch Layer 2](../image/03-layer2-switching.png)

*Switch học địa chỉ MAC nguồn và sử dụng bảng MAC để chuyển tiếp Frame đến cổng phù hợp.*

### Layer 3 – Network Layer (Lớp mạng)

Chịu trách nhiệm truyền dữ liệu giữa các mạng khác nhau, từ thiết bị nguồn đến thiết bị đích.

- Cung cấp địa chỉ logic (IP Address).
- Đóng gói Segment hoặc Datagram thành IP Packet.
- Xác định đường đi thông qua định tuyến (Routing).
- Chuyển tiếp Packet giữa các mạng (Forwarding).
- Hỗ trợ thông báo lỗi và chẩn đoán kết nối mạng.

**Giao thức:** IPv4, IPv6, ICMP; các giao thức định tuyến như OSPF, BGP (BGP sử dụng TCP).

**Thiết bị:** Router, Switch Layer 3.

**Đơn vị dữ liệu:** Packet.

![Định tuyến Layer 3](../image/04-layer3-routing.png)

### Layer 4 – Transport Layer (Lớp giao vận)

Chịu trách nhiệm truyền dữ liệu đầu cuối giữa các tiến trình ứng dụng trên thiết bị nguồn và thiết bị đích.

- Phân chia và tập hợp dữ liệu (TCP).
- Sử dụng Port để xác định ứng dụng gửi và nhận dữ liệu (TCP/UDP).
- Kiểm soát lỗi và truyền lại dữ liệu (TCP).
- Kiểm soát luồng và tắc nghẽn (TCP).
- Đảm bảo dữ liệu đến đúng thứ tự (TCP).
- Hỗ trợ truyền dữ liệu hướng kết nối và không kết nối.

Hai giao thức chính:

| Đặc điểm | TCP | UDP |
|---|---|---|
| Kết nối | Hướng kết nối | Không kết nối |
| Độ tin cậy | Có cơ chế đảm bảo | Không đảm bảo |
| Truyền lại | Có | Không |
| Thứ tự dữ liệu | Đảm bảo | Không đảm bảo |
| Overhead | Cao hơn | Thấp hơn |
| Ứng dụng | SSH, HTTP/1.1, HTTP/2 | DNS, VoIP, QUIC |

**Đơn vị dữ liệu:** Segment (TCP), Datagram (UDP).

**Ví dụ cơ chế bắt tay 3 bước của TCP (TCP Three-way Handshake):**

![TCP Three-way Handshake](../image/05-tcp-handshake.png)

### Layer 5 – Session Layer (Lớp phiên)

Chịu trách nhiệm thiết lập, duy trì và kết thúc phiên giao tiếp giữa các ứng dụng.

- Thiết lập phiên giao tiếp (Session Establishment).
- Duy trì và quản lý phiên (Session Management).
- Kết thúc phiên (Session Termination).
- Điều khiển quá trình hội thoại giữa hai bên.
- Hỗ trợ đồng bộ và khôi phục phiên từ các điểm kiểm tra nếu giao thức có hỗ trợ.

**Ví dụ công nghệ có chức năng quản lý phiên:** RPC, NetBIOS Session Service.

**Đơn vị dữ liệu:** Data.

**Lưu ý:** Phiên giao tiếp ở Layer 5 không hoàn toàn giống với kết nối TCP ở Layer 4. Một phiên ứng dụng có thể sử dụng nhiều kết nối TCP khác nhau.

### Layer 6 – Presentation Layer (Lớp trình bày)

Chịu trách nhiệm chuyển đổi dữ liệu sang định dạng mà các ứng dụng có thể hiểu được.

- Chuyển đổi định dạng dữ liệu.
- Mã hóa và giải mã dữ liệu (Encryption/Decryption).
- Nén và giải nén dữ liệu (Compression/Decompression).
- Chuẩn hóa cách biểu diễn dữ liệu giữa các hệ thống.

**Ví dụ:** UTF-8, ASCII, JPEG, PNG, JSON; chức năng mã hóa của TLS có thể liên hệ với lớp này.

**Đơn vị dữ liệu:** Data.

### Layer 7 – Application Layer (Lớp ứng dụng)

Là lớp gần nhất với ứng dụng của người dùng, cung cấp các dịch vụ giao tiếp qua mạng.

- Cung cấp dịch vụ truy cập web.
- Cung cấp dịch vụ phân giải tên miền.
- Cung cấp dịch vụ truyền tải tập tin.
- Cung cấp dịch vụ truy cập và quản trị từ xa.
- Cung cấp giao diện giao tiếp giữa các ứng dụng thông qua giao thức mạng.

**Các giao thức phổ biến:**

| Giao thức | Chức năng | Port mặc định |
|---|---|---:|
| HTTP | Truy cập web | 80 |
| HTTPS | Truy cập web bảo mật | 443 |
| SSH | Quản trị từ xa | 22 |
| DNS | Phân giải tên miền | 53 |
| FTP | Truyền tập tin | 20, 21 (FTP active) |
| SMTP | Gửi email | 25 |
| DHCP | Cấp phát cấu hình IP | 67, 68 (DHCPv4) |
| SNMP | Giám sát thiết bị mạng | 161, 162 |

**Đơn vị dữ liệu:** Data.

---

## 3. Workflow – Quy trình truyền dữ liệu trong mô hình OSI

Quá trình truyền dữ liệu giữa hai thiết bị gồm hai quá trình chính:

- **Encapsulation (Đóng gói):** Tại thiết bị gửi, dữ liệu đi từ Layer 7 xuống Layer 1.
- **Decapsulation (Gỡ đóng gói):** Tại thiết bị nhận, dữ liệu đi từ Layer 1 lên Layer 7.

![Workflow truyền dữ liệu trong mô hình OSI](../image/06-osi-workflow.png)

*Các đường nét đứt thể hiện giao tiếp logic giữa các lớp tương ứng. Dữ liệu thực tế được truyền qua môi trường vật lý.*

### 3.1. Quá trình đóng gói dữ liệu (Encapsulation)

Khi dữ liệu đi xuống các lớp, mỗi lớp bổ sung hoặc xử lý thông tin điều khiển cần thiết để lớp tương ứng ở phía nhận có thể xử lý.

![Quá trình đóng gói dữ liệu](../image/07-encapsulation.png)

| Lớp | Quá trình xử lý | Kết quả |
|---|---|---|
| Layer 7 | Tạo dữ liệu ứng dụng | Data |
| Layer 6 | Định dạng, mã hóa, nén nếu cần | Data |
| Layer 5 | Quản lý phiên giao tiếp | Data |
| Layer 4 | Thêm TCP/UDP Header | Segment/Datagram |
| Layer 3 | Thêm IP Header | Packet |
| Layer 2 | Thêm Frame Header và Trailer (Ethernet) | Frame |
| Layer 1 | Chuyển thành tín hiệu truyền dẫn | Bit |

### 3.2. Quá trình gỡ đóng gói (Decapsulation)

Tại thiết bị nhận, quá trình diễn ra theo chiều ngược lại.

| Lớp | Quá trình xử lý |
|---|---|
| Layer 1 | Nhận tín hiệu và khôi phục các bit |
| Layer 2 | Kiểm tra Frame, MAC, FCS và loại bỏ thông tin Layer 2 |
| Layer 3 | Kiểm tra IP đích và xử lý IP Header |
| Layer 4 | Kiểm tra Port, xử lý TCP/UDP, tập hợp dữ liệu nếu cần |
| Layer 5 | Xử lý phiên giao tiếp |
| Layer 6 | Giải mã, giải nén, chuyển đổi định dạng nếu cần |
| Layer 7 | Chuyển dữ liệu đến ứng dụng |

---

## 4. Workflow thực tế khi truy cập một Website

Giả sử máy tính truy cập một website HTTPS sử dụng HTTP/2 trên TCP. Các địa chỉ IP dưới đây chỉ dùng để minh họa.

| Thông số | Client | Web Server |
|---|---|---|
| IP | 192.168.1.10 | 203.0.113.20 |
| Port | 52000 | 443 |
| Giao thức | TCP | TCP |

Default Gateway của Client: `192.168.1.1`.

![Workflow truy cập website HTTPS](../image/08-https-workflow.png)

1. **DNS Resolution:** Trình duyệt phân giải tên miền thành địa chỉ IP của Web Server nếu chưa có thông tin trong bộ nhớ đệm.
2. **Routing và ARP:** Client kiểm tra bảng định tuyến và xác định Web Server không thuộc mạng nội bộ. Client sử dụng ARP để tìm địa chỉ MAC của Default Gateway nếu chưa có trong ARP Cache.
3. **TCP Three-way Handshake – Layer 4:** Client thiết lập kết nối TCP đến Server thông qua Port 443 bằng SYN, SYN-ACK và ACK.
4. **TLS Handshake:** Client và Server xác thực danh tính máy chủ, thỏa thuận các tham số bảo mật và thiết lập khóa mã hóa. Chức năng mã hóa này có thể liên hệ với Layer 6 trong mô hình OSI.
5. **HTTP Request – Layer 7:** Trình duyệt tạo yêu cầu HTTP gửi đến Web Server. Dữ liệu được TLS bảo vệ trước khi chuyển xuống TCP.
6. **Encapsulation – Layer 4, 3, 2:** TCP bổ sung Port nguồn và đích. IP bổ sung địa chỉ IP nguồn và đích. Ethernet bổ sung MAC nguồn và MAC của Default Gateway.
7. **Transmission – Layer 1:** Frame được chuyển thành tín hiệu vật lý và truyền qua card mạng.
8. **Switching và Routing:** Switch chuyển tiếp Frame dựa trên MAC. Router gỡ đóng gói Layer 2, kiểm tra IP đích, giảm TTL, chọn Next Hop và đóng gói lại Layer 2 cho liên kết tiếp theo.
9. **Decapsulation tại Server:** Server nhận dữ liệu, xử lý lần lượt Ethernet, IP, TCP, TLS rồi chuyển yêu cầu HTTP đến ứng dụng Web Server.
10. **HTTP Response:** Web Server xử lý yêu cầu, trả về dữ liệu website. Client nhận, giải mã và hiển thị nội dung trên trình duyệt.

### Sự thay đổi của địa chỉ IP và MAC qua các Hop

Giả sử tất cả các liên kết sử dụng Ethernet, TTL ban đầu là 64 và không thực hiện NAT trong sơ đồ minh họa riêng bên dưới.

![Sự thay đổi MAC, IP, Port và TTL qua Router](../image/09-mac-ip-per-hop.png)

| Thông tin Header | Hop 1: Client → R1 | Hop 2: R1 → R2 | Hop 3: R2 → Server |
|---|---|---|---|
| MAC nguồn | MAC Client | MAC cổng ra R1 | MAC cổng ra R2 |
| MAC đích | MAC cổng vào R1 | MAC cổng vào R2 | MAC Server |
| IP nguồn | 192.168.1.10 | 192.168.1.10 | 192.168.1.10 |
| IP đích | 203.0.113.20 | 203.0.113.20 | 203.0.113.20 |
| TTL | 64 | 63 | 62 |
| Port nguồn | 52000 | 52000 | 52000 |
| Port đích | 443 | 443 | 443 |

**Kiến thức quan trọng cần nhớ:**

- Địa chỉ MAC thay đổi khi đi qua các chặng định tuyến Ethernet.
- Địa chỉ IP nguồn và đích thông thường không thay đổi trên đường truyền, ngoại trừ các trường hợp như NAT.
- TTL giảm khi Packet đi qua Router.
- Switch Layer 2 thông thường không thay đổi MAC nguồn và đích của Frame.
- Port nguồn và đích thông thường không thay đổi, ngoại trừ PAT, Proxy và một số cơ chế trung gian khác.
- Khi Client dùng IP riêng để truy cập Internet công cộng, thông thường Gateway thực hiện NAT/PAT; sơ đồ không NAT ở trên chỉ nhằm minh họa sự thay đổi Header qua Router.

---

## 5. So sánh mô hình OSI và TCP/IP

OSI là mô hình tham chiếu về chức năng, trong khi TCP/IP là mô hình gắn với bộ giao thức được triển khai thực tế trên Internet.

![So sánh mô hình OSI và TCP/IP](../image/10-osi-vs-tcp-ip.png)

| Mô hình OSI (7 lớp) | Mô hình TCP/IP (4 lớp) |
|---|---|
| Application, Presentation, Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link, Physical | Network Access |

Trong thực tế, các chức năng của Layer 5, 6 và 7 thường được triển khai chung trong ứng dụng hoặc thư viện. Không nhất thiết tồn tại ba thành phần phần mềm độc lập tương ứng với ba lớp này.
