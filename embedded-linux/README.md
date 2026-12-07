# Embedded Linux

Embedded Linux là việc dùng Linux trong một thiết bị được thiết kế để đảm nhiệm một chức năng cụ thể, như máy ghi nhiệt độ, camera hoặc bộ điều khiển. Bộ ghi chú này giải thích cách phần cứng, mã khởi động, kernel và các chương trình phối hợp để thiết bị làm được việc đó. Câu hỏi xuyên suốt là **sau khi cấp điện, điều gì phải xảy ra để ứng dụng chạy và nhận được dữ liệu?**

## Phạm vi

- **Đối tượng** là người đã biết CPU, RAM, file và chương trình ở mức IT cơ bản. Các khái niệm về bo mạch và Linux được giải thích khi xuất hiện. Có thể đọc ba bài đầu mà chưa cần biết C hay cài công cụ.
- **Nội dung** đi từ phần cứng và boot đến kernel, userspace, driver, cross-compilation, system image và cách đọc dấu hiệu khi có lỗi. Firmware được học ở phần bàn giao điều khiển trong lúc boot.
- **Thực hành** bắt đầu với các ví dụ đọc được ngay trong bài. Một số bài có lệnh quan sát trên Linux, kể cả WSL, hoặc bài tùy chọn trên QEMU khi đã có image thích hợp. Lệnh được ghi rõ chạy ở đâu và cần quan sát gì.

## Bản đồ tư duy

```text
Cấp điện
  → SoC bắt đầu chạy mã khởi động
  → Firmware hoặc bootloader chuẩn bị môi trường cho Linux
  → Kernel quản lý phần cứng và tài nguyên
  → Kernel mở được cây file gốc và chạy tiến trình init
  → Init khởi động ứng dụng ghi nhiệt độ
  → Ứng dụng nhận dữ liệu qua giao diện do kernel và driver cung cấp

Máy phát triển → toolchain → các thành phần của system image → thiết bị đích
```

## Kiến trúc cơ bản của Linux kernel

```mermaid
flowchart TB
    accTitle: Kiến trúc cơ bản của Linux kernel
    accDescr: Ứng dụng gọi kernel qua system call. Kernel phân lịch trên CPU, quản lý bộ nhớ và cung cấp các đường truy cập file, cổng serial và mạng qua các driver tương ứng.

    subgraph USER["Userspace"]
        APP["Ứng dụng và dịch vụ"]
    end

    subgraph KERNEL["Linux kernel"]
        API["Giao diện system call"]
        SCHED["Bộ lập lịch CPU"]
        MM["Quản lý bộ nhớ"]
        VFS["VFS · Lớp truy cập file chung"]
        NET["Ngăn xếp mạng"]
        FS["Filesystem, ví dụ ext4"]
        TTY["Lớp TTY cho cổng serial"]
        DRV["Driver tương ứng với thiết bị"]

        API --> SCHED
        API --> MM
        API --> VFS
        API --> NET
        VFS --> FS
        VFS --> TTY
        FS -->|qua lớp I/O khối| DRV
        TTY --> DRV
        NET --> DRV
    end

    subgraph HW["Phần cứng"]
        CPU["CPU"]
        RAM["RAM"]
        IO["Bộ lưu trữ, UART hoặc bộ điều khiển mạng"]
    end

    APP --> API
    SCHED --> CPU
    MM --> RAM
    DRV --> IO
```

Mỗi nhánh minh họa một trách nhiệm. Bộ lập lịch quyết định luồng nào được chạy trên CPU. Quản lý bộ nhớ cấp phát và theo dõi bộ nhớ của tiến trình. VFS (Virtual File System) cho ứng dụng dùng thao tác file chung, rồi chuyển yêu cầu đến thành phần phù hợp. Sơ đồ giản lược các tương tác giữa những thành phần bên trong kernel. [Linux scheduler](https://docs.kernel.org/scheduler/index.html) · [Linux memory management](https://docs.kernel.org/admin-guide/mm/concepts.html) · [Linux VFS](https://docs.kernel.org/filesystems/vfs.html)

Ví dụ, khi chương trình ghi nhiệt độ đọc cổng serial, nó mở một đường dẫn như `/dev/ttyAMA0` thông qua system call. VFS đưa thao tác tới lớp TTY, lớp này phối hợp với driver UART để ứng dụng nhận byte. Khi chương trình lưu số đo vào file trên ext4, yêu cầu đi theo nhánh filesystem. Hai thao tác cùng dùng giao diện file nhưng đi tiếp qua các thành phần kernel khác nhau. [Linux VFS](https://docs.kernel.org/filesystems/vfs.html) · [Linux TTY](https://docs.kernel.org/driver-api/tty/index.html)

## Các file

| File | Nội dung |
|---|---|
| [01 · Embedded Linux là gì?](01-what-is-embedded-linux.md) | Nhận diện các lớp trong một thiết bị ghi nhiệt độ và hiểu từ “Linux” theo ngữ cảnh. |
| [02 · Phần cứng mà Linux chạy trên đó](02-hardware-foundations.md) | Theo đường đi của dữ liệu qua CPU, RAM, bộ nhớ lưu trữ và ngoại vi. |
| [03 · Từ lúc cấp điện đến khi kernel chạy](03-boot-sequence.md) | Lần theo quá trình bàn giao điều khiển từ mã khởi động đến kernel. |
| [04 · Kernel và userspace](04-kernel-and-userspace.md) | Giải thích một tiến trình đọc file qua system call và cơ chế kiểm tra quyền. |
| [05 · Root filesystem và khởi động userspace](05-root-filesystem-and-init.md) | Hiểu cách kernel có cây file gốc để chạy init, rồi init khởi động dịch vụ. |
| [06 · Device Tree, driver và đường đi của dữ liệu](06-device-tree-and-drivers.md) | Lần từ mô tả một UART đến driver và giao diện mà ứng dụng mở. |
| [07 · Cross-compilation, toolchain và ABI](07-cross-compilation-and-abi.md) | Đọc dấu hiệu trong binary để biết target cần đáp ứng những điều kiện nào. |
| [08 · Từ mã nguồn đến system image](08-system-images.md) | Nhận diện các đầu ra của build system và cách chúng trở thành hệ thống chạy được. |
| [09 · Đọc dấu hiệu để hiểu hệ thống](09-system-debugging.md) | Dùng log và phép kiểm tra nhỏ để xác định hệ thống đã chạy tới đâu. |
