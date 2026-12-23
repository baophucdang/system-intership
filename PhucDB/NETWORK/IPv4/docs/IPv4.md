# Tìm hiểu về IPv4

## 1. IPv4 là gì?

IPv4 là cụm từ viết tắt của **Internet Protocol version 4** – giao thức Internet phiên bản 4. Đây là giao thức thuộc lớp Network (Layer 3) trong mô hình OSI và lớp Internet trong mô hình TCP/IP, được sử dụng rộng rãi để định địa chỉ và chuyển tiếp các gói tin giữa các mạng.

Địa chỉ IPv4 là địa chỉ logic 32 bit, thường được gán cho giao diện mạng của thiết bị. Địa chỉ được biểu diễn bằng bốn nhóm số thập phân (octet), ngăn cách bằng dấu chấm. Mỗi octet có 8 bit, giá trị từ 0 đến 255. Ví dụ: `192.168.0.1`.

![Cấu trúc địa chỉ IPv4](../image/01-ipv4-address.png)

IPv4 có tổng cộng 2³² = 4.294.967.296 địa chỉ về mặt lý thuyết, nhưng không phải tất cả đều có thể cấp cho host. Do không gian địa chỉ hữu hạn, IPv6 (128 bit) được triển khai song song để đáp ứng nhu cầu kết nối ngày càng tăng.

IPv4 cung cấp địa chỉ nguồn, địa chỉ đích và hỗ trợ định tuyến Packet theo cơ chế best-effort; bản thân IPv4 không đảm bảo gói tin đến đích, đúng thứ tự hoặc không bị trùng lặp.

## 2. Phân loại các lớp địa chỉ IPv4

Theo phương pháp phân lớp truyền thống (Classful Addressing), địa chỉ IPv4 được chia thành năm lớp A, B, C, D và E.

### 2.1. Lớp A

- Dải địa chỉ: `1.0.0.0 – 126.255.255.255` (dải lớp A thông thường; `0.0.0.0/8` và `127.0.0.0/8` dành cho mục đích đặc biệt).
- Subnet mask mặc định: `255.0.0.0` (`/8`).
- 8 bit phần mạng, 24 bit phần host.
- Mỗi mạng lớp A có tối đa 2²⁴ − 2 = 16.777.214 địa chỉ host theo cách tính subnet thông thường.
- Trước đây được sử dụng cho các tổ chức lớn có nhu cầu nhiều địa chỉ IP.

### 2.2. Lớp B

- Dải địa chỉ: `128.0.0.0 – 191.255.255.255`.
- Subnet mask mặc định: `255.255.0.0` (`/16`).
- 16 bit phần mạng, 16 bit phần host.
- Mỗi mạng lớp B có tối đa 2¹⁶ − 2 = 65.534 địa chỉ host.
- Trước đây được sử dụng cho các tổ chức có quy mô trung bình.

### 2.3. Lớp C

- Dải địa chỉ: `192.0.0.0 – 223.255.255.255`.
- Subnet mask mặc định: `255.255.255.0` (`/24`).
- 24 bit phần mạng, 8 bit phần host.
- Mỗi mạng lớp C có tối đa 2⁸ − 2 = 254 địa chỉ host.
- Trước đây được sử dụng cho các tổ chức nhỏ có nhu cầu ít địa chỉ.

### 2.4. Lớp D (Multicast)

- Dải địa chỉ: `224.0.0.0 – 239.255.255.255` (`224.0.0.0/4`).
- Được sử dụng làm địa chỉ nhóm để truyền dữ liệu đến nhiều thiết bị (Multicast).
- Không áp dụng subnet mask mặc định và cách tính host như lớp A, B, C.

### 2.5. Lớp E (Dự trữ)

- Dải địa chỉ: `240.0.0.0 – 255.255.255.255`.
- Phần lớn được dành cho mục đích dự trữ; không được cấp phát làm địa chỉ unicast công cộng thông thường.
- Riêng `255.255.255.255` là địa chỉ Limited Broadcast.

![Các lớp địa chỉ IPv4](../image/02-ipv4-classes.png)

| Lớp | Octet đầu (thập phân) | Bit đầu | Subnet mask mặc định | Số host mỗi mạng thông thường |
|:---|:---|:---|:---|---:|
| A | 1–126 | `0` | `/8` | 16.777.214 |
| B | 128–191 | `10` | `/16` | 65.534 |
| C | 192–223 | `110` | `/24` | 254 |
| D | 224–239 | `1110` | Không áp dụng | Không áp dụng |
| E | 240–255 | `1111` | Không áp dụng | Không áp dụng |

**Lưu ý:** Classful Addressing là phương pháp phân lớp truyền thống. Mạng hiện đại sử dụng CIDR (Classless Inter-Domain Routing), cho phép xác định độ dài tiền tố mạng linh hoạt, ví dụ `/20`, `/24`, `/27`. Không thể suy ra subnet mask thực tế chỉ từ lớp địa chỉ. Công thức host 2ʰ − 2 áp dụng cho subnet thông thường, không áp dụng nguyên xi cho `/31` và `/32`.

## 3. Phân biệt IP Public và IP Private

### 3.1. IP Public

IP Public là địa chỉ IP thuộc không gian địa chỉ có thể định tuyến trên Internet công cộng (đối với unicast). Địa chỉ này cần được cấp phát hợp lệ và không trùng lặp trong không gian định tuyến toàn cầu.

IP Public có thể được cấp thông qua nhà cung cấp dịch vụ Internet (ISP), nhà cung cấp Cloud hoặc tổ chức quản lý địa chỉ Internet. Địa chỉ có thể được gán cho router, máy chủ hoặc giao diện mạng của thiết bị. Nhiều thiết bị nội bộ có thể dùng chung một IP Public thông qua NAT/PAT.

IP Public cho phép trao đổi dữ liệu qua Internet khi có định tuyến và các chính sách bảo mật phù hợp. Có IP Public không đồng nghĩa với việc mọi thiết bị bên ngoài đều có thể truy cập được dịch vụ.

### 3.2. IP Private

IP Private là địa chỉ IPv4 dành cho mạng riêng theo RFC 1918, không được định tuyến trực tiếp trên Internet công cộng. IP Private thường dùng trong mạng gia đình, doanh nghiệp, trường học và mạng ảo trên Cloud. Các mạng riêng độc lập có thể sử dụng lại cùng một dải địa chỉ.

| Dải địa chỉ | CIDR | Tổng số địa chỉ |
|:---|:---|---:|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` | 16.777.216 |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` | 1.048.576 |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` | 65.536 |

Khi thiết bị sử dụng IP Private truy cập Internet IPv4, router biên thường thực hiện NAT/PAT (Network Address Translation/Port Address Translation), chuyển đổi địa chỉ và thường cả cổng nguồn sang IP Public. Gói tin phản hồi được ánh xạ ngược về thiết bị nội bộ. Proxy hoặc các cơ chế trung gian khác cũng có thể cung cấp truy cập Internet.

![IP Public và IP Private qua NAT](../image/03-public-private-nat.png)

### 3.3. Bảng so sánh

| Tiêu chí | IP Public | IP Private |
|:---|:---|:---|
| Phạm vi hoạt động | Internet công cộng | Mạng riêng |
| Nguồn cấp phát | ISP, nhà cung cấp Cloud, tổ chức được cấp phát | Quản trị viên, DHCP server, router hoặc hệ thống Cloud |
| Định tuyến trên Internet | Có thể, nếu được cấp phát và định tuyến hợp lệ | Không trực tiếp |
| Tính duy nhất | Trong không gian định tuyến toàn cầu | Trong phạm vi mạng riêng liên quan |
| Truy cập Internet | Có thể không cần NAT | Thường qua NAT/PAT hoặc proxy |
| Dải địa chỉ | Các địa chỉ unicast công cộng hợp lệ | `10/8`, `172.16/12`, `192.168/16` |

**Lưu ý:** Không phải mọi địa chỉ nằm ngoài ba dải Private đều là IP Public. Ví dụ các dải đặc biệt sau không phải địa chỉ unicast công cộng thông thường:

| Địa chỉ/dải | Chức năng |
|:---|:---|
| `127.0.0.0/8` | Loopback (ví dụ `127.0.0.1`) |
| `169.254.0.0/16` | Link-local |
| `100.64.0.0/10` | Shared Address Space, thường dùng cho CGNAT |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Dành cho tài liệu và ví dụ |
| `224.0.0.0/4` | Multicast |
| `255.255.255.255` | Limited Broadcast |

## 4. Phân biệt Multicast, Broadcast, Unicast

Ba phương thức này được phân biệt dựa trên đối tượng đích nhận dữ liệu.

### 4.1. Multicast (Truyền đa hướng)

Multicast là phương thức truyền dữ liệu từ một thiết bị gửi đến một nhóm thiết bị nhận xác định (Multicast Group), còn gọi là **One-to-Many**.

![Mô hình Multicast](../image/04-multicast.png)

**Đặc điểm:**

- Thiết bị gửi sử dụng địa chỉ IP của nhóm Multicast thay vì địa chỉ của từng thiết bị nhận.
- Thiết bị nhận tham gia nhóm để nhận dữ liệu tương ứng; nguồn không nhất thiết phải tham gia nhóm để gửi.
- Nguồn gửi một luồng dữ liệu đến nhóm; mạng nhân bản gói tin tại những nhánh cần thiết.
- Tiết kiệm băng thông so với việc gửi nhiều luồng Unicast giống nhau.
- Có thể truyền qua nhiều mạng nếu phạm vi địa chỉ, TTL và cấu hình Multicast Routing cho phép.
- IP Multicast thường sử dụng UDP ở lớp giao vận.

**Địa chỉ và giao thức:**

| Loại | Giá trị/chức năng |
|:---|:---|
| IPv4 Multicast | `224.0.0.0 – 239.255.255.255` |
| IPv4 Multicast MAC (Ethernet) | `01:00:5E:00:00:00 – 01:00:5E:7F:FF:FF` |
| IGMP | Quản lý thành viên nhóm IPv4 giữa host và router lân cận |
| IGMP Snooping | Switch quan sát bản tin IGMP để giới hạn chuyển tiếp tới các cổng liên quan |
| PIM | Giao thức định tuyến Multicast giữa các router |

Ví dụ: IPTV, phân phối video trực tiếp trong mạng hỗ trợ Multicast, OSPF (`224.0.0.5`, `224.0.0.6`). Dải `224.0.0.0/24` có phạm vi liên kết cục bộ và không được router chuyển tiếp ra ngoài liên kết.

**Workflow:**

1. Receiver B và C tham gia nhóm, ví dụ `239.1.1.1`, thông qua IGMP.
2. Switch hỗ trợ IGMP Snooping học thông tin cổng liên quan đến nhóm.
3. Sender gửi Packet với IP đích `239.1.1.1`.
4. Switch chuyển tiếp đến các cổng thích hợp; router hỗ trợ Multicast Routing nhân bản và chuyển tiếp qua các nhánh cần thiết nếu có.
5. Các Receiver thuộc nhóm nhận và xử lý dữ liệu.

Nếu Switch không hỗ trợ hoặc không bật IGMP Snooping, Multicast Frame có thể bị flood trong VLAN. Host không tham gia nhóm thông thường sẽ loại bỏ lưu lượng không liên quan.

### 4.2. Broadcast (Truyền quảng bá)

Broadcast là phương thức truyền dữ liệu từ một thiết bị gửi đến tất cả thiết bị trong cùng miền quảng bá (Broadcast Domain), còn gọi là **One-to-All**.

![Mô hình Broadcast](../image/05-broadcast.png)

**Đặc điểm:**

- Không cần biết địa chỉ cụ thể của từng thiết bị nhận.
- Tất cả thiết bị trong cùng miền Broadcast có thể nhận Frame và kiểm tra xem dữ liệu có liên quan hay không.
- Switch flood Broadcast trong cùng VLAN, trừ cổng nhận và các cổng không đủ điều kiện chuyển tiếp.
- Router không chuyển tiếp Limited Broadcast; Directed Broadcast cũng thường bị vô hiệu hóa mặc định.
- Lưu lượng Broadcast quá mức có thể gây quá tải hoặc Broadcast Storm.
- IPv6 không có địa chỉ Broadcast ở lớp IP; sử dụng Multicast cho các chức năng tương ứng.

**Địa chỉ Broadcast:**

| Loại | Giá trị |
|:---|:---|
| Ethernet Broadcast MAC | `FF:FF:FF:FF:FF:FF` |
| IPv4 Limited Broadcast | `255.255.255.255` |
| IPv4 Directed Broadcast của `192.168.1.0/24` | `192.168.1.255` |

Địa chỉ Directed Broadcast phụ thuộc vào subnet mask. Ví dụ `192.168.1.0/26` có địa chỉ Broadcast là `192.168.1.63`, không phải `.255`.

Ví dụ: ARP Request là Broadcast ở Layer 2 (ARP không được đóng gói trong IP Packet); DHCP Discover thường sử dụng cả Ethernet Broadcast và IPv4 Limited Broadcast.

**Workflow:**

1. Sender tạo dữ liệu cần quảng bá, chẳng hạn ARP Request.
2. Sender đóng gói Ethernet Frame với MAC đích `FF:FF:FF:FF:FF:FF`.
3. Switch flood Frame ra các cổng đủ điều kiện trong cùng VLAN, ngoại trừ cổng nhận.
4. Các thiết bị trong miền quảng bá tiếp nhận và kiểm tra Frame.
5. Thiết bị có liên quan xử lý dữ liệu; các thiết bị khác loại bỏ nếu không cần thiết. Với ARP Request thông thường, thiết bị sở hữu IP được hỏi gửi ARP Reply bằng Unicast.

### 4.3. Unicast (Truyền đơn hướng)

Unicast là phương thức truyền dữ liệu từ một thiết bị gửi đến một thiết bị nhận xác định, còn gọi là **One-to-One**.

![Mô hình Unicast](../image/06-unicast.png)

**Đặc điểm:**

- Sử dụng địa chỉ đích cụ thể.
- Muốn gửi cùng nội dung đến nhiều đích bằng Unicast, nguồn thường phải gửi các bản sao riêng.
- Có thể truyền trong cùng mạng hoặc qua nhiều router.
- Là phương thức phổ biến trong các giao tiếp Client–Server.

Ví dụ: HTTP/HTTPS, SSH, FTP, truy vấn cơ sở dữ liệu.

**Workflow:**

1. Sender xác định IP đích, ví dụ `192.168.1.20`.
2. Sender tra bảng định tuyến để xác định Next Hop; dùng ARP để tìm MAC của đích hoặc Gateway nếu chưa biết.
3. Sender đóng gói Packet thành Ethernet Frame với MAC đích của Next Hop.
4. Switch tra bảng MAC để chuyển tiếp Frame; router tra bảng định tuyến để chuyển tiếp Packet qua các mạng.
5. Receiver nhận, gỡ đóng gói và xử lý dữ liệu.

Nếu Switch chưa biết MAC đích, nó có thể thực hiện Unknown Unicast Flooding. Frame vẫn là Unicast vì MAC đích không thay đổi thành địa chỉ Broadcast.

### 4.4. Bảng so sánh

| Tiêu chí | Multicast | Broadcast | Unicast |
|:---|:---|:---|:---|
| Phương thức | One-to-Many | One-to-All | One-to-One |
| Đối tượng nhận | Nhóm thiết bị xác định | Tất cả trong miền quảng bá | Một đích xác định |
| Địa chỉ IP đích | Địa chỉ nhóm | Địa chỉ Broadcast | Địa chỉ Unicast |
| Tham gia nhóm | Có (đối với thiết bị nhận) | Không | Không |
| Switch | IGMP Snooping hoặc Flooding | Flood trong VLAN | Tra bảng MAC, flood nếu chưa biết |
| Router | Multicast Routing nếu được hỗ trợ | Thông thường không chuyển tiếp | IP Routing |
| IPv4 | Có | Có | Có |
| IPv6 | Có | Không ở lớp IP | Có |
| Ví dụ | IPTV, OSPF | DHCP, ARP (L2) | HTTPS, SSH |

### 4.5. So sánh mức tiêu thụ băng thông

Giả sử một Server truyền một luồng video 10 Mbps, có 100 thiết bị trong cùng VLAN và chỉ 20 thiết bị muốn xem. Bỏ qua overhead giao thức và giả sử Multicast được hỗ trợ đầy đủ.

| Phương thức | Băng thông đầu ra Server | Số thiết bị được chuyển tiếp video |
|:---|---:|---:|
| Unicast | 20 × 10 = 200 Mbps | 20 |
| Broadcast | 10 Mbps | 100 |
| Multicast | 10 Mbps | 20 |

![So sánh băng thông](../image/07-bandwidth-comparison.png)

Multicast giảm số bản sao tại nguồn so với Unicast và hạn chế lưu lượng không cần thiết so với Broadcast. Băng thông trên từng liên kết trong mạng còn phụ thuộc vào topology và cách thiết bị mạng nhân bản gói tin. Broadcast video trong bảng chỉ là giả định minh họa.
