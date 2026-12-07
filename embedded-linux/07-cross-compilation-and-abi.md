# Cross-compilation, toolchain và ABI

> Cross-compilation tạo mã thực thi cho thiết bị đích từ máy phát triển, theo các quy ước mà CPU và hệ thống đích hiểu được.

## Tại sao cần biết

Bạn viết chương trình ghi nhiệt độ trên laptop x86-64, nhưng thiết bị dùng ARM64. Cùng một mã nguồn C có thể được dịch cho cả hai. File đã dịch mang theo lựa chọn về tập lệnh, định dạng và cách nó tương tác với phần còn lại của hệ thống.

## Khái niệm cốt lõi

| Thành phần | Là gì | Dùng để |
|---|---|---|
| Máy phát triển và target | Máy phát triển chạy công cụ build. Target là hệ thống sẽ chạy kết quả | Xác định nơi công cụ chạy và nơi chương trình chạy |
| ISA (Instruction Set Architecture) | Quy ước của CPU về lệnh máy, thanh ghi và hành vi cơ bản khi thực thi | Cho công cụ sinh mã mà CPU tương ứng có thể chạy |
| ABI (Application Binary Interface) | Quy ước giữa các thành phần ở mức mã đã dịch, như cách truyền tham số và biểu diễn kiểu dữ liệu | Cho các thành phần được biên dịch riêng phối hợp khi chạy |
| ELF | Định dạng file mà Linux dùng cho nhiều chương trình, thư viện và file trung gian | Ghi thông tin như kiến trúc đích, các vùng cần nạp và loader được yêu cầu |
| Toolchain | Bộ công cụ và thành phần phát triển, gồm trình biên dịch, trình liên kết, header và thư viện đích tùy cấu hình | Tạo và liên kết binary cho môi trường đích |
| Sysroot | Cây thư mục dùng khi build có các file phát triển của target, như header và thư viện | Cho toolchain tìm tài nguyên của đích thay vì vô tình dùng file của máy phát triển |
| Dynamic loader | Chương trình hỗ trợ nạp ELF liên kết động và các thư viện cần khi chạy | Hoàn tất việc chuẩn bị binary trước khi mã ứng dụng bắt đầu |

## Cách hoạt động

1. Compiler và assembler tạo mã máy cho kiến trúc đích. Linker kết hợp các phần mã và xử lý tham chiếu giữa chúng.
2. ELF đầu ra ghi thông tin để hệ điều hành biết cách nạp chương trình. Với một ELF liên kết động thông thường, thông tin đó gồm đường dẫn của dynamic loader.
3. Trên target, kernel xử lý yêu cầu thực thi. Nếu ELF cần loader, hệ thống phải tìm được loader tại đường dẫn mà binary yêu cầu. Loader tiếp tục xử lý các thư viện dùng chung cần thiết.

```text
Máy phát triển                       Target
mã nguồn → toolchain → ELF ─────────→ kernel → loader nếu cần → ứng dụng
               ↑                                      ↓
            sysroot                            thư viện của target
```

ISA cho biết mã máy dành cho CPU nào. ABI bổ sung các quy ước để những thành phần đã dịch gọi được nhau. ELF chứa thông tin để các công cụ và hệ điều hành xử lý file. [Arm ELF ABI](https://github.com/ARM-software/abi-aa/blob/main/aaelf64/aaelf64.rst) · [Linux execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html)

## Ví dụ

Kết quả `readelf -h` có trường `Machine` là `AArch64` cho một ELF ARM64. Kết quả `readelf -l` có thể cho thấy file yêu cầu một bộ nạp như `/lib/ld-linux-aarch64.so.1`. Ngay cả trên một thiết bị ARM64, file vẫn có thể không chạy nếu bộ nạp mà nó yêu cầu không có. Đây là hai kiểm tra riêng. [GNU readelf](https://sourceware.org/binutils/docs/binutils/readelf.html) · [Linux execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html)

### Thực hành ngắn

Trên máy Linux đã có `readelf`, xem một chương trình sẵn có. Dùng `/bin/cat` nếu file đó tồn tại.

```sh
readelf -h /bin/cat
readelf -l /bin/cat
```

Ghi lại trường `Machine` và dòng `Requesting program interpreter` nếu có. Nếu đã có compiler C cho x86-64 và cross-compiler `aarch64-linux-gnu-gcc` cho Linux ARM64, thử tạo hai ELF từ cùng một file trong thư mục thử nghiệm.

```sh
printf '%s\n' 'int main(void) { return 0; }' > hello.c
cc -o hello-host hello.c
aarch64-linux-gnu-gcc -o hello-arm64 hello.c
readelf -h hello-host
readelf -h hello-arm64
readelf -l hello-arm64
```

Đối chiếu `Machine` giữa hai file. Nếu chỉ có một binary, vẫn có thể trả lời hai câu từ ví dụ: file dành cho CPU nào, và target phải có file nào để nạp được chương trình liên kết động?

## Câu hỏi

**Vì sao một binary build thành công có thể không chạy trên target?**
> Build là bước tạo file thực thi. Target là môi trường dùng file đó, gồm CPU, kernel và phần mềm cần lúc chạy.
>
> Build thành công xác nhận công cụ đã tạo được đầu ra theo cấu hình build. Target còn phải hỗ trợ tập lệnh, định dạng và môi trường mà đầu ra đòi hỏi. Laptop x86-64 và target ARM64 thường cần hai binary khác nhau của cùng chương trình.
>
> Cơ chế mô phỏng hoặc tương thích có thể chạy một số binary ngoại kiến trúc. Điều đó phụ thuộc môi trường thực thi.

**ISA và ABI khác nhau thế nào?**
> ISA là quy ước về lệnh với CPU. ABI là quy ước để các thành phần ở mức binary phối hợp với nhau.
>
> Dùng ISA để xét CPU có hiểu lệnh không. Dùng ABI để xét cách các thành phần truyền tham số, trả kết quả hoặc dùng dữ liệu có ăn khớp không.
>
> Hai thành phần cùng nhắm tới một ISA vẫn cần dùng các quy ước ABI tương thích tại giao diện mà chúng chia sẻ.

**Sysroot và root filesystem của thiết bị có phải cùng một thứ không?**
> Sysroot là cây tài nguyên dùng khi build. Root filesystem là cây gốc của hệ thống khi chạy.
>
> Phân biệt theo giai đoạn sử dụng. Sysroot có thể chứa header cho compiler. Root filesystem cần thư viện thực thi cho ứng dụng, nhưng hệ thống có thể chạy mà không chứa header.
>
> Hai cây có thể có file chung hoặc được tạo từ cùng nguồn. Chúng phục vụ hai yêu cầu khác nhau.

**Vì sao shell có thể báo không tìm thấy file dù binary có mặt?**
> ELF liên kết động có thể chỉ định một chương trình nạp gọi là interpreter. Khi thực thi, kernel cần tìm được interpreter được ghi trong ELF.
>
> Tìm đủ file tham gia thao tác thực thi. Nếu binary tồn tại mà đường dẫn interpreter không có, yêu cầu vẫn có thể trả lỗi không tìm thấy.
>
> Với script, thiếu chương trình trong dòng `#!` có thể gây triệu chứng tương tự. Dùng `readelf -l` cho ELF và xem dòng đầu cho script.

## Hiểu nhầm thường gặp

- `64-bit` mô tả một đặc tính chung. Cần trường kiến trúc để phân biệt ELF x86-64 và ELF ARM64.
- `readelf` đọc cấu trúc của file mà không thực thi chương trình trong đó.

## Liên quan

- Các file mà ứng dụng nhìn thấy trên thiết bị được giải thích ở [05 · Root filesystem và init](05-root-filesystem-and-init.md).
- Cách đưa binary vào image nằm ở [08 · System image](08-system-images.md).
