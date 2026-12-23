# Mô hình TCP/IP (Transmission Control Protocol / Internet Protocol)

## 1. Tổng quan mô hình TCP/IP

TCP/IP là mô hình kiến trúc và bộ giao thức truyền thông được sử dụng trên Internet và trong các mạng máy tính hiện nay. TCP (Transmission Control Protocol) và IP (Internet Protocol) là hai giao thức tiêu biểu của bộ giao thức này; TCP/IP còn bao gồm nhiều giao thức khác như UDP, ICMP, DNS và HTTP.

Mô hình TCP/IP thường được biểu diễn bằng **4 lớp**. Mỗi lớp đảm nhận một nhóm chức năng, cung cấp dịch vụ cho lớp phía trên và sử dụng dịch vụ của lớp phía dưới.

Mục đích của mô hình TCP/IP:

- Chuẩn hóa cách trao đổi dữ liệu giữa các hệ thống mạng khác nhau.
- Cho phép định địa chỉ, định tuyến và truyền dữ liệu qua nhiều mạng trung gian.
- Cung cấp các cơ chế truyền dữ liệu đầu cuối phù hợp với từng ứng dụng.
- Hỗ trợ triển khai các dịch vụ mạng như web, DNS, email và truy cập từ xa.
- Phân chia chức năng để thuận tiện cho thiết kế, vận hành và xử lý sự cố mạng.

![Mô hình TCP/IP 4 lớp](../image/01-tcpip-4-layers.png)

| Lớp | Tên tiếng Anh | Chức năng chính | Đơn vị dữ liệu (PDU) |
|---:|---|---|---|
| 4 | Application | Dịch vụ mạng cho ứng dụng, định dạng và quản lý phiên | Data / Message |
| 3 | Transport | Giao vận giữa các tiến trình, phân biệt ứng dụng bằng Port | TCP Segment / UDP Datagram |
| 2 | Internet | Địa chỉ IP và định tuyến giữa các mạng | IP Packet |
| 1 | Network Access | Truyền Frame trên liên kết và truyền tín hiệu vật lý | Frame / Bit |

**Lưu ý:** Tài liệu sử dụng mô hình TCP/IP 4 lớp. Một số giáo trình sử dụng mô hình Internet 5 lớp bằng cách tách Network Access thành Data Link và Physical. Số thứ tự lớp TCP/IP trong tài liệu không phải số thứ tự lớp OSI.

## 2. Chức năng của từng lớp

### Layer 1 – Network Access Layer (Lớp truy cập mạng)

Còn gọi là Link Layer hoặc Network Interface Layer. Chịu trách nhiệm truyền IP Packet qua một liên kết mạng cụ thể, bao gồm chức năng liên kết dữ liệu và truyền dẫn vật lý.

- Đóng gói IP Packet thành Frame phù hợp với công nghệ liên kết.
- Sử dụng địa chỉ MAC nguồn và đích trên các mạng như Ethernet.
- Xác định địa chỉ liên kết của Next Hop bằng ARP đối với IPv4 trên Ethernet; IPv6 sử dụng Neighbor Discovery (ICMPv6).
- Điều khiển truy cập môi trường truyền dẫn và hỗ trợ chuyển mạch Frame.
- Phát hiện lỗi Frame bằng FCS/CRC trong Ethernet.
- Hỗ trợ phân chia mạng logic bằng VLAN.
- Chuyển đổi bit thành tín hiệu điện, quang hoặc vô tuyến và ngược lại.

**Giao thức và tiêu chuẩn:** Ethernet (IEEE 802.3), Wi-Fi (IEEE 802.11), ARP, PPP, IEEE 802.1Q.

**Thiết bị:** NIC, Switch Layer 2, Bridge, Hub, Repeater, Access Point.

**Đơn vị dữ liệu:** Frame ở phần liên kết dữ liệu, Bit ở phần vật lý.

![Môi trường truyền dẫn vật lý](../image/02-physical-media.png)

![Chuyển mạch Ethernet dựa trên MAC](../image/03-layer2-switching.png)

*Switch học MAC nguồn trên cổng nhận và tra bảng MAC để chuyển tiếp Frame theo MAC đích. Với đích unicast chưa biết, Switch thường flood Frame trong VLAN tương ứng.*

### Layer 2 – Internet Layer (Lớp liên mạng)

Chịu trách nhiệm truyền IP Packet từ thiết bị nguồn đến thiết bị đích, kể cả khi hai thiết bị thuộc các mạng khác nhau.

- Cung cấp địa chỉ logic IPv4 hoặc IPv6 để xác định nguồn và đích.
- Đóng gói dữ liệu của Transport Layer vào IP Packet.
- Định tuyến (Routing): xây dựng và lựa chọn đường đi đến mạng đích.
- Chuyển tiếp (Forwarding): tra bảng định tuyến để chuyển Packet đến Next Hop hoặc đích trực tiếp.
- Giới hạn vòng đời Packet bằng TTL (IPv4) hoặc Hop Limit (IPv6).
- Hỗ trợ báo lỗi, chẩn đoán mạng qua ICMP/ICMPv6.
- Hỗ trợ phân mảnh IPv4 khi phù hợp; với IPv6, router trung gian không phân mảnh Packet.

IP cung cấp cơ chế truyền **Best Effort**: không tự đảm bảo Packet đến đích, đúng thứ tự hay không bị trùng lặp. Những chức năng đảm bảo độ tin cậy có thể được triển khai ở lớp giao vận hoặc ứng dụng.

**Giao thức:** IPv4, IPv6, ICMP, ICMPv6. OSPF và BGP hỗ trợ xây dựng thông tin định tuyến; BGP chạy trên TCP, không nên coi mọi giao thức định tuyến đều trực tiếp thuộc Internet Layer.

**Thiết bị:** Router, Switch Layer 3.

**Đơn vị dữ liệu:** IP Packet (IP Datagram).

![Định tuyến Packet giữa hai mạng](../image/04-layer3-routing.png)

*Router lựa chọn đường đi dựa trên IP đích. Khi chuyển tiếp qua một liên kết Ethernet mới, Router tạo Frame mới với MAC phù hợp cho chặng kế tiếp.*

### Layer 3 – Transport Layer (Lớp giao vận)

Chịu trách nhiệm truyền dữ liệu đầu cuối giữa các tiến trình ứng dụng đang chạy trên thiết bị nguồn và thiết bị đích.

- Sử dụng Port nguồn và Port đích để phân biệt các luồng giao tiếp của ứng dụng.
- Đóng gói dữ liệu vào TCP Segment hoặc UDP Datagram.
- Cung cấp cơ chế truyền hướng kết nối (TCP) hoặc không kết nối (UDP).
- TCP phân chia luồng byte, sắp xếp lại dữ liệu, phát hiện mất dữ liệu và truyền lại.
- TCP kiểm soát luồng (Flow Control) và kiểm soát tắc nghẽn (Congestion Control).
- TCP và UDP có trường Checksum để phát hiện lỗi; UDP không tự truyền lại dữ liệu khi mất gói.

**Hai giao thức chính:**

| Đặc điểm | TCP | UDP |
|---|---|---|
| Tên đầy đủ | Transmission Control Protocol | User Datagram Protocol |
| Kết nối | Hướng kết nối | Không kết nối |
| Kiểu dữ liệu | Luồng byte | Datagram, giữ ranh giới bản tin |
| Độ tin cậy | Có cơ chế xác nhận, truyền lại | Không tự đảm bảo việc giao dữ liệu |
| Thứ tự | Cung cấp luồng byte đúng thứ tự | Không đảm bảo |
| Kiểm soát luồng và tắc nghẽn | Có | Không tích hợp sẵn |
| Header tối thiểu | 20 byte | 8 byte |
| Ứng dụng | SSH, HTTP/1.1, HTTP/2 | DNS, VoIP, QUIC |

DNS có thể sử dụng cả UDP và TCP. QUIC chạy trên UDP nhưng tự triển khai các cơ chế truyền tin tin cậy, kiểm soát tắc nghẽn và bảo mật; HTTP/3 sử dụng QUIC.

**Đơn vị dữ liệu:** Segment đối với TCP, Datagram đối với UDP.

**TCP Three-way Handshake (bắt tay 3 bước):**

1. Client gửi SYN để yêu cầu thiết lập kết nối và thông báo số thứ tự ban đầu.
2. Server gửi SYN-ACK để xác nhận SYN và thông báo số thứ tự ban đầu của mình.
3. Client gửi ACK để xác nhận SYN của Server. Kết nối được thiết lập khi quá trình bắt tay hoàn tất.

![TCP Three-way Handshake](../image/05-tcp-handshake.png)

Sau khi thiết lập kết nối, hai bên có thể truyền dữ liệu. TCP sử dụng Sequence Number và Acknowledgment Number để quản lý luồng byte; kết nối thường được đóng bằng FIN/ACK hoặc hủy bằng RST khi cần.

### Layer 4 – Application Layer (Lớp ứng dụng)

Là lớp gần nhất với ứng dụng người dùng, cung cấp các giao thức và chức năng cần thiết để các ứng dụng trao đổi thông tin qua mạng. Lớp này bao gồm các chức năng tương ứng với Application, Presentation và Session trong OSI.

- Cung cấp các dịch vụ mạng: truy cập web, DNS, email, truyền tệp và truy cập từ xa.
- Quy định cú pháp, định dạng, ngữ nghĩa của các bản tin ứng dụng.
- Thực hiện hoặc sử dụng thư viện mã hóa, giải mã, nén và chuyển đổi định dạng dữ liệu.
- Quản lý phiên giao tiếp, xác thực người dùng và trạng thái ứng dụng nếu cần.
- Sử dụng dịch vụ của lớp Transport để trao đổi dữ liệu với tiến trình ở đầu bên kia.

**Các giao thức phổ biến:**

| Giao thức | Chức năng | Port mặc định / thông dụng | Giao vận |
|---|---|---:|---|
| HTTP | Truy cập web | 80 | TCP đối với HTTP/1.1 và HTTP/2 |
| HTTPS | Truy cập web bảo mật | 443 | TCP/TLS hoặc QUIC/UDP với HTTP/3 |
| DNS | Phân giải tên miền | 53 | UDP/TCP |
| SSH | Quản trị từ xa bảo mật | 22 | TCP |
| FTP | Truyền tập tin | 21; 20 cho dữ liệu active truyền thống | TCP |
| SMTP | Gửi và chuyển tiếp email | 25 | TCP |
| DHCPv4 | Cấp phát cấu hình IP tự động | 67, 68 | UDP |
| SNMP | Giám sát, quản trị mạng | 161, 162 | Thường là UDP |
| NTP | Đồng bộ thời gian | 123 | Thường là UDP |

**Đơn vị dữ liệu:** Data / Message.

**Lưu ý:** TLS thực hiện bảo mật dữ liệu và thường được xếp vào phạm vi lớp Application trong mô hình TCP/IP 4 lớp (đối với HTTPS trên TCP, TLS nằm giữa HTTP và TCP). JSON, UTF-8, JPEG là định dạng hoặc cách biểu diễn dữ liệu, không phải tất cả đều là giao thức truyền thông mạng.

---

## 3. Workflow – Quy trình truyền dữ liệu trong mô hình TCP/IP

Quá trình truyền dữ liệu giữa hai thiết bị gồm hai quá trình chính:

- **Encapsulation (Đóng gói):** Tại thiết bị gửi, dữ liệu đi từ Application xuống Network Access.
- **Decapsulation (Gỡ đóng gói):** Tại thiết bị nhận, dữ liệu đi từ Network Access lên Application.

![Workflow truyền dữ liệu TCP/IP](../image/06-tcpip-workflow.png)

*Các lớp tương ứng giao tiếp logic với nhau; dữ liệu thực tế đi qua các lớp phía dưới và môi trường truyền dẫn.*

### 3.1. Quá trình đóng gói (Encapsulation)

Ví dụ một ứng dụng gửi dữ liệu HTTP qua TLS, TCP, IPv4 và Ethernet. Mỗi lớp xử lý dữ liệu và bổ sung thông tin điều khiển phù hợp với giao thức của lớp đó.

![Quá trình đóng gói dữ liệu TCP/IP](../image/07-tcpip-encapsulation.png)

| Lớp | Quá trình xử lý | Kết quả |
|---|---|---|
| Application | Tạo bản tin HTTP và bảo vệ bằng TLS nếu sử dụng HTTPS | Data / Message |
| Transport | TCP phân chia luồng byte, thêm TCP Header (Port, Sequence Number...) hoặc UDP thêm UDP Header | Segment / Datagram |
| Internet | Thêm IP Header (IP nguồn, IP đích, TTL...) | IP Packet |
| Network Access | Với Ethernet: thêm Ethernet Header (MAC nguồn, MAC đích...) và FCS Trailer | Frame |
| Network Access – phần vật lý | Mã hóa bit thành tín hiệu truyền dẫn | Bit / Tín hiệu |

Cấu trúc đóng gói minh họa (không theo tỷ lệ kích thước):

```text
Application:                      [ TLS / Data ]
Transport:                  [ TCP ][ TLS / Data ]
Internet:              [ IP ][ TCP ][ TLS / Data ]
Network Access:  [ ETH ][ IP ][ TCP ][ TLS / Data ][ FCS ]
Physical:        10110010 11010100 ... → tín hiệu truyền dẫn
```

Không phải mỗi bản tin ứng dụng luôn tương ứng đúng một TCP Segment hoặc một Frame; TCP là giao thức luồng byte và dữ liệu có thể được chia thành nhiều Segment hoặc gộp tùy trường hợp.

### 3.2. Quá trình gỡ đóng gói (Decapsulation)

Tại thiết bị nhận, quá trình diễn ra theo chiều ngược lại.

| Lớp | Quá trình xử lý |
|---|---|
| Network Access | Nhận tín hiệu, khôi phục bit, kiểm tra Frame và FCS; xử lý MAC và chuyển IP Packet lên lớp Internet |
| Internet | Kiểm tra địa chỉ IP đích, xử lý IP Header, xác định giao thức lớp trên (TCP, UDP, ICMP...) |
| Transport | Kiểm tra Header, Checksum, Port; TCP sắp xếp và tập hợp luồng byte, UDP chuyển Datagram lên ứng dụng |
| Application | Xử lý TLS nếu có, giải mã/giải nén nếu cần và xử lý bản tin theo giao thức ứng dụng |

### 3.3. Vai trò của các loại địa chỉ

| Thông tin | Lớp TCP/IP | Mục đích |
|---|---|---|
| MAC Address | Network Access | Xác định giao tiếp trên liên kết Ethernet hiện tại |
| IP Address | Internet | Xác định nguồn và đích IP, hỗ trợ định tuyến giữa các mạng |
| Port | Transport | Phân biệt các tiến trình hoặc luồng giao tiếp TCP/UDP |
| Domain / URL | Application | Nhận diện tên dịch vụ hoặc tài nguyên ở lớp ứng dụng |

---

## 4. Workflow thực tế khi truy cập một Website

Giả sử máy tính truy cập `https://example.com` bằng HTTP/2 trên TLS và TCP. Địa chỉ IP dưới đây chỉ dùng minh họa, không phải bản ghi DNS thực tế của tên miền.

| Thông số | Client | Web Server |
|---|---|---|
| IPv4 | 192.168.1.10/24 | 203.0.113.20 |
| TCP Port | 52000 (ví dụ) | 443 |
| Vai trò | Gửi yêu cầu HTTPS | Xử lý và trả về phản hồi |

Default Gateway của Client: `192.168.1.1`. Giả sử Client dùng Ethernet. Với mạng Internet thực tế, địa chỉ IP riêng 192.168.1.10 thường được dịch sang địa chỉ public bằng NAT/PAT tại gateway hoặc thiết bị biên.

![Workflow truy cập website HTTPS](../image/08-https-workflow.png)

### Bước 1 – DNS Resolution (Application)

Trình duyệt hoặc hệ điều hành kiểm tra cache DNS. Nếu chưa có kết quả, Client truy vấn DNS Resolver để tìm IP của Web Server. Trong ví dụ giả định, kết quả là `203.0.113.20`. DNS có thể sử dụng UDP/TCP port 53 hoặc các phương thức bảo mật như DoH/DoT.

Truy vấn DNS cũng được đóng gói qua các lớp Transport, Internet và Network Access để truyền đến DNS Resolver; nó không phải một thao tác nằm ngoài mô hình TCP/IP.

### Bước 2 – Routing và ARP (Internet và Network Access)

Client tra bảng định tuyến và xác định IP đích không nằm trong mạng `192.168.1.0/24`. Client lựa chọn Default Gateway `192.168.1.1` làm Next Hop.

Nếu chưa có MAC của Gateway trong bảng ARP, Client gửi ARP Request dạng broadcast. Gateway trả về ARP Reply chứa MAC của nó. Client dùng MAC này làm MAC đích của Frame gửi về phía Gateway, nhưng IP đích trong Packet vẫn là IP của Web Server.

### Bước 3 – TCP Three-way Handshake (Transport)

Client thiết lập kết nối TCP đến `203.0.113.20:443`:

```text
Client (52000)                        Server (443)
    |------------ SYN ------------------->|
    |<----------- SYN-ACK ----------------|
    |------------ ACK ------------------->|
    |         Kết nối TCP thiết lập       |
```

Mỗi Segment bắt tay cũng được đóng gói vào IP Packet và Frame để truyền qua mạng.

### Bước 4 – TLS Handshake (Application trong mô hình 4 lớp)

Client và Server thỏa thuận các tham số bảo mật, xác thực máy chủ thông qua chứng chỉ số và thiết lập khóa phiên. Khi sử dụng TLS và HTTP/2, hai bên có thể thỏa thuận giao thức HTTP/2 qua ALPN.

### Bước 5 – Tạo HTTP Request (Application)

Trình duyệt tạo HTTP Request để yêu cầu tài nguyên, ví dụ GET `/`. Với HTTP/2, yêu cầu được biểu diễn dưới dạng HTTP/2 Frame thay vì chuỗi dòng HTTP/1.1. TLS bảo vệ dữ liệu trước khi chuyển xuống TCP.

### Bước 6 – Đóng gói (Transport, Internet, Network Access)

- TCP thêm Port nguồn `52000`, Port đích `443`, số thứ tự và các trường cần thiết.
- IPv4 thêm IP nguồn `192.168.1.10`, IP đích `203.0.113.20`, TTL và các trường Header.
- Ethernet thêm MAC nguồn của Client, MAC đích của Gateway và FCS.
- NIC chuyển Frame thành tín hiệu để truyền qua mạng.

### Bước 7 – Switching và Routing

Switch chuyển tiếp Frame theo MAC đích. Router nhận Frame, xử lý lớp liên kết, giảm TTL của IP Packet, tra bảng định tuyến và đóng gói Packet vào Frame mới để chuyển đến Next Hop.

Quá trình này lặp lại qua các Router trung gian cho đến khi Packet đến mạng chứa Web Server. Nếu có NAT/PAT, thiết bị thực hiện NAT/PAT có thể thay đổi IP và/hoặc Port tương ứng.

### Bước 8 – Gỡ đóng gói tại Web Server

Server nhận tín hiệu, xử lý Ethernet, IP và TCP. TCP cung cấp luồng byte cho TLS; TLS xác minh và giải mã dữ liệu để giao yêu cầu HTTP/2 cho Web Server.

### Bước 9 – HTTP Response và hiển thị website

Web Server xử lý yêu cầu, tạo phản hồi HTTP chứa nội dung hoặc mã trạng thái, bảo vệ bằng TLS và gửi lại Client qua các lớp TCP/IP. Client gỡ đóng gói, giải mã TLS và trình duyệt xử lý nội dung. Website có thể yêu cầu thêm nhiều tài nguyên như CSS, JavaScript và hình ảnh.

### 4.1. Sự thay đổi MAC, IP, Port và TTL khi qua Router

Để minh họa nguyên lý định tuyến, xét một đường đi Ethernet giả lập trong phòng lab, **không có NAT/PAT**: Client → Router 1 → Router 2 → Server. Trong mô hình giả lập này, các Router có route đến mạng đích và mạng nguồn.

![Sự thay đổi thông tin Header qua các chặng](../image/09-mac-ip-per-hop.png)

| Trường Header | Client → Router 1 | Router 1 → Router 2 | Router 2 → Server |
|---|---|---|---|
| MAC nguồn | MAC Client | MAC cổng ra R1 | MAC cổng ra R2 |
| MAC đích | MAC cổng vào R1 | MAC cổng vào R2 | MAC Server |
| IP nguồn | 192.168.1.10 | 192.168.1.10 | 192.168.1.10 |
| IP đích | 203.0.113.20 | 203.0.113.20 | 203.0.113.20 |
| Port nguồn | 52000 | 52000 | 52000 |
| Port đích | 443 | 443 | 443 |
| TTL (giả sử ban đầu 64) | 64 | 63 | 62 |

**Kiến thức quan trọng cần nhớ:**

- MAC nguồn và đích gắn với liên kết Ethernet hiện tại, được thiết lập lại tại các chặng định tuyến.
- Switch Layer 2 thông thường không thay đổi MAC nguồn và đích của Frame.
- IP nguồn và đích thông thường giữ nguyên khi định tuyến, ngoại trừ NAT hoặc các cơ chế trung gian khác.
- TTL giảm khi Router chuyển tiếp IPv4 Packet; IPv6 sử dụng Hop Limit.
- Port nguồn và đích thông thường giữ nguyên, ngoại trừ PAT, Proxy hoặc các cơ chế trung gian khác.

---

## 5. So sánh mô hình TCP/IP và OSI

OSI là mô hình tham chiếu 7 lớp chuẩn hóa chức năng truyền thông. TCP/IP là kiến trúc gắn với bộ giao thức được triển khai thực tế trên Internet. Hai mô hình có nhiều chức năng tương đồng nhưng không ánh xạ hoàn toàn một-một ở mọi giao thức.

![So sánh mô hình OSI và TCP/IP](../image/10-osi-vs-tcp-ip.png)

| Mô hình OSI (7 lớp) | Mô hình TCP/IP (4 lớp) |
|---|---|
| 7. Application | 4. Application |
| 6. Presentation | 4. Application |
| 5. Session | 4. Application |
| 4. Transport | 3. Transport |
| 3. Network | 2. Internet |
| 2. Data Link | 1. Network Access |
| 1. Physical | 1. Network Access |

| Tiêu chí | OSI | TCP/IP |
|---|---|---|
| Số lớp | 7 | 4 theo cách biểu diễn trong tài liệu |
| Bản chất | Mô hình tham chiếu tổng quát | Kiến trúc và bộ giao thức Internet |
| Lớp ứng dụng | Tách Application, Presentation, Session | Gộp chức năng của ba lớp trên vào Application |
| Lớp giao vận | Mô tả chức năng giao vận tổng quát | TCP, UDP và các giao thức giao vận liên quan |
| Lớp mạng | Network Layer | Internet Layer, dựa trên IP |
| Các lớp thấp | Tách Data Link và Physical | Gộp vào Network Access |
| Ứng dụng | Học nguyên lý, thiết kế, phân tích và troubleshooting | Triển khai và vận hành mạng Internet, mạng IP |

Trong thực tế, các chức năng của Application, Presentation và Session của OSI thường được triển khai trong ứng dụng hoặc thư viện chứ không nhất thiết tồn tại dưới dạng ba lớp phần mềm độc lập. Network Access cũng có thể sử dụng nhiều công nghệ liên kết khác nhau mà không yêu cầu thay đổi các ứng dụng phía trên.

**Tóm lại:** OSI giúp phân tích chức năng theo 7 lớp, còn TCP/IP mô tả cách bộ giao thức Internet phối hợp để truyền dữ liệu thực tế. Hai mô hình bổ trợ nhau trong quá trình học và vận hành mạng.
