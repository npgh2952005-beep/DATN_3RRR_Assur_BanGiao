# Bàn giao đồ án: cơ cấu 3RRR và Assur

Kho này chứa hai gói chạy độc lập. Mỗi ZIP có mã nguồn, dữ liệu và trang hướng dẫn riêng. Hãy giải nén ZIP trước khi chạy; không chạy Python trực tiếp bên trong ZIP.

| Phần | Gói tải xuống | Nội dung |
|---|---|---|
| Cơ cấu 3RRR, Chương 4 | [`Ban_giao_3RRR_Chuong4.zip`](Ban_giao_3RRR_Chuong4.zip) | Mã, dữ liệu Gröbner, nội suy hệ số, CSE, nghiệm và kiểm chứng; có PySR tùy chọn. |
| Cơ cấu Assur, Chương 4–5 | [`Assur_Ban_giao_v2.zip`](Assur_Ban_giao_v2.zip) | Mã Laurent/CSE, phép giải và kiểm chứng, đối chứng Rojas, bộ dữ liệu 120 cấu hình và kết quả đã lưu. |

## 1. Chuẩn bị trên Windows

1. Cài Python 3.14 bản 64 bit. Khi cài, bật tùy chọn thêm Python vào `PATH` nếu trình cài đặt có hiển thị.
2. Tải ZIP cần làm từ trang GitHub và giải nén bằng **Extract All**. Giữ nguyên cấu trúc thư mục bên trong gói.
3. Mở thư mục con `3RRR` hoặc `Assur` trong File Explorer. Bấm vào thanh địa chỉ, gõ `powershell`, rồi Enter. Cửa sổ cần hiện dấu nhắc `PS ...>`.
4. Không gõ các lệnh dưới đây vào Python IDLE. Nếu thấy `>>>`, gõ `exit()` để thoát rồi mở PowerShell như bước 3.
5. Dùng một môi trường Python riêng cho từng gói. Không cài chung thư viện của hai gói vào Python hệ thống.

## 2. Chạy gói 3RRR từ đầu

### 2.1 Cài thư viện

Trong thư mục `3RRR`, chạy từng lệnh một:

```powershell
py -3.14 --version
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

Nếu `py` không được nhận diện hoặc không khởi chạy được (ví dụ báo lỗi từ alias `WindowsApps`), dùng đường dẫn Python 3.14 mặc định ở Windows:

```powershell
& "$env:LOCALAPPDATA\Python\pythoncore-3.14-64\python.exe" -m venv .venv
```

Nếu Python được cài ở nơi khác, thay đường dẫn trên bằng đường dẫn thật tới `python.exe`. Chỉ chạy tiếp khi pip cài xong và `pip check` báo `No broken requirements found`.

### 2.2 Chạy thử nhanh

```powershell
.\.venv\Scripts\python.exe run.py demo
```

Lệnh này chạy các ví dụ và phép kiểm tra đã chuẩn bị sẵn. Các CSV và ảnh mới do lệnh tạo nằm ngay trong thư mục `3RRR`; `run.py` ghi log cạnh mã nguồn với tên `log_*.txt`. Thư mục `Doi_chieu` chứa các bảng và hình tham chiếu đã đóng gói sẵn. Lệnh có thể mất vài phút tùy máy.

Đọc kết quả theo thứ tự:

1. Mở `Doi_chieu\ket_qua_6_mode_p0.csv` và `ket_qua_6_mode_p1.csv`.
2. Mỗi hàng là một tư thế; xem tọa độ, góc và `max_loop_error`.
3. Mở `Doi_chieu\audit.csv` để xem kiểm tra hội tụ Newton trên tập kiểm tra.
4. Xem `Doi_chieu\p0.png`, `Doi_chieu\p1.png` để hình dung các nhánh lắp.
5. Các file `log_*.txt` cho biết lệnh con nào chạy và dòng lỗi cuối nếu có.

### 2.3 Kiểm tra công thức chính xác

```powershell
.\.venv\Scripts\python.exe exact.py
```

`exact.py` kiểm tra các bước biến đổi đại số và hệ số đa thức bằng số hữu tỉ. Một nghiệm của đa thức một biến chỉ là ứng viên; mã giải vẫn phải thử dấu, dựng lại tọa độ và kiểm tra các ràng buộc ban đầu.

### 2.4 Chạy bộ hệ số có sẵn

```powershell
.\.venv\Scripts\python.exe run.py cached
```

Lệnh này chạy Step 1 và tính hệ số `a6`, rồi dùng các hệ số `a5…a0` đã có trong gói. Sau đó ghép đa thức, gom CSE, giải và kiểm tra. Đây là đường chạy khuyến nghị để nắm toàn quy trình mà không phải nội suy lại toàn bộ hệ số.

### 2.5 Tính lại toàn bộ hệ số

```powershell
.\.venv\Scripts\python.exe run.py rebuild
```

Đây là đường chạy dài: lần lượt tính Step 1 rồi nội suy `a6, a5, …, a0`, ghép đa thức, tạo biểu thức CSE và giải. Mỗi bước ghi log riêng. Thời gian phụ thuộc cấu hình máy; không chạy `cached` và `rebuild` đồng thời trong cùng thư mục vì cả hai cập nhật các tệp đầu ra.

Muốn chỉ hoàn tất phần ghép và giải bằng các hệ số đang có:

```powershell
.\.venv\Scripts\python.exe run.py finish
```

### 2.6 PySR là phần tùy chọn

Các công thức PySR và chỉ số kiểm tra đã lưu sẵn trong `NEW_train`, `STEP5_PYSR_MODELS` và các thư mục đối chiếu. Muốn tạo dữ liệu và huấn luyện lại:

```powershell
.\.venv\Scripts\python.exe -m pip install -r training.txt
.\.venv\Scripts\python.exe run.py data
.\.venv\Scripts\python.exe run.py short
.\.venv\Scripts\python.exe run.py train
```

`short` là lượt ngắn để thử cài đặt. `train` là quy trình dài (150 vòng theo cấu hình gói), có thể cần Julia tải/biên dịch thư viện ở lần đầu và cần mạng. Theo dõi `log_train pysr_CSE.txt`. Sau huấn luyện, mở `NEW_train\validation_metrics.json` và các bảng `hall_of_fame_clean_*.csv`. PySR dự đoán một nhánh để tạo giá trị khởi tạo; kết quả vẫn cần bước Newton và kiểm tra. Dữ liệu huấn luyện trong gói không đại diện cho mọi nhánh lắp.

## 3. Chạy gói Assur từ đầu

### 3.1 Cài thư viện

Mở PowerShell tại thư mục `Assur` và chạy:

```powershell
py -3.14 --version
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

Nếu máy không nhận `py` hoặc `py` không khởi chạy được, dùng cùng cách thay thế đường dẫn `python.exe` ở mục 2.1.

### 3.2 Chạy một cấu hình

```powershell
.\.venv\Scripts\python.exe mot_mau.py 0
```

Mã mẫu hợp lệ từ `0` đến `119`. Lệnh in 15 tham số và số nhánh, đồng thời tạo `he_so_0.csv` và `tu_the_0.csv` trong thư mục `Assur`.

- `he_so_0.csv`: các hàng `R`, `B` và 19 hệ số đa thức `a0…a18`; cột `exact` giữ phân số chính xác.
- `tu_the_0.csv`: nghiệm đầu ra theo sáu biến `x,y,u1,v1,u2,v2`; `u` và `v` là cos/sin của góc tương ứng.
- Cột `method` phân biệt `direct`, `old`, `rojas`. Số dòng của từng phương pháp phải khớp với số tư thế tham chiếu trong bộ dữ liệu.

Để chạy mẫu khác, thay `0` bằng mã khác, ví dụ `110`. Chạy lại cùng mã sẽ ghi đè hai file đầu ra cùng tên.

### 3.3 Đối chứng 8 nghiệm với Rojas

```powershell
.\.venv\Scripts\python.exe compare_rojas.py
```

Chương trình dựng lại ví dụ Type III trong bài báo, so sánh nghiệm hình học giữa cách Rojas và Laurent/CSE. Các bảng CSV bắt đầu bằng `rojas_` được ghi tại thư mục hiện hành. Các bảng đối chứng có sẵn cũng nằm trong `Doi_chieu`. Đọc cùng nhau `rojas_ab_states.csv`, `rojas_ab_times.csv`, `rojas_ab_cse.csv` và `rojas_ab_rojas.csv`; không so trực tiếp hệ số của đa thức nếu hai phương pháp dùng biến hoặc tỷ lệ biến khác nhau.

### 3.4 Đối chứng 120 cấu hình

```powershell
.\.venv\Scripts\python.exe run_three120.py
.\.venv\Scripts\python.exe summary_three.py
```

Chạy lệnh đầu đến khi PowerShell trả lại dấu nhắc. Script chạy tuần tự 120 bộ tham số và ghi `three120.csv` ở thư mục `Assur`. Lệnh thứ hai tổng hợp thời gian và sai số. Có thể mất nhiều thời gian; không mở CSV bằng Excel khi chương trình đang ghi.

Trong `three120.csv`, các nhóm cột `old`, `rojas`, `direct` là ba cách giải; hậu tố `poly`, `roots`, `lift`, `total` là thời gian theo công đoạn; `real`, `candidates`, `poses` là số nghiệm theo từng giai đoạn; `residual` là sai số ràng buộc lớn nhất. `exact19=1` xác nhận 19 hệ số trùng tham chiếu chính xác. `err_old` và `err_rojas` đo độ lệch nghiệm sau khi ghép cặp với phương pháp direct. Cuối phần tổng kết, hai dòng `old` và `rojas` cho biết ở bao nhiêu trong 120 mẫu phương pháp `direct` nhanh hơn phương pháp tương ứng; đó không phải số mẫu đã chạy.

Gói đã kèm `Doi_chieu\three120.csv` và các bảng đối chứng Rojas. Chỉ chạy lại khi muốn đo trên máy hiện tại hoặc xác minh lại từ đầu; thời gian sẽ khác nhau theo CPU và tải hệ thống.

## 4. Lần theo mã khi bàn giao

### 3RRR

1. Đọc `00_MO_DAU.html` trong trình duyệt để có hướng dẫn kèm hình.
2. Mở `run.py` để xem thứ tự chạy từng bước.
3. Đọc `step 1.py` và `STEP1_GROEBNER_SINCOS_DATA` để xem mẫu hệ số từ Gröbner.
4. Đọc `step 2_a6.py` đến `step 2_a0.py` và các thư mục `STEP2_...`, `STEP3_...` để xem nội suy chính xác.
5. Đọc `ghep_da_thuc_P_u.py`, rồi `gop cse.py` để xem cách ghép đa thức và gom phép tính lặp.
6. Đọc `ghep cse vào bo giai.py`, `audit.py`, rồi cuối cùng các script PySR nếu cần.

### Assur

1. Đọc `00_MO_DAU.html` trong trình duyệt; có diễn giải Chương 4–5, hình, ví dụ và thứ tự chạy.
2. Đọc `mot_mau.py` để hiểu một bộ dữ liệu được nạp, giải và xuất CSV ra sao.
3. Đọc `assur_laurent.py` để xem phép khử Laurent/CSE và cách lập đa thức.
4. Đọc `direct_rb120.py` để xem nội suy hữu tỉ trực tiếp các hệ số `R`, `B`.
5. Đọc `solver.py` để xem cô lập nghiệm, dựng nhánh và kiểm tra sáu biến đầu ra.
6. Đọc `compare_rojas.py` và `run_three120.py` cho hai phép đối chứng.

## 5. Quy tắc đọc kết quả

- Bậc đa thức không phải số tư thế vật lý. Nghiệm một biến là giá trị chiếu cần thử; các dấu và nhánh hình học phải được khôi phục.
- Một ứng viên chỉ được tính là tư thế sau khi dựng đủ biến và thế lại các phương trình đóng kín gốc.
- Thời gian chạy thay đổi theo máy. Khi so phương pháp, dùng cùng cấu hình, cùng độ chính xác và so cả số nghiệm, phần dư ràng buộc, hệ số chính xác.
- Không sửa file dữ liệu tham chiếu trong `Doi_chieu` trước khi chạy kiểm tra. Sao chép thư mục nếu muốn thử sửa mã.

## 6. Xử lý lỗi thường gặp

| Dấu hiệu | Cách xử lý |
|---|---|
| `py` hoặc `python` không tìm thấy | Cài Python 3.14 64 bit hoặc dùng đường dẫn đầy đủ tới `python.exe`. |
| `No module named ...` | Xác nhận đang ở đúng thư mục gói, rồi chạy lại pip bằng `\.venv\Scripts\python.exe` của chính gói đó. |
| `No such file or directory` | Giải nén toàn bộ ZIP; không chạy lệnh ở thư mục cha hoặc trong ZIP. Dùng `Get-Location` để xem vị trí hiện tại. |
| IDLE hiện `SyntaxError` khi nhập lệnh PowerShell | Thoát IDLE và chạy lệnh trong cửa sổ PowerShell có dấu nhắc `PS ...>`. |
| CSV không ghi được / `PermissionError` | Đóng CSV trong Excel, kiểm tra thư mục có quyền ghi và chạy lại. |
| Chạy lâu | Xem CPU và RAM; không khởi chạy thêm một tiến trình của cùng quy trình. `run.py rebuild` và `run_three120.py` là các lượt dài. |
| Có traceback | Mở log phù hợp, sao chép từ dòng `Traceback` đến dòng lỗi cuối; giữ lại mã cấu hình gây lỗi. Không bỏ qua bước kiểm tra nghiệm. |

## 7. Tệp kết quả nào đã có sẵn?

Cả hai ZIP đều chứa dữ liệu và một số kết quả kiểm tra đã tạo, vì vậy người nhận có thể đọc trước rồi mới chạy lại. Các đầu ra mới thường được tạo cạnh script đang chạy. Các bảng tham chiếu đã đóng gói trong `Doi_chieu`; giữ nguyên chúng để so sánh.

## 8. Thứ tự bàn giao đề xuất

1. Người nhận đọc `README.md` này.
2. Chọn một ZIP, giải nén và cài môi trường riêng.
3. Chạy một lệnh demo: 3RRR dùng `run.py demo`; Assur dùng `mot_mau.py 0`.
4. Đối chiếu các CSV tạo mới với `Doi_chieu`.
5. Chỉ sau khi demo chạy được, mới chạy `cached`, `rebuild`, PySR hoặc toàn bộ 120 cấu hình.
6. Ghi lại phiên bản Python, CPU, thời gian chạy và file log khi báo cáo kết quả.

**Khuyến nghị quyền riêng tư:** để repo ở chế độ private khi còn chứa luận văn, dữ liệu đồ án hoặc mã chưa công bố. Chỉ chuyển public sau khi chủ repo đã rà lại quyền chia sẻ.

