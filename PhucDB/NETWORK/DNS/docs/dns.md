# TÌM HIỂU VỀ DNS

## 1. DNS là gì? Chức năng của DNS

### 1.1. DNS là gì?

DNS (Domain Name System) là hệ thống phân giải tên miền. DNS giúp các thiết bị tìm được địa chỉ IP tương ứng với tên miền, nhờ đó người dùng có thể truy cập các dịch vụ mà không phải ghi nhớ địa chỉ IP của máy chủ.

Ví dụ: trong mạng nội bộ, tên miền `cloud.test` được ánh xạ đến địa chỉ IP `192.168.10.10` của Web Server.

DNS là hệ thống phân cấp và phân tán, thuộc tầng ứng dụng (Application Layer). DNS truyền thống sử dụng cổng 53 trên cả UDP và TCP. UDP thường dùng cho truy vấn thông thường; TCP được dùng khi cần truyền phản hồi lớn, thử lại phản hồi bị cắt ngắn hoặc truyền dữ liệu zone.

### 1.2. Chức năng của DNS

- Phân giải thuận (Forward Lookup): tìm địa chỉ IPv4 hoặc IPv6 từ tên miền.
- Phân giải ngược (Reverse Lookup): tìm tên miền tương ứng với địa chỉ IP thông qua bản ghi PTR.
- Xác định máy chủ nhận thư điện tử thông qua bản ghi MX.
- Tạo bí danh cho tên miền thông qua bản ghi CNAME.
- Xác định vị trí dịch vụ thông qua bản ghi SRV.
- Lưu đệm kết quả truy vấn (DNS Cache) để giảm độ trễ và lưu lượng mạng.

### 1.3. Cấu trúc của hệ thống DNS

Ví dụ với tên miền đầy đủ `www.example.com.`:

| Thành phần | Ý nghĩa |
|---|---|
| `.` | Root: gốc của cây DNS. |
| `com` | TLD (Top-Level Domain): tên miền cấp cao nhất. |
| `example` | SLD (Second-Level Domain): tên miền cấp hai. |
| `www` | Nhãn thuộc tên miền con của `example.com`. |
| `www.example.com.` | FQDN (Fully Qualified Domain Name): tên miền đầy đủ. |

```mermaid
graph TD
    R[Root .] --> C[.com]
    R --> O[.org]
    R --> V[.vn]
    C --> E[example.com]
    C --> G[google.com]
    E --> W[www.example.com]
    E --> M[mail.example.com]
```

### 1.4. Nguyên lý hoạt động của DNS

Giả sử Client muốn truy cập `www.example.com` và chưa có kết quả trong bộ nhớ đệm. Resolver thực hiện truy vấn theo sơ đồ sau (không xét các bản ghi ủy quyền đã được cache):

```mermaid
sequenceDiagram
    participant C as DNS Client
    participant D as Recursive Resolver
    participant R as Root Server
    participant T as TLD Server (.com)
    participant A as Authoritative Server
    C->>D: 1. Hỏi địa chỉ www.example.com
    D->>R: 2. Truy vấn tên miền
    R-->>D: 3. Chỉ dẫn tới DNS .com
    D->>T: 4. Truy vấn tên miền
    T-->>D: 5. Chỉ dẫn tới DNS example.com
    D->>A: 6. Truy vấn bản ghi A
    A-->>D: 7. Trả kết quả
    Note over D: Lưu cache theo TTL
    D-->>C: 8. Trả địa chỉ IP
```

Client sử dụng IP nhận được để kết nối đến Web Server. DNS không truyền nội dung của website; việc đó do HTTP hoặc HTTPS thực hiện.



## 2. Các loại DNS và vai trò của nó

### 2.1. Phân loại theo chức năng

| Loại DNS | Vai trò |
|---|---|
| DNS Recursive Resolver | Thực hiện phân giải thay cho Client. |
| DNS Root Server | Chỉ dẫn đến máy chủ của TLD phù hợp. |
| DNS TLD Server | Cung cấp thông tin ủy quyền của các miền thuộc TLD. |
| DNS Authoritative Server | Trả lời từ dữ liệu zone mà nó quản lý. |
| DNS Caching Server | Tái sử dụng kết quả còn hiệu lực trong cache. |
| DNS Forwarder | Chuyển truy vấn đến Resolver khác. |

### 2.2. Phân loại theo mô hình quản lý zone

- **Primary DNS Server (Master):** quản lý bản dữ liệu zone gốc để cập nhật các bản ghi.
- **Secondary DNS Server (Slave):** nhận bản sao dữ liệu zone thông qua zone transfer, tăng tính sẵn sàng. Cả Primary và Secondary đều có thể trả lời có thẩm quyền.
- **Public DNS:** phục vụ phân giải hoặc cung cấp bản ghi có thể truy cập công khai, ví dụ Google Public DNS (`8.8.8.8`) và Cloudflare (`1.1.1.1`).
- **Private DNS:** phục vụ các tên miền và dịch vụ trong mạng nội bộ, ví dụ `cloud.test`.

Một máy BIND có thể đảm nhiệm nhiều vai trò. Trong bài thực hành, BIND quản lý zone nội bộ và phân giải các tên miền bên ngoài cho Client được phép.


# 3. Triển khai DNS Server trên Ubuntu

## 3.1. Mô hình thực hành

Sử dụng BIND9 trên Ubuntu 24.04.5 LTS để phân giải tên miền `cloud.test` thành địa chỉ IP của máy Ubuntu. Máy Windows dùng DNS Server này để truy cập WordPress sau khi cài đặt.


## 3.2. Cài đặt BIND9

```bash
sudo apt update
sudo apt install bind9 dnsutils -y
```

- `bind9`: cung cấp dịch vụ DNS Server.
- `dnsutils`: cung cấp công cụ `dig`, `nslookup` để kiểm tra DNS.

## 3.4. Cấu hình DNS Server

Mở file cấu hình:

```bash
sudo nano /etc/bind/named.conf.options
```

Trong khối `options`: 

![](..\image\image.png)


Khai báo zone:

```bash
sudo nano /etc/bind/named.conf.local
```
![](..\image\imagecopy.png)

## 3.5. Tạo bản ghi DNS

```bash
sudo nano /etc/bind/db.cloud.test
```

Nhập nội dung:
![](..\image\imagecopy2.png)


Trong đó:
- `SOA`: thông tin quản lý zone; số `1` là Serial, tăng lên mỗi lần sửa zone.
- `NS`: khai báo DNS Server của tên miền.
- `A`: ánh xạ tên miền thành IPv4.
- `CNAME`: tạo bí danh `www.cloud.test`.
- `@`: đại diện cho `cloud.test`.


## 3.6. Khởi động DNS Server

```bash
sudo systemctl enable --now named
sudo systemctl restart named
```


## 3.7. Kiểm tra từ Windows


Mở PowerShell:

```powershell
ping 192.168.10.10
nslookup cloud.test 192.168.10.10
```

Kết quả:

![](..\image\imagecopy3.png)


## 4. Các bản ghi trên DNS

### 4.1. Khái niệm

Bản ghi tài nguyên (Resource Record – RR) biểu diễn dữ liệu DNS của một tên. Cấu trúc cơ bản của bản ghi trong zone file:

```text
Tên bản ghi    TTL    Class    Type    Dữ liệu
cloud.test.    3600   IN       A       192.168.10.10
```

`IN` là Internet Class; TTL được tính bằng giây, quy định thời gian cache tối đa của bản ghi.

### 4.2. Các loại bản ghi DNS phổ biến

| Bản ghi | Chức năng | Ví dụ |
|---|---|---|
| A | Ánh xạ tên sang IPv4. | `cloud.test. IN A 192.168.10.10` |
| AAAA | Ánh xạ tên sang IPv6. | `cloud.test. IN AAAA 2001:db8::10` |
| CNAME | Tạo tên bí danh. | `www.cloud.test. IN CNAME cloud.test.` |
| MX | Chỉ định máy nhận email. | `cloud.test. IN MX 10 mail.cloud.test.` |
| NS | Chỉ định DNS có thẩm quyền. | `cloud.test. IN NS dns.cloud.test.` |
| PTR | Ánh xạ ngược địa chỉ IP. | `10.10.168.192.in-addr.arpa. IN PTR cloud.test.` |
| SOA | Metadata và tham số quản lý zone. | `@ IN SOA dns.cloud.test. admin.cloud.test. (...)` |
| TXT | Lưu chuỗi thông tin. | `cloud.test. IN TXT "DNS Lab"` |
| SRV | Chỉ vị trí dịch vụ, cổng và ưu tiên. | `_sip._tcp.cloud.test. IN SRV 10 5 5060 sip.cloud.test.` |
| CAA | Quy định CA được phép cấp chứng chỉ. | `example.com. IN CAA 0 issue "letsencrypt.org"` |

Các bản ghi MX, AAAA, SRV, CAA trên là ví dụ cú pháp, không có nghĩa các dịch vụ hoặc địa chỉ đó đã được triển khai trong lab.

### 4.3. Ý nghĩa các thông số của bản ghi SOA

| Thành phần | Ý nghĩa |
|---|---|
| Primary Name Server | Máy chủ chính của zone. |
| Responsible Mailbox | Hộp thư quản trị, viết `admin.cloud.test.` tương ứng `admin@cloud.test`. |
| Serial | Số phiên bản dữ liệu zone. |
| Refresh | Chu kỳ Secondary kiểm tra cập nhật. |
| Retry | Thời gian chờ thử lại khi đồng bộ lỗi. |
| Expire | Giới hạn thời gian Secondary sử dụng dữ liệu khi không liên hệ được Primary. |
| Minimum | Cùng TTL của SOA xác định thời gian cache kết quả phủ định. |

### 4.4. TTL (Time To Live)

TTL bằng `3600` nghĩa là kết quả có thể được lưu đệm tối đa 3600 giây (1 giờ), tính từ khi nhận bản ghi. TTL ngắn giúp cập nhật địa chỉ nhanh hơn; TTL dài giảm truy vấn lặp lại.



## 5. Học về lệnh `dig`

### 5.1. Khái niệm và cú pháp

`dig` (Domain Information Groper) là công cụ truy vấn DNS từ dòng lệnh, thường dùng để xác minh bản ghi và chẩn đoán lỗi.

Cài đặt:

```bash
sudo apt update
sudo apt install -y dnsutils
```

Cú pháp:

```text
dig [@DNS_SERVER] DOMAIN [RECORD_TYPE] [OPTION]
```

Nếu không chỉ định `@DNS_SERVER`, dig sử dụng thông tin resolver trong cấu hình hệ điều hành (thường là `/etc/resolv.conf`). Loại bản ghi mặc định là A đối với truy vấn tên miền thông thường.

### 5.2. Các lệnh thường sử dụng

| Lệnh | Chức năng |
|---|---|
| `dig @192.168.10.10 cloud.test A` | Truy vấn IPv4. |
| `dig @192.168.10.10 cloud.test AAAA` | Truy vấn IPv6. |
| `dig @192.168.10.10 cloud.test NS` | Truy vấn Name Server. |
| `dig @192.168.10.10 cloud.test MX` | Truy vấn máy chủ email. |
| `dig @192.168.10.10 cloud.test SOA` | Truy vấn SOA. |
| `dig @192.168.10.10 cloud.test TXT` | Truy vấn TXT. |
| `dig @192.168.10.10 www.cloud.test CNAME` | Kiểm tra tên bí danh. |
| `dig @192.168.10.10 -x 192.168.10.10` | Phân giải ngược IP. |
| `dig @192.168.10.10 cloud.test +short` | Chỉ hiển thị dữ liệu trả lời. |
| `dig @192.168.10.10 cloud.test +noall +answer` | Chỉ hiển thị Answer Section. |
| `dig @192.168.10.10 cloud.test +tcp` | Sử dụng TCP. |
| `dig @192.168.10.10 cloud.test +norecurse` | Không yêu cầu đệ quy. |
| `dig example.com +trace` | Theo dõi chuỗi phân cấp DNS công cộng. |

`+trace` không phù hợp để kiểm tra zone nội bộ `.test` vì zone này không được ủy quyền trên DNS Internet công cộng. Bản ghi AAAA và MX chưa được cấu hình trong lab nên truy vấn có thể trả về `NOERROR` với ANSWER bằng 0.

### 5.3. Phân tích kết quả truy vấn

```bash
dig @192.168.10.10 cloud.test A
```

Ví dụ kết quả rút gọn (minh họa):

```text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1

;; QUESTION SECTION:
;cloud.test.        IN      A

;; ANSWER SECTION:
cloud.test. 3600    IN      A       192.168.10.10

;; Query time: 1 msec
;; SERVER: 192.168.10.10#53
```

| Thành phần | Ý nghĩa |
|---|---|
| `NOERROR` | Truy vấn không gặp lỗi giao thức DNS. |
| `qr` | Gói tin là phản hồi. |
| `aa` | Phản hồi có thẩm quyền. |
| `rd` | Client yêu cầu đệ quy. |
| `ra` | Server có hỗ trợ đệ quy cho Client. |
| `QUESTION SECTION` | Nội dung yêu cầu. |
| `ANSWER SECTION` | Bản ghi trả lời. |
| `Query time` | Thời gian truy vấn. |
| `SERVER` | Địa chỉ và cổng máy chủ trả lời. |

### 5.4. Các trạng thái thường gặp

| Trạng thái | Ý nghĩa |
|---|---|
| NOERROR | Không lỗi; có thể không có bản ghi thuộc loại yêu cầu. |
| NXDOMAIN | Tên được hỏi không tồn tại. |
| SERVFAIL | DNS Server không hoàn tất việc xử lý. |
| REFUSED | Server từ chối truy vấn. |
| FORMERR | Truy vấn có định dạng không hợp lệ. |
| Timeout | Không nhận được phản hồi trong thời gian chờ (không phải mã RCODE). |

Thử truy vấn một tên không tồn tại:

```bash
dig @192.168.10.10 nonexistent.cloud.test
```

Kết quả mong đợi: `NXDOMAIN`.

*Tham khảo mục 5: [BIND 9 – Manual Pages, dig][6].*

## 6. Tìm hiểu cách sử dụng file `hosts`

### 6.1. File hosts là gì?

`hosts` là file văn bản của hệ điều hành dùng để ánh xạ tên máy hoặc tên miền với địa chỉ IP ngay trên máy cục bộ. Trong cấu hình thông thường, trình phân giải của hệ điều hành có thể ưu tiên nội dung file này trước khi truy vấn DNS.

| Hệ điều hành | Vị trí file |
|---|---|
| Ubuntu | `/etc/hosts` |
| Windows | `C:\Windows\System32\drivers\etc\hosts` |
| macOS | `/etc/hosts` |

### 6.2. Sử dụng trên Linux

```bash
sudo vi /etc/hosts
```

Thêm dòng:

```text
192.168.10.10    cloud.test www.cloud.test
```

Kiểm tra:

```bash
getent hosts cloud.test
ping -c 4 cloud.test
grep '^hosts:' /etc/nsswitch.conf
```

Nếu thứ tự là `hosts: files dns`, hệ điều hành sẽ kiểm tra file hosts trước DNS. Không xóa các mục mặc định của file.

### 6.3. Sử dụng trên Windows

Mở PowerShell bằng quyền Administrator:

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

Thêm dòng:

```text
192.168.10.10    cloud.test www.cloud.test
```

Lưu file với tên `hosts`, không thêm phần mở rộng `.txt`. Sau đó:

```powershell
ipconfig /flushdns
ping cloud.test
```

### 6.4. So sánh file hosts và DNS Server

| Tiêu chí | File hosts | DNS Server |
|---|---|---|
| Phạm vi | Máy cục bộ | Nhiều Client |
| Quản lý | Thủ công từng máy | Tập trung |
| Loại dữ liệu | Ánh xạ IP và tên | A, AAAA, MX, NS, PTR, SRV... |
| Khả năng mở rộng | Hạn chế | Cao |
| Ứng dụng | Thử nghiệm, ghi đè cục bộ | Mạng doanh nghiệp và Internet |

**Lưu ý:** `dig`, `host` và `nslookup` là các công cụ truy vấn DNS, không dùng file hosts làm nguồn bản ghi. Dùng `getent`, `ping` hoặc `curl` để thử cơ chế phân giải của hệ điều hành. Sau khi thực hành, xóa các dòng `cloud.test` đã thêm vào hosts để kiểm tra BIND thực sự hoạt động ở mục 7.

## 7. Cài đặt một trang WordPress và truy cập bằng địa chỉ `cloud.test`

### 7.1. Cài đặt Apache, PHP và MariaDB


```bash
sudo apt update
sudo apt install -y apache2 mariadb-server php libapache2-mod-php \
    php-mysql php-gd php-mbstring php-xml php-intl \
    php-curl php-zip wget tar

sudo systemctl enable --now apache2 mariadb
php -v
mariadb --version
apache2 -v
```

Nếu UFW đang bật, cho phép truy cập HTTP từ mạng nội bộ:

```bash
sudo ufw allow from 192.168.10.0/24 to 192.168.10.10 port 80 proto tcp
sudo ufw status
curl -I http://127.0.0.1
```

### 7.2. Tạo cơ sở dữ liệu WordPress

```bash
sudo mariadb-secure-installation
sudo mariadb
```

Thực hiện các câu lệnh SQL sau. Thay mật khẩu mẫu bằng mật khẩu mạnh riêng trước khi chạy; không công khai mật khẩu trong báo cáo hoặc GitHub.

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'THAY_BANG_MAT_KHAU_MANH';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
EXIT;
```

Kiểm tra tài khoản:

```bash
mariadb -u wpuser -p wordpress
```

Nhập `EXIT;` để thoát MariaDB.

### 7.3. Tải mã nguồn WordPress

```bash
workdir=$(mktemp -d)
cd "$workdir"
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo mkdir -p /var/www/cloud.test
sudo cp -a wordpress/. /var/www/cloud.test/

sudo chown -R root:www-data /var/www/cloud.test
sudo find /var/www/cloud.test -type d -exec chmod 755 {} \;
sudo find /var/www/cloud.test -type f -exec chmod 644 {} \;
```

Cấp quyền ghi cho thư mục upload của WordPress. Không cấp quyền ghi toàn bộ mã nguồn cho Web Server hoặc dùng `chmod 777`.

```bash
sudo mkdir -p /var/www/cloud.test/wp-content/uploads
sudo chown www-data:www-data /var/www/cloud.test/wp-content/uploads
sudo chmod 755 /var/www/cloud.test/wp-content/uploads
```

### 7.4. Cấu hình Apache Virtual Host

```bash
sudo vi /etc/apache2/sites-available/cloud.test.conf
```

Nội dung:

```apache
<VirtualHost *:80>
    ServerName cloud.test
    ServerAlias www.cloud.test
    DocumentRoot /var/www/cloud.test
    DirectoryIndex index.php index.html

    <Directory /var/www/cloud.test>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog /var/log/apache2/cloud.test-error.log
    CustomLog /var/log/apache2/cloud.test-access.log combined
</VirtualHost>
```

Kiểm tra và khởi động lại Apache:

```bash
sudo a2enmod rewrite
sudo a2ensite cloud.test.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
sudo apache2ctl -S
curl -I --resolve cloud.test:80:192.168.10.10 http://cloud.test/
```

Virtual Host giúp Apache chọn đúng website dựa vào HTTP Host. DNS chỉ cung cấp địa chỉ IP, không quyết định thư mục chứa mã nguồn WordPress.

### 7.5. Cấu hình DNS Client trên Windows

Kiểm tra VMnet2 trong PowerShell Administrator:

```powershell
Get-NetAdapter
Get-NetIPAddress -InterfaceAlias "VMware Network Adapter VMnet2" -AddressFamily IPv4
```

Nếu chưa có IP thích hợp, cấu hình IPv4 tĩnh `192.168.10.100/24` qua thuộc tính của card VMnet2 (không đặt gateway). Nếu đang dùng DHCP và đã có IP đúng subnet, có thể giữ nguyên địa chỉ đó.

Thiết lập DNS:

```powershell
Set-DnsClientServerAddress `
  -InterfaceAlias "VMware Network Adapter VMnet2" `
  -ServerAddresses ("192.168.10.10")

ipconfig /flushdns
nslookup cloud.test 192.168.10.10
```

Vì Windows có thể sử dụng đồng thời Wi-Fi và VMnet2, nếu cần có thể định tuyến truy vấn riêng cho miền lab bằng NRPT:

```powershell
Add-DnsClientNrptRule -Namespace "cloud.test",".cloud.test" `
  -NameServers "192.168.10.10" -Comment "DNS Lab cloud.test"
```

Kiểm tra phân giải qua DNS hệ điều hành và cổng Web:

```powershell
Resolve-DnsName cloud.test -DnsOnly -NoHostsFile
Test-NetConnection cloud.test -Port 80
```

Địa chỉ mong đợi là `192.168.10.10`, cổng 80 có `TcpTestSucceeded : True`. Nếu trình duyệt sử dụng Secure DNS/DoH với resolver ngoài, cấu hình nó sử dụng DNS hệ thống cho lab. Đảm bảo đã xóa bản ghi `cloud.test` khỏi file hosts trước khi thử nghiệm.

### 7.6. Hoàn tất cài đặt WordPress trên trình duyệt

Truy cập `http://cloud.test/` và thực hiện:

1. Chọn ngôn ngữ.
2. Điền tên database `wordpress`, username `wpuser`, mật khẩu đã đặt, database host `localhost`, table prefix `wp_`.
3. Nếu WordPress yêu cầu tạo `wp-config.php` thủ công do quyền ghi hạn chế, sao chép nội dung mà trình cài đặt cung cấp vào `/var/www/cloud.test/wp-config.php` trên Ubuntu.

```bash
sudo vi /var/www/cloud.test/wp-config.php
sudo chown root:www-data /var/www/cloud.test/wp-config.php
sudo chmod 640 /var/www/cloud.test/wp-config.php
```

4. Tiếp tục trình cài đặt, nhập tên website, tên tài khoản quản trị, mật khẩu mạnh và email.
5. Đăng nhập quản trị tại `http://cloud.test/wp-admin/` và kiểm tra trang chủ tại `http://cloud.test/`.


