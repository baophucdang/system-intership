

## 1. Tìm hiểu Bash Shell

### 1.1. Bash Shell là gì?

Bash (Bourne Again Shell) là trình thông dịch dòng lệnh và ngôn ngữ kịch bản được sử dụng phổ biến trên Linux. Bash tiếp nhận lệnh từ người dùng, thực thi các lệnh hoặc chương trình tương ứng và trả về kết quả


Các chức năng chính của Bash:

- Thực thi các câu lệnh Linux
- Quản lý tập tin, thư mục, tiến trình và dịch vụ
- Tự động hóa các công việc quản trị hệ thống
- Hỗ trợ biến, hàm, vòng lặp và câu lệnh điều kiện
- Kết hợp với SSH, Cron, Curl và các API


### 1.2. Cách tạo một file Bash Shell

Sử dụng trình soạn thảo Nano:

```bash
nano hello.sh
```

### 1.3. Cách chạy một file Bash Shell

**Cách 1:** Sử dụng Bash trực tiếp.

```bash
bash hello.sh
```

**Cách 2:** Cấp quyền thực thi và chạy file.

```bash
chmod +x hello.sh
./hello.sh
```

**Cách 3:** Chạy với quyền root khi script cần thay đổi hệ thống.

```bash
sudo bash hello.sh
```

Kiểm tra cú pháp script:

```bash
bash -n hello.sh
```

Theo dõi quá trình thực thi ở chế độ debug:

```bash
bash -x hello.sh
```



### 1.4. Cú pháp Bash Shell cơ bản

| Cú pháp | Chức năng |
| --- | --- |
| `echo` | In nội dung ra màn hình |
| `read` | Nhập dữ liệu |
| `name="Phuc"` | Khai báo biến |
| `$name` | Truy xuất giá trị biến |
| `$(command)` | Lấy kết quả của câu lệnh |
| `if ... fi` | Câu lệnh điều kiện |
| `for ... done` | Vòng lặp for |
| `while ... done` | Vòng lặp while |
| `function` | Khai báo hàm |
| `$1`, `$2` | Tham số truyền vào script |
| `$?` | Mã thoát của lệnh trước đó |
| `exit 0` | Kết thúc thành công |
| `exit 1` | Kết thúc với lỗi |
| `>` | Ghi đè nội dung file |
| `>>` | Ghi thêm nội dung vào file |
| `\|` | Chuyển đầu ra của lệnh trước thành đầu vào của lệnh sau |

## 2. Viết script Hello World

Tạo file:

```bash
nano hello.sh
```

Nội dung file `hello.sh`:

```
echo "Hello World"
```

Chạy script:

```
bash hello.sh
```

Kết quả:

![](..\image\image1.png)

## 3. Tự động cài đặt HTTP
### 3.1. Viết script cài đặt Apache2

Tạo file:

```bash
nano install_http.sh
```

Nội dung file `install_http.sh`:

```bash
echo "Cap nhat apt va install Apache"
apt update
apt install -y apache2 curl

echo "Khoi dong Apache2..."
systemctl enable --now apache2

echo "Kiem tra Apache..."
systemctl is-active apache2

echo "Cai dat thanh cong!"
echo "Dia chi IP: $(hostname -I)"
```

### 3.2. Chạy script

```
sudo bash install_htpp.sh
```

Kết quả:
![](..\image\image2.png)

## 4. Tự động cài đặt WordPress
### 4.1. Viết script cài đặt WordPress

Tạo file:

```bash
nano install_wordpress.sh
```

Nội dung file `install_wordpress.sh`:

```bash
# Cap nhat va cai dat cac goi can thiet
apt update
apt install -y apache2 mariadb-server php php-mysql libapache2-mod-php wget

# Khoi dong dich vu
systemctl enable --now apache2 mariadb

# Tao database va user
mysql <<EOF
CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'WordPress@123';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EOF

# Tai va giai nen WordPress
cd /var/www/html
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
rm latest.tar.gz

# Phan quyen thu muc
chown -R www-data:www-data /var/www/html/wordpress

# Khoi dong lai Apache
systemctl restart apache2

echo "Cai dat WordPress thanh cong!"
echo "Dia chi IP: $(hostname -I)"
```

### 4.3. Chạy script

```bash
sudo bash install_wordpress.sh
```

Kết quả:
![](..\image\image3.png)

## 5. Khởi tạo và sử dụng Telegram Bot

### 5.1. Telegram Bot là gì?

Telegram Bot là tài khoản tự động được điều khiển thông qua Telegram Bot API. Có thể sử dụng Bash kết hợp với `curl` để gửi yêu cầu HTTPS đến Telegram API và gửi thông báo đến người dùng, Group hoặc Channel


### 5.2. Cách tạo Telegram Bot

1. Mở Telegram và tìm kiếm [@BotFather](https://t.me/BotFather)
2. Nhấn **Start**, nhập lệnh `/newbot`
3. Nhập tên Bot: `TELEBOT`
4. Nhập username chưa được sử dụng, kết thúc bằng `bot`
5. BotFather sẽ cung cấp Bot Token để xác thực với Telegram Bot API


### 5.3. Các phương thức Telegram Bot API

| Phương thức | Chức năng |
| --- | --- |
| `getMe` | Kiểm tra thông tin Bot |
| `getUpdates` | Lấy các sự kiện và tin nhắn mới |
| `sendMessage` | Gửi tin nhắn |
| `sendPhoto` | Gửi hình ảnh |
| `sendDocument` | Gửi tài liệu |
| `getChat` | Lấy thông tin cuộc trò chuyện |

Cấu trúc Telegram Bot API:

```text
https://api.telegram.org/bot<TOKEN>/<METHOD>
```

### 5.4. Lấy Chat ID cá nhân

Truy cập Bot vừa tạo, nhấn **Start** và gửi một tin nhắn bất kỳ

Cài đặt các công cụ cần thiết trên Ubuntu:

```bash
sudo apt update
sudo apt install -y curl jq
```

Nhập Bot Token mà không hiển thị trên màn hình:

```bash
read -rsp "Nhap Bot Token: " BOT_TOKEN
echo
```



Lấy Chat ID:

```bash
curl -fsS "https://api.telegram.org/bot${BOT_TOKEN}/getUpdates" | jq
```


### 5.5. Tạo file cấu hình Telegram Bot

Tạo thư mục và file cấu hình dùng chung cho các script:

```bash
sudo install -d -m 700 -o root -g root /opt/telegram-bot
sudo touch /opt/telegram-bot/telegram.conf
sudo chown root:root /opt/telegram-bot/telegram.conf
sudo chmod 600 /opt/telegram-bot/telegram.conf
sudo nano /opt/telegram-bot/telegram.conf
```

Nội dung file `telegram.conf`:

```bash
BOT_TOKEN="TOKEN"
CHAT_ID="CHAT_ID"
```
### 5.6. Viết script gửi tin nhắn dùng chung

Tạo file:

```bash
sudo nano /opt/telegram-bot/send_message.sh
```

Nội dung file `send_message.sh`:

```bash
#!/bin/bash

set -e

source /opt/telegram-bot/telegram.conf

MESSAGE="$1"
TARGET="${2:-$CHAT_ID}"

curl -s -f -X POST \
    "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
    --data-urlencode "chat_id=${TARGET}" \
    --data-urlencode "text=${MESSAGE}"
```

Cấp quyền thực thi:

```bash
sudo chmod 700 /opt/telegram-bot/send_message.sh
```

Trong đó:

- `$1`: Nội dung tin nhắn.
- `$2`: Chat ID hoặc Channel ID (tùy chọn).
- `${2:-$CHAT_ID}`: Sử dụng Chat ID cá nhân nếu không truyền tham số thứ hai.
- `--data-urlencode`: Mã hóa nội dung để gửi an toàn qua HTTP POST.

## 6. Gửi Hello world qua Telegram

Tạo file:

```bash
sudo nano /opt/telegram-bot/hello_telegram.sh
```

Nội dung file `hello_telegram.sh`:

```bash
#!/bin/bash

MESSAGE="Hello world"

/opt/telegram-bot/send_message.sh "$MESSAGE"
```

Cấp quyền và chạy script:

```bash
sudo chmod 700 /opt/telegram-bot/hello_telegram.sh
sudo /opt/telegram-bot/hello_telegram.sh
```

Kết quả:

![](..\image\image4.png)

## 7. Cảnh báo khi có user đăng nhập SSH

### 7.1. Mục đích

Khi user đăng nhập SSH thành công vào máy ảo, hệ thống gửi thông báo đến Telegram gồm:

- Tên máy chủ.
- Tên user đăng nhập.
- Địa chỉ IP truy cập.
- Thời gian đăng nhập.
- Trạng thái đăng nhập.

Sử dụng PAM (Pluggable Authentication Modules) để thực thi Bash Script khi SSH mở phiên đăng nhập. PAM cung cấp các biến `PAM_USER`, `PAM_RHOST` và `PAM_TYPE` để lấy thông tin phiên



### 7.2. Cài đặt SSH Server

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
systemctl status ssh
```

Thiết lập múi giờ Việt Nam:

```bash
sudo timedatectl set-timezone Asia/Ho_Chi_Minh
timedatectl
```

### 7.3. Viết script cảnh báo SSH

```bash
sudo nano /opt/telegram-bot/ssh_alert.sh
```

Nội dung file `ssh_alert.sh`:

```bash
#!/bin/bash

# Chi thong bao khi mo phien SSH
if [ "${PAM_TYPE:-}" != "open_session" ]; then
    exit 0
fi

USERNAME="${PAM_USER:-unknown}"
IP_ADDRESS="${PAM_RHOST:-unknown}"
HOST_NAME=$(hostname)
TIME=$(date '+%d/%m/%Y %H:%M:%S %Z')

MESSAGE="🚨 CẢNH BÁO ĐĂNG NHẬP SSH

🖥 Máy chủ: $HOST_NAME
👤 User: $USERNAME
🌐 IP truy cập: $IP_ADDRESS
🕒 Thời gian: $TIME
✅ Trạng thái: Đăng nhập thành công"

if ! /opt/telegram-bot/send_message.sh "$MESSAGE"; then
    logger -t ssh-telegram "Khong gui duoc canh bao SSH"
fi

exit 0
```

Cấp quyền thực thi:

```bash
sudo chmod 700 /opt/telegram-bot/ssh_alert.sh
```

Kiểm tra script bằng dữ liệu giả lập:

```bash
sudo env PAM_TYPE=open_session \
    PAM_USER=testuser \
    PAM_RHOST=192.168.1.100 \
    /opt/telegram-bot/ssh_alert.sh
```

### 7.4. Cấu hình PAM cho SSH

Sao lưu cấu hình PAM trước khi thay đổi:

```bash
sudo cp -n /etc/pam.d/sshd /etc/pam.d/sshd.bak
```

Mở file cấu hình:

```bash
sudo nano /etc/pam.d/sshd
```

Thêm dòng:

```text
session optional pam_exec.so quiet seteuid type=open_session /opt/telegram-bot/ssh_alert.sh
```

| Tham số | Chức năng |
| --- | --- |
| `session` | Xử lý phiên đăng nhập |
| `optional` | Lỗi của module này không bắt buộc làm phiên đăng nhập thất bại |
| `pam_exec.so` | Thực thi chương trình bên ngoài |
| `quiet` | Hạn chế thông báo lỗi đến user |
| `seteuid` | Thực thi với Effective User ID |
| `type=open_session` | Chỉ thực thi khi mở phiên |

Kiểm tra SSH đang sử dụng PAM:

```bash
sudo sshd -T | grep usepam
```

Kết quả:

```text
usepam yes
```

Thay đổi PAM thường được áp dụng cho phiên SSH mới mà không cần khởi động lại dịch vụ SSH. Giữ cửa sổ SSH hiện tại hoặc VMware Console để có thể khôi phục cấu hình khi gặp lỗi

### 7.5. Kiểm tra cảnh báo SSH

Trên Windows PowerShell, kết nối SSH đến máy ảo:

```powershell
ssh ubuntu@192.168.221.128
```

Kết quả:

![](..\image\image5.png)



## 8. Tìm hiểu Crontab

### 8.1. Crontab là gì?

Cron là dịch vụ lập lịch thực thi tự động các câu lệnh hoặc script trên Linux. Crontab (Cron Table) là bảng cấu hình xác định thời điểm thực thi các công việc đó

Ứng dụng của Crontab:

- Tự động sao lưu dữ liệu
- Kiểm tra trạng thái dịch vụ
- Gửi báo cáo định kỳ
- Dọn dẹp file log
- Gửi thông báo sinh nhật

### 8.2. Cấu trúc Crontab

```text
* * * * * command
│ │ │ │ │
│ │ │ │ Thứ trong tuần (0 - 7, 0 và 7 là Chủ nhật)
│ │ │ Tháng (1 - 12)
│ │ Ngày trong tháng (1 - 31)
│ Giờ (0 - 23)
Phút (0 - 59)
```

| Ký tự | Ý nghĩa |
| --- | --- |
| `*` | Tất cả giá trị |
| `,` | Liệt kê nhiều giá trị |
| `-` | Khoảng giá trị |
| `/` | Bước nhảy thời gian |

### 8.3. Các ví dụ Crontab

| Cấu hình | Thời điểm thực thi |
| --- | --- |
| `* * * * *` | Mỗi phút |
| `*/5 * * * *` | Mỗi 5 phút |
| `0 * * * *` | Mỗi giờ |
| `0 8 * * *` | 8 giờ sáng mỗi ngày |
| `30 7 * * *` | 7 giờ 30 mỗi ngày |
| `0 8 * * 1` | 8 giờ sáng thứ Hai |
| `0 0 1 * *` | 0 giờ ngày đầu tiên mỗi tháng |
| `0 8 24 12 *` | 8 giờ sáng ngày 24/12 hằng năm |
| `@reboot` | Khi Cron khởi động |

Nếu chỉ định đồng thời ngày trong tháng và thứ trong tuần, Cron có thể thực thi khi một trong hai điều kiện khớp

### 8.4. Cài đặt và sử dụng Crontab

```bash
sudo apt install -y cron
sudo systemctl enable --now cron
systemctl status cron
```

| Lệnh | Chức năng |
| --- | --- |
| `crontab -e` | Chỉnh sửa lịch của user hiện tại |
| `crontab -l` | Xem lịch của user hiện tại |
| `crontab -r` | Xóa toàn bộ lịch của user hiện tại |
| `sudo crontab -e` | Chỉnh sửa lịch của root |
| `sudo crontab -l` | Xem lịch của root |

## 9. Thông báo sinh nhật qua Telegram Channel

### 9.1. Yêu cầu bài toán

Thông tin sinh nhật của các thành viên thực tập được lưu tại một file riêng theo định dạng:

```text
<tên> <ngày sinh>
```

Hệ thống sử dụng Crontab để tự động kiểm tra danh sách vào 8 giờ sáng mỗi ngày. Nếu ngày và tháng hiện tại trùng với ngày và tháng sinh của thành viên, Telegram Bot sẽ gửi lời chúc sinh nhật đến Channel


### 9.2. Tạo Telegram Channel

1. Mở Telegram và chọn **New Channel**
2. Đặt tên Channel
3. Chọn Private Channel nếu chứa thông tin cá nhân của thành viên
4. Truy cập Channel, chọn **Administrators → Add Administrator**
5. Tìm Bot đã tạo và cấp quyền **Post Messages**

Lấy id channel:

```bash
read -rsp "Nhap Bot Token: " BOT_TOKEN
echo

curl -fsS "https://api.telegram.org/bot${BOT_TOKEN}/getUpdates" \
    | jq '.result[].channel_post.chat // empty'

unset BOT_TOKEN
```

Kết quả:

![](..\image\image6.png)

Cập nhật cấu hình Telegram Bot:

```bash
sudo nano /opt/telegram-bot/telegram.conf
```

```bash
BOT_TOKEN="TOKEN"
CHAT_ID="CHAT"
CHANNEL_ID="-1005876149875"
```


### 9.3. Tạo file lưu thông tin sinh nhật

```bash
sudo nano /opt/telegram-bot/birthdays.txt
```


### 9.4. Viết script thông báo sinh nhật

```bash
sudo nano /opt/telegram-bot/birthday_alert.sh
```

Nội dung file `birthday_alert.sh`:

```bash
#!/bin/bash

set -u
umask 077

source /opt/telegram-bot/telegram.conf

BIRTHDAY_FILE="/opt/telegram-bot/birthdays.txt"
SENT_FILE="/opt/telegram-bot/birthday-sent-$(TZ=Asia/Ho_Chi_Minh date +%F).txt"

export TZ=Asia/Ho_Chi_Minh

TODAY=$(date '+%d/%m')
CURRENT_YEAR=$(date '+%Y')
STATUS=0

if [ ! -f "$BIRTHDAY_FILE" ]; then
    echo "Khong tim thay file danh sach!" >&2
    exit 1
fi

if [ -z "${CHANNEL_ID:-}" ]; then
    echo "Chua cau hinh CHANNEL_ID!" >&2
    exit 1
fi

# Ngan hai tien trinh kiem tra cung luc
exec 9>/opt/telegram-bot/birthday.lock
flock -n 9 || exit 0

touch "$SENT_FILE" || exit 1

echo "Kiem tra sinh nhat ngay $(date '+%d/%m/%Y')"

while IFS= read -r LINE || [ -n "$LINE" ]
do
    # Ho tro file CRLF duoc tao tren Windows
    LINE=${LINE%$'\r'}

    # Bo qua dong trong va dong chu thich
    [[ -z "$LINE" || "$LINE" == \#* ]] && continue

    # Tach ho ten va ngay sinh
    if [[ "$LINE" =~ ^(.+)[[:space:]]([0-9]{2}/[0-9]{2}/[0-9]{4})$ ]]; then
        NAME="${BASH_REMATCH[1]}"
        BIRTHDAY="${BASH_REMATCH[2]}"

        BIRTH_DAY_MONTH="${BIRTHDAY:0:5}"
        BIRTH_YEAR="${BIRTHDAY:6:4}"
        ISO_DATE="$BIRTH_YEAR-${BIRTHDAY:3:2}-${BIRTHDAY:0:2}"

        # Kiem tra ngay sinh hop le
        if ! date -d "$ISO_DATE" '+%F' >/dev/null 2>&1 ||
           [[ "$ISO_DATE" > "$(date '+%F')" ]]; then
            echo "Ngay sinh khong hop le: $BIRTHDAY" >&2
            STATUS=1
            continue
        fi

        # So sanh ngay va thang
        if [ "$TODAY" = "$BIRTH_DAY_MONTH" ]; then

            # Bo qua neu da gui thong bao trong ngay
            if grep -Fxq -- "$LINE" "$SENT_FILE"; then
                continue
            fi

            AGE=$((CURRENT_YEAR - 10#$BIRTH_YEAR))

            MESSAGE="🎂 CHÚC MỪNG SINH NHẬT 🎂

🎉 Thành viên: $NAME
📅 Ngày sinh nhật: $TODAY
🎈 Tuổi mới: $AGE

Chúc bạn sinh nhật vui vẻ,
nhiều sức khỏe và thành công!


            if /opt/telegram-bot/send_message.sh "$MESSAGE" "$CHANNEL_ID"; then
                printf '%s\n' "$LINE" >> "$SENT_FILE" || exit 1
                echo "Da gui loi chuc den $NAME"
            else
                echo "Loi gui thong bao cho $NAME" >&2
                STATUS=1
            fi
        fi
    else
        echo "Dong sai dinh dang: $LINE" >&2
        STATUS=1
    fi

done < "$BIRTHDAY_FILE"

echo "Hoan tat kiem tra sinh nhat"
exit "$STATUS"
```


### 9.6. Chạy script

Cấp quyền và kiểm tra cú pháp:

```bash
sudo chmod 700 /opt/telegram-bot/birthday_alert.sh
sudo bash -n /opt/telegram-bot/birthday_alert.sh
```
Chạy script:

```bash
sudo /opt/telegram-bot/birthday_alert.sh
```

Kết quả:
![](..\image\image7.png)





