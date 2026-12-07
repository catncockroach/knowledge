# Device Tree, driver và đường đi của dữ liệu

> Device Tree mô tả phần cứng cho hệ điều hành, còn driver dùng thông tin mà kernel cung cấp để điều khiển thiết bị.

## Tại sao cần biết

Kernel có thể hỗ trợ một loại UART, nhưng một bo mạch cụ thể còn phải cho Linux biết cổng nằm ở đâu và nối với nguồn tín hiệu nào. Phân biệt thông tin mô tả thiết bị, mã điều khiển và giao diện ứng dụng giúp hiểu vì sao từng bước có thể thành công hoặc thất bại.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Device Tree | Cây dữ liệu gồm các node và thuộc tính mô tả phần cứng | Truyền thông tin như loại thiết bị, vùng thanh ghi và interrupt cho hệ điều hành |
| DTS và DTB | DTS là dạng văn bản của mô tả, DTB là dạng nhị phân dùng khi bàn giao | Cho phép chỉnh mô tả ở dạng nguồn rồi cung cấp dữ liệu cho kernel |
| Thuộc tính `compatible` | Danh sách chuỗi nhận diện mô hình hoặc giao diện tương thích của một node | Giúp kernel và driver xác định thiết bị có thể được xử lý bằng cách nào |
| Driver | Mã trong kernel triển khai cách tương tác với một loại thiết bị | Khởi tạo phần cứng và cung cấp chức năng qua lớp kernel thích hợp |
| Binding và probe | Driver binding là việc gắn thiết bị với driver. Probe là bước driver thử khởi tạo một thiết bị phù hợp | Tạo liên kết quản lý và kiểm tra thiết bị có thể được đưa vào sử dụng |
| Device node | Một loại file đặc biệt, thường nằm dưới `/dev` | Cho ứng dụng mở giao diện của một số thiết bị bằng thao tác file |
| sysfs | Filesystem ảo thường được mount ở `/sys` | Cho userspace quan sát đối tượng và quan hệ mà kernel đang quản lý |

## Cách hoạt động

1. Trên hệ thống dùng Device Tree, kernel nhận DTB và đọc thông tin phần cứng. Một số node sẽ dẫn tới việc đăng ký thiết bị trên bus tương ứng.
2. Kernel tìm driver theo quy tắc so khớp của bus. Với nhiều thiết bị mô tả bằng Device Tree, driver có thể khai báo chuỗi `compatible` mà nó hỗ trợ.
3. Driver chạy probe và lấy các tài nguyên cần thiết, như vùng MMIO hoặc interrupt. Nếu thành công, nó đăng ký chức năng với lớp quản lý thích hợp, chẳng hạn lớp cổng serial.
4. Khi đã có giao diện userspace, ứng dụng mở cổng và yêu cầu đọc. Kernel có thể trả byte đã có trong bộ đệm hoặc chờ dữ liệu mới, tùy chế độ của cổng.

```text
Mô tả thiết bị → thiết bị được đăng ký → driver khởi tạo → giao diện serial
                                                              ↑
Tín hiệu cảm biến → UART → driver → bộ đệm của kernel ──────────┘
```

Bus có khả năng tự liệt kê thiết bị, như USB, có thể cung cấp thông tin nhận dạng theo giao thức bus. Các cơ chế mô tả và liệt kê có thể cùng tồn tại trên một hệ thống. [Linux và Device Tree](https://docs.kernel.org/devicetree/usage-model.html) · [Linux driver binding](https://docs.kernel.org/driver-api/driver-model/binding.html)

## Ví dụ

Trên QEMU ARM `virt`, hệ thống có thể dùng UART PL011. Khi driver serial hỗ trợ cổng đó và image cung cấp giao diện, Linux thường làm cổng đầu tiên xuất hiện dưới tên `/dev/ttyAMA0`. Dữ liệu mô tả cho kernel biết loại và tài nguyên của UART. Driver dùng những tài nguyên đó để đọc và ghi dữ liệu. [Thiết bị của QEMU ARM virt](https://www.qemu.org/docs/master/system/arm/virt.html)

### Thực hành ngắn

Nếu bạn có Linux ARM64 chạy trên QEMU `virt` đã thấy cổng `ttyAMA0`, dùng các lệnh chỉ đọc sau trên **guest**, tức hệ Linux chạy trong QEMU.

```sh
port=/sys/class/tty/ttyAMA0
ls -l /dev/ttyAMA0
ls -l "$port/device/driver"
if [ -r "$port/device/of_node/compatible" ]; then
    tr '\000' '\n' < "$port/device/of_node/compatible"
fi
```

Tìm ba dấu hiệu nếu image công bố chúng: đường dẫn ứng dụng mở, liên kết tới driver và chuỗi mô tả từ Device Tree. Sự xuất hiện của chúng cho thấy các bước đăng ký đã diễn ra ở mức tương ứng. Muốn xác nhận có tín hiệu và đọc được dữ liệu, cần phép đo hoặc dữ liệu đầu vào riêng. Nếu chưa có guest, hãy chỉ ra ba dấu hiệu tương ứng trong sơ đồ và giải thích vì sao có node trong Device Tree mới là bước đầu.

## Câu hỏi

**Linux biết bo mạch có thiết bị gì bằng cách nào?**
> Device Tree mô tả phần cứng bằng dữ liệu. Bus là cơ chế kết nối mà một số loại thiết bị có thể dùng để cung cấp thông tin nhận dạng.
>
> Cách phát hiện phụ thuộc thiết bị và nền tảng. UART gắn trong SoC thường cần mô tả về địa chỉ và interrupt. Thiết bị USB có thể báo danh tính khi bus phát hiện và hỏi nó.
>
> Thấy phần cứng trong mô tả hoặc trên bus mới xác định kernel có thông tin về thiết bị. Khả năng dùng nó còn phụ thuộc driver và quá trình khởi tạo.

**Một driver có thể điều khiển nhiều cổng UART không?**
> Driver chứa mã chung cho các thiết bị tương thích. Mỗi thiết bị là một đối tượng riêng với tài nguyên và trạng thái riêng.
>
> Một driver có thể được gắn cho nhiều thiết bị phù hợp. Hai UART cùng loại có thể dùng cùng mã driver nhưng có vùng thanh ghi khác nhau.
>
> Số cổng dùng được còn phụ thuộc phần cứng, cấu hình và kết quả khởi tạo của từng cổng.

**Sửa Device Tree có thay được việc bổ sung driver không?**
> Device Tree cung cấp dữ liệu mô tả. Driver cung cấp mã thực hiện các thao tác phần cứng.
>
> Phải có cả thông tin cần thiết và mã hỗ trợ. Sửa địa chỉ trong DTB có thể giúp driver sẵn có truy cập đúng thiết bị. Nếu kernel thiếu mã điều khiển, thuộc tính mới không tự tạo được mã đó.
>
> Đổi `compatible` chỉ hợp lý khi phần cứng thực sự tương thích với cách driver điều khiển nó.

**Khi ứng dụng ghi một byte ra UART, ai làm cho tín hiệu xuất hiện trên chân truyền?**
> Ứng dụng gửi yêu cầu qua giao diện serial. Driver điều phối việc ghi. Bộ điều khiển UART chuyển byte thành tín hiệu nối tiếp.
>
> Hãy phân biệt nơi phần mềm yêu cầu thao tác và nơi phần cứng tạo tín hiệu. Với một cổng serial đã mở, kernel nhận yêu cầu, driver đưa dữ liệu vào hàng truyền, rồi UART phát tín hiệu theo cấu hình.
>
> Một lệnh ghi được chấp nhận có thể chỉ xác nhận dữ liệu đã vào bộ đệm. Thiết bị bên kia nhận được hay chưa cần bằng chứng riêng.

## Hiểu nhầm thường gặp

- Một node trong Device Tree, một driver đã bind và một giao diện sẵn sàng cho ứng dụng là ba trạng thái khác nhau.
- Tên dưới `/dev` phản ánh cách kernel và userspace đặt tên giao diện. Dùng thêm thông tin từ sysfs hoặc tài liệu bo mạch để xác định cổng vật lý.

## Liên quan

- Các thanh ghi, MMIO và interrupt được giới thiệu ở [02 · Phần cứng](02-hardware-foundations.md).
- Các điều kiện để chương trình đọc cổng chạy được trên target thuộc [07 · Cross-compilation và ABI](07-cross-compilation-and-abi.md).
