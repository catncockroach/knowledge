# Embedded Linux là gì?

> Embedded Linux dùng kernel Linux cùng phần mềm cần thiết để một thiết bị thực hiện chức năng của nó.

## Tại sao cần biết

Hãy hình dung một hộp ghi nhiệt độ trong kho. Sau khi có điện, hộp tự khởi động, đọc số đo và lưu lại. Để hiểu hệ thống, ta cần phân biệt chương trình ghi nhiệt độ với phần chuẩn bị máy để chương trình đó chạy và phần điều khiển phần cứng mà chương trình sử dụng.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Thiết bị nhúng | Máy tính nằm trong một sản phẩm có chức năng xác định | Tự thực hiện công việc của sản phẩm, như thu thập số đo |
| Phần cứng | CPU, bộ nhớ và bộ điều khiển tín hiệu trên bo mạch | Chạy lệnh, giữ dữ liệu và kết nối với bên ngoài |
| Firmware khởi động | Mã chạy ở giai đoạn đầu khi thiết bị bật lên | Đưa phần cứng về trạng thái mà phần mềm tiếp theo có thể dùng |
| Bootloader | Phần mềm có nhiệm vụ nạp và chuyển điều khiển cho giai đoạn tiếp theo | Đưa kernel vào trạng thái có thể bắt đầu chạy, trực tiếp hoặc qua bước nạp khác |
| Kernel | Phần lõi của hệ điều hành | Quản lý tài nguyên và cung cấp giao diện có kiểm soát cho chương trình |
| Userspace | Môi trường chạy chương trình bên ngoài kernel | Chạy dịch vụ và ứng dụng của sản phẩm |

## Cách hoạt động

Khi bật nguồn, CPU bắt đầu chạy mã khởi động theo thiết kế của nền tảng. Sau các bước chuẩn bị, kernel nhận điều khiển. Kernel thiết lập môi trường chạy chương trình, rồi trao việc khởi động dịch vụ cho tiến trình đầu tiên trong userspace. Khi chương trình ghi nhiệt độ cần lấy dữ liệu, nó gửi yêu cầu cho kernel qua một giao diện mà driver hỗ trợ. Driver là mã giúp kernel điều khiển một loại thiết bị.

```text
Lúc khởi động   mã khởi động → kernel → tiến trình init → ứng dụng
Lúc chạy        ứng dụng ↔ kernel và driver ↔ phần cứng
```

Hai hàng trả lời hai câu hỏi khác nhau. Hàng đầu cho biết ai bắt đầu ai. Hàng sau cho biết dữ liệu và yêu cầu đi qua đâu khi ứng dụng đã chạy. [Tài liệu Linux về boot trên AArch64](https://docs.kernel.org/arch/arm64/booting.html) · [Linux driver model](https://docs.kernel.org/driver-api/driver-model/binding.html)

## Ví dụ

Khi cảm biến gửi số đo `24.5`, một bộ điều khiển trên bo mạch tiếp nhận dữ liệu. Kernel và driver chuyển dữ liệu tới chương trình ghi nhiệt độ. Quyết định lưu mỗi phút hay cảnh báo trên một ngưỡng thuộc về ứng dụng. Nếu đổi quy tắc cảnh báo nhưng vẫn giữ giao diện đọc dữ liệu, thường chỉ cần sửa ứng dụng.

## Câu hỏi

**Thiết bị chạy Embedded Linux gồm những lớp nào?**
> Phần cứng chạy lệnh và xử lý tín hiệu. Mã khởi động chuẩn bị máy. Kernel quản lý tài nguyên. Userspace chứa các chương trình phục vụ công việc của thiết bị.
>
> Phân lớp theo trách nhiệm mà từng thành phần đảm nhiệm. Với hộp ghi nhiệt độ, bootloader nạp hệ điều hành, kernel cung cấp đường đọc dữ liệu, ứng dụng chọn cách lưu và xử lý số đo.
>
> Cách đóng gói các lớp vào file hoặc phân vùng phụ thuộc sản phẩm.

**“Linux” chỉ kernel hay cả hệ thống?**
> Kernel Linux là phần lõi quản lý tài nguyên. Hệ thống Linux đang chạy còn có các chương trình, thư viện và dữ liệu cấu hình để dùng được phần lõi đó.
>
> Hãy dựa vào đối tượng được bàn đến. “Build Linux kernel” nói về phần lõi. “Thiết bị chạy Linux” mô tả hệ thống mà người dùng hoặc ứng dụng tương tác.
>
> Khi phân tích lỗi hoặc đầu ra build, gọi rõ tên lớp để tránh nhầm đối tượng.

**Embedded Linux khác Linux trên máy tính cá nhân ở đâu?**
> Cả hai có thể dùng kernel Linux. Hệ thống nhúng được tích hợp vào một sản phẩm có nhiệm vụ xác định, còn hệ thống máy tính cá nhân thường phục vụ nhiều loại công việc do người dùng lựa chọn.
>
> Xét mục đích và cách tích hợp. Một hộp ghi nhiệt độ có thể tự bật dịch vụ thu thập khi có điện, chỉ mang các thành phần cần cho công việc đó.
>
> Thiết bị nhúng vẫn có thể có màn hình, giao diện đồ họa hoặc nhiều ứng dụng.

**Vì sao một thiết bị nhúng có thể dùng Linux, còn thiết bị khác chỉ chạy một chương trình trên vi điều khiển?**
> Vi điều khiển là chip có CPU, bộ nhớ hoặc giao diện bộ nhớ và ngoại vi để điều khiển thiết bị. Kernel là lớp quản lý tài nguyên dùng chung cho các chương trình.
>
> Lựa chọn phụ thuộc tài nguyên phần cứng và dịch vụ hệ thống mà sản phẩm cần. Một bộ đo đơn giản có thể tự đọc cảm biến và gửi số đo. Một thiết bị thu thập có lưu file, kết nối mạng và chạy nhiều dịch vụ có thể tận dụng các cơ chế Linux cung cấp.
>
> Tên “thiết bị nhúng” mô tả vai trò trong sản phẩm. Kiến trúc chip và nhu cầu phần mềm quyết định hệ thống nào chạy được.

## Hiểu nhầm thường gặp

- Một image của sản phẩm có thể gói nhiều loại phần mềm. Tên file chung ít hữu ích hơn việc xác định từng thành phần bên trong làm gì.
- Kernel có thể đã chạy dù người dùng chưa thấy màn hình đăng nhập. Thiết bị có thể chỉ đưa log ra cổng serial.

## Liên quan

- Phần cứng thực thi các bước trên được giới thiệu trong [02 · Phần cứng](02-hardware-foundations.md).
