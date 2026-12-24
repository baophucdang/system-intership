# 1. DHCP là gì
DHCP (Dynamic Host Configuration Protocol), hay Giao thức Cấu hình Động Máy chủ, là một giao thức mạng tiêu chuẩn được sử dụng để cấp phát tự động địa chỉ IP và các thông số cấu hình mạng khác (như Subnet Mask, Default Gateway, DNS Server) cho các thiết bị khi chúng kết nối vào mạng
Lợi ích của DHCP là tự động hóa việc cấp phát địa chỉ IP và các thông số cấu hình mạng như subnet mask, default gateway hoặc DNS server. Nhờ đó, quản trị viên không cần cấu hình thủ công cho từng thiết bị, giúp tiết kiệm thời gian và giảm sai sót trong quá trình vận hành
Bên cạnh đó, DHCP giúp hạn chế rủi ro trùng địa chỉ IP so với cách gán IP thủ công, đồng thời hỗ trợ thiết bị di động như laptop, điện thoại dễ dàng kết nối mạng khi di chuyển giữa các khu vực khác nhau. Thông qua cơ chế cấp phát, gia hạn và thu hồi địa chỉ IP, DHCP cũng giúp quản lý và tái sử dụng tài nguyên mạng tập trung, linh hoạt hơn.

![](..\image\dhcp.png)

# 2. DHCP server là gì
DHCP Server là máy chủ, router, modem, firewall hoặc dịch vụ mạng dùng để tự động cấp phát địa chỉ IP cho các thiết bị trong mạng. Ngoài địa chỉ IP, DHCP Server còn có thể cấp thêm subnet mask, default gateway, DNS Server và thời gian thuê IP cho thiết bị

Hiểu đơn giản, khi một thiết bị muốn tham gia vào mạng, nó cần có “địa chỉ” để giao tiếp. DHCP Server sẽ tự động cấp địa chỉ đó, giúp thiết bị có thể truy cập Internet hoặc kết nối với các tài nguyên trong mạng nội bộ

Ví dụ: khi kết nối điện thoại vào WiFi ở nhà, điện thoại không cần nhập IP thủ công. Router WiFi sẽ đóng vai trò DHCP Server và tự động cấp IP cho điện thoại
# 3. Các thành phần của DHCP
- DHCP Client: Là thiết bị trong mạng được cấu hình để tự động nhận địa chỉ IP và các thông số mạng từ DHCP Server. Ví dụ: laptop, điện thoại, máy tính, máy in, camera IP, tivi thông minh hoặc thiết bị IoT.
- DHCP Server: Là máy chủ hoặc dịch vụ có nhiệm vụ tiếp nhận yêu cầu từ DHCP Client, sau đó cấp phát địa chỉ IP cùng các thông số cấu hình mạng như subnet mask, default gateway và DNS server.
- DHCP Relay Agent: Là thành phần trung gian giúp chuyển tiếp yêu cầu DHCP giữa DHCP Client và DHCP Server khi hai bên nằm ở các subnet hoặc VLAN khác nhau. DHCP Relay Agent thường được cấu hình trên router, switch layer 3 hoặc máy chủ trung gian trong các hệ thống mạng lớn.
- Binding: Là bản ghi thể hiện mối liên kết giữa DHCP Client và địa chỉ IP được cấp phát. Một binding thường bao gồm địa chỉ IP, địa chỉ MAC của client, thời gian thuê IP và một số thông tin cấu hình liên quan.
- DHCP Lease: Là khoảng thời gian mà DHCP Client được phép sử dụng một địa chỉ IP do DHCP Server cấp phát. Trước khi lease hết hạn, client thường sẽ gửi yêu cầu gia hạn để tiếp tục sử dụng địa chỉ IP đó nếu vẫn còn hợp lệ.

# 4. Cách hoạt động của DHCP
Quá trình cấp phát địa chỉ IP của DHCP không diễn ra như một thao tác đơn lẻ, mà là một chuỗi trao đổi giữa thiết bị cần kết nối mạng DHCP Client và máy chủ cấp phát địa chỉ DHCP Server. Quy trình này thường được gọi là DORA, viết tắt của 4 giai đoạn: Discover, Offer, Request và Acknowledge
## Bước 1: Discover (Khám phá)
Khi một thiết bị lần đầu kết nối vào mạng, thiết bị chưa có địa chỉ IP để giao tiếp. Lúc này, DHCP Client sẽ gửi đi gói tin DHCPDISCOVER dưới dạng broadcast trong mạng, nhằm tìm kiếm DHCP Server có thể cấp phát địa chỉ IP
## Bước 2: Offer (Đề nghị)
Sau khi nhận được gói DHCPDISCOVER, DHCP Server sẽ phản hồi bằng gói tin DHCPOFFER. Gói tin này chứa đề nghị cấp phát một địa chỉ IP cho thiết bị, ví dụ như 192.168.1.101, kèm theo các thông tin cấu hình như thời gian thuê địa chỉ Lease Time và địa chỉ IP của chính DHCP Server
## Bước 3: Request (Yêu cầu)
Khi nhận được một hoặc nhiều đề nghị từ DHCP Server, thiết bị thường sẽ chọn đề nghị phù hợp, phổ biến nhất là đề nghị phản hồi sớm nhất. Sau đó, DHCP Client tiếp tục gửi gói tin DHCPREQUEST để thông báo rằng thiết bị đồng ý sử dụng địa chỉ IP được đề xuất từ DHCP Server đã chọn
## Bước 4: Acknowledge (Xác nhận)
Cuối cùng, DHCP Server được chọn sẽ gửi lại gói tin DHCPACK để xác nhận việc cấp phát địa chỉ IP. Gói tin này bao gồm địa chỉ IP đã cấp và các thông tin cấu hình mạng cần thiết khác như subnet mask, default gateway hoặc DNS server. Sau bước này, thiết bị chính thức có địa chỉ IP và có thể bắt đầu giao tiếp trong mạng.

# 5. Cách cấu hình lab

Sử dụng một máy ảo Ubuntu trên VMware Workstation làm DHCP Server. Máy ảo có hai card mạng: một card NAT để kết nối Internet và một card Host-only để cấp phát địa chỉ IP cho Client

| Thông số | Giá trị |
| --- | --- |
| Phần mềm DHCP | ISC DHCP Server |
| Card mạng NAT | `ens33` |
| Card mạng Host-only | `ens37` |
| Mạng ảo Host-only | `VMnet2` |
| Địa chỉ IP DHCP Server | `192.168.10.2/24` |
| Subnet | `192.168.10.0/24` |
| Subnet Mask | `255.255.255.0` |
| DHCP Pool | `192.168.10.100 - 192.168.10.200` |
| Broadcast Address | `192.168.10.255` |
| Default Lease Time | 600 giây |
| Max Lease Time | 7200 giây |

Trong VMware, cấu hình VMnet2 ở chế độ Host-only với subnet `192.168.10.0/24`, bật kết nối host virtual adapter nếu sử dụng Windows thật làm Client và tắt DHCP tích hợp trên VMnet2. Giữ nguyên DHCP của VMnet8 (NAT).

## 5.1 Cấu hình địa chỉ IP cho DHCP Server

### 5.1.1 Cấu hình card mạng NAT

Cho phép card mạng `ens33` kết nối qua NAT để Ubuntu có thể truy cập Internet và tải phần mềm:

```bash
sudo nmcli device connect ens33
```

### 5.1.2. Cấu hình IP tĩnh cho card mạng Host-only

Tạo connection profile `dhcp-lab` cho card mạng `ens37` bằng NetworkManager:

```bash
sudo nmcli connection add \
  type ethernet \
  ifname ens37 \
  con-name dhcp-lab \
  ipv4.method manual \
  ipv4.addresses 192.168.10.2/24 \
  ipv4.never-default yes \
  ipv6.method disabled \
  connection.autoconnect yes
```

Kích hoạt connection profile:

```bash
sudo nmcli connection up dhcp-lab
```

```bash
sudo nmcli connection modify dhcp-lab \
  ipv4.method manual \
  ipv4.addresses 192.168.10.2/24 \
  ipv4.never-default yes \
  ipv6.method disabled \
  connection.autoconnect yes
```

Card mạng Host-only không cần cấu hình Default Gateway vì chỉ phục vụ mạng nội bộ.

## 5.2 Cài đặt DHCP Server

Cập nhật danh sách gói phần mềm và cài đặt ISC DHCP Server:

```bash
sudo apt update
sudo apt install -y isc-dhcp-server
```

## 5.3 Cấu hình DHCP Server

Sao lưu file cấu hình mặc định:

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
```

Mở file cấu hình DHCP Server:

```bash
sudo nano /etc/dhcp/dhcpd.conf
```

Cấu hình như sau:

```conf
authoritative;

default-lease-time 600;
max-lease-time 7200;

ddns-update-style none;

subnet 192.168.10.0 netmask 255.255.255.0 {
    range 192.168.10.100 192.168.10.200;
    option subnet-mask 255.255.255.0;
    option broadcast-address 192.168.10.255;
}
```


### Giải thích các tham số

| Tham số | Chức năng |
| --- | --- |
| `authoritative` | Khai báo DHCP Server có thẩm quyền trên mạng được cấu hình |
| `default-lease-time` | Thời gian thuê IP mặc định, tính bằng giây |
| `max-lease-time` | Thời gian thuê IP tối đa, tính bằng giây |
| `ddns-update-style none` | Tắt cập nhật DNS động |
| `subnet` | Khai báo mạng cần cấp phát IP |
| `netmask` | Mặt nạ mạng |
| `range` | Dải địa chỉ IP cấp phát cho Client |
| `option subnet-mask` | Subnet Mask cấp cho Client |
| `option broadcast-address` | Địa chỉ Broadcast |


## 5.4 Khai báo card mạng cấp phát DHCP

Mở file:

```bash
sudo nano /etc/default/isc-dhcp-server
```

Cấu hình:

```conf
INTERFACESv4="ens37"
INTERFACESv6=""
```

## 5.5 Cấu hình Firewall

Nếu UFW đang được sử dụng, cho phép DHCP Client gửi yêu cầu đến cổng UDP 67 trên card mạng `ens37`:

```bash
sudo ufw allow in on ens37 to any port 67 proto udp
```

## 5.6 Khởi động DHCP Server

Cho phép dịch vụ DHCP tự khởi động cùng hệ điều hành:

```bash
sudo systemctl enable isc-dhcp-server
```

Khởi động lại dịch vụ để áp dụng cấu hình:

```bash
sudo systemctl restart isc-dhcp-server
```

Sau khi thiết lập, DHCP Server phục vụ các Client trên mạng VMnet2 và cấp phát địa chỉ trong dải `192.168.10.100 - 192.168.10.200`.
