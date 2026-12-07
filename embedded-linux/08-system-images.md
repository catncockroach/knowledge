# Từ mã nguồn đến system image

> Build system phối hợp nhiều bản build và đóng gói đầu ra để thiết bị có mã khởi động, kernel và các file cần khi chạy.

## Tại sao cần biết

Một chương trình C đã biên dịch mới giải quyết phần mã ứng dụng. Hộp ghi nhiệt độ còn cần kernel, driver, phần mềm khởi tạo và các file cấu hình phù hợp. Hiểu đầu ra của từng bước giúp kiểm tra một thay đổi đi vào đâu và nó sẽ xuất hiện trên thiết bị như thế nào.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Build system | Công cụ điều phối việc cấu hình, biên dịch và đóng gói thành phần | Tạo các đầu ra phù hợp với target từ cấu hình và mã nguồn |
| Package trong build system | Đơn vị mô tả một thành phần, nguồn của nó và cách build hoặc cài kết quả vào cây đích | Đưa ứng dụng hay thư viện vào hệ thống cùng các phụ thuộc cần thiết |
| Cấu hình build | Tập lựa chọn về kiến trúc, tính năng kernel, package và dạng đầu ra | Cho công cụ biết phải tạo hệ thống nào |
| Kernel image | File chứa mã kernel đóng gói để nạp khi boot | Cung cấp phần lõi của hệ thống đang chạy |
| Root filesystem image | Dữ liệu đóng gói cho một filesystem hoặc cây file gốc | Cung cấp chương trình, thư viện và cấu hình cho userspace |
| Disk image | File biểu diễn nội dung của một thiết bị lưu trữ ở mức khối | Chứa một hoặc nhiều vùng cần thiết, chẳng hạn các phân vùng boot và dữ liệu |
| Buildroot | Build system cho Embedded Linux | Tạo toolchain, kernel, root filesystem và bootloader tùy cấu hình |

## Cách hoạt động

1. Cấu hình xác định target và các thành phần cần build. Build system dùng hoặc tạo toolchain để biên dịch cho target.
2. Các gói userspace chép kết quả cần khi chạy vào cây file đích, chẳng hạn chương trình ở `/usr/bin` và cấu hình ở `/etc`.
3. Cây file được chuyển thành dạng đầu ra phù hợp, chẳng hạn một image `ext4` hoặc một gói `cpio` dùng làm initramfs. Kernel và bootloader có thể được build riêng.
4. Tùy nền tảng, các thành phần có thể được ghép vào disk image hoặc giữ thành các file riêng để công cụ boot nạp theo cấu hình.

```text
cấu hình + nguồn → build system ─┬→ kernel image
                                  ├→ bootloader nếu cần
                                  └→ cây file đích → root filesystem image
                                           │
                        các đầu ra có thể được ghép thành disk image
```

Buildroot dùng `output/images/` cho các image đã tạo. Cây `output/target/` có ích khi muốn kiểm tra file ứng dụng được đưa vào, nhưng một số thuộc tính dùng khi chạy, như quyền hoặc thiết bị đặc biệt, được hoàn tất ở bước tạo image. [Buildroot User Manual](https://buildroot.org/downloads/manual/manual.html)

## Ví dụ

Một cấu hình Buildroot cho QEMU ARM64 có thể tạo `Image` và `rootfs.ext4`. QEMU nhận `Image` làm kernel, cấp `rootfs.ext4` như một thiết bị lưu trữ ảo và truyền tên thiết bị root qua kernel command line. Trong cấu hình này, hai đầu ra phục vụ hai vai trò dù thuộc cùng một hệ thống chạy. [Hướng dẫn Buildroot cho QEMU ARM64](https://raw.githubusercontent.com/buildroot/buildroot/master/board/qemu/aarch64-virt/readme.txt)

### Thực hành ngắn

Nếu đã có đầu ra từ cấu hình Buildroot `qemu_aarch64_virt_defconfig` tiêu chuẩn, chạy từ thư mục build và xem vai trò từng file.

```sh
ls -lh output/images/
file output/images/Image output/images/rootfs.ext4
```

Đối chiếu kết quả với lệnh boot trong hướng dẫn Buildroot ở trên. Xác định file đưa vào `-kernel`, file đưa vào `-drive` và tham số cho Linux biết thiết bị root. Nếu chưa có các file, trả lời ba câu bằng cách đọc lệnh mẫu trong hướng dẫn. [Hướng dẫn Buildroot cho QEMU ARM64](https://raw.githubusercontent.com/buildroot/buildroot/master/board/qemu/aarch64-virt/readme.txt)

## Câu hỏi

**Kernel image và root filesystem image khác nhau thế nào?**
> Kernel image chứa mã phần lõi để bắt đầu chạy Linux. Root filesystem image đóng gói cây file cung cấp chương trình, thư viện và cấu hình.
>
> Phân biệt theo nội dung và nơi tiêu thụ. Trong ví dụ QEMU, công cụ boot nạp `Image`, rồi Linux truy cập filesystem để chạy userspace.
>
> Một kernel có thể mang initramfs tích hợp. Khi đó hai vai trò vẫn tồn tại dù chúng đến trong cùng một file.

**Một disk image có thể chứa nhiều thành phần không?**
> Disk image biểu diễn nội dung của một thiết bị lưu trữ. Một phân vùng là vùng được định nghĩa trong bố cục của thiết bị đó.
>
> Disk image có thể chứa nhiều vùng với mục đích khác nhau. Ví dụ, vùng boot chứa kernel, vùng root chứa chương trình, và vùng dữ liệu chứa số đo.
>
> Một file `rootfs.ext4` đơn lẻ có thể chỉ chứa một filesystem, không có bảng phân vùng. Tên đuôi file chưa đủ để khẳng định bố cục.

**Cài chương trình vào cây file đích có giống biên dịch chương trình không?**
> Biên dịch và liên kết tạo binary. Cài vào cây file đích đặt binary và file đi kèm ở đường dẫn sẽ xuất hiện trong hệ thống.
>
> Kiểm tra cả sản phẩm build lẫn bước đưa nó vào image. Chương trình ghi nhiệt độ có thể build thành công nhưng vẫn vắng mặt trên thiết bị nếu bước đóng gói chưa thêm nó.
>
> Tự khởi động ứng dụng còn cần cấu hình của init phù hợp. File hiện diện tại `/usr/bin` mới xác nhận một phần.

**Có cần chép compiler lên thiết bị để chạy ứng dụng đã build không?**
> Compiler tạo mã thực thi. Kernel và các thành phần lúc chạy nạp và thực thi mã đó.
>
> Đưa vào image những thành phần cần cho công việc lúc chạy. Hộp ghi nhiệt độ cần ứng dụng và các thư viện mà nó sử dụng. Compiler thuộc môi trường build khi ứng dụng đã được biên dịch từ trước.
>
> Hệ thống phát triển có thể chủ động đóng gói compiler khi công việc của nó bao gồm biên dịch trên target.

## Hiểu nhầm thường gặp

- “Image” có nhiều nghĩa. Xác định file chứa gì và công cụ nào đọc nó trước khi chọn cách dùng.
- Thành công của bước build chưa xác nhận thiết bị boot được. Boot còn phụ thuộc bố cục, tham số, phần cứng và các điều kiện thực thi đã học.

## Liên quan

- Toolchain và kiến trúc của binary được giải thích ở [07 · Cross-compilation và ABI](07-cross-compilation-and-abi.md).
- Đọc bằng chứng từ hệ thống sau khi boot ở [09 · Đọc dấu hiệu](09-system-debugging.md).
