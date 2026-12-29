# 1. Các tính năng của KVM đối với VM

Trong mô hình LAB này, VMware Workstation trên Windows chạy Ubuntu Desktop 24.04. Ubuntu đóng vai trò KVM Host. Máy ảo được tạo bên trong Ubuntu có tên VM01. Vì vậy, khi tạm dừng VM01 bằng Virt-manager, Ubuntu Host vẫn chạy và có thể quản lý các VM khác.

Các tính năng quản trị máy ảo được cung cấp bởi nhiều thành phần phối hợp với nhau.

| Thành phần | Vai trò |
|---|---|
| KVM | Thành phần trong Linux Kernel cho phép thực thi vCPU của máy ảo bằng công nghệ ảo hóa phần cứng như AMD-V. |
| QEMU | Tạo mô hình máy tính ảo, cung cấp thiết bị ảo, xử lý I/O và sử dụng KVM để tăng tốc thực thi. |
| libvirt | Cung cấp API quản lý vòng đời máy ảo, cấu hình, mạng và lưu trữ. Trong libvirt, một máy ảo được gọi là domain. |
| virsh và Virt-manager | Cho phép người quản trị thao tác với libvirt bằng dòng lệnh hoặc giao diện đồ họa. |

Để hiểu tác động của từng thao tác, cần phân biệt ba loại thông tin của VM01.

| Loại thông tin | Ví dụ | Khi tắt VM bình thường |
|---|---|---|
| Cấu hình lâu dài | Tên, UUID, số vCPU, dung lượng RAM, đường dẫn đĩa, địa chỉ MAC | Được giữ lại nếu VM đã đăng ký lâu dài với libvirt. |
| Trạng thái đang chạy | Nội dung RAM, thanh ghi vCPU, trạng thái thiết bị | Kết thúc cùng phiên chạy nếu không lưu trạng thái riêng. |
| Dữ liệu trên đĩa | Hệ điều hành, ứng dụng, tệp người dùng đã ghi xuống đĩa | Vẫn còn trên đĩa ảo. |


## 1.1. Tạo máy ảo (Create)

Tạo VM gồm xác định phần cứng ảo, chuẩn bị ổ đĩa, kết nối mạng và cung cấp nguồn khởi động. Người quản trị có thể cài hệ điều hành mới từ ISO hoặc sử dụng một ổ đĩa đã có hệ điều hành.

Ví dụ, VM01 được cấp 2 vCPU, 4 GiB RAM, một ổ đĩa QCOW2 dung lượng 40 GiB và một card mạng VirtIO kết nối vào mạng NAT. Trong quá trình cài đặt, máy ảo khởi động từ ISO Ubuntu. Sau khi cài xong, VM01 khởi động từ đĩa QCOW2.

Libvirt cho phép đăng ký cấu hình VM trước khi bật máy. Một VM đã xuất hiện trong danh sách quản lý vẫn có thể chưa có hệ điều hành.


## 1.2. Khởi động và tắt máy ảo (Start, Shutdown)

Khi bật VM01, libvirt đọc cấu hình, chuẩn bị thiết bị và khởi chạy tiến trình QEMU. QEMU sử dụng KVM để thực thi vCPU. Khi tắt máy bình thường, hệ điều hành khách đóng ứng dụng, ghi dữ liệu còn chờ xuống đĩa và kết thúc phiên làm việc.

| Thao tác | Cơ chế | Trường hợp sử dụng |
|---|---|---|
| Start | Bật máy ảo đang tắt. | Khởi động VM01 để sử dụng. |
| Shutdown | Gửi yêu cầu tắt máy đến hệ điều hành khách. | Tắt máy trước khi bảo trì hoặc sao lưu lạnh. |
| Reboot | Yêu cầu hệ điều hành khách khởi động lại. | Áp dụng bản cập nhật kernel. |
| Destroy | Buộc VM ngừng chạy ngay, tương tự cắt nguồn. | Xử lý khi VM treo và không thể tắt mềm. |

Shutdown cần hệ điều hành khách phản hồi. Việc gửi lệnh thành công chưa chứng minh máy đã tắt. Destroy có thể làm mất dữ liệu chưa ghi hoặc gây lỗi hệ thống tệp.

## 1.3. Tạm dừng và tiếp tục máy ảo (Suspend, Resume)

Suspend dừng việc thực thi vCPU và giữ trạng thái máy ảo trong bộ nhớ của host. Resume cho phép vCPU tiếp tục thực thi từ thời điểm bị tạm dừng. VM vẫn chiếm RAM trong thời gian này.

Ví dụ, khi VM01 đang chạy một chương trình đếm số, người quản trị tạm dừng VM trong 30 giây. Chương trình ngừng thực thi trong khoảng thời gian đó. Các máy khác vẫn hoạt động nên kết nối đến VM01 có thể hết thời gian chờ.

## 1.4. Chỉnh sửa cấu hình máy ảo (Edit)

Người quản trị có thể thay đổi vCPU, RAM, ổ đĩa, card mạng và các thiết bị khác của VM. Thời điểm thay đổi có hiệu lực phụ thuộc vào phạm vi áp dụng và khả năng hỗ trợ của thiết bị, QEMU và hệ điều hành khách.

| Phạm vi | Tác động |
|---|---|
| Live | Thay đổi phiên đang chạy. Nếu chỉ áp dụng Live, thay đổi có thể mất sau khi tắt rồi bật lại VM. |
| Config | Thay đổi cấu hình lâu dài cho lần bật máy tiếp theo. |
| Live và Config | Áp dụng cho phiên hiện tại và lưu lại cho lần bật sau nếu thao tác hỗ trợ cả hai. |

Ví dụ, để nâng VM01 từ 2 lên 4 vCPU, cách đơn giản trong LAB là tắt hẳn máy, sửa cấu hình lâu dài rồi bật lại. Việc tăng số vCPU không đồng nghĩa với việc dành riêng từng ấy lõi vật lý cho VM01.


## 1.5. Xóa máy ảo (Delete)

Xóa VM có thể bao gồm nhiều thao tác độc lập. Cần xác định rõ thành phần nào phải giữ lại trước khi thực hiện.

| Thao tác | Kết quả đối với VM01 |
|---|---|
| Dừng máy bằng destroy | Phiên chạy kết thúc. Định nghĩa lâu dài và đĩa vẫn còn. |
| Bỏ đăng ký bằng undefine khi máy đã tắt | VM01 biến mất khỏi danh sách quản lý. Mặc định đĩa vẫn còn nếu không yêu cầu xóa storage. |
| Xóa volume chứa ổ đĩa | Dữ liệu trên volume bị xóa. Chỉ còn XML sẽ không đủ để phục hồi hệ điều hành và dữ liệu. |

Trước khi xóa, cần kiểm tra các ổ đĩa, snapshot, NVRAM nếu dùng UEFI và các bản clone có thể phụ thuộc vào đĩa gốc. Xóa một đĩa nền có thể khiến nhiều VM không khởi động được.

## 1.6. Sao lưu máy ảo (Backup)

Sao lưu tạo bản dữ liệu có thể dùng để phục hồi khi VM hoặc thiết bị lưu trữ gặp sự cố. Một bản sao lưu đầy đủ cần xác định rõ phạm vi dữ liệu và thời điểm sao lưu.

| Phương pháp | Cách thực hiện | Điểm cần lưu ý |
|---|---|---|
| Sao lưu lạnh | Tắt VM hoàn toàn rồi sao lưu cấu hình và các đĩa. | Dễ kiểm soát tính nhất quán, có thời gian gián đoạn. |
| Sao lưu nóng | Dùng cơ chế sao lưu trực tuyến của libvirt và QEMU khi VM đang chạy. | Cần phối hợp với hệ điều hành và ứng dụng nếu yêu cầu dữ liệu nhất quán ở cấp ứng dụng. |

Với VM01, cần lưu XML và nội dung đĩa tại cùng mốc. Nếu đĩa có nhiều lớp, phải lưu đủ các lớp phụ thuộc hoặc tạo bản đĩa độc lập chứa dữ liệu hiện hành. Với VM dùng UEFI, TPM ảo hoặc mã hóa, cần chuẩn bị thêm trạng thái và khóa tương ứng.

Trong mô hình VMware, hai thư mục khác nhau bên trong Ubuntu Host có thể vẫn nằm trên cùng một ổ đĩa ảo VMware. Để bảo vệ trước sự cố mất ổ đĩa đó, cần lưu thêm bản sao ở nơi độc lập.

## 1.7. Khôi phục máy ảo (Restore)

Khôi phục đưa VM trở lại trạng thái sử dụng được sau sự cố. Cách thực hiện phụ thuộc vào thành phần bị mất hoặc hỏng.

| Tình huống | Hướng xử lý |
|---|---|
| VM bị treo nhưng đĩa còn tốt | Kiểm tra trạng thái và log, thử tắt mềm hoặc khởi động lại. |
| Mất định nghĩa VM, đĩa còn nguyên | Đăng ký lại XML và kiểm tra đúng đường dẫn đĩa, firmware, mạng. |
| Đĩa bị mất hoặc hỏng | Phục hồi đĩa từ bản sao lưu sang vị trí mới rồi gắn vào VM. |
| KVM Host gặp sự cố | Chuẩn bị host tương thích, cô lập host cũ và phục hồi VM trên host thay thế. |

Trong virsh, lệnh restore có nghĩa cụ thể là nạp lại trạng thái đã lưu bằng save. Trạng thái này gồm bộ nhớ và thiết bị, cần đi kèm các đĩa ở trạng thái phù hợp. Một tệp QCOW2 thông thường không thể đưa trực tiếp vào lệnh restore.

## 1.8. Sao chép máy ảo (Clone)

Clone tạo một VM mới dựa trên cấu hình và dữ liệu của VM nguồn. Ví dụ, từ VM01 đã cài Ubuntu và các công cụ mạng, có thể tạo VM02 để kiểm tra kết nối giữa hai máy.

| Tiêu chí | Full Clone | Linked Clone |
|---|---|---|
| Cách lưu dữ liệu | Sao chép nội dung đĩa thành bản độc lập. | Dùng đĩa nền chung và một lớp ghi riêng cho mỗi bản sao. |
| Dung lượng ban đầu | Phụ thuộc lượng dữ liệu cần sao chép và cách cấp phát. | Thường nhỏ vì chủ yếu lưu phần thay đổi. |
| Phụ thuộc đĩa nền | Bản sao có thể hoạt động độc lập. | Phải duy trì đĩa nền nguyên vẹn và đúng đường dẫn. |
| Ứng dụng | Tạo VM cần sử dụng lâu dài hoặc di chuyển riêng. | Tạo nhiều VM thử nghiệm từ cùng một mẫu. |

VM02 cần tên, UUID và MAC riêng. Bên trong hệ điều hành khách, cần kiểm tra hostname, IP tĩnh, machine-id và khóa SSH vì các thông tin này có thể được sao chép theo đĩa.

## 1.9. Chụp và khôi phục trạng thái máy ảo (Snapshot, Revert)

Snapshot ghi nhận một mốc trạng thái để có thể quay lại bằng thao tác Revert. Tùy cấu hình, snapshot có thể lưu trạng thái đĩa hoặc gồm cả bộ nhớ và trạng thái thiết bị của VM đang chạy.

| Loại snapshot | Cơ chế lưu trữ |
|---|---|
| Internal Snapshot | Lưu mốc bên trong tệp QCOW2. Các trạng thái có thể dùng chung những khối dữ liệu chưa thay đổi. |
| External Snapshot | Giữ lớp đĩa tại mốc chụp và chuyển các lần ghi mới sang một tệp overlay. Khi đọc, nếu dữ liệu chưa có ở lớp trên, QEMU tìm ở lớp bên dưới. |

Ví dụ kiểm chứng trên VM01 sử dụng một ổ đĩa QCOW2, chụp snapshot nội bộ khi máy đã tắt.

| Bước | Thao tác | Kết quả cần quan sát |
|---|---|---|
| 1 | Tạo tệp /var/tmp/kiemtra.txt chứa nội dung A, sau đó tắt VM01. | Nội dung A đã được ghi xuống đĩa. |
| 2 | Tạo snapshot có tên S0. | S0 xuất hiện trong danh sách snapshot. |
| 3 | Bật VM01, sửa nội dung thành B, đọc lại và tắt máy. | Tệp hiện chứa B. |
| 4 | Revert về S0 rồi bật VM01. | Tệp trở lại nội dung A. |

Khi quay về S0, các thay đổi sau mốc này có thể mất khỏi trạng thái hiện hành. Chỉ thử trên dữ liệu có thể bỏ. Nếu tệp QCOW2 chứa cả đĩa và snapshot nội bộ bị mất, cả hai đều có thể mất theo. Vì vậy, vẫn cần sao lưu độc lập.

## 1.10. Di chuyển máy ảo (Migration)

Migration chuyển một VM từ host nguồn sang host đích để bảo trì, phân bổ lại tài nguyên hoặc thay đổi hạ tầng. Trong LAB, có thể dựng thêm Ubuntu KVM Host 02 trên VMware để nhận VM01 từ KVM Host 01.

| Tiêu chí | Cold Migration | Live Migration |
|---|---|---|
| Trạng thái VM | Tắt máy trước khi chuyển. | VM tiếp tục chạy trong phần lớn quá trình chuyển. |
| Dữ liệu cần xử lý | Cấu hình, đĩa và trạng thái lưu trữ liên quan. | Thêm RAM, trạng thái vCPU và thiết bị đang hoạt động. |
| Thời gian gián đoạn | Từ khi tắt ở nguồn tới khi dịch vụ hoạt động ở đích. | Thường ngắn hơn, vẫn có thể gián đoạn khi chuyển quyền thực thi. |

Với Live Migration theo cơ chế pre-copy, QEMU sao chép các trang RAM sang host đích trong lúc VM tiếp tục chạy. Những trang bị ghi lại được chuyển tiếp ở các vòng sau. Ở bước cuối, VM tạm dừng ngắn để chuyển phần trạng thái còn lại rồi tiếp tục chạy trên host đích.

Nếu hai host dùng chung storage, host đích có thể truy cập đĩa hiện có. Nếu dùng storage riêng, cần chuyển dữ liệu đĩa hoặc đồng bộ trước. Hai host cũng phải có CPU, thiết bị và mạng tương thích. Hai mạng NAT trùng tên trên hai host không đảm bảo phiên kết nối đang mở được duy trì.

# 2. Các option khi tạo VM (CPU, Memory, Disk, NIC)

Khi tạo máy ảo, người quản trị cần quyết định VM được sử dụng bao nhiêu tài nguyên, hệ điều hành khách nhìn thấy loại phần cứng nào và các thiết bị ảo kết nối tới đâu trên host. Ví dụ, hai VM cùng có một card mạng VirtIO vẫn có thể nằm trên hai mạng khác nhau vì chúng dùng hai nguồn mạng khác nhau

Trong LAB này, Windows chạy VMware Workstation. Máy Ubuntu Desktop 24.04 trong VMware đóng vai trò KVM Host. VM01 là máy ảo tạo bên trong Ubuntu bằng libvirt và QEMU/KVM. Vì vậy, khi cấu hình VM01, cần căn cứ vào tài nguyên Ubuntu Host nhìn thấy

| Thành phần | Cấu hình đề xuất cho VM01 | Lý do lựa chọn |
|---|---|---|
| CPU | 2 vCPU, 1 socket, 2 core, 1 thread mỗi core, host-model | Đủ để thực hành các thao tác quản trị cơ bản và dễ đối chiếu topology |
| Memory | 4096 MiB, tương đương 4 GiB | Mức khởi đầu cho Ubuntu Desktop, có thể tăng nếu guest thường xuyên dùng swap |
| Disk | 40 GiB, QCOW2, bus VirtIO | Dùng để cài hệ điều hành, thực hành snapshot nội bộ và clone |
| NIC | Một card VirtIO, mạng default ở chế độ NAT | Thuận tiện cài gói và kiểm tra DHCP nếu mạng default đang hoạt động và có cấu hình NAT |
| Firmware và chipset | BIOS, Q35 | Cấu hình mẫu cho Ubuntu x86_64, đơn giản hóa bài sao lưu và snapshot đầu tiên |
| Nguồn cài đặt | ISO Ubuntu Desktop 24.04 amd64 | Khởi động trình cài đặt, sau đó chuyển sang đĩa hệ thống |


## 2.1. CPU

### 2.1.1. vCPU

vCPU (Virtual Central Processing Unit) là bộ xử lý logic mà hệ điều hành khách sử dụng để chạy các tác vụ. Trong mô hình QEMU/KVM thông thường, mỗi vCPU tương ứng với một luồng thực thi do bộ lập lịch của Linux Host phân phối thời gian CPU

Giả sử VMware cấp cho Ubuntu Host 6 CPU logic. Nếu VM01 và VM02 mỗi máy được cấp 2 vCPU, cả hai có tổng cộng 4 vCPU có thể thực thi. Ubuntu Host vẫn phải xử lý các tác vụ của chính nó, QEMU và I/O. Sáu CPU logic của Ubuntu cũng chịu sự điều phối của VMware trên Windows

| Tùy chọn | Ý nghĩa | Ví dụ |
|---|---|---|
| Current allocation | Số vCPU hiện được cấp cho VM | 2 vCPU khi khởi động |
| Maximum allocation | Giới hạn số vCPU theo cấu hình VM | Có thể đặt tối đa 4 để dự kiến tăng sau này nếu nền tảng hỗ trợ |
| CPU model | Tập đặc điểm và tập lệnh CPU mà guest có thể sử dụng | host-model |
| Topology | Cách tổ chức vCPU thành socket, core và thread trong guest | 1 socket × 2 core × 1 thread |
| CPU pinning | Giới hạn các CPU logic của host mà từng vCPU được phép chạy trên đó | vCPU 0 chạy trên CPU logic 2 của Ubuntu Host |

Có thể cấp tổng số vCPU của các VM lớn hơn số CPU logic host nhìn thấy. Cách này gọi là CPU overcommit. Khi nhiều VM cùng tải nặng, các luồng phải chờ đến lượt thực thi. Vì vậy, tăng số vCPU không phải lúc nào cũng giúp chương trình chạy nhanh hơn

### 2.1.2. CPU Model

CPU Model quyết định guest nhìn thấy những tính năng nào của CPU, ví dụ các tập lệnh SSE hoặc AVX. Đây là lựa chọn cần xem xét trước khi di chuyển VM giữa hai host

| Chế độ | Cơ chế | Khi nên dùng |
|---|---|---|
| host-model | Libvirt chọn một model gần CPU mà host cung cấp và điều chỉnh các tính năng thích hợp | LAB thông thường. Vẫn cần kiểm tra host đích trước khi migrate |
| host-passthrough | Chuyển tiếp đặc điểm CPU sát với những gì host cung cấp và KVM có thể hỗ trợ | Khi cần tính năng CPU cụ thể và ít di chuyển VM giữa các host khác nhau |
| custom | Người quản trị chọn model có tên cụ thể và có thể yêu cầu hoặc loại bỏ một số tính năng | Khi cần thống nhất tập tính năng CPU chung cho nhiều host |


### 2.1.3. CPU Topology

| Thành phần | Ý nghĩa trong VM |
|---|---|
| Socket | Một bộ xử lý được mô phỏng như một gói CPU riêng |
| Core | Một lõi thuộc socket |
| Thread | Một luồng xử lý logic trên mỗi lõi |

Với cấu hình cơ bản không chia thêm die hoặc cluster, số vCPU tối đa bằng số socket × số core trên mỗi socket × số thread trên mỗi core

| Socket | Core/socket | Thread/core | Tổng vCPU | Cách guest nhìn thấy CPU |
|---|---|---|---|---|
| 1 | 2 | 1 | 2 | Một socket có hai lõi |
| 1 | 4 | 1 | 4 | Một socket có bốn lõi |
| 2 | 2 | 1 | 4 | Hai socket, mỗi socket hai lõi |
| 1 | 2 | 2 | 4 | Hai lõi, mỗi lõi có hai luồng logic |

Ba ví dụ cuối có cùng số vCPU nhưng topology khác nhau. Hệ điều hành khách và phần mềm cấp phép theo socket có thể xử lý các cấu hình này khác nhau. Khai báo hai thread mỗi core cũng không tự ghim chúng vào hai luồng SMT của cùng một lõi vật lý


~~~xml
<vcpu placement='static'>2</vcpu>
<cpu mode='host-model'>
  <topology sockets='1' cores='2' threads='1'/>
</cpu>
~~~

### 2.1.4. CPU Pinning

Khi chưa ghim CPU, Linux có thể chuyển luồng vCPU giữa các CPU logic được phép sử dụng. CPU pinning giới hạn tập CPU được phép cho từng vCPU. Kỹ thuật này có thể giúp ổn định độ trễ nếu đã đo và xác định được nguyên nhân liên quan đến lập lịch

Ví dụ bổ sung dưới domain, chỉ dùng khi Ubuntu Host có CPU logic 2 và 3 đang hoạt động

~~~xml
<cputune>
  <vcpupin vcpu='0' cpuset='2'/>
  <vcpupin vcpu='1' cpuset='3'/>
</cputune>
~~~

Trong ví dụ, vCPU 0 chỉ được chạy trên CPU logic 2 và vCPU 1 chỉ được chạy trên CPU logic 3. Các tiến trình khác vẫn có thể chạy trên hai CPU này. Việc ghim cũng chỉ có hiệu lực trong Ubuntu Host. VMware tiếp tục quyết định cách thực thi trên CPU vật lý. LAB cơ bản nên để Linux tự lập lịch


## 2.2. Memory

### 2.2.1. Current Memory và Maximum Memory

RAM được cấu hình cho VM là dung lượng bộ nhớ mà nền tảng ảo hóa cung cấp cho hệ điều hành khách. Cần phân biệt cấu hình của VM, bộ nhớ guest sử dụng và RAM thực tế mà tiến trình QEMU đang chiếm trên host

| Trường cấu hình | Ý nghĩa |
|---|---|
| Maximum allocation | Mức bộ nhớ cấu hình cho VM, thường tương ứng phần tử memory |
| Current allocation | Mức bộ nhớ hiện hành được yêu cầu cho guest, tương ứng currentMemory |
| maxMemory trong XML | Giới hạn riêng phục vụ việc bổ sung bộ nhớ khi VM đang chạy bằng cơ chế memory hotplug nếu được hỗ trợ |

Trong Virt-manager, mở Memory. Với VM01, đặt Current allocation và Maximum allocation cùng bằng 4096 MiB để có cấu hình khởi đầu dễ kiểm tra

~~~xml
<memory unit='MiB'>4096</memory>
<currentMemory unit='MiB'>4096</currentMemory>
~~~

Nếu đặt memory bằng 6144 MiB và currentMemory bằng 4096 MiB, mức hiện hành yêu cầu là 4 GiB trong cấu hình 6 GiB. Khả năng điều chỉnh khi VM đang chạy phụ thuộc vào thiết bị ảo và trình điều khiển phía guest

### 2.2.2. Memory Ballooning

Memory Ballooning cho phép host thu hồi một phần RAM từ guest và trả lại khi cần thông qua thiết bị balloon cùng trình điều khiển trong guest

| Giai đoạn | Hoạt động |
|---|---|
| Inflate | Trình điều khiển trong guest giữ lại các trang nhớ và báo cho hypervisor để host có thể thu hồi phần RAM tương ứng. Guest còn ít RAM sử dụng hơn |
| Deflate | Trình điều khiển giải phóng các trang đã giữ, cho phép guest sử dụng lại bộ nhớ |

Ví dụ thiết bị balloon nằm bên trong phần devices của XML

~~~xml
<memballoon model='virtio'/>
~~~

Sự hiện diện của thiết bị balloon không bảo đảm có một chính sách tự cân bằng RAM giữa các VM. Nếu yêu cầu thu hồi quá nhiều, guest có thể phải dùng swap hoặc dừng tiến trình vì thiếu bộ nhớ

Nếu Ubuntu Host được cấp 12 GiB và hai VM mỗi máy cấu hình 4 GiB, phép trừ đơn giản còn 4 GiB cho host. Phần này còn phải đáp ứng nhu cầu của Ubuntu Desktop, QEMU, cache và các tiến trình khác. Nên kiểm tra cột available trước khi bật đồng thời cả hai VM

## 2.3. Disk

### 2.3.1. Storage Pool và Storage Volume

Storage Pool là vùng lưu trữ mà libvirt quản lý. Storage Volume là một đơn vị lưu trữ bên trong pool. Khi tạo VM01, người quản trị chọn volume có sẵn hoặc yêu cầu tạo một volume mới

| Thành phần | Ví dụ trong LAB | Chức năng |
|---|---|---|
| Storage Pool | default | Tên pool trong libvirt |
| Đường dẫn pool dạng thư mục | /var/lib/libvirt/images/ | Nơi host lưu các tệp ảnh đĩa nếu pool được cấu hình tại đây |
| Storage Volume | VM01.qcow2 | Tệp chứa dữ liệu đĩa hệ thống của VM01 |
| Target device | vda | Tên đĩa đích thường gặp trong Linux Guest khi dùng virtio-blk |

Ngoài pool dạng thư mục, libvirt có thể quản lý các backend như LVM hoặc lưu trữ mạng. Một volume có thể là thiết bị khối thay vì tệp. Cần kiểm tra đường dẫn thực tế bằng pool-dumpxml và domblklist

### 2.3.2. Disk Size, RAW, QCOW2 và ISO

Disk Size là dung lượng logic mà guest nhìn thấy. Với đĩa 40 GiB, guest có thể chia phân vùng trong phạm vi đó. Phần dung lượng host đã cấp phát phụ thuộc định dạng, cách tạo đĩa và dữ liệu đã ghi

| Tiêu chí | RAW | QCOW2 | ISO |
|---|---|---|---|
| Cấu trúc | Dữ liệu đĩa tại các vị trí tương ứng, không có lớp metadata QCOW2 | Có metadata quản lý ánh xạ khối, copy-on-write và các tính năng ảnh đĩa | Ảnh nội dung đĩa quang, thường chứa bộ cài hoặc môi trường Live |
| Vai trò trong LAB | Đĩa dữ liệu hoặc đĩa hệ thống để so sánh | Đĩa cài Ubuntu của VM01 | Nguồn cài Ubuntu gắn qua CD-ROM ảo |
| Ghi dữ liệu khi sử dụng | Đọc và ghi nếu được phép | Đọc và ghi nếu được phép | Thường được gắn chỉ đọc |
| Snapshot | Có thể thực hiện ở tầng storage hoặc dùng overlay bên ngoài | Hỗ trợ snapshot nội bộ và có thể làm lớp ghi cho snapshot ngoài | Thường tháo sau khi cài xong |

Ví dụ, khi khởi động trình cài Ubuntu, guest đọc bộ cài từ ISO và ghi hệ điều hành vào VM01.qcow2. Sau khi cài, tháo ISO rồi khởi động lại. Nếu guest vẫn vào được Ubuntu thì hệ điều hành đã nằm trên đĩa hệ thống


### 2.3.5. Disk Bus

Disk Bus quyết định giao diện mà hệ điều hành khách sử dụng để giao tiếp với đĩa. Trong Virt-manager, mở thiết bị Disk và xem mục Disk bus. Định dạng QCOW2 được xử lý phía host, còn trình điều khiển trong guest phụ thuộc vào bus và controller

| Bus | Cơ chế | Tên thường gặp trong Linux | Trường hợp sử dụng |
|---|---|---|---|
| IDE | Mô phỏng giao tiếp đĩa đời cũ | Tùy driver | Hệ điều hành cũ trên máy ảo hỗ trợ IDE. Q35 thường dùng SATA |
| SATA | Mô phỏng bộ điều khiển AHCI | /dev/sda | Tương thích rộng, dùng được cho đĩa hoặc CD-ROM nếu cấu hình phù hợp |
| SCSI | Kết nối qua bộ điều khiển SCSI | /dev/sda | Có thể chọn controller virtio-scsi khi cần quản lý nhiều thiết bị |
| VirtIO | Dùng giao diện virtio-blk với driver tối ưu cho ảo hóa | /dev/vda | Lựa chọn cho đĩa hệ thống Ubuntu trong LAB |

SCSI là loại bus, còn virtio-scsi là một lựa chọn controller. Đổi bus của đĩa khởi động có thể làm guest không tìm thấy đĩa nếu thiếu driver trong initramfs hoặc hệ thống tham chiếu trực tiếp tên thiết bị cũ

### 2.3.6. Cache Mode và I/O Mode

Cache Mode quyết định QEMU sử dụng bộ nhớ đệm phía host và xử lý xác nhận ghi như thế nào. I/O Mode quyết định cơ chế QEMU dùng để gửi và xử lý yêu cầu đọc ghi

| Cache Mode | Cơ chế và lưu ý |
|---|---|
| default | Dùng chính sách mặc định của nền tảng. Phù hợp để bắt đầu LAB khi chưa có yêu cầu hiệu năng cụ thể |
| none | Bỏ qua page cache của host cho dữ liệu bằng direct I/O khi backend hỗ trợ. Guest và thiết bị lưu trữ vẫn có thể có cache |
| writeback | Có thể báo hoàn tất ghi khi dữ liệu còn trong cache. Guest cần gửi flush đúng lúc để yêu cầu lưu bền vững |
| writethrough | Dùng cache phía host nhưng chờ việc ghi đồng bộ hoàn tất trước khi xác nhận |
| directsync | Kết hợp direct I/O với ghi đồng bộ |
| unsafe | Có thể bỏ qua yêu cầu flush của guest, làm tăng nguy cơ mất dữ liệu khi có sự cố. Tránh dùng cho VM chứa dữ liệu cần giữ |

| I/O Mode | Cách xử lý |
|---|---|
| threads | QEMU dùng nhóm luồng để xử lý yêu cầu I/O |
| native | Dùng Linux native AIO, thường cần direct I/O và backend phù hợp |
| io_uring | Sử dụng giao diện I/O bất đồng bộ io_uring của Linux nếu phiên bản và môi trường cho phép |

Với VM01, giữ mặc định khi cài lần đầu. Nếu so sánh hiệu năng RAW và QCOW2 sau này, giữ cố định bus, chế độ cache, I/O Mode, dung lượng, kiểu cấp phát và tải thử. Thay đổi nhiều yếu tố cùng lúc sẽ khiến kết quả khó giải thích

## 2.4. NIC
### 2.4.1. Network Source

Trong Virt-manager, mở NIC → Network source. Với kiểu Virtual network, VM tham chiếu tên mạng do libvirt quản lý. Với kiểu Bridge device, VM kết nối trực tiếp vào bridge đã có trên Ubuntu Host

| Chế độ | Nguồn mẫu | DHCP thường do ai cung cấp? | Khả năng kết nối |
|---|---|---|---|
| NAT | Virtual network default có forward mode nat | dnsmasq do libvirt khởi chạy nếu có dải DHCP | Guest đi ra ngoài qua cơ chế định tuyến và dịch địa chỉ trên KVM Host |
| Bridged | Bridge device br0 có cổng nối mạng ngoài | Máy chủ DHCP của mạng lớp 2 mà br0 nối vào, nếu có | Guest tham gia cùng miền Ethernet với mạng phía ngoài bridge |
| Isolated | Virtual network lab-iso không có forward | dnsmasq nếu mạng có cấu hình DHCP, hoặc tự đặt IP | Các VM cùng mạng có thể giao tiếp với nhau và host nếu cấu hình cho phép. Mặc định không chuyển tiếp ra ngoài |

Các lựa chọn tương ứng khi dùng virt-install được minh họa dưới đây. Mỗi dòng là một phương án cho một NIC. Chỉ chọn mạng hoặc bridge đã tồn tại

~~~bash
--network network=default,model=virtio
--network bridge=br0,model=virtio
--network network=lab-iso,model=virtio
~~~

Với NAT mặc định, người quản trị thường không cần tạo br0 hoặc đưa card mạng của Ubuntu Host vào bridge. Libvirt tạo bridge riêng, thường là virbr0, cho mạng NAT đang hoạt động. VM01 gửi gói tới gateway của mạng này. Ubuntu Host định tuyến và dịch địa chỉ nguồn trước khi chuyển gói ra card mạng do VMware cung cấp

Nếu card của Ubuntu Host cũng đặt ở chế độ NAT trong VMware, lưu lượng VM01 đi Internet qua hai tầng NAT. DHCP cấp IP cho VM01 thuộc mạng libvirt, còn DHCP cấp IP cho Ubuntu Host thuộc mạng VMware nếu cả hai đều dùng cấp phát động

Với Bridged, nếu br0 nối vào card của Ubuntu Host đang dùng VMware NAT, VM01 tham gia mạng ảo phía VMware khi tầng ngoài cho phép chuyển tiếp MAC của guest. Muốn VM01 tham gia trực tiếp LAN vật lý, cần kiểm tra thêm chế độ của VMware, uplink và khả năng chuyển tiếp nhiều MAC. Tên br0 không tự xác định mạng bên ngoài

### 2.4.2. Network Model

| Model | Cách hoạt động | Trường hợp sử dụng |
|---|---|---|
| virtio | Card mạng ảo dùng driver virtio-net trong guest | Ưu tiên cho Ubuntu để giảm chi phí mô phỏng thiết bị |
| e1000 | Mô phỏng card Intel Gigabit Ethernet | Hữu ích với guest có driver Intel nhưng chưa có driver VirtIO |
| rtl8139 | Mô phỏng card Realtek 8139 đời cũ | Dùng khi cần tương thích với hệ điều hành cũ và nền tảng hỗ trợ |

Chuyển từ e1000 sang virtio thay đổi thiết bị mà guest nhìn thấy. Chuyển từ NAT sang Isolated thay đổi nơi kết nối. Đây là hai quyết định độc lập. Sau khi đổi model, kiểm tra lại driver và tên interface trong guest

### 2.4.3. MAC Address

MAC Address là địa chỉ lớp 2 của NIC. Libvirt có thể tự tạo MAC khi người quản trị không khai báo. Với VM01 nên để tự động, sau đó giữ ổn định nếu dùng DHCP reservation. Khi clone VM, cần tránh để hai NIC cùng miền Ethernet có địa chỉ MAC trùng nhau

Ví dụ một NIC thuộc phần devices trong XML. Địa chỉ MAC dưới đây chỉ dùng để minh họa

~~~xml
<interface type='network'>
  <mac address='52:54:00:12:34:56'/>
  <source network='default'/>
  <model type='virtio'/>
</interface>
~~~

Trong cấu hình trên, default là tên mạng libvirt. Để kết luận mạng đó có dùng NAT hay không, phải xem phần forward trong XML của chính mạng


# 3. Cấu trúc lưu trữ máy ảo trên KVM

## 3.1. Máy ảo được lưu ở đâu?
## 3.2. Cấu trúc các thư mục của libvirt
## 3.3. File cấu hình máy ảo
## 3.4. File ổ đĩa máy ảo
## 3.5. File cấu hình network
## 3.6. File cấu hình Storage Pool
## 3.7. File Snapshot
## 3.8. File Log
## 3.9. File NVRAM
## 3.10. Các file trạng thái khi máy ảo hoạt động
## 3.11. LAB kiểm chứng cấu trúc lưu trữ máy ảo

# 4. Thao tác với VM bằng CLI

## 4.1. Giới thiệu các công cụ CLI
- virsh
- virt-install
- virt-clone
- qemu-img

## 4.2. Tìm hiểu virsh client
- Khái niệm
- Nguyên lý hoạt động
- Cấu trúc câu lệnh
- Các option thông dụng
- Phân biệt qemu:///system và qemu:///session

## 4.3. Kiểm tra thông tin KVM Host
## 4.4. Tạo máy ảo bằng virt-install
## 4.5. Kiểm tra thông tin máy ảo
## 4.6. Quản lý trạng thái máy ảo
## 4.7. Chỉnh sửa CPU và RAM
## 4.8. Thêm, xóa và mở rộng Disk
## 4.9. Thêm, xóa và chỉnh sửa NIC
## 4.10. Cấu hình tự động khởi động VM
## 4.11. Snapshot và Revert trên QCOW2
## 4.12. Backup VM
## 4.13. Clone VM
## 4.14. Xóa VM

# 5. Thao tác với VM bằng Virt-manager

## 5.1. Giới thiệu Virt-manager
## 5.2. Giao diện và các thành phần
## 5.3. Tạo máy ảo
## 5.4. Quản lý trạng thái máy ảo
## 5.5. Chỉnh sửa CPU và RAM
## 5.6. Quản lý Disk
## 5.7. Quản lý NIC
## 5.8. Quản lý Virtual Network
## 5.9. Quản lý Storage Pool
## 5.10. Snapshot và Revert
## 5.11. Clone VM
## 5.12. Xóa VM
## 5.13. So sánh CLI và Virt-manager

# 6. Thao tác với VM bằng file XML

## 6.1. Tổng quan về XML trong KVM
## 6.2. Cấu trúc file XML của VM
- Domain
- Name
- UUID
- Memory
- vCPU
- CPU
- OS
- Features
- Devices
- Disk
- Interface
- Graphics

## 6.3. Cấu trúc file XML của Network
- Network
- Name
- UUID
- Forward
- Bridge
- MAC
- IP
- DHCP
- Range

## 6.4. Xuất file XML của máy ảo
## 6.5. Tạo máy ảo mới bằng file XML
## 6.6. Chỉnh sửa cấu hình máy ảo bằng XML
## 6.7. Xuất file XML của Network
## 6.8. Tạo Network mới bằng file XML
## 6.9. Chỉnh sửa Network bằng file XML
## 6.10. Phân biệt cấu hình Live và Persistent
## 6.11. LAB kiểm chứng

# 7. Migrate và Restore VM

## 7.1. Tổng quan về Migration
## 7.2. Nguyên lý hoạt động của Migration
## 7.3. Cold Migration
## 7.4. Live Migration
## 7.5. Migration với Shared Storage
## 7.6. Migration với Non-shared Storage
## 7.7. Điều kiện thực hiện Migration
## 7.8. Mô hình LAB Migration
## 7.9. LAB kiểm chứng Migration
## 7.10. Các trường hợp máy ảo gặp sự cố
## 7.11. Restore VM từ Snapshot
## 7.12. Restore VM từ Backup
## 7.13. Restore VM từ file XML và Disk
## 7.14. Khôi phục VM khi KVM Host gặp sự cố
## 7.15. LAB kiểm chứng Restore

# 8. Clone Disk

## 8.1. Tổng quan về Clone Disk
## 8.2. Phân biệt Clone Disk và Clone VM
## 8.3. Full Clone
## 8.4. Linked Clone
## 8.5. Backing File và Copy-on-Write
## 8.6. Clone Disk bằng qemu-img
## 8.7. Clone Disk bằng virsh
## 8.8. Kiểm tra tính toàn vẹn dữ liệu
## 8.9. So sánh Full Clone và Linked Clone
## 8.10. LAB kiểm chứng


# 10. Phân tích đường đi gói tin với 3 chế độ card mạng

## 10.1. Mô hình LAB
- Sơ đồ kết nối
- Cấu hình thiết bị
- Bảng địa chỉ IP
- Các điểm bắt gói tin
- Công cụ kiểm chứng

## 10.2. NAT Network

### 10.2.1. Layout
### 10.2.2. Cấu hình
### 10.2.3. Cơ chế cấp phát DHCP
### 10.2.4. Vai trò của dnsmasq
### 10.2.5. Vai trò của virbr0
### 10.2.6. IP Forwarding
### 10.2.7. Cơ chế NAT và MASQUERADE
### 10.2.8. Đường đi gói tin giữa hai VM
### 10.2.9. Đường đi gói tin từ VM đến Host
### 10.2.10. Đường đi gói tin từ VM ra Internet
### 10.2.11. Đường đi gói tin phản hồi
### 10.2.12. VM có thể ra Internet khi không tự tạo Bridge không?
### 10.2.13. Kiểm chứng bằng tcpdump và Wireshark

## 10.3. Bridged Network

### 10.3.1. Layout
### 10.3.2. Cấu hình
### 10.3.3. Cơ chế cấp phát DHCP
### 10.3.4. Đường đi gói tin giữa hai VM
### 10.3.5. Đường đi gói tin từ VM đến Host
### 10.3.6. Đường đi gói tin từ VM ra Internet
### 10.3.7. Mối quan hệ giữa switch ảo và card mạng vật lý
### 10.3.8. Kiểm chứng bằng tcpdump và Wireshark

## 10.4. Isolated Network

### 10.4.1. Layout
### 10.4.2. Cấu hình
### 10.4.3. Cơ chế cấp phát DHCP
### 10.4.4. Đường đi gói tin giữa hai VM
### 10.4.5. Đường đi gói tin từ VM đến Host
### 10.4.6. Kiểm tra khả năng truy cập Internet
### 10.4.7. Kiểm chứng bằng tcpdump và Wireshark

## 10.6. Phân tích đường đi gói tin 
