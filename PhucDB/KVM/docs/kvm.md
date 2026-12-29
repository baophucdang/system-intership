# 1. Ảo hóa là gì?
Ảo hóa là quá trình tạo ra phiên bản ảo của một tài nguyên nào đó, chẳng hạn như máy chủ, thiết bị lưu trữ, tài nguyên, hoặc thậm chí cả hệ điều hành. Công nghệ này sử dụng phần mềm mô phỏng chức năng phần cứng để tạo ra hệ thống ảo. Việc này cho phép doanh nghiệp vận hành cùng lúc nhiều hệ điều hành, ứng dụng và hệ thống ảo trên một máy chủ duy nhất
Công nghệ ảo hóa giúp chạy được nhiều khối lượng công việc cùng lúc như các máy ảo chỉ trên một máy tính duy nhất. Mỗi máy ảo được tạo ra bằng phần mềm, giống như một máy tính vật lý, chạy hệ điều hành và chứa các ứng dụng. Mỗi máy ảo đều có phần cứng riêng, gốm có CPU, bộ nhớ, đĩa cứng, card mạng ảo giống như một phần cứng cho hệ điều hành và ứng dụng

| **Loại ảo hóa** | **Mục đích chính** | **Cách hoạt động** | **Ưu điểm nổi bật** | **Phù hợp với nhu cầu** |
|---|---|---|---|---|
| Ảo hóa máy chủ | Chia một máy chủ vật lý thành nhiều máy chủ ảo | Dùng hypervisor để tạo và quản lý các máy ảo độc lập | Tối ưu tài nguyên phần cứng, giảm chi phí đầu tư máy chủ, dễ mở rộng | VPS, Cloud Server, website, phần mềm doanh nghiệp |
| Ảo hóa lưu trữ | Gom nhiều thiết bị lưu trữ thành một hệ thống quản lý chung | Tạo lớp lưu trữ ảo để phân bổ dung lượng linh hoạt | Quản lý dữ liệu tập trung, dễ mở rộng, hỗ trợ backup tốt hơn | Doanh nghiệp có nhiều dữ liệu, hệ thống backup, cloud storage |
| Ảo hóa mạng | Tạo tài nguyên mạng ảo trên hạ tầng vật lý | Mô phỏng switch, router, firewall, VLAN bằng phần mềm | Quản trị mạng linh hoạt, tăng bảo mật, dễ phân tách hệ thống | Data Center, doanh nghiệp nhiều chi nhánh, hệ thống cloud |
| Ảo hóa ứng dụng | Chạy ứng dụng trong môi trường tách biệt | Đóng gói ứng dụng để chạy mà không phụ thuộc hoàn toàn vào thiết bị người dùng | Giảm xung đột phần mềm, dễ triển khai và cập nhật | Doanh nghiệp có nhiều người dùng phần mềm nội bộ |
| Ảo hóa desktop | Tạo máy tính để bàn ảo trên máy chủ trung tâm | Người dùng truy cập desktop ảo từ xa qua Internet hoặc mạng nội bộ | Bảo mật dữ liệu tốt hơn, quản lý máy trạm tập trung, hỗ trợ làm việc từ xa | Nhân viên remote, trung tâm đào tạo, doanh nghiệp cần VDI |
| Ảo hóa hệ điều hành / Container | Tạo nhiều môi trường chạy độc lập trên cùng một hệ điều hành | Các container dùng chung kernel của hệ điều hành chủ | Nhẹ, khởi động nhanh, tiết kiệm tài nguyên, dễ triển khai ứng dụng | DevOps, lập trình viên, microservices, Docker, Kubernetes |

# 2. KVM
## 2.1 KVM là gì?
KVM (Kernel-based Virtual Machine) là công nghệ ảo hóa mã nguồn mở được tích hợp trực tiếp trong nhân Linux, cho phép máy chủ vật lý chạy đồng thời nhiều máy ảo độc lập. KVM hoạt động trên phần cứng x86 có hỗ trợ công nghệ ảo hóa Intel VT-x hoặc AMD-V

Mỗi máy ảo KVM được cấp các tài nguyên phần cứng ảo riêng như CPU, RAM, ổ đĩa, card mạng và bộ điều hợp đồ họa. Nhờ đó, người dùng có thể cài đặt và vận hành nhiều hệ điều hành khác nhau, chẳng hạn Linux hoặc Windows, mà không cần chỉnh sửa hệ điều hành gốc

## 2.2 KVM thuộc loại ảo hóa nào?
KVM hoạt động bên trong nhân Linux. Khi KVM được tải, máy chủ Linux về cơ bản sẽ trở thành một hypervisor bare-metal
KVM thường được xếp vào nhóm Hypervisor Type 1 vì có các đặc tính hiệu suất tương tự công nghệ ảo hóa bare-metal. Tuy nhiên, xét về mặt kỹ thuật, KVM vẫn hoạt động bên trong một hệ điều hành đa dụng
Nếu xét theo tiêu chí Hypervisor có phụ thuộc vào một hệ điều hành chủ hay không, KVM có thể được xem là Type 2 vì:
- KVM cần hệ điều hành Linux để hoạt động
- KVM sử dụng cơ chế quản lý CPU, RAM và tài nguyên của Linux
- KVM không phải một Hypervisor độc lập như VMware ESXi
Tuy nhiên, đây là cách phân loại dựa trên sự phụ thuộc vào Host OS, không phải cách phân loại phổ biến nhất đối với KVM

## 2.3 So sánh KVM với các công cụ ảo hóa khác
| **Tiêu chí** | **VMware** | **Hyper-V** | **KVM** | **Proxmox VE** |
|---|---|---|---|---|
| Nhà cung cấp | VMware, Inc. | Microsoft | Dự án mã nguồn mở do Red Hat hỗ trợ | Proxmox Server Solutions GmbH |
| Mô hình ảo hóa | Hypervisor Type 1 (ESXi) | Hypervisor Type 1 (trên Windows Server) | Hypervisor Type 1 (trên Linux Kernel) | Hypervisor Type 1 (dựa trên KVM và LXC) |
| Hệ điều hành host | Không yêu cầu OS riêng, chạy trực tiếp | Windows Server | Linux | Debian Linux |
| Quản lý giao diện | VMware vCenter | System Center Virtual Machine Manager (SCVMM) | Virt-Manager, command line | Giao diện web tích hợp Proxmox VE |
| Hiệu suất | Cao, được tối ưu hóa cho doanh nghiệp | Cao, tích hợp tốt với môi trường Windows | Phụ thuộc vào kernel Linux, rất linh hoạt | Cao, với nhiều tính năng tối ưu cho hạ tầng ảo hóa |
| Tính năng đặc biệt | DRS, HA, vMotion, Snapshots | Live Migration, Replica, Shielded VMs | Kernel-based Virtual Machine, Snapshots | Tích hợp hoàn toàn KVM và LXC, ZFS, Backup linh hoạt |
| Hỗ trợ hệ điều hành guest | Windows, Linux, macOS, các hệ điều hành khác | Windows, Linux | Windows, Linux, các hệ điều hành khác | Windows, Linux, các hệ điều hành khác |
| Mức độ phức tạp trong cài đặt | Cao, cần kiến thức chuyên sâu | Trung bình, phụ thuộc vào kinh nghiệm với Windows | Trung bình, cần hiểu về Linux | Trung bình, dễ dàng với giao diện web |
| Khả năng mở rộng | Rất cao, dành cho các môi trường lớn | Cao, tốt cho môi trường Windows | Cao, có thể tùy chỉnh theo nhu cầu | Cao, linh hoạt, dễ mở rộng |
| Chi phí | Cao, với nhiều mức phí bản quyền và hỗ trợ | Thấp hơn so với VMware, tính theo số lượng CPU | Miễn phí (mã nguồn mở), có hỗ trợ trả phí | Miễn phí, có phiên bản hỗ trợ trả phí |
| Cộng đồng và hỗ trợ | Rất lớn, nhiều tài liệu và hỗ trợ từ VMware | Tích hợp tốt trong hệ sinh thái Microsoft | Cộng đồng mã nguồn mở lớn, nhiều tài liệu | Cộng đồng mã nguồn mở mạnh mẽ, hỗ trợ trả phí tốt |

#### Phân loại hypervisor
Có hai loại Hypervisor chính, mỗi loại phù hợp với từng mục đích sử dụng và môi trường triển khai khác nhau:
- Hypervisor Type 1 (Native/Bare-metal): Đây là loại Hypervisor hoạt động trực tiếp trên phần cứng máy chủ vật lý, không cần hệ điều hành trung gian. Type 1 thường được sử dụng trong các trung tâm dữ liệu và môi trường doanh nghiệp, vì mang lại hiệu suất cao, khả năng chia sẻ tài nguyên hiệu quả giữa các máy ảo, giảm độ trễ và đảm bảo sự tách biệt, ổn định giữa các môi trường ảo hóa. Loại này giúp doanh nghiệp tối ưu hóa sử dụng tài nguyên vật lý và giảm chi phí đầu tư hạ tầng.
- Hypervisor Type 2 (Hosted): Đây là loại Hypervisor được cài đặt như một ứng dụng trên hệ điều hành chủ của máy vật lý. Các hệ điều hành khách sẽ chạy đồng thời trên máy vật lý thông qua lớp Hypervisor này. Type 2 phù hợp cho các nhu cầu thử nghiệm, kiểm thử phần mềm hoặc cài đặt các môi trường ảo hóa trên máy trạm cá nhân. Tuy nhiên, do chia sẻ tài nguyên với hệ điều hành chủ, hiệu suất thường thấp hơn so với Type 1 và có thể chịu ảnh hưởng từ chính hệ điều hành chủ.

![](..\images\image.png)

## 2.4 Các thành phần trong KVM và cách hoạt động
### 2.4.1 Các thành phần trong KVM

KVM (Kernel-based Virtual Machine) nằm trong nhân Linux của máy chủ. Trên x86, KVM gồm phần lõi dùng chung và phần hỗ trợ công nghệ ảo hóa của CPU Intel hoặc AMD. Hai phần này phối hợp để chạy máy ảo trên phần cứng thật.

#### Bản thân KVM gồm những thành phần nào?

| Thành phần | Module khi biên dịch dạng nạp được | Nhiệm vụ |
| --- | --- | --- |
| Lõi KVM | kvm.ko | Cung cấp giao diện KVM cho chương trình bên ngoài, quản lý đối tượng VM, vCPU và các vùng bộ nhớ khách. Trên x86, phần này cũng chứa mã dùng chung cho Intel và AMD. |
| Phần hỗ trợ CPU | kvm-intel.ko hoặc kvm-amd.ko | Thiết lập và sử dụng cơ chế VMX của Intel hoặc SVM của AMD để vào chế độ khách, nhận và xử lý các nguyên nhân thoát đặc thù của CPU. |

Ví dụ, máy chủ Intel thường dùng cặp kvm và kvm_intel. Máy chủ AMD thường dùng kvm và kvm_amd. Nếu chức năng này được biên dịch trực tiếp vào nhân, nó có thể không xuất hiện dưới dạng tệp module riêng.

Phân biệt module, giao diện và đối tượng

- QEMU là chương trình giám sát máy ảo (VMM) chạy trong không gian người dùng. QEMU gọi KVM và cung cấp mô hình thiết bị ảo.
- /dev/kvm là tệp thiết bị ký tự để QEMU mở giao diện KVM. ioctl() là lời gọi hệ thống dùng để gửi yêu cầu điều khiển.
- VM và vCPU là các đối tượng KVM tạo trong nhân. QEMU dùng số mô tả tệp (file descriptor, viết tắt là FD) để chỉ rõ đối tượng nhận yêu cầu.
- Intel VT-x và AMD-V là tính năng của CPU vật lý. KVM điều khiển các tính năng này. FD chỉ tham chiếu đến giao diện KVM hoặc đối tượng do KVM quản lý.

#### Cách KVM hoạt động

Bước 1. QEMU mở /dev/kvm

Khi người quản trị khởi động VM, libvirt có thể khởi chạy tiến trình QEMU. Tiến trình này mở /dev/kvm với quyền đọc và ghi. Linux kiểm tra quyền truy cập rồi trả về FD của giao diện KVM.

![](..\images\buoc1.png)

Kết quả. QEMU có thể gửi yêu cầu tới KVM. Lúc này KVM chưa tạo VM. Các số FD từ 3 đến 6 chỉ dùng để minh họa.

Bước 2. QEMU yêu cầu KVM tạo máy ảo

QEMU gọi `ioctl(kvm_fd, KVM_CREATE_VM, 0)`. KVM tạo đối tượng quản lý trạng thái của VM trong nhân và trả về một FD mới cho riêng máy ảo này.

![](..\images\buoc2.png)

Kết quả. QEMU dùng FD 4 để cấu hình VM vừa tạo. Nếu tạo thêm VM qua FD 3, QEMU sẽ nhận một FD khác cho VM mới.

Bước 3. QEMU tạo hai CPU ảo

QEMU gọi KVM_CREATE_VCPU hai lần trên FD của VM. Tham số cuối là mã vCPU trong máy ảo. Mỗi vCPU có trạng thái riêng, gồm các thanh ghi, vị trí lệnh đang thực thi và trạng thái ngắt.

![](..\images\buoc3.png)

Kết quả. QEMU có thể điều khiển từng vCPU riêng. Trong cấu hình thông thường, QEMU dùng một luồng cho mỗi vCPU. Linux lập lịch hai luồng này trên các CPU logic của máy chủ. Cấp hai vCPU không đồng nghĩa với dành riêng hai nhân vật lý.

Bước 4. QEMU chuẩn bị và đăng ký RAM cho máy ảo

QEMU tạo vùng nhớ trong không gian địa chỉ của tiến trình, chẳng hạn bằng mmap(). Sau đó, QEMU dùng KVM_SET_USER_MEMORY_REGION để đăng ký từng vùng RAM với KVM. Mỗi lần đăng ký xác định địa chỉ bắt đầu phía khách, kích thước vùng và địa chỉ tương ứng trong QEMU.

![](..\images\buoc4.png)

Khi ứng dụng trong Ubuntu đọc RAM, CPU thực hiện hai cấp dịch địa chỉ với phần cứng hỗ trợ EPT của Intel hoặc NPT của AMD.

| Cấp dịch | Địa chỉ đầu vào | Địa chỉ đầu ra | Bên thiết lập bảng trang |
| --- | --- | --- | --- |
| 1 | Địa chỉ ảo của ứng dụng (GVA) | Địa chỉ vật lý trong máy ảo (GPA) | Nhân Ubuntu khách |
| 2 | Địa chỉ vật lý trong máy ảo (GPA) | Địa chỉ vật lý trên máy chủ (HPA) | KVM phối hợp với bộ quản lý bộ nhớ Linux |

Kết quả. Ubuntu nhìn thấy 4 GiB RAM. Linux có thể cấp các trang vật lý dần khi sử dụng. Khi ánh xạ hợp lệ và quyền truy cập phù hợp, CPU đọc hoặc ghi RAM mà không cần quay về QEMU sau mỗi lệnh.

Bước 5. QEMU chạy vCPU và CPU chuyển sang chế độ khách

Trước khi chạy, QEMU chuẩn bị firmware, thiết bị ảo và trạng thái ban đầu của vCPU. QEMU cũng ánh xạ vùng dữ liệu dùng chung kvm_run của từng vCPU để trao đổi thông tin với KVM. Vùng này phục vụ điều khiển và trao đổi kết quả, tách biệt với RAM của Guest ở bước 4.

![](..\images\buoc5.png)

Lần đầu khởi động theo cách thông thường, CPU chạy firmware ảo, sau đó đến bộ nạp khởi động và nhân Ubuntu. Khi Ubuntu đã chạy, CPU cũng thực thi trực tiếp phần lớn lệnh của ứng dụng khách. Chẳng hạn, một phép cộng trên thanh ghi có thể hoàn tất ngay trong chế độ khách.

Kết quả. Trong lúc vCPU 0 đang chạy mã khách, lời gọi KVM_RUN của luồng đó vẫn chưa trả về QEMU. Luồng của vCPU 1 dùng FD 6 và có thể chạy đồng thời nếu Linux cấp thời gian CPU.

Bước 6. CPU thoát khỏi chế độ khách và KVM xử lý sự kiện

VM Exit xảy ra khi CPU gặp một sự kiện cần chuyển quyền điều khiển về phía Host theo cấu hình ảo hóa. CPU trở về KVM trước. KVM có thể tự xử lý sự kiện và cho vCPU chạy tiếp ngay trong nhân. Nếu cần mô phỏng thiết bị ở không gian người dùng, KVM trả quyền điều khiển cho QEMU.

Ví dụ dưới đây theo dõi một lần trình điều khiển trong Ubuntu đọc thanh ghi của thiết bị do QEMU mô phỏng qua vùng địa chỉ dành cho I/O (MMIO).

![](..\images\buoc6.png)

Kết quả. Trình điều khiển trong Ubuntu nhận được giá trị thanh ghi và tiếp tục chạy. Một VM Exit chỉ tạm ngừng việc thực thi trên vCPU liên quan. Các vCPU khác vẫn có thể hoạt động.

Các bước 1–4 chủ yếu thuộc giai đoạn khởi tạo. Trong khi VM hoạt động, quá trình thực thi và xử lý sự kiện ở bước 5–6 diễn ra nhiều lần. Thứ tự tạo vCPU và đăng ký RAM có thể thay đổi tùy VMM.

Hai phần của KVM phối hợp ra sao?

| Bước | Lõi KVM và mã x86 dùng chung | Phần hỗ trợ Intel hoặc AMD |
| --- | --- | --- |
| 1. Mở giao diện | Cung cấp điểm truy cập /dev/kvm qua Linux. | Chưa có vCPU khách để chạy. |
| 2. Tạo VM | Tạo đối tượng VM và trả FD. | Khởi tạo trạng thái riêng của nền tảng khi cần. |
| 3. Tạo vCPU | Quản lý trạng thái chung và FD của từng vCPU. | Chuẩn bị cấu trúc điều khiển phần cứng cho vCPU. |
| 4. Đăng ký RAM | Ghi nhận vùng nhớ và quản lý ánh xạ cùng Linux. | Hỗ trợ EPT hoặc NPT khi được bật. |
| 5. Chạy vCPU | Tiếp nhận KVM_RUN và chuẩn bị chạy. | Thực hiện VM Entry bằng cơ chế của CPU. |
| 6. VM Exit | Xử lý sự kiện chung hoặc trả thông tin cho QEMU. | Đọc nguyên nhân thoát do CPU cung cấp và xử lý phần đặc thù. |

### 2.4.2 Mối quan hệ giữa KVM và OS
KVM được tích hợp trực tiếp vào Linux Kernel, do đó KVM tận dụng những chức năng quản lý tài nguyên đã có sẵn trong Linux.
#### Mối quan hệ giữa KVM và host OS
| Thành phần của Linux | Vai trò đối với KVM |
|---|---|
| CPU Scheduler | Phân chia thời gian CPU cho các vCPU |
| Memory Management | Quản lý bộ nhớ vật lý cấp cho máy ảo |
| Process Management | Quản lý các tiến trình QEMU |
| File System | Lưu trữ các tệp ổ đĩa ảo |
| Network Stack | Xử lý kết nối mạng |
| Device Drivers | Giao tiếp với thiết bị vật lý |
| Cgroups | Kiểm soát và giới hạn tài nguyên |
| SELinux/AppArmor | Hỗ trợ cô lập và bảo vệ tiến trình máy ảo |

#### Mối quan hệ giữa KVM và guest OS
Guest OS có Kernel riêng và quản lý các tài nguyên ảo mà nó được cung cấp.
Ví dụ, khi Windows chạy trong máy ảo Ubuntu Server:
- Windows sử dụng Windows Kernel.
- Ubuntu Server sử dụng Linux Kernel.
- Windows quản lý các tiến trình bên trong máy ảo.
- Linux quản lý tiến trình QEMU và các luồng vCPU trên máy chủ.
- KVM hỗ trợ thực thi Windows trên CPU vật lý.

## 2.5 Các chế độ card trong KVM

Khi dựng LAB với KVM, hãy chọn chế độ mạng dựa trên thiết bị nào cần chủ động mở kết nối tới máy ảo (VM).

- NAT phù hợp khi VM cần tải phần mềm từ Internet và các máy khác trong LAN không cần truy cập trực tiếp vào VM.
- Bridge phù hợp khi VM chạy dịch vụ mà máy tính khác trong LAN cần truy cập bằng IP của VM.
- Isolated phù hợp khi các VM cần trao đổi dữ liệu trong một mạng thực hành tách khỏi LAN.

Các thành phần chung

Trong mô hình QEMU/KVM dùng libvirt, host là máy Linux chạy các VM. QEMU cung cấp card mạng ảo cho hệ điều hành khách. Trên host, giao diện TAP (thường có tên như vnet0) nối card mạng ảo với Linux bridge. Bridge hoạt động như một switch lớp 2, chuyển khung Ethernet dựa trên địa chỉ MAC.

Cả ba mô hình dưới đây đều dùng Linux bridge. Điểm khác nhau nằm ở cách mạng ảo kết nối với mạng bên ngoài. Trong ví dụ, router LAN có IP 192.168.1.1/24 và đã có kết nối Internet. Mỗi sơ đồ mô tả một cấu hình độc lập.

### 2.5.1 NAT — Chuyển đổi địa chỉ mạng

![](../images/nat.png)

Mạng default của libvirt thường sử dụng NAT. Trong ví dụ này, host có IP LAN 192.168.1.10 và địa chỉ 192.168.122.1 trên bridge virbr0. Hai địa chỉ thuộc hai mạng khác nhau. Dịch vụ DHCP do libvirt quản lý cấp IP cho các VM nếu được bật.

Khi VM1 truy cập một trang web

1. VM1 có IP 192.168.122.101/24. Vì máy chủ web nằm ngoài mạng con, VM1 gửi gói tin đến gateway 192.168.122.1.
2. Linux trên host định tuyến gói tin ra card mạng vật lý và thay IP nguồn bằng 192.168.1.10.
3. Khi nhận gói phản hồi, host dựa vào trạng thái kết nối đã lưu để chuyển gói về đúng VM1.

Nếu VM1 gửi dữ liệu đến VM2 tại 192.168.122.102, hai máy trao đổi trực tiếp qua virbr0. Lưu lượng này không cần đi qua NAT.

Host có thể truy cập IP riêng của VM. Máy khác trong LAN thường không thể tự mở kết nối đến VM theo cấu hình mặc định. Nếu cần công bố một dịch vụ cụ thể ra LAN, có thể cấu hình chuyển tiếp cổng trên host.

### 2.5.2 Bridge — Kết nối trực tiếp vào LAN

![](../images/bridge.png)

Host nối card Ethernet vật lý eno1 và các giao diện TAP vào cùng bridge br0. Trong cấu hình này, địa chỉ IP của host nằm trên br0. Mỗi VM có địa chỉ MAC riêng và có thể nhận IP từ DHCP của LAN hoặc dùng IP tĩnh phù hợp.

Khi máy tính trong LAN truy cập VM1

1. Máy tính 192.168.1.20/24 cần truy cập dịch vụ web trên VM1 tại 192.168.1.11/24.
2. Vì hai máy cùng mạng con, máy tính dùng ARP để tìm địa chỉ MAC của VM1 nếu chưa có trong bộ nhớ đệm.
3. Khung Ethernet đi qua switch LAN, vào eno1, rồi qua br0 và vnet0 đến VM1. Host không đổi IP nguồn hay IP đích.

Khi truy cập Internet, VM1 dùng router LAN 192.168.1.1 làm gateway. Máy khác trong LAN có thể truy cập dịch vụ của VM nếu tường lửa và chính sách mạng cho phép.
Nên dùng Ethernet có dây cho mô hình này. Card Wi-Fi ở chế độ máy khách thông thường có thể không chuyển được khung mang nhiều địa chỉ MAC của các VM.

### 2.5.3 Isolated — Mạng cô lập

![](../images/isolated.png)

Libvirt tạo bridge riêng virbr1 không gắn với card mạng vật lý. Mạng Isolated không có phần tử `<forward>` trong cấu hình XML của libvirt. Host không chuyển tiếp gói tin từ mạng này ra LAN hoặc Internet theo cấu hình mặc định.

Khi VM1 gửi dữ liệu đến VM2

1. VM1 có IP 192.168.100.10/24 và VM2 có IP 192.168.100.11/24.
2. VM1 xác định VM2 cùng mạng con và tìm địa chỉ MAC của VM2 bằng ARP nếu cần.
3. Bridge virbr1 chuyển khung giữa hai cổng TAP. Hai VM không cần gateway để liên lạc với nhau.

Host có thể giao tiếp với hai VM qua địa chỉ 192.168.100.1/24 trên virbr1.
Isolated áp dụng cho mạng đang xét. Nếu VM có thêm một card NAT, VM vẫn có thể truy cập Internet qua card đó.

## 2.6 Phân biệt thin và thick provisioning

### 2.6.1 Thick provisioning

![](../images/thin.png)

Với thick Provisioning, dung lượng lưu trữ đĩa ảo hoàn chỉnh được phân bổ trước trên bộ nhớ vật lý khi đĩa ảo được tạo.
Đĩa ảo được cấp thick Provisioning tiêu thụ tất cả không gian được phân bổ cho nó trong kho dữ liệu ngay từ đầu, do đó không gian không có sẵn để sử dụng bởi các máy ảo khác.

- Có 2 kiểu của thick-provisioned virtual disks

	+ Lazy zeroed disk: là một đĩa ảo dùng tất cả không gian của nó tại thời điểm tạo, nhưng không gian này có thể chứa một số dữ liệu cũ trên phương tiện vật lý. Dữ liệu cũ này không bị xóa hoặc ghi đè lên, do đó, nó cần phải được "zeroed out" trước khi dữ liệu mới có thể được ghi vào các khối. Loại disk này có thể được tạo nhanh hơn, nhưng hiệu suất của nó sẽ thấp hơn cho lần ghi đầu tiên do IOPS tăng cho các block mới.

	+ Eager zeroed disk: là một đĩa ảo có được tất cả các không gian cần thiết vẫn còn tại thời điểm tạo ra nó, và không gian bị xóa sạch mọi dữ liệu trước đó trên phương tiện vật lý. Việc tạo đĩa không mong muốn mất nhiều thời gian hơn vì các số 0 được ghi vào toàn bộ đĩa, nhưng hiệu suất của chúng nhanh hơn trong lần viết đầu tiên. Đây là loại phụ của đĩa ảo cung cấp dày hỗ trợ các tính năng phân cụm, chẳng hạn như khả năng chịu lỗi.

Thick Provisioned Eager Zeroed cũng giống như Full Format định dạng này thực hiện việc ghi giá trị 0 lên tất cả sector, đồng nghĩa việc sao chép dữ liệu vào sẽ chỉ việc ghi thêm giá trị 1 lên. 
Thick Provisioned Lazy Zeroe thì như Quick Format, sao chép dự liệu đến đâu sẽ ghi đến đó.

Vì lý do bảo mật dữ liệu, eager zeroing là phổ biến hơn so với lazy zeroing trong thick-provisioned virtual disks. Khi bạn xóa một file disk máy ảo (vmdk), dữ liệu trên datastore không bị xóa hoàn toàn, các block được đánh dấu là available, cho đến khi hệ điều hành ghi đè chúng. Nếu bạn muốn tạo eager zeroed muốn trên datastore, vùng đĩa sẽ bị xóa hoàn toàn (nghĩa là zeroed), do đó ngăn chặn bất kỳ ai có ý định xấu có thể khôi phục dữ liệu trước đó - ngay cả khi họ sử dụng phần mềm chuyên dụng của bên thứ ba.


### 2.6.2 Thin Provisioning

Thin provisioning là một loại phân bổ trước bộ nhớ khác. Đĩa ảo được tạo kiểu thin provisioning chỉ tiêu thụ không gian cần thiết ban đầu và tăng theo thời gian theo nhu cầu.
Ví dụ: Nếu tạo một đĩa ảo 30GB mới thin provisioning và sao chép 10 GB tệp, kích thước của tệp VMDK kết quả sẽ là 10 GB, trong khi bạn sẽ có tệp VMDK 30 GB nếu đã chọn sử dụng đĩa được tạo thick provisioning.

![](../images/thick.png)

Các đĩa ảo thin provisioning nhanh chóng tạo và hữu ích để tiết kiệm dung lượng lưu trữ. Hiệu suất của một đĩa được cấp thin provisioning không cao hơn ổ đĩa lazy zeroed thick-provisioned  bởi vì đối với cả hai loại đĩa này, các số 0 phải được ghi trước khi ghi dữ liệu vào một khối mới. Lưu ý rằng khi xóa dữ liệu của mình khỏi ổ đĩa ảo được cấp thin provisioning, kích thước đĩa sẽ không tự động giảm. Điều này là do hệ điều hành chỉ xóa các chỉ mục từ bảng tệp tham chiếu đến phần thân tệp trong hệ thống tệp; nó đánh dấu các khối thuộc về các tệp "đã xóa" là free và có thể truy cập được để ghi dữ liệu mới. 


Hiệu suất thì Thick Provisioned Eager Zeroed sẽ có hiệu suất tốt nhất, sau đó đến Thick Provisioned Lazy Zeroe và sau cùng là Thin Provisioned.

## 2.7 Định dạng file image
Công nghệ ảo hóa phần cứng QEMU rất giống với KVM. Cả hai đều được điều khiển thông qua libvirt, cả hai đều hỗ trợ tính năng thiết lập giống nhau, và tất cả các hình ảnh máy ảo tương thích với KVM thì cũng tương thích với QEMU. Điểm khác biệt chính giữa QEMU và KVM là QEMU không hỗ trợ ảo hóa bản địa (native virtualization); do đó, QEMU có hiệu suất kém hơn KVM.

QEMU được sử dụng trong các trường hợp sau:
- Chạy trên các phần cứng cũ không hỗ trợ ảo hóa.
- Chạy các dịch vụ Compute trên một máy ảo cho mục đích phát triển hoặc thử nghiệm.

QEMU hỗ trợ các định dạng hình ảnh máy ảo sau đây:
- Raw
- QEMU Copy-on-write (qcow2)
- VMWare virtual machine disk format (vmdk)

File Image (còn gọi là file ảnh) của đĩa CD/DVD chính là một dạng file có định dạng theo các chuẩn tạo file ảnh. File image là một file đóng gói hết tất cả nội dung của một đĩa CD/DVD vào trong nó.

Trong KVM Guest có 2 thành phần chính đó là VM definition được lưu dưới dạng file xml tại /etc/libvirt/qemu. File này chứa các thông tin của máy ảo như tên, số ram, số cpu... File còn lại là storage thường được lưu dưới dạng file image tại thư mục /var/lib/libvirt/images.

3 định dạng thông dụng nhất của file image sử dụng trong KVM đó là ISO, raw và qcow2.

### 2.7.1 File ISO

File ISO là file ảnh của 1 đĩa CD/DVD, nó chứa toàn bộ dữ liệu của đĩa CD/DVD đó. File ISO thường được sử dụng để cài đặt hệ điều hành vủa VM, người dùng có thể import trực tiếp hoặc tải từ trên internet về.

Boot từ file ISO cũng là một trong số những tùy chọn mà người dùng có thể sử dụng khi tạo máy ảo.

### 2.7.2 File raw

Là định dạng file image phi cấu trúc

Khi người dùng tạo mới một máy ảo có disk format là raw thì dung lượng của file disk sẽ đúng bằng dung lượng của ổ đĩa máy ảo bạn đã tạo.

Định dạng raw là hình ảnh theo dạng nhị phân (bit by bit) của ổ đĩa.

Mặc định khi tạo máy ảo với virt-manager hoặc không khai báo khi tạo VM bằng virt-install thì định dạng ổ đĩa sẽ là raw. Hay nói cách khác, raw chính là định dạng mặc định của QEMU.

### 2.7.3 File qcow2

-  Qcow2 là một định dạng tập tin cho image nơi các tập tin được sử dụng bởi QEMU. Viết tắt của "QEMU Copy On Write " và sử dụng một cách thức tối ưu hóa lưu trữ disk để trì hoãn phân bổ dung lượng lưu trữ cho đến khi nó thực sự cần thiết. Các tập tin trong định dạng qcow có thể chứa một loạt các disk image thường được gắn liền với client cụ thể các hệ điều hành . Hai phiên bản của các định dạng tồn tại: qcow, và qcow2, trong đó sử dụng các .qcow và .qcow2 mở rộng tập tin, tương ứng.

- Qcow2 là một phiên bản cập nhật của định dạng qcow, nhằm để thay thế. Khác biệt với bản gốc là qcow2 hỗ trợ nhiều snapshots thông qua một mô hình mới, linh hoạt để lưu trữ ảnh chụp nhanh. Khi khởi tạo máy ảo mới sẽ dựa vào disk này rồi snapshot thành một máy mới.

- Qcow2 hỗ trợ copy-on-write với những tính năng đặc biệt như snapshot, mã hóa ,nén dữ liệu...

	+ Các tập tin với định dạng này có thể phát triển khi dữ liệu được thêm vào. Điều này cho phép kích thước tệp nhỏ hơn hình ảnh đĩa thô , phân bổ toàn bộ không gian image vào tệp, ngay cả khi các phần của nó trống. Điều này đặc biệt hữu ích cho các hệ thống tập tin không hỗ trợ các lỗ hổng, chẳng hạn như FAT32.

	+ Định dạng qcow cũng cho phép lưu trữ các thay đổi được thực hiện với một base image chỉ đọc trên một tập tin qcow riêng biệt bằng cách sử dung copy on write . Tập tin qcow mới này chứa đường dẫn đến base image để có thể tham chiếu trở lại khi cần thiết. Khi một phần dữ liệu cụ thể đã được đọc từ image mới này, nội dung sẽ được lấy ra từ nó nếu nó là mới và được lưu giữ ở đó; Nếu không, dữ liệu sẽ được lấy ra từ base image.

	+ Tính năng tùy chọn bao gồm AES mã hóa và zlib dựa trên giải nén trong suốt .

	+ Một bất lợi của hình ảnh qcow là không thể được gắn trực tiếp như disk image.
	
- Copy on write (cow), đôi khi được gọi là chia sẻ tiềm ẩn, là một kỹ thuật quản lý tài nguyên được sử dụng trong lập trình máy tính để thực hiện có hiệu quả thao tác "nhân bản" hoặc "sao chép" trên các tài nguyên có thể thay đổi. Nếu một tài nguyên được nhân đôi nhưng không bị sửa đổi, không cần thiết phải tạo một tài nguyên mới. Tài nguyên có thể được chia sẻ giữa bản sao và bản gốc. Sửa đổi vẫn phải tạo ra một bản sao, do đó kỹ thuật: các hoạt động sao chép được hoãn đến việc viết đầu tiên. Bằng cách chia sẻ tài nguyên theo cách này, có thể làm giảm đáng kể lượng tiêu thụ tài nguyên của các bản sao chưa sửa đổi.

- Qcow2 hỗ trợ việc tăng bộ nhớ bằng cơ chế Thin Provisioning (Máy ảo dùng bao nhiêu file có dung lượng bấy nhiêu).


## 2.8 Giới thiệu về Linux Bridge

Để hiểu về Linux Bridge trước tiên ta nên hiểu trong Network Bridge là gì?

- Hiểu theo nghĩa một thiết bị: 

+Bridge là thiết bị mạng thuộc lớp thứ 2 trong mô hình OSI (Data Link Layer). Bridge được sử dụng để ghép nối 2 mạng để tạo thành một mạng lớn hơn (Bridge dùng làm cầu nối giữa hai mạng Ethernet).

+Khi có một gói tin từ một máy tính thuộc mạng này chuyển tới một máy tính thuộc mạng khác, Bridge sẽ sao chép lại gói tin và và gửi nó tới mạng đích.

+Bridge là hoạt động trong suốt, các máy tính thuộc các mạng khác nhau có thể gửi các thông tin với nhau đơn giản mà không cần biết sự có mặt của Bridge.

+Một Bridge có thể xử lý được nhiều lưu thông trên mạng cũng như địa chỉ IP cùng một lúc. Tuy nhiên, Bridge chỉ kết nối những mạng cùng loại và sử dụng cho những mạng tốc độ cao sẽ khó hơn nếu chúng nằm cách xa nhau.

- Linux Bridge trong ảo hóa network

Linux bridge là một switch dạng mềm – đây là 1 trong 3 công nghệ cung cấp switch ảo trong hệ thống Linux (bên cạnh macvlan và OpenvSwitch), giải quyết vấn đề ảo hóa network bên trong các thiết bị vật lý.

Linux bridge sẽ tạo ra các switch layer 2 kết nối các máy ảo (VM) để các VM đó giao tiếp được với nhau và có thể kết nối được ra mạng ngoài. Linux bridge thường sử dụng kết hợp với hệ thống ảo hóa KVM-QEMU.

Linux Bridge bản chất là một switch ảo và được sử dụng với ảo hóa KVM/QEMU. Nó là 1 module trong nhân kernel của hệ điều hành Linux. Sử dụng câu lệnh brctl để quản lý.

### 2.8.1 Một số khái niệm thường sử dụng trong Linux Bridge

#### Port

+ Trong network, khái niệm port đại diện cho điểm vào ra của dữ liệu trên máy tính hoặc các thiết bị mạng. Port có thể là khái niệm phần mềm hoặc phần cứng. Software port là khái niệm tồn tại trong hệ điều hành. Chúng thường là các điểm vào ra cho các lưu lượng của ứng dụng. Tức là khái niệm port mức logic. Ví dụ: port 80 trên server liên kết với Web server và truyền các lưu lượng HTTP.

+ Hardware port (port khái niệm phần cứng): là các điểm kết nối lưu lượng ở mức khái niệm vật lý trên các thiết bị mạng như switch, router, máy tính, … ví dụ: router với cổng kết nối RJ45 (L2/Ethernet) kết nối tới máy tính của bạn.

+ Physical switch port: Thông thường chúng ta hay sử dụng các switch L2/ethernet với các cổng RJ45. Một đầu connector RJ45 kết nối port trên switch tới các port trên NIC của máy tính.

+ Virtual switch port: giống như các physical switch port mà tồn tại như một phần mềm trên switch ảo. cả virtual NIC và virtual port đều duy trì bởi phần mềm, được kết nối với nhau thông qua virtual cable.

#### Uplink port

Uplink port là khái niệm chỉ điểm vào ra của lưu lượng trong một switch ra các mạng bên ngoài. Nó sẽ là nơi tập trung tất cả các lưu lượng trên switch nếu muốn ra mạng ngoài.

Virtual uplink switch port được hiểu có chức năng tương đương, là điểm để các lưu lượng trên các máy guest ảo đi ra ngoài máy host thật, hoặc ra mạng ngoài. Khi thêm một interface trên máy thật vào bridge (tạo mạng bridging với interface máy thật và đi ra ngoài), thì interface trên máy thật chính là virtual uplink port.

#### Tap interface

Ethernet port trên máy ảo gọi là vNIC (Virtual NIC). Virtual port được mô phỏng với sự hỗ trợ của KVM/QEMU.

Port trên máy ảo VM chỉ có thể xử lý các frame Ethernet. Trong môi trường thực tế (không ảo hóa) interface NIC vật lý sẽ nhận và xử lý các frame Ethernet. Nó sẽ bóc lớp header và chuyển tiếp payload (thường là gói tin IP) tới lên cho hệ điều hành. Tuy nhiên, với môi trường ảo hóa, nó sẽ không làm việc vì các virtual NIC sẽ mong đợi các frame Ethernet. Chính vì thể phải có một cách khác để các gói tin chuyển tiếp ra ngoài.

Tap interface sử dụng trong Linux bridge là để chuyến tiếp frame Ethernet vào nó. Hay nói cách khác, máy ảo kết nối tới tap interface sẽ có thể nhận được các khung frame Ethernet. Và do đó, máy ảo VM có thể tiếp tục được mô phỏng như là một máy vật lý ở trong mạng.

-> Về cơ bản tap interface là một port trên switch dùng để kết nối với các máy ảo VM.

### 2.8.2 Chức năng của một switch ảo do Linux bridge tạo ra

+ STP: Spanning Tree Protocol - giao thức chống lặp gói tin trong mạng.

+ VLAN: chia switch (do linux bridge tạo ra) thành các mạng LAN ảo, cô lập traffic giữa các VM trên các VLAN khác nhau của cùng một switch.

+ FDB (forwarding database): chuyển tiếp các gói tin theo database để nâng cao hiệu năng switch. Database lưu các địa chỉ MAC mà nó học được. Khi gói tin Ethernet đến, bridge sẽ tìm kiếm trong database có chứa MAC address không. Nếu không, nó sẽ gửi gói tin đến tất cả các cổng.

###  2.8.3 Công cụ và lệnh làm việc với Linux Bridge

Linux bridge được hỗ trợ từ version nhân kernel từ 2.4 trở lên. Để sử dụng và quản lý các tính năng của linux birdge, cần cài đặt gói bridge-utilities (dùng các câu lệnh brctl để sử dụng linux bridge). Cài đặt dùng lệnh như sau:

```
+ Ubuntu
sudo apt-get install bridge-ultils -y

+ Centos
sudo yum install bridge-ultils -y
```

### 2.8.4 Bridge management commandline

|ACTION	|BRCTL	|BRIDGE|
|-|-|-|
|Tạo một bridge|	`brctl addbr <bridge>`| |	
|Xóa đi một bridge|	`brctl delbr <bridge>`| |
|Thêm một interface (port) to bridge	| `brctl addif <bridge> <ifname>`	| |
|Xóa đi một interface (port) on bridge |	`brctl delbr <bridge>`|  |	




