# ARP là gì
Giao thức phân giải địa chỉ (ARP) là một giao thức rất cơ bản trong mạng máy tính. Khi một máy tính muốn gửi một thông điệp qua mạng, nó phải đóng gói dữ liệu xuống các lớp của mô hình OSI. Ở mỗi lớp, nó phải điền đầy đủ thông tin tiêu đề như cổng TCP/UDP trong tiêu đề lớp 4, địa chỉ IP nguồn và đích trong tiêu đề lớp 3, và địa chỉ MAC nguồn và đích trong tiêu đề lớp 2. Tất cả thông tin này đều có sẵn cho máy khách cuối cùng ngoại trừ địa chỉ MAC đích.  Giao thức phân giải địa chỉ (ARP) được giới thiệu để phân giải địa chỉ MAC dựa trên một địa chỉ IP cho trước trong mạng cục bộ
# Cách ARP hoạt động
Giao thức ARP sử dụng giao tiếp quảng bá (một đến tất cả) để hỏi tất cả các máy khách cuối trong mạng LAN xem địa chỉ vật lý của một IP nhất định là gì
## Thông báo ARP
Trong hoạt động của giao thức ARP, có 2 loại gói tin chính:
- Yêu cầu ARP
- Phản hồi ARP
Có 4 trường trong tiêu đề ARP:
- Địa chỉ phần cứng nguồn (MAC)
- Địa chỉ giao thức nguồn (IP)
- Địa chỉ phần cứng mục tiêu (MAC)
- Địa chỉ giao thức đích (IP)

![Các thông điệp ARP](..\image\arp.png)
Trong thông điệp Yêu cầu ARP, địa chỉ MAC đích là địa chỉ broadcast FFFF-FFFF-FFFF . Điều này báo hiệu cho các thiết bị chuyển mạch trong mạng LAN rằng đây là giao tiếp broadcast và tất cả các thiết bị được kết nối trong mạng LAN phải nhận được một bản sao của khung dữ liệu. Giá trị quan trọng khác cần lưu ý là địa chỉ MAC đích là 0000-0000-0000 . Điều này báo hiệu cho chủ sở hữu của địa chỉ IP đích rằng người gửi đang cố gắng phân giải địa chỉ vật lý của địa chỉ IP này
Trong cách thông báo ARP reply, cả địa chỉ MAC nguồn và đích đều là địa chỉ unicast

![Các trường hợp điển hình khi sử dụng ARP](..\image\arp2.png)

Có 4 trường hợp điển hình:
1. Máy chủ muốn gửi dữ liệu đến một máy chủ khác trong cùng một mạng. Ví dụ, PC2 gửi tin nhắn đến PC3
- PC2 gửi yêu cầu ARP về địa chỉ IP của PC3 là 192.168.1.3
- Mọi người trên cùng mạng LAN đều nhận được một bản sao của khung ARP
- PC3 trả lời lại bằng địa chỉ vật lý của nó là BBBB-BBBB-BBBB. Tất cả các máy chủ khác đều từ chối yêu cầu ARP
2. Máy chủ muốn gửi dữ liệu đến một máy chủ khác trong một mạng khác. Ví dụ, PC2 gửi một tin nhắn đến google.com
- PC2 xem xét bảng định tuyến của nó
- Tìm địa chỉ IP của cổng mặc định 192.168.1.1
- Gửi yêu cầu ARP về địa chỉ IP cổng mặc định 192.168.1.1
- Mọi thiết bị trên mạng LAN đều nhận được một bản sao của khung ARP, bao gồm cả Router1
- Router1 trả lời lại bằng địa chỉ vật lý của nó là DDDD-DDDD-DDDD
3. Bộ định tuyến nhận dữ liệu dành cho máy chủ trong mạng được kết nối cục bộ. Bộ định tuyến 1 nhận dữ liệu dành cho PC2
- Bộ định tuyến 1 gửi yêu cầu ARP về địa chỉ IP đích 192.168.1.2
- Mọi người trên mạng LAN đều nhận được một bản sao của khung ARP
- PC2 trả lời bằng địa chỉ vật lý của nó. Tất cả các máy chủ khác đều từ chối yêu cầu ARP
4. 
