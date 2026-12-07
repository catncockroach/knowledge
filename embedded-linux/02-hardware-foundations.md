# Phần cứng mà Linux chạy trên đó

> CPU chạy lệnh, bộ nhớ giữ mã và dữ liệu, ngoại vi đưa tín hiệu hoặc dữ liệu qua ranh giới của thiết bị.

## Tại sao cần biết

Một số đo có thể đã có mặt trên dây tín hiệu mà ứng dụng vẫn chưa đọc được. Muốn hiểu vì sao, cần lần qua các bước từ chân tín hiệu, bộ điều khiển phần cứng, RAM cho tới chương trình.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| CPU core | Đơn vị thực thi lệnh máy | Chạy mã khởi động, kernel hoặc chương trình |
| SoC (System on Chip) | Chip tích hợp CPU cùng nhiều khối chức năng, như bộ điều khiển bộ nhớ và UART | Tập hợp các khối cần để tạo một hệ thống trên bo mạch |
| RAM | Bộ nhớ làm việc, thường mất nội dung khi mất điện | Chứa mã và dữ liệu đang được xử lý |
| Flash | Bộ nhớ bán dẫn giữ dữ liệu khi mất điện | Lưu mã khởi động, image hoặc dữ liệu cần giữ lại |
| Ngoại vi và bộ điều khiển | Ngoại vi đảm nhiệm một chức năng vào/ra. Bộ điều khiển thực hiện các thao tác phần cứng để truy cập chức năng đó | Đưa dữ liệu giữa CPU và các thiết bị, như cảm biến hoặc cổng serial |
| Thanh ghi ngoại vi | Vị trí lưu trạng thái, cấu hình hoặc dữ liệu mà phần cứng công bố | Cho phần mềm đọc trạng thái, đặt cấu hình hoặc trao đổi dữ liệu |
| MMIO (memory-mapped I/O) | Cách ánh xạ thanh ghi ngoại vi vào một vùng địa chỉ mà CPU có thể truy cập | Cho driver giao tiếp với bộ điều khiển qua thao tác đọc và ghi theo quy tắc của thiết bị |
| Interrupt | Thông báo từ phần cứng khiến CPU chuyển sang xử lý sự kiện khi điều kiện cho phép | Báo có dữ liệu, hoàn thành thao tác hoặc xảy ra lỗi |

## Cách hoạt động

Giả sử cảm biến gửi dữ liệu qua UART, bộ điều khiển truyền thông nối tiếp. UART chuyển tín hiệu trên chân nhận thành các byte và giữ chúng trong bộ đệm phần cứng. UART có thể phát interrupt khi có dữ liệu. Driver xử lý sự kiện, lấy dữ liệu qua các thanh ghi thích hợp rồi chuyển vào bộ đệm trong RAM để kernel phục vụ yêu cầu đọc của ứng dụng.

```text
Cảm biến → chân nhận → UART → driver → bộ đệm trong RAM → ứng dụng
                         │       ↑
                         └─ IRQ ─┘  CPU chuyển vào trình xử lý sự kiện
```

Ở phần cứng hỗ trợ DMA, bộ điều khiển có thể chuyển dữ liệu giữa thiết bị và RAM dưới sự điều phối của driver, giảm việc CPU phải tự chuyển từng phần dữ liệu. Một thiết bị cũng có thể được phục vụ bằng polling, tức phần mềm chủ động kiểm tra trạng thái. [Linux device I/O](https://docs.kernel.org/driver-api/device-io.html) · [Linux DMA API](https://docs.kernel.org/core-api/dma-api-howto.html)

## Ví dụ

Sau khi tắt hộp ghi nhiệt độ, file số đo đã được ghi bền vững lên bộ lưu trữ vẫn có thể đọc lại. Một số đo còn nằm trong bộ đệm RAM sẽ mất. Để biết dữ liệu sống sót qua việc mất điện hay không, hãy tìm nơi lần gần nhất dữ liệu đã thực sự được lưu.

## Câu hỏi

**SoC và bo mạch khác nhau thế nào?**
> SoC là một chip có CPU và các khối chức năng. Bo mạch là nơi nối chip này với nguồn, bộ nhớ, đầu cắm và các linh kiện khác.
>
> Xét ranh giới vật lý của thành phần. Một SoC có bộ điều khiển RAM, còn chip RAM có thể được gắn riêng trên bo mạch.
>
> Hai bo dùng cùng SoC vẫn có thể nối cảm biến vào những bộ điều khiển hoặc chân khác nhau.

**Vì sao thiết bị cần RAM khi đã có flash?**
> RAM là không gian làm việc của phần mềm. Flash là nơi giữ dữ liệu qua lần mất điện.
>
> Phân biệt dữ liệu cần trong lúc chạy với dữ liệu cần giữ khi tắt máy. Ví dụ, một image lưu trong flash có thể được mã khởi động nạp vào RAM để chạy.
>
> Một số nền tảng chạy được một phần mã trực tiếp từ bộ nhớ không mất dữ liệu. Chúng vẫn cần bộ nhớ làm việc cho dữ liệu thay đổi lúc chạy.

**Đọc một địa chỉ MMIO khác gì đọc RAM?**
> Địa chỉ RAM trỏ tới bộ nhớ lưu dữ liệu. Địa chỉ MMIO trỏ tới vùng được phần cứng dành cho một thiết bị.
>
> Ý nghĩa của thao tác phụ thuộc vùng địa chỉ và quy tắc của thiết bị. Đọc thanh ghi nhận của một UART có thể vừa lấy một byte vừa bỏ byte đó khỏi hàng đợi phần cứng.
>
> Cách đọc, ghi và tác dụng phụ của mỗi thanh ghi do tài liệu phần cứng quy định.

**Interrupt có mang số đo từ cảm biến không?**
> Interrupt là tín hiệu báo sự kiện. Bộ đệm hoặc thanh ghi dữ liệu là nơi giữ byte mà phần mềm có thể đọc.
>
> Phân biệt đường báo sự kiện với đường mang dữ liệu. UART có thể gửi interrupt để báo có byte. Driver lấy byte qua giao diện dữ liệu mà phần cứng cung cấp.
>
> Với polling, phần mềm vẫn có thể dùng giao diện dữ liệu đó sau khi đọc trạng thái thấy dữ liệu sẵn sàng.

## Hiểu nhầm thường gặp

- SoC, CPU core và bo mạch là ba đơn vị khác nhau. Chúng lần lượt là chip tích hợp, đơn vị chạy lệnh và nơi nối các linh kiện.
- Cùng một địa chỉ xuất hiện trong sơ đồ ngoại vi chỉ có nghĩa khi biết bản đồ địa chỉ của nền tảng đang xét.

## Liên quan

- Mã chạy lúc mới cấp điện dùng những tài nguyên nào được giải thích ở [03 · Quá trình boot](03-boot-sequence.md).
