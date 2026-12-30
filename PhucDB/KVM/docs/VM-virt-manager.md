# 1. Thao tác với VM bằng Virt-manager

## 1.1. Giới thiệu Virt-manager

Virt-manager là công cụ đồ họa quản lý máy ảo thông qua libvirt. VM đã tạo bằng CLI có thể được quản lý trực tiếp trên giao diện này

~~~bash
virt-manager
~~~
![](../images/vmvirtmanager/image0.png)

## 1.3. Tạo máy ảo

| Bước | Thao tác |
|---|---|
| 1 | File → New Virtual Machine → Local install media |
| 2 | Browse -> chọn ISO|
| 3 | Memory: 4096 MiB, CPUs: 2 |
| 4 | Enable storage → Tạo đĩa mới 40 GiB |
| 5 | Name: VM-GUI, Network: default NAT |
| 6 | Customize configuration before install → Finish |
| 7 | Kiểm tra đĩa QCOW2, bus VirtIO → Begin Installation |


### Bước 1
![](../images/vmvirtmanager/image1.png)
![](../images/vmvirtmanager/image2.png)

### Bước 2
![](../images/vmvirtmanager/image3.png)

### Bước 3
![](../images/vmvirtmanager/image4.png)

### Bước 4
![](../images/vmvirtmanager/image5.png)

### Bước 5
![](../images/vmvirtmanager/image6.png)

### Bước 6
![](../images/vmvirtmanager/image7.png)

### Bước 7
![](../images/vmvirtmanager/image8.png)



## 1.4. Quản lý trạng thái máy ảo

| Thao tác | Chức năng |
|---|---|
| Run | Bật máy |
| Shut Down | Tắt máy an toàn |
| Reboot | Khởi động lại |
| Pause / Resume | Tạm dừng / Tiếp tục |
| Force Off | Cắt nguồn khi máy treo, có thể mất dữ liệu chưa lưu |

![](../images/vmvirtmanager/image9.png)


## 1.5. Chỉnh sửa CPU và RAM

Khi VM01 đã tắt, các thông số được chỉnh trong cửa sổ Details

| Mục | Thao tác | Ý nghĩa |
|---|---|---|
| CPUs | Current allocation → 4 → Apply | Cấp 4 vCPU nếu giới hạn tối đa cho phép |
| Memory | Maximum allocation → 5120 MiB | Đặt giới hạn RAM là 5 GiB |
| Memory | Current allocation → 5120 MiB → Apply | Cấp 5 GiB RAM cho VM |

![](../images/vmvirtmanager/image10.png)

![](../images/vmvirtmanager/image11.png)


## 1.6. Quản lý Disk

| Thao tác | Cách thực hiện khi VM01 đã tắt |
|---|---|
| Thêm ổ phụ | Add Hardware → Storage → Tạo ổ mới 2 GiB |
| Chọn giao tiếp | Disk bus → VirtIO → Finish |
| Tháo ổ phụ | Chọn đúng ổ 2 GiB → Remove, giữ lại volume |

![](../images/vmvirtmanager/image12.png)

![Tạo](../images/vmvirtmanager/image13.png)

![Xóa](../images/vmvirtmanager/image14.png)


## 1.7. Quản lý NIC

| Thao tác | Cách thực hiện khi VM đã tắt |
|---|---|
| Thêm NIC | Add Hardware → Network → Network source: default → Device model: virtio → Finish |
| Đổi mạng | Chọn NIC phụ → Network source → Chọn mạng đã tạo → Apply |
| Tháo NIC | Xác định NIC phụ theo MAC → Remove |

Network source xác định mạng kết nối. Device model xác định loại card mà guest nhận diện. Địa chỉ MAC giúp phân biệt NIC phụ với NIC gốc

![](../images/vmvirtmanager/image15.png)

![Tạo Bridge](../images/vmvirtmanager/image16.png)

![Tạo xóa NIC](../images/vmvirtmanager/image17.png)



## 1.8. Quản lý Virtual Network

Tại cửa sổ chính, chọn kết nối QEMU/KVM → Edit → Connection Details → Virtual Networks → Dấu cộng

![](../images/vmvirtmanager/image18.png)

![](../images/vmvirtmanager/image19.png)

![](../images/vmvirtmanager/image20.png)

## 1.9. Quản lý Storage Pool

Tại Edit → Connection Details → Storage, pool default hiển thị các volume do libvirt quản lý

![](../images/vmvirtmanager/image18.png)

![](../images/vmvirtmanager/image21.png)



| Thao tác | Chức năng |
|---|---|
| Refresh | Cập nhật danh sách volume |
| Dấu cộng tại danh sách Volumes | Tạo volume mới với tên, định dạng và dung lượng xác định |
| Delete Volume | Xóa dữ liệu của volume, chỉ áp dụng khi không còn thiết bị phụ thuộc |

![](../images/vmvirtmanager/image22.png)

Remove trong phần cứng VM có thể chỉ tháo ổ đĩa. Delete Volume xóa dữ liệu lưu trữ


## 1.10. Clone VM

VM01 ở trạng thái Shutoff → Nhấp chuột phải → Clone


![](../images/vmvirtmanager/image23.png)

![](../images/vmvirtmanager/image24.png)


## 1.11. Xóa VM

Phép thử chỉ áp dụng cho bản sao VM03 đã tắt

1. Nhấp chuột phải vào VM02-clone → Delete
![](../images/vmvirtmanager/image25.png)

2. Bỏ chọn xóa ổ đĩa nếu cần giữ dữ liệu
![](../images/vmvirtmanager/image26.png)

3. Xác nhận thao tác và kiểm tra lại danh sách VM
![](../images/vmvirtmanager/image27.png)


