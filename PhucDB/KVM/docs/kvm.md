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


##  2.9 Giới thiệu về file XML trong KVM
- VM trong KVM có hai thành phần chính đó là VM's definition được lưu dưới dạng file XML mặc định ở thư mục `/etc/libvirt/qemu` và VM's storage lưu dưới dạng file image.
- File domain XML chứa những thông tin về thành phần của máy ảo (số CPU, RAM, các thiết lập của I/O devices...)
- libvirt dùng những thông tin này để tiến hành khởi chạy tiến trình QEMU-KVM tạo máy ảo.
- Ngoài domain XML, KVM cũng có các file XML khác để lưu các thông tin liên quan tới network, storage...

###  1. Các thành phần trong file domain XML 
Để xem hoặc thay đổi cấu hình có thể sử dụng câu lệnh `virsh edit`:

```sh
virsh edit generic
```
Thẻ domain có 2 thành phần chính là `type`: công nghệ ảo hóa và `id`: id của máy ảo
```sh
<domain type='kvm'>
    ...
</domain>
```
#### Thông tin chung của máy ảo
```sh
 <name>generic</name>
  <uuid>62f3ae48-ca8f-4eba-bd9a-109e8b272228</uuid>
  <memory unit='KiB'>1048576</memory>
  <currentMemory unit='KiB'>1048576</currentMemory>
  <vcpu placement='static'>1</vcpu>
  <os>
    <type arch='x86_64' machine='pc-i440fx-xenial'>hvm</type>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/>
    <apic/>
  </features>
  <cpu mode='custom' match='exact'>
    <model fallback='allow'>SandyBridge</model>
  </cpu>
  <clock offset='utc'>
    <timer name='rtc' tickpolicy='catchup'/>
    <timer name='pit' tickpolicy='delay'/>
    <timer name='hpet' present='no'/>
  </clock>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <pm>
    <suspend-to-mem enabled='no'/>
    <suspend-to-disk enabled='no'/>
  </pm>
```
- `name`: Tên của máy ảo.
- `uuid`: uuid của máy ảo
- `maxMemory` : Dung lượng RAM tối đa có thể sử dụng
- `currentMemory` : Dung lượng RAM thực tế đang được sử dụng
- `vcpu placement='static'`: số lượng vCPU của máy

**CPU:**
```sh
#1
<cpu match='exact'>
    <model fallback='allow'>core2duo</model>
    <vendor>Intel</vendor>
    <topology sockets='1' cores='2' threads='1'/>
    <feature policy='disable' name='lahf_lm'/>
</cpu>

#2
<cpu mode='host-model'>
   <model fallback='forbid'/>
   <topology sockets='1' cores='2' threads='1'/>
</cpu>

#3
<cpu mode='host-passthrough'/>

#4
<cpu>
   <topology sockets='1' cores='2' threads='1'/>
</cpu>
```
- `match`: Quest OS phải có khớp với giá trị, nếu không có thể xảy ra lỗi.
- `mode`: 
    - `custom`: mô tả cách CPU được trình bày cho quest os. Đây là cài đặt mặc định khi thuộc tính chế độ không được chỉ định. Chế độ này làm cho nó sao cho một máy ảo khách liên tục sẽ thấy cùng một phần cứng bất kể máy chủ vật lý nào mà máy khách ảo được khởi động.
    - `host-model`: đây thực chất là một phím tắt để sao chép định nghĩa CPU máy vật lý máy chủ từ các khả năng XML vào XML của domain. 
    - `host-passthrough`: CPU ở Quest OS giống như máy vậy lý đang tạo, bao gồm các phần tử gây ra lỗi trong libvirt

 
**BIOS Bootloader**

- Boot thông qua BIOS được hỗ trợ bởi những hypervisors full virtualization. Người dùng sẽ phải thiết lập thứ tự ưu tiên các thiết bị boot.
```sh
  <os>
    <type arch='x86_64' machine='pc-i440fx-xenial'>hvm</type>
    <boot dev='hd'/>
  </os>
```
- `type` : Chỉ ra loại OS được boot để tạo thành VM. `hvm` cho biết OS cần chạy trên "bare metal", yêu cầu full virtualization. `arch` chỉ ra loại kiến trúc CPU dùng để ảo hóa, `machine` chỉ la loại máy sử dụng.
- `boot` : `dev` chỉ ra thiết bị dùng để khởi động. Nó có thể là `fd`, `hd`, `cdrom` hoặc `network`. Nếu có nhiều thiết bị được khai báo, nó sẽ được sắp xếp làm thứ tự ưu tiên.
- `bootmenu` : Chỉ ra có cho khởi động boot menu hay không. Tùy chọn `enable` có giá trị `yes` hoặc `no`. `timeout` là thời gian đợi trước khi sử dụng chế độ mặc định.


#### Events configuration

```sh
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
```

- `on_poweroff` : Hành động được thực hiện khi người dùng yêu cầu tắt máy
- `on_reboot`: Hành động được thực hiện khi người dùng yêu cầu reset máy
- `on_crash` : Hành động được thực hiện khi có sự cố
- Những hành động được phép thực thi:
    - `destroy` : Chấm dứt và giải phóng tài nguyên
    - `restart` : Chấm dứt rồi khởi động lại giữ nguyên cấu hình
    - `preserve` : Chấm dứt nhưng dữ liệu vẫn được lưu lại
    - `rename-restart` : Khởi động lại với tên mới

- `destroy` và `restart` được hỗ trợ trong cả `on_poweroff` và `on_reboot`. `preserve` dùng trong `on_reboot`, `rename-restart` dùng trong `on_poweroff`
- `on_crash` hỗ trợ 2 hành động: 
    - `coredump-destroy`: domain bị lỗi sẽ được dump trước khi bị chấm dứt và giải phóng tài nguyên
    - `coredump-restart`: domain bị lỗi sẽ được dump trước khi được khởi động lại với cấu hình cũ

#### Hypervisor features
```sh
  <features>
    <acpi/>
    <apic/>
  </features>
```

- `pae` : Chế độ mở rộng địa chỉ vật lí cho phép sử dụng 32 bit để lưu trữ tới hơn 4GB bộ nhớ.
- `acpi` : Được sử dụng để quản lí nguồn điện
- `apic`: Sử dụng cho quản lí IRQ 
- `hap` : Bật/tắt chết độ phần cứng hỗ trợ, mặc định nó sẽ bật.

#### Time keeping

**Clock**
```sh
  <clock offset='utc'>
    <timer name='rtc' tickpolicy='catchup'/>
    <timer name='pit' tickpolicy='delay'/>
    <timer name='hpet' present='no'/>
  </clock>
```

- `offset` : giá trị `utc`, `localtime`, `timezone` và `variable`

#### Trong thẻ \<Devices>

**emulator**
```sh
    <emulator>/usr/bin/kvm-spice</emulator>
```
- Đường dẫn tới thiết bị mô phỏng nhị phân. Trong KVM, đó là `/usr/bin/kvm`

**Hard drives, floppy disks, CDROMs**

**1. Disk**
```sh
 <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/generic.qcow2'/>
      <target dev='hda' bus='ide'/>
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
```

- `disk` : Mô tả ổ đĩa, bao gồm các giá trị:
    - `type` : kiểu ổ đĩa, có thể chọn `file`, `block`, `dir`, `network` hoặc `volume`
    - `device` : Cách ổ đĩa tiếp xúc với hệ điều hành. Các giá trị có thể chọn là `floppy`, `disk`, `cdrom`,`lun`. Giá trị mặc định là `disk`.
    - `snapshot` : Chọn chế độ mặc định của ổ đĩa khi snapshot. Các giá trị ở đây là `internal`, `external` và `no`  
- `source` : 
    - `file` : Đường dẫn tới ổ đĩa
    - `dir`: Đường dẫn tới thư mục chứa ổ đĩa  
- `target` : 
    - `dev` : tên loại ổ đĩa, ví dụ: vda, hda...
    - `bus` : xác định loại thiết bị ổ đĩa để mô phỏng, các giá trị : "ide", "scsi", "virtio", "xen", "usb", "sata", or "sd" "sd"
- `driver` : 
    - `name`: tên trình điều khiển hỗ trợ, ở đây mặc định sẽ là "qemu"
    - `type` : "dự bị" cho "name" ở trên, các giá trị có thể chọn : "raw", "bochs", "qcow2", và "qed"
- `address`: 
    - `type` : Loại controller, có thể chọn "pci" hoặc "drive", đối với "drive", các giá trị "controller", "bus", "target", và "unit" sẽ được mặc định thêm vào và có giá trị là 0
  
**2. Controller**
```sh
    <controller type='usb' index='0' model='ich9-ehci1'>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x7'/>
    </controller>
    <controller type='usb' index='0' model='ich9-uhci1'>
      <master startport='0'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x0' multifunction='on'/>
    </controller>
    <controller type='usb' index='0' model='ich9-uhci2'>
      <master startport='2'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x1'/>
    </controller>
    <controller type='usb' index='0' model='ich9-uhci3'>
      <master startport='4'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x06' function='0x2'/>
    </controller>
    <controller type='pci' index='0' model='pci-root'/>
    <controller type='ide' index='0'>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x01' function='0x1'/>
    </controller>
    <controller type='virtio-serial' index='0'>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x05' function='0x0'/>
    </controller>
```

- Tùy thuộc vào cấu trúc của máy ảo mà nó có thể có các thiết bị ảo đi kèm, mỗi cái lại đi theo một bộ điều khiển. Thường thì libvirt sẽ tự động chỉ ra mà không cần khai báo qua file xml.
- Mỗi bộ điều khiển có một tham số bắt buộc là `type` và `index`, các giá trị có thể chọn của `type` là: 'ide', 'fdc', 'scsi', 'sata', 'usb', 'ccid', 'virtio-serial' hoặc 'pci'. Trong khi đó `index` sẽ chỉ ra thứ tự ưu tiên.

**Network interfaces**

- Có một vài kiểu set up network ví dụ như Virtual network (type = network), Bridge to LAN (type = bridge), Userspace SLIRP stack (type=user). Ở đây sẽ nói về Bridge to LAN.
```sh
   <interface type='bridge'>
      <mac address='52:54:00:e3:d7:80'/>
      <source bridge='br0'/>
      <model type='rtl8139'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x03' function='0x0'/>
    </interface>
```
- `source` : tham số bắt buộc là "bridge":  tên bridge
- `mac` : tham số bắt buộc là "address": địa chỉ mac
- `model` : tham số bắt buộc là "type", các giá trị thường được sử dụng trong KVM: "ne2k_isa, i82551, i82557b, i82559er, ne2k_pci, pcnet, rtl8139, e1000, virtio"

**Input devices**
```sh
   <input type='mouse' bus='ps2'/>
   <input type='keyboard' bus='ps2'/>
```
- Chỉ có 1 tham số bắt buộc đó là `type`, các giá trị có thể chọn là 'mouse', 'tablet',  'keyboard' hoặc 'passthrough'. Tham số `bus` để xác định chính xác thiết bị, các giá trị có thể chọn là "xen" (paravirtualized), "ps2", "usb" và "virtio".

**Graphical framebuffers**
```sh
    <graphics type='spice' autoport='yes'>
      <image compression='off'/>
    </graphics>
```
- `graphic` : Thuộc tính bắc buộc là type, các giá trị có thể chọn : "sdl", "vnc", "spice", "rdp" và "desktop". Đối với mỗi loại sẽ có thêm những tham số được thêm vào. 

**Video devices**
```sh
    <video>
      <model type='qxl' ram='65536' vram='65536' vgamem='16384' heads='1'/>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x02' function='0x0'/>
    </video>
```
- `model`  : Tham số bắt buộc là "type", các giá trị có thể lựa chọn là  "vga", "cirrus", "vmvga", "xen", "vbox", "qxl", "virtio" và "gop", tùy thuộc vào hypervisor.
- `heads` : số lượng màn hình
- `ram` và `vram` chỉ ra kích thước của primary và secondary bar
  
**Guest interface**

- serial port:
```sh
    <serial type='pty'>
      <target port='0'/>
    </serial>
```
- console:
Nếu không có `target type` được chọn , mặc định trong KVM sẽ sử dụng `serial`.
```sh
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
```

**Channel**

Kết nối riêng giữa host và quest OS
```sh
 <channel type='unix'>
    <source mode='bind' path='/tmp/guestfwd'/>
    <target type='guestfwd' address='10.0.2.1' port='4600'/>
  </channel>

  <!-- KVM virtio channel -->
  <channel type='pty'>
    <target type='virtio' name='arbitrary.virtio.serial.port.name'/>
  </channel>
```
Tùy thuộc vào thẻ \<target> mà các \<channel> có các chức năng khác nhau:
- `guestfwd`: TCP traffic gửi bới Quest OS tới 1 IP /Port sẽ forward vào channel của host
- `virtio`: Paravirtualized virtio channel. Với qemu, nếu tên là "org.qemu.guest_agent.0", thì libvirt có thể tương tác với quest agent được cài đặt trong quest OS.
- `xen`
- `spicevmc`: Paravirtualized SPICE channel.

**Sound devices**
```sh
    <sound model='ich6'>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x04' function='0x0'/>
    </sound>
```
- `sound` : tham số bắt buộc là `model`, các giá trị có thể chọn : 'es1370', 'sb16', 'ac97', 'ich6' và 'usb'

**Memory balloon device**
```sh
    <memballoon model='virtio'>
      <address type='pci' domain='0x0000' bus='0x00' slot='0x07' function='0x0'/>
    </memballoon>
```
- Được thêm tự động, mặc định với KVM, `model` sẽ là `virtio`


### 2. Hướng dẫn tạo máy ảo bằng file XML

**Bước 1: Chuẩn bị file xml**
- Tạo file XML VM1.xml với nội dung dưới:

``` sh
<domain type='kvm'>
  <name>phuc</name>
  <memory unit='MB'>1024</memory>
  <currentMemory unit='MB'>1024</currentMemory>
  <uuid>dc985106-cfd8-11e8-af56-8f2ed6092233</uuid>
  <vcpu>1</vcpu>
  <os>
    <type>hvm</type>
    <boot dev='cdrom'/>
  </os>
  <features>
    <acpi/>
  </features>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>destroy</on_crash>
  <devices>
    <emulator>/usr/bin/kvm</emulator>
    <disk type="file" device="disk">
      <driver name="qemu" type="raw"/>
      <source file="/var/lib/libvirt/images/phuc.img"/>
      <target dev="vda" bus="virtio"/>
      <address type="pci" domain="0x0000" bus="0x00" slot="0x04" function="0x0"/>
    </disk>
    <disk type="file" device="cdrom">
      <driver name="qemu" type="raw"/>
      <source file="/var/lib/libvirt/images/CentOS-6.9-x86_64-minimal.iso"/>
      <target dev="hdc" bus="ide"/>
      <readonly/>
      <address type="drive" controller="0" bus="1" target="0" unit="0"/>
    </disk>
    <interface type='bridge'>
      <source bridge='br0'/>    
    </interface>
    <controller type="ide" index="0">
      <address type="pci" domain="0x0000" bus="0x00" slot="0x01" function="0x1"/>
    </controller>
    <input type='mouse' bus='ps2'/>
    <graphics type='vnc' port='-1' autoport="yes" listen='0.0.0.0'/>
    <console type='pty'>
      <target port='0'/>
    </console>
  </devices>
</domain>
```

- file domain xml phía trên sẽ tạo ra máy ảo với những thông số sau:
    - 1 GB RAM, 1 vCPU, 1 ổ đĩa
    - Đường dẫn tới ổ đĩa: `/var/lib/libvirt/images/phuc.img`
    - Máy ảo được boot từ CDROM
    - Sử dụng Linux Bridge br0
  
- Đối với mã uuid, các bạn có thể download package `uuid` về rồi sử dụng câu lệnh `uuid` để generate đoạn mã uuid:
```sh
root@kvm:~# uuid
dc985106-cfd8-11e8-af56-8f2ed6092233
```

- Ngoài ra, bạn cũng có thể tạo ra file xml bằng việc dump từ một máy ảo đang chạy bằng câu lệnh `virsh dumpxml vm01 > vm02.xml`

**Bước 2: Tạo ổ đĩa**

- Dùng câu lệnh `qemu-img create -f raw /var/lib/libvirt/images/phuc.img 10G` để tạo ổ đĩa có dung lượng 10GB với định dạng raw.
```sh
root@kvm:~# qemu-img create -f raw /var/lib/libvirt/images/phuc.img 10G
Formatting '/var/lib/libvirt/images/phuc.img', fmt=raw size=10737418240
```
**Bước 3: Khởi tạo máy ảo**

- Dùng câu lệnh `virsh create VM1.xml` để khởi tạo máy ảo

Sử dụng `virt-manager` để quản lý

## 2.10 Tìm hiểu một số lệnh cơ bản với Virsh

### Một số lệnh cơ bản thao tác với máy ảo

#### 1, Bật máy ảo

+ Start 

```sh
virsh start <name_máy_ảo>
```

+ Start và mở console

```sh
virsh start --console
```

#### 2, Tắt máy ảo

```sh
virsh shutdown <name_máy_ảo>

or

virsh destroy <name_máy_ảo>
```

#### 3, Auto bật máy ảo

```sh
+enable

virsh autostart <name_máy_ảo>

+disable

virsh autostart --disable <name_máy_ảo>
```
#### 4, List tất cả máy ảo

```sh
virsh list --all
```

#### 5, 	Chuyển chế độ console GuestOS <-> HostOS

Hệ điều hành chủ (host operating system): là hệ điều hành chạy trên máy chủ.

Hệ điều hành khách (guest operating system): là hệ điều hành chạy trên một VM

#### 6, Dump file xml máy ảo

```sh
virsh dumpxml <name_máy_ảo>
```

#### 7, Reboot máy ảo

```sh
virsh reboot <name_máy_ảo>

or

virsh reset <name_máy_ảo>
```

#### 8, Hiển thị thông tin về cpu

```sh
virsh vcpuinfo <name_máy_ảo>
```

#### 9, Suppen máy ảo

```sh
virsh suspend <name_máy_ảo>
```

#### 10, Cho máy ảo tiếp tục hoạt động

```sh
virsh resume <name_máy_ảo>
```

#### 11, Hiển thị thông tin io disk

```sh
virsh blkiotune <name_máy_ảo>
```

#### 12, Hiển thị cpu statistic

```sh
virsh cpu-stats <name_máy_ảo>
```

### Lệnh giám sát một số thông tin máy ảo

- Thông tin chung của máy ảo

```sh
virsh dominfo <name_máy_ảo>
```

- Thông tin về disk máy ảo

```sh
virsh domblklist <name_máy_ảo>
```

- Thông tin I/O disk

```sh
virsh domblkstat  <name_máy_ảo>
```

- Thông tin về interface

```sh
virsh domcontrol <name_máy_ảo>

virsh domif-getlink <name_máy_ảo>
```

- List all interface máy ảo

```sh
virsh domiflist <name_máy_ảo>
```

- Hiển thị thông tin về RAM máy ảo

```sh
virsh dommemstat <name_máy_ảo>
```

- Hiển thị thông tin trạng thái máy ảo

```sh
virsh domstate <name_máy_ảo>
```

### Hiển thị thông tin về node KVM

- Hiển thị thông tin về dung lượng node

```sh
virsh capabilities
```
- Hiển thị ram free

```sh
virsh freecell
```

- Hiển thị hostname

```sh
virsh hostname
```

- Hiển thị các tham số của RAM

```sh
virsh node-memory-tune
```

- Hiển thị thông tin CPU

```sh
virsh nodecpumap
```

- Hiển thị thông tin CPU

```sh
virsh nodecpustats
```

- Hiển thị thông tin chung của node

```sh
virsh nodeinfo
```

- Hiển thị thông tin về RAM 

```sh
virsh nodememstats
```

- Hiển thị version ảo hóa của VM

```sh
virsh version
```