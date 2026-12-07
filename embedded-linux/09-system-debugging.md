# Đọc dấu hiệu để hiểu hệ thống

> Debug hệ thống nhúng bắt đầu từ dấu hiệu đáng tin cậy gần nhất và chọn phép kiểm tra giúp phân biệt các nguyên nhân còn có thể xảy ra.

## Tại sao cần biết

“Hộp ghi nhiệt độ không gửi số đo” có thể là lỗi cấp nguồn, lỗi boot, lỗi khởi động dịch vụ hoặc lỗi đọc ngoại vi. Mỗi lớp để lại dấu hiệu khác nhau. Khi tìm được bước cuối đã hoàn thành, bạn có thể đặt câu hỏi cụ thể cho bước kế tiếp.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Serial console | Kênh văn bản qua cổng serial của một giai đoạn boot hoặc hệ điều hành | Quan sát log hoặc tương tác khi màn hình và mạng chưa hoạt động |
| Kernel log | Thông báo do kernel và driver ghi | Quan sát các bước khởi tạo và lỗi phần cứng hoặc driver |
| Log userspace | Thông báo do init, dịch vụ hoặc ứng dụng ghi | Xác định chương trình đã chạy và lỗi xảy ra ở thao tác nào |
| Giả thuyết | Giải thích có thể kiểm tra được cho một triệu chứng | Dự đoán dấu hiệu sẽ xuất hiện nếu giải thích đúng |
| Kiểm tra đối chứng | Phép kiểm tra so với một trạng thái đã biết, thường giữ nguyên các điều kiện khác | Hạn chế việc gán kết quả cho thay đổi sai |

## Cách hoạt động

1. Ghi lại điều kiện kiểm tra và log theo thứ tự. Giữ kết quả của lần chạy thành công nếu đã có.
2. Xác định nguồn của dòng cuối đáng tin cậy. Một thông báo của driver do kernel phát ra cho biết hệ thống đã tiến xa hơn thông báo “đang nạp kernel” của bootloader.
3. Gọi tên hai nguyên nhân có thể và tìm dấu hiệu phân biệt. Nếu kernel không mount được root, kiểm tra tham số chọn thiết bị và việc kernel có phát hiện thiết bị đó hay chưa.
4. Chỉ thay một điều kiện có liên quan. Chạy lại và tìm bằng chứng đã dự đoán, chẳng hạn tiến trình đã tồn tại và số đo mới đã được ghi.

| Dấu hiệu đã quan sát | Nó xác nhận được gì? | Phép kiểm tra tiếp theo |
|---|---|---|
| Không thấy dòng serial nào | Chưa có bằng chứng qua kênh đó | Kiểm tra cổng, dây nối, tùy chọn console và thiết lập serial |
| Bootloader báo đã nạp kernel | Bootloader đã đi đến điểm ghi thông báo | Tìm dòng do kernel phát ra hoặc xác minh thiết lập console của kernel |
| Kernel báo không mount được root | Kernel đã chạy tới bước chuẩn bị root filesystem | Đối chiếu thiết bị đã thấy, tham số root và hỗ trợ filesystem |
| Kernel báo không chạy được init | Kernel đã tới bước thử thực thi init | Kiểm tra đường dẫn, định dạng, quyền và interpreter trong cây đang dùng |
| Có dịch vụ nhưng chưa có số đo | Có bằng chứng dịch vụ đã được khởi động | Kiểm tra log ứng dụng, quyền đọc cổng và dữ liệu từ ngoại vi |

Các thông báo cụ thể phụ thuộc nền tảng, cấu hình và đường khởi động. Dùng nguồn ghi log và thứ tự sự kiện làm căn cứ. [Linux init troubleshooting](https://docs.kernel.org/admin-guide/init.html) · [Tham số kernel](https://docs.kernel.org/admin-guide/kernel-parameters.html)

## Ví dụ

Image mẫu dùng `root=/dev/vda`. Trong lần lỗi, kernel đã thấy `vda` nhưng đang cố mount `vdb`. Giả thuyết là tham số đã chọn sai thiết bị. Kiểm tra chuỗi tham số mà kernel nhận, sửa mỗi giá trị `root=` ở lần boot sau, rồi tìm dấu hiệu mount thành công. Nếu máy vẫn không chạy được init, lúc đó đã có một ranh giới cụ thể hơn để điều tra.

### Thực hành ngắn

Đọc đoạn log minh họa sau. Tên thông báo đã được giản lược để tập trung vào thứ tự sự kiện.

```text
[bootloader] kernel image loaded
[kernel]    virtio block device vda detected
[kernel]    root filesystem mounted from /dev/vda
[kernel]    requested init /sbin/start-logger failed to execute
```

1. Dòng nào xác nhận kernel đã chạy? Dòng nào xác nhận gắn được root filesystem?
2. Hai nguyên nhân nào có thể khiến dòng cuối xuất hiện? Kiểm tra nào phân biệt được chúng?

**Cách giải.** Hai bằng chứng lần lượt là dòng phát hiện `vda` và dòng báo đã mount root. Kiểm tra `/sbin/start-logger` ở chính image đó. File có thể vắng mặt, hoặc có mặt nhưng cần một interpreter chưa được đóng gói. Với ELF, xem `readelf -l`. Với script, xem dòng `#!`. Nếu interpreter có mặt, tiếp tục kiểm tra quyền và định dạng.

## Câu hỏi

**Không thấy serial log có nghĩa là thiết bị chưa boot không?**
> Serial console là kênh đưa văn bản ra ngoài. Boot là quá trình các giai đoạn khởi động chạy và bàn giao.
>
> Thiếu dấu hiệu trên một kênh chỉ xác nhận rằng chưa quan sát được qua kênh ấy. Thiết bị có thể đang chạy nhưng chọn cổng khác hoặc chưa bật log ở mức phù hợp.
>
> Nếu đã xác minh đường serial bằng một lần chạy thành công, sự im lặng giúp thu hẹp phạm vi. Đối chiếu nó với các dấu hiệu khác để xác định bước dừng.

**Dựa vào đâu để phân biệt lỗi mount root và lỗi chạy init?**
> Mount root gắn filesystem vào cây gốc. Chạy init đòi hỏi kernel thực thi một chương trình có thể đọc được qua cây đang dùng.
>
> Tìm hành động cụ thể đã thất bại. Thông báo không mở được thiết bị root dẫn tới kiểm tra lưu trữ và filesystem. Thông báo thử thực thi một init rồi thất bại dẫn tới kiểm tra file và các điều kiện thực thi.
>
> Nếu dùng initramfs, phân biệt init sớm và init sau khi chuyển root. Dòng báo đã chạy init sớm chưa xác nhận root cuối đã sẵn sàng.

**Vì sao nên thay một điều kiện mỗi lần?**
> Giả thuyết nối một nguyên nhân với dấu hiệu dự đoán. Kiểm tra đối chứng so sánh lần lỗi với lần chạy có điều kiện đã biết.
>
> Giữ các điều kiện còn lại để kết quả gắn được với thay đổi đang xét. Nếu sửa console cùng lúc với tham số root, log mới xuất hiện có thể do đổi console, dù lỗi root vẫn còn.
>
> Có lúc cần đổi nhiều thứ để khôi phục hệ thống. Để giải thích nguyên nhân, có thể tái hiện và kiểm tra từng điều kiện ở môi trường thử nghiệm.

**Thế nào là bằng chứng bản sửa đã có tác dụng?**
> Triệu chứng là điều quan sát được. Bằng chứng xác nhận là kết quả của phép kiểm tra trực tiếp hành vi mong đợi.
>
> Kiểm tra cả bước từng lỗi lẫn chức năng cần dùng. Nếu đã sửa cách dịch vụ mở UART, xác nhận mở được cổng rồi kiểm tra có số đo mới được ứng dụng lưu.
>
> Dòng “service started” chỉ xác nhận quyết định khởi chạy. Khả năng thu được dữ liệu cần được quan sát riêng.

## Hiểu nhầm thường gặp

- Dòng cuối trong log là điểm cuối ta nhìn thấy. Sự cố có thể xảy ra sau đó hoặc trên kênh chưa thu được.
- Thông báo “không tìm thấy file” có thể đề cập đến file mà chương trình phụ thuộc. Kiểm tra đường dẫn của cả chương trình lẫn interpreter.

## Liên quan

- Xem [03 · Quá trình boot](03-boot-sequence.md) và [05 · Root filesystem và init](05-root-filesystem-and-init.md) để xác định ranh giới theo thứ tự thời gian.
- Đối chiếu [06 · Device Tree và driver](06-device-tree-and-drivers.md) cho lỗi ngoại vi và [07 · Cross-compilation và ABI](07-cross-compilation-and-abi.md) cho lỗi thực thi.
