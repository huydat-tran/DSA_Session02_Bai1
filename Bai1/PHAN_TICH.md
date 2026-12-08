# PHÂN TÍCH VÀ THIẾT KẾ: ĐƠN GIAO TRONG NGÀY GHTK

## 1. Input / Output

  -------------------------------------------------------------------------------------------------------------
  Chức năng         Dữ liệu nhập      Kết quả in ra khi Thông báo trong các bẫy
                    (kiểu)            hợp lệ            
  ----------------- ----------------- ----------------- -------------------------------------------------------
  1\. Xem danh sách Không cần nhập    Hiển thị danh     Nếu danh sách rỗng: `Danh sách đơn đang trống.`
  đơn                                 sách đơn theo số  
                                      thứ tự, tổng số   
                                      đơn và tổng tiền  
                                      thu hộ            

  2\. Thêm đơn mới  Mã đơn (`str`),   Thêm đơn vào cuối Mã đơn trống hoặc trùng; người nhận trống; quận trống;
                    người nhận        danh sách; thông  tiền thu hộ không phải số nguyên không âm
                    (`str`), quận     báo mã đơn vừa    
                    (`str`), tiền thu thêm và số lượng  
                    hộ (`str`)        đơn hiện tại      

  3\. Tra cứu đơn   Mã đơn cần tìm    Nếu tìm thấy:     Nếu không tìm thấy: thông báo mã đơn không tồn tại và
                    (`str`)           hiển thị thông    số lần so sánh
                                      tin đơn và số lần 
                                      so sánh mã        

  4\. Đếm đơn theo  Tên quận (`str`)  Hiển thị số lượng Nếu tên quận trống: `Lỗi: Quận không được để trống`
  quận                                đơn thuộc quận    
                                      được nhập         

  Menu              Lựa chọn chức     Gọi chức năng     Nếu nhập sai:
                    năng (`str`)      tương ứng với lựa `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`
                                      chọn từ 1 đến 5   
  -------------------------------------------------------------------------------------------------------------

**Lưu ý về dữ liệu đầu vào:**

-   Dữ liệu nhận từ `input()` ban đầu đều có kiểu chuỗi (`str`).
-   Mã đơn được loại bỏ khoảng trắng ở hai đầu và chuyển thành chữ in
    hoa.
-   Tên người nhận và quận được loại bỏ khoảng trắng ở hai đầu.
-   Tiền thu hộ được chuyển sang kiểu số nguyên (`int`) sau khi kiểm tra
    hợp lệ.
-   Tiền thu hộ phải là số nguyên không âm.

## 2. Luồng chương trình

Chương trình bắt đầu bằng việc gọi `make_orders()` để tạo danh sách đơn
hàng ban đầu từ dữ liệu mẫu.

Sau đó, chương trình sử dụng vòng lặp `while True` để hiển thị menu và
nhận lựa chọn từ người dùng. Cấu trúc `match-case` được sử dụng để phân
nhánh và gọi chức năng tương ứng.

**Luồng xử lý chính:**

1.  Khởi tạo danh sách đơn hàng bằng `make_orders()`.
2.  Hiển thị menu chức năng.
3.  Nhận lựa chọn từ người dùng.
4.  Sử dụng `match-case` để xác định chức năng:
    -   Chọn `1`: hiển thị danh sách đơn và tổng tiền thu hộ.
    -   Chọn `2`: nhập thông tin và thêm đơn mới.
    -   Chọn `3`: nhập mã và tra cứu đơn hàng.
    -   Chọn `4`: nhập tên quận và đếm số đơn.
    -   Chọn `5`: in thông báo kết thúc và dùng `break` để thoát vòng
        lặp.
    -   Trường hợp khác: in thông báo lựa chọn không hợp lệ và tiếp tục
        vòng lặp.
5.  Nếu chưa thoát, quay lại bước 2.

**Các hàm nghiệp vụ trong `don_hang.py`:**

  -----------------------------------------------------------------------
  Hàm                                 Nhiệm vụ
  ----------------------------------- -----------------------------------
  `make_orders()`                     Tạo bản sao danh sách đơn hàng mẫu

  `money()`                           Định dạng số tiền có dấu phân cách
                                      hàng nghìn và ký hiệu đồng

  `format_order()`                    Định dạng thông tin một đơn hàng
                                      thành chuỗi

  `total_cod()`                       Tính tổng số đơn và tổng tiền thu
                                      hộ

  `find_order()`                      Tìm đơn theo mã và đếm số lần so
                                      sánh

  `add_order()`                       Kiểm tra dữ liệu và thêm đơn mới
                                      vào danh sách

  `count_by_district()`               Đếm số đơn thuộc một quận
  -----------------------------------------------------------------------

## 3. Số lần so sánh của tra cứu

Chương trình sử dụng **Linear Search (tìm kiếm tuyến tính)**: duyệt lần
lượt từng đơn hàng từ đầu danh sách và so sánh mã đơn cho đến khi tìm
thấy hoặc duyệt hết danh sách.

  Trường hợp              5 đơn mẫu   n đơn
  --------------------- ----------- -------
  Mã ở đầu danh sách          1 lần   1 lần
  Mã ở cuối danh sách         5 lần   n lần
  Mã không tồn tại            5 lần   n lần

**Giải thích:**

-   **Mã ở đầu:** tìm thấy ngay tại phần tử đầu tiên nên chỉ cần 1 lần
    so sánh.
-   **Mã ở cuối:** phải duyệt qua toàn bộ danh sách mới tìm thấy nên cần
    5 lần với 5 đơn.
-   **Mã không tồn tại:** phải kiểm tra hết tất cả đơn hàng nhưng vẫn
    không tìm thấy nên cần 5 lần với 5 đơn.

Với danh sách có `n` đơn:

-   Trường hợp tốt nhất: 1 lần so sánh, tương ứng O(1).
-   Trường hợp xấu nhất: `n` lần so sánh, tương ứng O(n).
-   Trường hợp trung bình: khoảng `(n + 1) / 2` lần so sánh nếu mã cần
    tìm chắc chắn tồn tại và có khả năng nằm đều ở mọi vị trí; độ phức
    tạp vẫn là O(n).

## 4. Big-O

  -----------------------------------------------------------------------
  Chức năng               Big-O thời gian         Lý do
  ----------------------- ----------------------- -----------------------
  Xem danh sách đơn và    O(n)                    Duyệt toàn bộ danh sách
  tổng tiền thu hộ                                để in từng đơn và tính
                                                  tổng tiền thu hộ

  Thêm đơn mới            O(n)                    Phải duyệt danh sách để
                                                  kiểm tra mã đơn đã tồn
                                                  tại hay chưa; thao tác
                                                  `append()` ở cuối danh
                                                  sách có độ phức tạp
                                                  khấu hao O(1)

  Tra cứu đơn theo mã     O(n)                    Sử dụng tìm kiếm tuyến
                                                  tính; trong trường hợp
                                                  xấu nhất phải so sánh
                                                  với toàn bộ `n` đơn

  Đếm đơn theo quận       O(n)                    Duyệt toàn bộ danh sách
                                                  để kiểm tra quận của
                                                  từng đơn và đếm số đơn
                                                  phù hợp

  Hiển thị menu và xử lý  O(1)                    Số lựa chọn trong menu
  một lựa chọn                                    cố định, không phụ
                                                  thuộc vào số lượng đơn
                                                  hàng
  -----------------------------------------------------------------------

**Nhận xét:**

Các chức năng xử lý danh sách trong bài chủ yếu có độ phức tạp thời gian
O(n), vì cần duyệt qua danh sách đơn hàng. Riêng thao tác thêm đơn có
bước kiểm tra trùng mã nên tổng độ phức tạp vẫn là O(n), dù thao tác
thêm phần tử vào cuối danh sách thường có độ phức tạp khấu hao O(1).

Với quy mô dữ liệu lớn, nếu cần tra cứu mã đơn thường xuyên, có thể cân
nhắc sử dụng `dict` để lưu mã đơn làm khóa. Cách này có thể đưa thời
gian tra cứu trung bình xuống O(1), đổi lại cần thêm bộ nhớ để lưu cấu
trúc dữ liệu.
