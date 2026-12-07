# Từ lúc cấp điện đến khi kernel chạy

> Boot là chuỗi bàn giao điều khiển, trong đó mỗi giai đoạn chuẩn bị đủ điều kiện cho mã ở giai đoạn kế tiếp.

## Tại sao cần biết

Khi hộp ghi nhiệt độ vừa bật, phần mềm chưa có một hệ điều hành sẵn để tìm và chạy kernel. Cần một điểm bắt đầu mà CPU có thể thực thi ngay và một cách đưa hệ thống từ điểm đó tới kernel.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Reset | Trạng thái khởi đầu của CPU và các khối phần cứng liên quan | Đưa hệ thống về một trạng thái mà mã khởi động có thể dựa vào |
| Boot ROM | Mã khởi động nằm trong bộ nhớ chỉ đọc của SoC trên nhiều nền tảng | Làm các bước đầu và tìm mã tiếp theo từ nguồn boot mà SoC hỗ trợ |
| Bootloader | Mã nạp và chuyển điều khiển cho giai đoạn sau | Chuẩn bị tài nguyên và nạp thành phần như kernel hoặc một bootloader khác |
| Kernel image | Bản đóng gói mã kernel có định dạng phù hợp với phương thức boot | Cung cấp mã mà bootloader hoặc firmware sẽ nạp và gọi |
| Boot protocol | Quy ước về trạng thái và dữ liệu tại lúc bàn giao | Cho hai bên thống nhất vị trí kernel, thông tin phần cứng và trạng thái CPU cần có |
| Kernel command line | Chuỗi tùy chọn đưa vào kernel lúc boot | Chọn các thông số như thiết bị console hoặc nguồn root filesystem |

## Cách hoạt động

1. Sau reset, CPU bắt đầu thực thi từ điểm mà nền tảng quy định. Trên nhiều SoC, mã đầu tiên nằm trong Boot ROM. ROM dùng tài nguyên sẵn có lúc đó để tìm và nạp giai đoạn tiếp theo.
2. Mã khởi động chuẩn bị thêm tài nguyên, chẳng hạn khởi tạo RAM ngoài. Một giai đoạn nhỏ có thể nạp bootloader đầy đủ hơn sau khi RAM đã dùng được.
3. Mã nạp đặt kernel và dữ liệu bàn giao tại những vị trí phù hợp. Dữ liệu có thể gồm Device Tree Blob (DTB), tức bản nhị phân mô tả phần cứng, và thông tin về vùng chứa các file khởi động sớm.
4. Mã nạp chuyển điều khiển sang điểm vào của kernel. Kernel tiếp tục tự thiết lập môi trường của mình.

```text
Reset → Boot ROM → một hoặc nhiều bước chuẩn bị và nạp → kernel
                     │                                    ↑
                     └─ RAM, trạng thái CPU, dữ liệu boot ┘
```

Sơ đồ minh họa một kiểu boot trên SoC. Ví dụ, giao thức khởi động Linux AArch64 quy định cách truyền địa chỉ DTB ở đường boot tương ứng. Nền tảng dùng UEFI có thể đi qua một điểm vào khác để thực hiện việc chuẩn bị. [Booting AArch64 Linux](https://docs.kernel.org/arch/arm64/booting.html) · [Linux EFI stub](https://docs.kernel.org/admin-guide/efi-stub.html)

## Ví dụ

Trong máy ảo ARM có UART PL011, kernel có hỗ trợ console tương ứng có thể nhận tùy chọn `console=ttyAMA0` để xuất log qua cổng đó. Tùy chọn này thuộc về kernel. Firmware và bootloader có thể có thiết lập cổng riêng. Nếu đã vào được Linux và procfs được mount, `cat /proc/cmdline` cho thấy chuỗi mà kernel nhận. [Tham số kernel](https://docs.kernel.org/admin-guide/kernel-parameters.html) · [Thiết bị của QEMU ARM virt](https://www.qemu.org/docs/master/system/arm/virt.html)

## Câu hỏi

**Thành phần nào chạy đầu tiên khi cấp điện?**
> Reset đưa CPU về trạng thái khởi đầu. Boot ROM là một nơi chứa mã mà nhiều SoC thiết kế để CPU chạy sớm.
>
> Thiết kế của CPU và nền tảng xác định điểm thực thi sau reset. Nếu điểm đó dẫn vào Boot ROM, ROM là bước đầu trên CPU được xét và có thể tìm mã tiếp theo từ flash.
>
> Tên giai đoạn và thứ tự các bộ xử lý khởi động phụ thuộc thiết bị. Tài liệu SoC hoặc bo mạch cho biết chuỗi thực tế.

**Firmware và bootloader khác nhau thế nào?**
> Firmware là tên gọi rộng cho mã gắn với cách thiết bị và nền tảng hoạt động. Bootloader gọi theo chức năng nạp và bàn giao điều khiển.
>
> Một thành phần có thể mang cả hai tên nếu firmware đó đảm nhận việc nạp. Ví dụ, mã boot trên một bo có thể khởi tạo phần cứng rồi nạp kernel trong cùng một chương trình.
>
> Firmware của một bộ điều khiển ngoại vi có thể chỉ phục vụ khối phần cứng đó trong lúc hệ thống chạy.

**Bootloader phải bàn giao gì cho kernel?**
> Bootloader chuẩn bị môi trường khởi động. Boot protocol xác định các điều kiện đầu vào mà kernel trông đợi.
>
> Mã nạp phải đáp ứng giao thức của kiến trúc và kiểu boot đang dùng. Chẳng hạn, một đường boot AArch64 dùng DTB yêu cầu kernel nhận được địa chỉ DTB theo quy ước.
>
> Tên file và cách tìm kernel thuộc cấu hình của nền tảng hoặc bootloader. Chúng có thể đổi mà giao thức bàn giao vẫn giữ nguyên.

**Vì sao sửa kernel command line có thể thay đổi log mà không cần build lại kernel?**
> Kernel command line là dữ liệu được truyền tại lúc boot. Kernel image chứa mã thực thi và những khả năng có sẵn trong bản build.
>
> Thay dữ liệu đầu vào có thể chọn một hành vi mà kernel đã hỗ trợ. Ví dụ, chỉnh `console=` có thể đổi đường xuất log khi cổng tương ứng được kernel hỗ trợ.
>
> Nếu bản build thiếu driver console phù hợp, tham số đầu vào không tự bổ sung driver đó.

## Hiểu nhầm thường gặp

- Mỗi giai đoạn có thể dùng một cách ghi log riêng. Thấy log bootloader chỉ chứng minh mã bootloader đã chạy đến chỗ ghi dòng đó.
- QEMU có thể cung cấp kernel trực tiếp bằng `-kernel` để quan sát phần Linux. Biến thể này bỏ qua việc quan sát chuỗi firmware của một bo thật. [QEMU Direct Linux Boot](https://www.qemu.org/docs/master/system/linuxboot.html)

## Liên quan

- Vai trò của RAM và flash nằm ở [02 · Phần cứng](02-hardware-foundations.md).
- Sau khi kernel nhận điều khiển, ranh giới tiếp theo được giải thích ở [04 · Kernel và userspace](04-kernel-and-userspace.md).
