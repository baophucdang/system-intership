
# 1. Linux là gì ?
Linux là một hệ điều hành mã nguồn mở dựa trên UNIX. Hệ điều hành là một phần mềm hệ thống dùng để quản lý phần cứng và phần mềm
Ví dụ: muốn thức hiện phép tính 1 + 1, hệ điều hành sẽ tạo điều kiện để input được thực hiện bằng các bộ vi xử lý máy tính (phần cứng) và hiển thị ra màn hình (phần mềm). Mã nguồn mở, có nghĩa là những phần mềm được phát triển và chia sẻ mã nguồn một cách miễn phí, những người khác có thể thêm vào đó các tính năng của riêng họ cũng như debug mã nguồn
# 2. Cấu trúc thư mục trong Linux
## 2.1 Cấu trúc cây thư mục 
Khác với Windows tổ chức ổ đĩa theo C:\, D:\, Linux tổ chức các thư mục theo cấu trúc cây thống nhất, bắt đầu từ thư mục gốc / (Root Directory)
![Cấu trúc thư mục](..\image\file.png)
## 2.2 Chức năng các thư mục
### /
Thư mục gốc, thư mục tên cùng trong hệ thống phân cấp. Mọi thư mục trong linux đều nằm trong thư mục này
### /bin: 
Là thư mục chứa các tệp nhị phân của ứng dụng, chương trình trên hệ thống. Thư mục này còn nằm trong nhiều thư mục khác nhau
### /boot: 
Chứa các tệp khởi động hệ điều hành
### /dev: 
Là thư mục chứa các tệp tin chứa các thông tin về thiết bị được kết nối với hệ thống
### /etc
Là thư mục lưu các tập tin cấu hình của hệ thống, ứng dụng
### /home
Là thư mục lưu những tập tin của người dùng. Mỗi người dùng sẽ quản lý một thư mục có tên là người dùng này. VD `/home/user1`
### /lib 
Là thư mục lưu các thư viện để khởi động hệ điều hành và chạy các tệp nhị phân
### /media
Là thư mục lưu thông tin media mà người dùng gắn vào hệ thống như: flash, CD DVD-ROM, đĩa mềm,...
### /mnt
Là một điểm gắn tạm thời cho các hệ thống tệp thông thường có thể được sử dụng trong khi quản trị viên đang sửa chữa hoặc làm việc trên hệ thống tệp
### /opt
Là nơi lưu các gói phần mềm ứng dụng
### /root 
Là thư mục cho superuser (root)
### /sbin: 
Tương tự /bin, /sbin chứa các file nhị phân dành cho superuser
### /srv 
Là thư mục chứa dữ liệu cho máy chủ
VD: máy chủ web (/srv/www, /srv/http), máy chủ FTP (/srv/ftp)
### /tmp 
Là thư mục chứa các tệp tin tạm thời
### /urs 
Là thư mục chưa dữ liệu người dùng chỉ đọc bao gồm dữ liệu cần thiết cho một số tiện ích và ứng dụng phụ
### /var 
Là thư mục lưu các dữ liệu biến đổi khi chạy hệ điều hành như log, file tạm thời hay cache trình duyệt
## 2.3 Các loại file trong linux
| Ký hiệu | Loại file        | Ý nghĩa                           |
| ------- | ---------------- | --------------------------------- |
| `-`     | Regular file     | File thông thường                 |
| `d`     | Directory        | Thư mục                           |
| `l`     | Symbolic link    | Liên kết tượng trưng              |
| `b`     | Block device     | Thiết bị khối, ví dụ ổ cứng       |
| `c`     | Character device | Thiết bị ký tự                    |
| `p`     | Named pipe       | Kênh giao tiếp giữa các tiến trình |
| `s`     | Socket           | Giao tiếp giữa các tiến trình      |
|


# 3. Ưu điểm, hạn chế của Linux
## 3.1 Ưu điểm
- Mã nguồn mở: Có thể nghiên cứu, chỉnh sửa và phân phối mã nguồn theo điều kiện giấy phép.
- Chi phí thấp: Nhiều bản phân phối được cung cấp miễn phí.
- Tính ổn định cao: Phù hợp với các hệ thống máy chủ hoạt động liên tục.
- Bảo mật tốt: Có cơ chế phân quyền người dùng, file, firewall, SELinux và AppArmor.
- Hiệu quả tài nguyên: Có thể hoạt động mà không cần giao diện đồ họa.
- Khả năng tùy biến cao: Có thể thay đổi Kernel, giao diện và các thành phần hệ thống.
- Khả năng tự động hóa: Hỗ trợ Shell Script, Ansible, Cron và nhiều công cụ quản trị.
- Cộng đồng lớn: Có nhiều tài liệu và dự án mã nguồn mở hỗ trợ.
## 3.2 Hạn chế
- Người mới cần thời gian làm quen với dòng lệnh.
- Một số phần mềm thương mại không hỗ trợ Linux trực tiếp.
- Một số thiết bị phần cứng có thể gặp vấn đề về driver.
- Các bản phân phối có công cụ quản trị và quản lý phần mềm khác nhau.
- Quản trị hệ thống chuyên sâu đòi hỏi kiến thức về mạng, bảo mật và hệ điều hành.
- Linux không mặc nhiên an toàn; cấu hình sai hoặc không cập nhật vẫn có thể gây ra lỗ hổng bảo mật.
# 4. Linux command là gì ?
Linux Command là các câu lệnh được sử dụng để tương tác với hệ thống Linux thông qua giao diện dòng lệnh (CLI – Command Line Interface)
## Cấu trúc câu lệnh 
`command [options] [arguments]`
Trong đó:
- command: tên câu lệnh
- options: các tùy chọn thay đổi cách hoạt động
- arguments: đối tượng mà câu lệnh tác động đến
VD: `ls -la /home`
- ls: liệt kê nội dung thư mục
- -l: hiển thị thông tin chi tiết
- -a: hiển thị cả file ẩn
- /home: thư mục cần liệt kê

# 5. Các loại user trong Linux
Linux là hệ điều hành đa người dùng, cho phép nhiều người dùng cùng sử dụng tài nguyên hệ thống với các quyền hạn khác nhau
Có 3 nhóm tài khoản chính:

| Loại user    | UID thường gặp | Chức năng                         |
| ------------ | -------------- | --------------------------------- |
| Root User    | `0`            | Tài khoản quản trị cao nhất       |
| System User  | `1–999`        | Tài khoản chạy dịch vụ hệ thống   |
| Regular User | Từ `1000`      | Tài khoản người dùng thông thường |
Dải UID của system user và regular user có thể thay đổi tùy bản phân phối và cấu hình
## 5.1 Root User
Root là tài khoản siêu người dùng (superuser), có quyền quản trị rất cao trên hệ thống
Root có thể cài đặt phần mềm, quản lý tài khoản, cấu hình mạng, quản lý dịch vụ và thay đổi các file hệ thống
Chuyển sang môi trường root: `sudo -i` hoặc `su -`
## 5.2 System User
Là các tài khoản được tạo để chạy ứng dụng và dịch vụ hệ thống, thường không được sử dụng để đăng nhập tương tác
VD:
| User    | Dịch vụ |
| ------------ | -------------- |
| www-data    | Web Server            |
| mysql  | MySQL        |
| postgres | 	PostgreSQL      |
| sshd | SSH |
| nobody | Tài khoản có quyền hạn chế |
## 5.3 Regular User
Là tài khoản dành cho người dùng thông thường, có quyền hạn chế để bảo vệ hệ thống

# 6. Distro linux 
## 6.1 Khái niệm
Linux Distribution (Linux Distro) là bản phân phối hệ điều hành được xây dựng dựa trên Linux Kernel, kết hợp với các thành phần:
- Công cụ và thư viện hệ thống.
- Trình quản lý gói phần mềm.
- Trình quản lý dịch vụ.
- Giao diện dòng lệnh hoặc giao diện đồ họa.
- Các phần mềm ứng dụng.
Mỗi Distro được phát triển để phục vụ những đối tượng và mục đích sử dụng khác nhau
## 6.2 Phân loại theo họ Linux
![Các nhóm họ linux phổ biến](..\image\linux.png)

| Họ Linux | Các Distro tiêu biểu | Trình quản lý gói | Định dạng gói |
| -------- | -------------------- | ----------------- | ------------- |
| Debian | Debian, Ubuntu, Kali, Linux Mint | APT | `.deb` |
| Red Hat | RHEL, Fedora, CentOS Stream, Rocky Linux, AlmaLinux | DNF, YUM | `.rpm` |
| Arch | Arch Linux, Manjaro | Pacman | `.pkg.tar.zst` |
| SUSE | openSUSE, SLES | Zypper | `.rpm` |
| Alpine | Alpine Linux | APK | `.apk` |
| Gentoo | Gentoo Linux | Portage | Ebuild |

### 6.3. Phân loại theo mục đích sử dụng

| Distro | Mục đích sử dụng |
| ------ | ---------------- |
| Ubuntu Desktop | Máy tính cá nhân, học tập |
| Ubuntu Server | Server, Cloud, DevOps |
| Debian | Máy chủ yêu cầu tính ổn định |
| RHEL | Hệ thống doanh nghiệp |
| CentOS Stream | Máy chủ, phát triển trong hệ sinh thái RHEL |
| Rocky Linux | Máy chủ tương thích RHEL |
| AlmaLinux | Máy chủ doanh nghiệp |
| Kali Linux | Kiểm thử bảo mật |
| Arch Linux | Hệ thống có khả năng tùy biến cao |
| Alpine Linux | Container, hệ thống nhỏ gọn |
| Fedora | Phát triển phần mềm, tiếp cận công nghệ mới |

# 7. Tìm hiểu về user, group trong Linux
## 7.1 User
User là tài khoản đại diện cho người dùng hoặc dịch vụ trên hệ thống Linux.
Mỗi User có các thông tin cơ bản:
| Thành phần     | Ý nghĩa                         |
| -------------- | ------------------------------- |
| Username       | Tên người dùng                  |
| UID            | Mã định danh người dùng         |
| GID            | Mã định danh nhóm chính         |
| Password       | Mật khẩu xác thực               |
| Home Directory | Thư mục cá nhân                 |
| Shell          | Chương trình dòng lệnh mặc định |
## 7.2 Group
Group là nhóm tập hợp các tài khoản người dùng nhằm quản lý và phân quyền truy cập tài nguyên dễ dàng hơn.

Một User thông thường có một nhóm chính (Primary Group) và có thể thuộc nhiều nhóm bổ sung (Supplementary Groups).

# 8. Cách đặt IP tĩnh trên Linux:
## 8.1 CentOS
### 1 card mạng
Bước 1: Kiểm tra card mạng và connection profile
```
nmcli device status
nmcli connection show
```
Bước 2: Cấu hình IP tĩnh
```
sudo nmcli connection modify ens33 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "8.8.8.8 1.1.1.1" \
  ipv4.never-default no \
  connection.autoconnect yes
```
Bước 3: Áp dụng cấu hình
`sudo nmcli connection up ens33`

### 2 card mạng
Cấu hình card mạng thứ nhất
```
sudo nmcli connection modify ens33 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.100/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns "8.8.8.8 1.1.1.1" \
  ipv4.never-default no \
  connection.autoconnect yes
```
Cấu hình card mạng thứ hai
```
sudo nmcli connection modify ens34 \
  ipv4.method manual \
  ipv4.addresses 10.0.0.10/24 \
  ipv4.gateway "" \
  ipv4.dns "" \
  ipv4.never-default yes \
  connection.autoconnect yes
```
Áp dụng cấu hình:
`sudo nmcli connection up ens33`
`sudo nmcli connection up ens34`
## 8.2 Ubuntu
### 1 card mạng
Bước 1: Kiểm tra card mạng và file cấu hình
```
ip -br addr
ls /etc/netplan/
```
Bước 2: Chỉnh sửa file cấu hình

`sudo nano /etc/netplan/00-installer-config.yaml`

Nội dung:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```
Bước 3: Kiểm tra và áp dụng cấu hình
```
sudo netplan generate
sudo netplan try
```
Xác nhận nếu cấu hình hoạt động đúng. Hoặc áp dụng trực tiếp:

`sudo netplan apply`


### 2 card mạng
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1

    ens34:
      dhcp4: false
      addresses:
        - 10.0.0.10/24
```



# 9. Một số thao tác lệnh cơ bản
## mkdir
mkdir là lệnh thao tác với thư mục cơ bản
`mkdir folder` với folder là tên thư mục muốn tạo
`mkdir /home/user1/linux`, tạo một file tên linux ở địa chỉ /home/user1/
## pwd
`pwd` xuất thư mục làm việc hiện tại trong terminal
## nano, vi, ex 
Chỉnh sửa file
## cat
Hiển thị toàn bộ nội dung của file văn bản
## cp
`cp file1 file2` tạo ra file2 có nội dung giống file1
## mv 
`mv file1 file2` đổi tên file1 thành file2
## rm 
`rm /home/user/text.txt` xóa text.txt
# 10. Tìm hiểu về giấy phép nguồn mở
Giấy phép nguồn mở (Open Source License) là giấy phép quy định quyền và nghĩa vụ của người sử dụng, chỉnh sửa và phân phối phần mềm mã nguồn mở
Giấy phép nguồn mở cho phép người dùng sử dụng, nghiên cứu, sửa đổi và chia sẻ phần mềm theo các điều kiện được quy định trong giấy phép
Mã nguồn mở không đồng nghĩa với việc phần mềm không có bản quyền hoặc không được kinh doanh.
## 10.1 Phân loại giấy phép mã nguồn mở
### Giấy phép Permissive (non-Copyleft)
Giấy phép Permissive (non-Copyleft) là nhóm giấy phép mã nguồn mở có ít ràng buộc, cho phép người dùng sử dụng, chỉnh sửa và phân phối lại phần mềm. Bạn có thể tích hợp mã nguồn vào các dự án thương mại hoặc phần mềm mã nguồn đóng mà không bắt buộc phải công khai toàn bộ mã nguồn của sản phẩm phái sinh
Đặc điểm nổi bật của nhóm giấy phép này là tính linh hoạt cao, tạo điều kiện thuận lợi cho việc tái sử dụng mã nguồn trong nhiều dự án khác nhau. Tuy nhiên, người dùng vẫn cần tuân thủ các điều kiện cụ thể của từng giấy phép, chẳng hạn như giữ thông báo bản quyền hoặc đính kèm nội dung giấy phép. Một số giấy phép Permissive phổ biến gồm MIT License, Apache License 2.0, BSD 2-Clause và BSD 3-Clause
### Giấy phép Copyleft
Giấy phép Copyleft cho phép người dùng sử dụng, chỉnh sửa và phân phối phần mềm. Đồng thời loại giấy phép này cũng yêu cầu duy trì các quyền tự do tương ứng khi phân phối lại mã nguồn hoặc tác phẩm phái sinh theo điều kiện của giấy phép
Đặc điểm nổi bật của nhóm này là giúp duy trì tính mở của mã nguồn qua các phiên bản chỉnh sửa và phân phối tiếp theo. Tùy từng giấy phép, nghĩa vụ cung cấp mã nguồn có thể áp dụng ở phạm vi toàn bộ tác phẩm phái sinh hoặc chỉ một phần mã nguồn nhất định. Một số giấy phép Copyleft phổ biến gồm GNU GPL, GNU LGPL, GNU AGPL, Mozilla Public License (MPL) và Eclipse Public License (EPL)
### Giấy phép Public Domain License
Public Domain Licenses là nhóm công cụ pháp lý cho phép tác giả đưa phần mềm vào phạm vi công cộng hoặc từ bỏ quyền tác giả trong phạm vi pháp luật cho phép. Người dùng có thể sử dụng, chỉnh sửa, sao chép và phân phối lại phần mềm với rất ít hoặc không có ràng buộc về bản quyền
Đặc điểm nổi bật của nhóm này là mức độ tự do cao, không yêu cầu các phiên bản phái sinh phải tiếp tục sử dụng cùng giấy phép như Copyleft. Tuy nhiên, hiệu lực của việc từ bỏ quyền tác giả có thể khác nhau tùy theo pháp luật từng quốc gia. Một số giấy phép hoặc công cụ pháp lý phổ biến gồm The Unlicense, Creative Commons Zero (CC0) và WTFPL