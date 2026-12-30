# 1. Phân tích đường đi gói tin với 3 chế độ card mạng

## 1.1. Mô hình LAB
- Sơ đồ kết nối
- Cấu hình thiết bị
- Bảng địa chỉ IP
- Các điểm bắt gói tin
- Công cụ kiểm chứng

## 1.2. NAT Network
### 1.2.1. Layout
### 1.2.2. Cấu hình
### 1.2.3. Cơ chế cấp phát DHCP
### 1.2.4. Vai trò của dnsmasq
### 1.2.5. Vai trò của virbr0
### 1.2.6. IP Forwarding
### 1.2.7. Cơ chế NAT và MASQUERADE
### 1.2.8. Đường đi gói tin giữa hai VM
### 1.2.9. Đường đi gói tin từ VM đến Host
### 1.2.10. Đường đi gói tin từ VM ra Internet
### 1.2.11. Đường đi gói tin phản hồi
### 1.2.12. VM có thể ra Internet khi không tự tạo Bridge không?
### 1.2.13. Kiểm chứng bằng tcpdump và Wireshark

## 1.3. Bridged Network
### 1.3.1. Layout
### 1.3.2. Cấu hình
### 1.3.3. Cơ chế cấp phát DHCP
### 1.3.4. Đường đi gói tin giữa hai VM
### 1.3.5. Đường đi gói tin từ VM đến Host
### 1.3.6. Đường đi gói tin từ VM ra Internet
### 1.3.7. Mối quan hệ giữa switch ảo và card mạng vật lý
### 1.3.8. Kiểm chứng bằng tcpdump và Wireshark

## 1.4. Isolated Network
### 1.4.1. Layout
### 1.4.2. Cấu hình
### 1.4.3. Cơ chế cấp phát DHCP
### 1.4.4. Đường đi gói tin giữa hai VM
### 1.4.5. Đường đi gói tin từ VM đến Host
### 1.4.6. Kiểm tra khả năng truy cập Internet
### 1.4.7. Kiểm chứng bằng tcpdump và Wireshark

## 1.5. Phân tích đường đi gói tin 