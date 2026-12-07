# Root filesystem và khởi động userspace

> Root filesystem cung cấp cây đường dẫn bắt đầu tại `/`, từ đó kernel có thể chạy chương trình init để khởi động môi trường userspace.

## Tại sao cần biết

Kernel có thể in log và điều khiển thiết bị lưu trữ trước khi có chương trình ghi nhiệt độ. Để chạy chương trình đầu tiên, kernel phải có cây file gốc và tìm thấy một chương trình init thực thi được.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Filesystem | Cách tổ chức và truy cập file và thư mục | Cho phép xử lý dữ liệu qua tên và đường dẫn |
| Mount | Gắn một filesystem vào cây thư mục tại một vị trí | Làm cho nội dung của filesystem xuất hiện dưới đường dẫn đã chọn |
| Root filesystem | Filesystem tạo phần gốc của cây đường dẫn mà tiến trình thấy tại `/` | Chứa hoặc dẫn tới chương trình, thư viện, cấu hình và điểm gắn filesystem khác |
| Initramfs | Gói file được kernel giải nén vào cây gốc ban đầu trong RAM | Cung cấp file và chương trình cho userspace sớm, hoặc cho toàn bộ một hệ thống nhỏ |
| Init và PID 1 | Init là chương trình đảm nhận vai trò khởi tạo userspace. PID 1 là số định danh của tiến trình đảm nhận vai trò đó trong hệ thống đang xét | Khởi động và quản lý các tiến trình, dịch vụ theo thiết kế của hệ thống |

## Cách hoạt động

Kernel luôn có một cây gốc ban đầu. Khi có initramfs chứa `/init` dùng được, kernel có thể bắt đầu userspace sớm từ đó. Chương trình `/init` có thể chuẩn bị thiết bị lưu trữ, gắn root filesystem cuối cùng, rồi chạy init của hệ thống đó. Một hệ thống nhỏ có thể tiếp tục dùng cây file trong RAM. Khi không dùng `/init` từ initramfs, Linux có thể gắn root filesystem theo cấu hình boot rồi tìm chương trình init trên đó.

```text
Kernel
  ├─ chạy /init từ cây ban đầu
  │    ├─ tiếp tục dùng cây ban đầu
  │    └─ chuẩn bị filesystem cuối → bàn giao cho init của hệ thống
  └─ gắn filesystem gốc → chạy init từ filesystem đó
                               ↓
                        dịch vụ ghi nhiệt độ
```

`root=` có thể chỉ nguồn root filesystem cho kernel trong đường boot phù hợp. `rdinit=` chọn chương trình init từ cây trong RAM, còn `init=` chọn chương trình init theo đường khởi động tương ứng sau đó. Userspace sớm cũng có thể tự đọc tham số và áp dụng quy tắc chọn root của nó. [Linux initramfs](https://docs.kernel.org/filesystems/ramfs-rootfs-initramfs.html) · [Tham số kernel](https://docs.kernel.org/admin-guide/kernel-parameters.html)

## Ví dụ

Hộp ghi nhiệt độ có thể dùng root filesystem chỉ đọc để giữ phần mềm cố định, rồi mount phân vùng có thể ghi tại `/data`. Cấu hình của ứng dụng nằm dưới `/etc`, trong khi số đo mới được ghi dưới `/data`. Hai đường dẫn cùng xuất hiện dưới `/` dù dữ liệu của chúng có thể nằm trên các filesystem khác nhau.

### Thực hành ngắn

Chạy các lệnh quan sát sau trong Linux hoặc WSL có procfs. Lệnh đầu liệt kê tên của PID 1 mà môi trường hiện tại nhìn thấy. Lệnh thứ hai tìm mục mount ở `/`.

```sh
cat /proc/1/comm
awk '$2 == "/" { print $1, $2, $3 }' /proc/mounts
```

Đọc kết quả thành hai câu riêng, chẳng hạn “PID 1 đang chạy chương trình `systemd`” và “filesystem tại `/` có loại `ext4`”. Tên chương trình, thiết bị và loại filesystem tùy môi trường. Kết quả là ảnh chụp trạng thái hiện tại. Muốn biết hệ thống từng dùng initramfs như thế nào, cần thêm log hoặc cấu hình boot.

## Câu hỏi

**Kernel lấy chương trình và thư viện từ đâu?**
> Root filesystem tạo cây đường dẫn bắt đầu tại `/`. Một chương trình có thể cần thư viện dùng chung để chạy.
>
> Đường dẫn được tìm trong cây filesystem mà tiến trình nhìn thấy. Kernel có thể tìm init ở `/sbin/init`. Với chương trình liên kết động, bộ nạp động tiếp tục tìm các thư viện mà chương trình cần.
>
> Một chương trình liên kết tĩnh có thể mang sẵn mã thư viện cần thiết, dù vẫn có thể cần file cấu hình hoặc dữ liệu riêng.

**Initramfs có luôn cần một filesystem cuối cùng trên ổ lưu trữ không?**
> Initramfs cung cấp cây file ban đầu trong RAM. Filesystem cuối cùng là nơi hệ thống định dùng cho phần còn lại của phiên chạy.
>
> Có chuyển sang cây khác hay không tùy chương trình `/init` và thiết kế hệ thống. Một image cứu hộ nhỏ có thể chạy toàn bộ từ cây ban đầu. Một image khác dùng cây này để chuẩn bị rồi chuyển sang root filesystem trên ổ lưu trữ.
>
> Nội dung có thể sửa trong RAM nếu cấu hình cho phép. Những thay đổi đó cần cơ chế lưu riêng để tồn tại sau lần khởi động lại.

**Có file `/sbin/init` thì kernel chắc chắn chạy được init chưa?**
> Init là chương trình bắt đầu userspace. Để thực thi, chương trình phải có định dạng hợp lệ, đủ quyền và có các thành phần hỗ trợ cần thiết.
>
> Kiểm tra toàn bộ điều kiện chạy, bắt đầu từ cây gốc thực sự được dùng. Một file có thể tồn tại nhưng vẫn lỗi nếu trình thông dịch của script hoặc bộ nạp của ELF liên kết động bị thiếu.
>
> Đọc log để phân biệt chưa mount được root với đã có cây file mà không chạy được chương trình. [Linux init troubleshooting](https://docs.kernel.org/admin-guide/init.html) · [Linux execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html)

**PID 1 và dịch vụ ứng dụng khác nhau thế nào?**
> PID 1 là tiến trình giữ vai trò khởi tạo userspace trong hệ thống đang xét. Dịch vụ là tiến trình hoặc nhóm tiến trình cung cấp một chức năng chạy nền.
>
> Init thường khởi động dịch vụ theo cấu hình. Hộp ghi nhiệt độ có thể chạy chương trình thu thập dưới PID riêng, sau khi phân vùng dữ liệu được mount.
>
> Một hệ thống rất nhỏ có thể giao công việc chính cho cùng chương trình đang giữ PID 1. Phần mềm khi đó cần xử lý các trách nhiệm của tiến trình init phù hợp với thiết kế.

## Hiểu nhầm thường gặp

- Cây thư mục dưới `/` có thể chứa nhiều filesystem gắn ở các đường dẫn khác nhau, như `/proc` và `/data`.
- Root filesystem là vị trí gốc của cây đường dẫn. Tài khoản root là danh tính dùng để xét quyền.

## Liên quan

- Ranh giới giữa ứng dụng và kernel ở [04 · Kernel và userspace](04-kernel-and-userspace.md).
- Thiết bị mà tiến trình có thể mở được giải thích ở [06 · Device Tree và driver](06-device-tree-and-drivers.md).
