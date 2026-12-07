# Kernel và userspace

> Kernel quản lý tài nguyên chung và cho các tiến trình trong userspace yêu cầu thao tác thông qua những giao diện xác định.

## Tại sao cần biết

Khi chương trình ghi nhiệt độ báo lỗi đọc file, có thể chương trình chọn sai đường dẫn hoặc kernel từ chối thao tác vì tài khoản thiếu quyền. Hiểu ranh giới kernel và userspace giúp tìm đúng nơi quyết định kết quả.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Kernel space | Môi trường thực thi có đặc quyền của kernel | Chạy mã quản lý bộ nhớ, tiến trình và thiết bị |
| User space | Môi trường thực thi của ứng dụng với các giới hạn do kernel và phần cứng kiểm soát | Cô lập ứng dụng và cấp quyền qua các giao diện xác định |
| Process | Một thể hiện đang chạy của chương trình, có PID và trạng thái do kernel quản lý | Theo dõi tài nguyên, quyền và vòng đời thực thi |
| System call | Điểm vào kernel theo giao diện mà kernel cung cấp | Yêu cầu mở file, đọc dữ liệu hoặc thực hiện thao tác hệ thống khác |
| File descriptor | Số nguyên mà một tiến trình dùng để tham chiếu tài nguyên I/O đã mở | Đọc, ghi hoặc đóng đối tượng mà không phải tìm lại nó bằng tên |
| Quyền truy cập | Quy tắc kernel dùng cùng thông tin định danh của tiến trình khi xử lý yêu cầu | Giới hạn thao tác lên file hoặc thiết bị |

## Cách hoạt động

1. Chương trình yêu cầu mở một đường dẫn. Thư viện có thể chuyển yêu cầu đó thành system call như `openat`.
2. Kernel phân giải đường dẫn và kiểm tra quyền tại bước mở. Nếu thành công, kernel trả về file descriptor cho tiến trình.
3. Chương trình yêu cầu `read` với descriptor. Kernel lấy dữ liệu qua lớp filesystem hoặc trình điều khiển thích hợp và trả kết quả về userspace.

```text
Ứng dụng → mở đường dẫn → kernel kiểm tra → nhận descriptor
Ứng dụng → đọc descriptor → kernel tìm dữ liệu → nhận byte hoặc lỗi
```

Nhiều hàm thư viện xử lý dữ liệu ngay trong userspace. Giao diện ở mã nguồn và tên system call quan sát được có thể khác nhau, tùy thư viện và kiến trúc. [Linux syscall(2)](https://man7.org/linux/man-pages/man2/syscall.2.html) · [Linux open(2)](https://man7.org/linux/man-pages/man2/open.2.html)

## Ví dụ

`cat readings.txt` mở file, đọc nội dung và ghi ra đầu ra chuẩn. Một lỗi ở thao tác mở có thể xuất hiện dù chương trình `cat` đã chạy được. Với chương trình đo nhiệt độ, phân biệt lỗi chạy chương trình với lỗi đọc dữ liệu giúp thu hẹp nguyên nhân.

### Thực hành ngắn

Trong một thư mục thử nghiệm trên Linux, tạo file nhỏ và dùng `strace` nếu công cụ đã có. `strace` hiển thị system call của chương trình mà nó theo dõi.

```sh
printf '%s\n' '24.5' > readings.txt
strace -e trace=open,openat,read,write cat -n readings.txt
```

Tìm lần mở đường dẫn `readings.txt`, ghi lại descriptor được trả về và tìm lần đọc trên cùng descriptor. Tùy chọn `-n` yêu cầu `cat` đọc nội dung để đánh số dòng trước khi ghi. Các dòng mở thư viện có thể xuất hiện trước. Nếu chưa có `strace`, dự đoán thứ tự mở, đọc và in ra từ sơ đồ trên.

## Câu hỏi

**Kernel space và user space khác nhau ở quyền gì?**
> Kernel space thực thi mã quản lý hệ thống với đặc quyền. User space thực thi ứng dụng trong môi trường bị giới hạn.
>
> Thao tác cần đặc quyền phải đi qua cơ chế mà kernel cho phép. Ví dụ, ứng dụng mở file bằng system call, còn kernel kiểm tra yêu cầu.
>
> Ứng dụng chạy dưới tài khoản root vẫn là tiến trình userspace. Danh tính đó có thể thay đổi quyền được kernel cấp.

**Một file chương trình có thể tạo ra nhiều process không?**
> File chương trình chứa mã có thể chạy. Process có PID và trạng thái của một lần thực thi.
>
> Một file có thể được dùng để chạy nhiều tiến trình độc lập. Hai cửa sổ chạy cùng một chương trình có thể dùng chung file mã nhưng có PID và dữ liệu đang xử lý riêng.
>
> Tiến trình Linux cũng có thể thay chương trình đang chạy bằng `execve` mà giữ PID.

**Vì sao cần file descriptor sau khi mở file?**
> Đường dẫn dùng để tìm đối tượng. File descriptor tham chiếu một tài nguyên đã mở trong tiến trình.
>
> Sau khi mở, các thao tác tiếp theo dùng descriptor để làm việc trên đối tượng đó. Hai tiến trình cùng có số descriptor 3 vẫn có thể dùng hai file khác nhau.
>
> Descriptor cũng có thể đại diện cho đối tượng I/O khác, chẳng hạn ống truyền dữ liệu giữa các tiến trình.

**Có phải mỗi hàm mà ứng dụng gọi đều là system call?**
> Hàm thư viện là mã được ứng dụng gọi. System call chuyển một yêu cầu sang kernel.
>
> Hãy tìm nơi công việc thực sự được thực hiện. So sánh hai chuỗi trong RAM thường xử lý ngay trong userspace. Mở file cần kernel phân giải đường dẫn và kiểm tra quyền.
>
> Một hàm thư viện có thể gọi nhiều system call, một system call hoặc xử lý hoàn toàn tại chỗ.

## Hiểu nhầm thường gặp

- Có quyền đọc một đường dẫn còn phụ thuộc việc được đi qua các thư mục dẫn tới nó.
- Đọc file có thể được phục vụ từ dữ liệu kernel đã lưu trong RAM. Một lần `read` thành công không cho biết thiết bị lưu trữ vừa được truy cập.

## Liên quan

- Tiến trình userspace đầu tiên được giải thích ở [05 · Root filesystem và init](05-root-filesystem-and-init.md).
- Đọc thêm về hành vi của [process khi execve](https://man7.org/linux/man-pages/man2/execve.2.html) và [Linux path resolution](https://man7.org/linux/man-pages/man7/path_resolution.7.html).
