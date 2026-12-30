# Zentra

[English](README.md) | Tiếng Việt

Zentra là app xem chart và giao dịch trên Windows cho MetaTrader 5 và crypto: vẽ và phân tích, đặt lệnh trên chart, backtest chiến lược và ghi nhật ký giao dịch trong một cửa sổ.

[**Tải bản mới nhất**](https://github.com/abcxyzerq/Zentra-Release/releases/latest) (Windows 10 hoặc 11, 64-bit)

## Cài đặt

Bạn cần Windows 10 hoặc 11 (64-bit). MetaTrader 5 chỉ cần khi xem mã của sàn môi giới: nếu chỉ dùng Crypto, bạn làm đến hết bước 2 là xong.

### 1. Tải về

Mở [bản phát hành mới nhất](https://github.com/abcxyzerq/Zentra-Release/releases/latest) và tải ba file này ở mục **Assets**.

![Ba file ở mục Assets](images/1-download.png)

### 2. Cài Zentra

Chạy `Zentra_X.Y.Z_x64-setup.exe`. Không cần quyền quản trị. Bộ cài chưa được ký số nên Windows có thể cảnh báo: bấm **More info**, rồi **Run anyway**. Chỉ làm vậy với file tải từ trang này.

![Bấm More info, rồi Run anyway](images/2-smartscreen.png)

Đọc thỏa thuận cấp phép (có bản tiếng Việt ở bên dưới) và bấm **I Agree**. Sau đó Zentra có trong Start menu.

![Bấm I Agree trong bộ cài](images/3-installer.png)

### 3. Chép Expert Advisor vào MetaTrader 5

1. Trong MetaTrader 5, chọn **File > Open Data Folder**.
2. Mở `MQL5`, rồi `Experts`, và chép `ZentraBridge.ex5` cùng `ZentraAlgo.ex5` vào đó. Hai file đã được biên dịch sẵn.
3. Ở khung **Navigator**, bấm chuột phải vào **Expert Advisors** và chọn **Refresh**.

### 4. Cho phép kết nối

Chọn **Tools > Options**, mở tab **Experts** và đặt như trong hình:

- Tích **Allow algorithmic trading** và bỏ tích bốn ô **Disable algorithmic trading...**, để không phải bật lại mỗi lần đổi tài khoản.
- Tích **Allow WebRequest for listed URL**, bấm đúp vào **add new URL**, gõ `127.0.0.1` và nhấn Enter.
- Để tắt **Allow DLL imports**. Zentra không cần mục này.

![Tab Experts trong Options](images/4-options.png)

Với cài đặt này, mọi Expert Advisor đang gắn trên chart cũng giao dịch được trên tài khoản bạn đăng nhập sau đó. Hãy kiểm tra đang mở tài khoản nào trước khi chạy chiến lược.

### 5. Gắn ZentraBridge vào chart

Kéo **ZentraBridge** từ Navigator vào một chart bất kỳ. Một chart là đủ cho mọi mã. Nút **Algo Trading** trên thanh công cụ phải bật thì mới đặt lệnh được.

![Kéo ZentraBridge vào chart](images/5-attach.png)

Tích **Allow Algo Trading** để đặt lệnh từ Zentra, rồi bấm **OK**.

![Tích Allow Algo Trading, rồi bấm OK](images/5-allow.png)

Muốn chạy chiến lược thật, gắn **ZentraAlgo** theo cách tương tự vào một chart khác: mỗi chart chỉ giữ một Expert Advisor.

### 6. Mở Zentra

Mở Zentra từ Start menu và để MetaTrader 5 chạy. Khi hai bên nhận ra nhau, Zentra báo đã kết nối với MetaTrader 5.

![Zentra với dữ liệu demo](images/zentra.png)

### Không kết nối được

- `127.0.0.1` có trong danh sách ở bước 4, không kèm `http://`.
- ZentraBridge đang nằm trên một chart đang mở, và MetaTrader 5 đã đăng nhập tài khoản.
- Tab **Experts** ở cuối cửa sổ MetaTrader 5 ghi rõ lý do.

## Giấy phép

Zentra là phần mềm đóng, sử dụng theo [Thỏa thuận cấp phép người dùng cuối Zentra](LICENSE). MetaTrader là nhãn hiệu của MetaQuotes Ltd. Zentra không liên kết với MetaQuotes.
