# 1. Thao tác với VM bằng CLI

## 1.1. Giới thiệu các công cụ CLI

| Công cụ | Chức năng |
|---|---|
| virsh | Quản lý máy ảo, mạng và lưu trữ qua libvirt |
| virt-install | Tạo VM và khởi chạy trình cài hệ điều hành |
| virt-clone | Sao chép VM và ổ đĩa |
| qemu-img | Tạo, kiểm tra và chuyển đổi ảnh đĩa |

## 1.2. Tìm hiểu virsh client

Virsh là công cụ dòng lệnh của libvirt. Virsh gửi yêu cầu qua libvirt API đến dịch vụ quản lý trên host. Dịch vụ này điều khiển QEMU để thực hiện thao tác trên VM

Cú pháp và ví dụ

~~~text
virsh [tùy chọn kết nối] lệnh [đối tượng] [tùy chọn của lệnh]
virsh -c qemu:///system list --all
~~~

| Tham số | Ý nghĩa |
|---|---|
| -c qemu:///system | Kết nối cấp hệ thống, dùng chung với Virt-manager trong LAB |
| -c qemu:///session | Kết nối riêng của người dùng, có danh sách VM riêng |
| -r | Chỉ cho phép truy vấn |
| help start | Xem hướng dẫn lệnh start |
| --all | Với list, hiển thị cả VM đang chạy và đã tắt |
| --live | Áp dụng cho phiên đang chạy nếu được hỗ trợ |
| --config | Lưu thay đổi cho lần bật tiếp theo |


## 1.3. Tạo máy ảo bằng virt-install

~~~bash
virt-install --connect qemu:///system \
  --name VM01 --virt-type kvm \
  --memory 4096 --vcpus 2,maxvcpus=4 \
  --disk path=/var/lib/libvirt/images/VM01.qcow2,size=40,format=qcow2,bus=virtio \
  --cdrom /var/lib/libvirt/iso/ubuntu24.iso \
  --network network=default,model=virtio \
  --osinfo detect=on,require=off
~~~

| Tham số | Ý nghĩa |
|---|---|
| --connect | Chọn kết nối libvirt |
| --name, --virt-type | Đặt tên VM01 và sử dụng KVM |
| --memory 4096 | Cấp 4096 MiB RAM |
| --vcpus 2,maxvcpus=4 | Khởi đầu với 2 vCPU, tối đa 4 vCPU |
| --disk path, size | Đường dẫn đĩa mới và dung lượng 40 GiB |
| format, bus | Định dạng QCOW2 và giao tiếp VirtIO |
| --cdrom | Đường dẫn ISO cài đặt |
| --network | Gắn NIC VirtIO vào mạng default |
| --osinfo | Tự nhận diện hệ điều hành, cho phép tiếp tục nếu không nhận diện được |

Ubuntu được cài trên đĩa ảo 40 GiB trong cửa sổ VM01
![](..\images\vmcli\vmcli1.png)

## 1.4 Kiểm tra thông tin máy ảo

| Lệnh | Thông tin |
|---|---|
| virsh list --all | Danh sách VM |
| virsh dominfo VM01 | UUID, trạng thái, CPU và RAM |
| virsh domblklist VM01 --details | Loại thiết bị, tên đích và nguồn đĩa |
| virsh domiflist VM01 | Mạng, loại NIC và địa chỉ MAC |
| virsh domifaddr VM01 | IP nếu libvirt có thông tin cấp phát |

![](..\images\vmcli\vmcli2.png)
![](..\images\vmcli\vmcli3.png)

## 1.5 Quản lý trạng thái máy ảo

| Lệnh | Chức năng |
|---|---|
| virsh start VM01 | Bật máy |
| virsh shutdown VM01 | Yêu cầu tắt mềm |
| virsh reboot VM01 | Khởi động lại |
| virsh suspend VM01 | Tạm dừng |
| virsh resume VM01 | Tiếp tục |
| virsh domstate VM01 | Kiểm tra trạng thái |

![](..\images\vmcli\vmcli4.png)

## 1.6 Chỉnh sửa CPU và RAM

Chỉnh trong lúc VM đang tắt

~~~bash
virsh setvcpus VM01 4 --config
virsh setmaxmem VM01 5120MiB --config
virsh setmem VM01 5120MiB --config
virsh dominfo VM01
~~~

| Lệnh | Ý nghĩa |
|---|---|
| setvcpus | Tăng từ 2 lên 4 vCPU trong giới hạn đã đặt |
| setmaxmem | Nâng giới hạn RAM lên 5 GiB |
| setmem | Đặt RAM cấp cho VM là 5 GiB |
![](..\images\vmcli\vmcli5.png)

## 1.7 Thêm, xóa và mở rộng Disk


~~~bash
virsh vol-create-as default data.qcow2 2G --format qcow2
virsh attach-disk VM01 /var/lib/libvirt/images/data.qcow2 vdb --targetbus virtio --subdriver qcow2 --config
virsh vol-resize data.qcow2 4G --pool default
virsh vol-info data.qcow2 --pool default
~~~

| Tham số | Ý nghĩa |
|---|---|
| 2G, --format qcow2 | Tạo đĩa QCOW2 dung lượng 2 GiB |
| vdb, --targetbus virtio | Tên đích và bus của ổ phụ |
| --subdriver qcow2 | Định dạng ảnh đĩa khi gắn vào VM |
| 4G, --pool default | Đặt dung lượng mới là 4 GiB trong pool default |

![](..\images\vmcli\vmcli6.png)

Tháo ổ phụ khỏi VM, giữ dữ liệu
~~~bash
virsh detach-disk VM01 vdb --config
~~~
![](..\images\vmcli\vmcli7.png)

Chỉ xóa volume khi đã xác nhận ổ phụ không còn được sử dụng và không cần giữ dữ liệu

~~~bash
virsh vol-delete data.qcow2 --pool default
~~~
![](..\images\vmcli\vmcli8.png)

## 1.8 Thêm, xóa và chỉnh sửa NIC

So sánh địa chỉ MAC trước và sau khi thêm NIC

~~~bash
virsh domiflist VM01
virsh attach-interface VM01 network default --model virtio --config
virsh domiflist VM01
~~~

network default chọn mạng nguồn, --model virtio chọn loại NIC. MAC_MOI trong các lệnh sau được thay bằng địa chỉ MAC của NIC vừa thêm

| Lệnh | Chức năng |
|---|---|
| virsh domif-setlink VM01 MAC_MOI down --config | Ngắt kết nối NIC |
| virsh domif-setlink VM01 MAC_MOI up --config | Bật lại kết nối |
| virsh detach-interface VM01 network --mac MAC_MOI --config | Tháo NIC theo địa chỉ MAC |

![](..\images\vmcli\vmcli9.png)
![](..\images\vmcli\vmcli10.png)

## 1.9 Cấu hình tự động khởi động VM

~~~bash
virsh autostart VM01
virsh list --all --autostart
~~~

Lệnh đầu bật tự khởi động. Tùy chọn --autostart lọc các VM đã bật tính năng này. Lệnh sau tắt tính năng

~~~bash
virsh autostart VM01 --disable
~~~
![](..\images\vmcli\vmcli11.png)

## 1.10 Snapshot và Revert trên QCOW2

| Bước | Thao tác |
|---|---|
| 1 | Trong VM01, tạo tệp chứa A rồi tắt máy |
| 2 | Tạo mốc bằng virsh snapshot-create-as VM01 S0 |
| 3 | Kiểm tra bằng virsh snapshot-list VM01 |
| 4 | Bật VM01, sửa A thành B rồi tắt máy |
| 5 | Khôi phục bằng virsh snapshot-revert VM01 S0 |
| 6 | Bật VM01 và đọc lại tệp |

![](..\images\vmcli\vmcli12.png)

## 1.11 Backup VM

Sao lưu lạnh khi VM01 đã tắt, dùng BIOS và một đĩa độc lập. Thư mục đích phải là thư mục mới

~~~bash
mkdir ~/backup-VM01
virsh dumpxml VM01 --inactive > ~/backup-VM01/VM01.xml
sudo qemu-img convert -O qcow2 /var/lib/libvirt/images/VM01.qcow2 ~/backup-VM01/disk.qcow2
~~~

| Tham số | Ý nghĩa |
|---|---|
| --inactive | Xuất cấu hình lâu dài của VM |
| > | Ghi XML vào tệp, ghi đè nếu tệp đã tồn tại |
| -O qcow2 | Đặt định dạng đầu ra. Hai đường dẫn lần lượt là đĩa nguồn và đĩa sao lưu |

## 1.12 Clone VM

Tạo VM02 từ VM01 đã tắt

~~~bash
virt-clone --connect qemu:///system \
  --original VM01 --name VM02 \
  --file /var/lib/libvirt/images/VM02.qcow2
~~~

| Tham số | Ý nghĩa |
|---|---|
| --original | Tên VM nguồn |
| --name | Tên bản sao |
| --file | Đường dẫn đĩa riêng của bản sao |

![](..\images\vmcli\vmcli13.png)


## 1.13 Xóa VM

~~~bash
virsh undefine VM02
virsh list --all
~~~

Với VM02 đã tắt, undefine xóa định nghĩa máy ảo và giữ lại ổ đĩa

![](..\images\vmcli\vmcli14.png)
