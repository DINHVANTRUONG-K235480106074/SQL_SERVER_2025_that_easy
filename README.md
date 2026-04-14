Download và cài đặt SQL Server 2025, phiên bản Developer
<img width="1918" height="1079" alt="Screenshot 2026-04-12 172126" src="https://github.com/user-attachments/assets/26922a52-8aa0-4d12-8c6c-3f7be7e503bd" />
<img width="1919" height="1079" alt="Screenshot 2026-04-12 172206" src="https://github.com/user-attachments/assets/84e2525e-e281-4ac9-97c8-2d727d68cbb1" />
<img width="1918" height="1078" alt="Screenshot 2026-04-12 172227" src="https://github.com/user-attachments/assets/8fd8bee4-68d3-4794-a160-cb21a611a010" />
<img width="1918" height="1073" alt="Screenshot 2026-04-12 172246" src="https://github.com/user-attachments/assets/4c2369d4-c35e-4e83-bfbd-0b594bf8716d" />
<img width="1919" height="1079" alt="Screenshot 2026-04-12 172305" src="https://github.com/user-attachments/assets/d023af32-a091-4c9d-b4f0-1845faea8803" />
<img width="1918" height="1072" alt="Screenshot 2026-04-12 172407" src="https://github.com/user-attachments/assets/00740d6a-14ec-4bcb-a56a-59f434cf22d6" />
CẤU HÌNH CỔNG THÀNH 36074
<img width="1915" height="1079" alt="Screenshot 2026-04-12 174312" src="https://github.com/user-attachments/assets/6bd79435-fb52-4ea7-98b9-72a7518b7881" />
kiểm tra xem thử kết nối cổng thành công không?
<img width="1919" height="1079" alt="Screenshot 2026-04-12 185809" src="https://github.com/user-attachments/assets/3f88276c-0a18-4f1b-b3a2-e64edc82d32a" />
Chạy phần mềm ssms để Đăng nhập vào SQL Server bằng 2 cách: Windows Authentication và SQL Server Authentication.
<img width="1919" height="1079" alt="Screenshot 2026-04-12 194024" src="https://github.com/user-attachments/assets/3d298d40-612d-4c6f-a024-38c5d2802826" />
<img width="1919" height="1079" alt="Screenshot 2026-04-12 194158" src="https://github.com/user-attachments/assets/91c6106f-4e99-48ea-8b90-fa793ad9c9b3" />
Sử dụng giao diện đồ hoạ của ssms: Tạo cơ sở dữ liệu mới (create database) với tên tuỳ ý, chọn Path (nơi lưu trữ db) cho file lưu dữ liệu và file lưu log ở ổ đĩa khác với ổ C. mở path đã chọn xem 2 file đã tạo ra.
<img width="1919" height="1079" alt="Screenshot 2026-04-13 204304" src="https://github.com/user-attachments/assets/46fec16b-e7fa-419d-bdfc-d4a904f60f95" />
<img width="1909" height="1079" alt="Screenshot 2026-04-14 162938" src="https://github.com/user-attachments/assets/319795d5-2f1b-4ab2-9323-7c8cb98d70f6" />
Sử dụng giao diện đồ hoạ của ssms: Tạo bảng dữ liệu (create and design table) với tên bảng tuỳ ý, có các trường dữ liệu phù hợp với dữ liệu của file data mẫu (CSV), với Khoá chính (Primary Key) là trường masv

<img width="1919" height="1079" alt="Screenshot 2026-04-14 160344" src="https://github.com/user-attachments/assets/97a55d78-4e07-4b4e-88b8-05d39e1c911d" />
import file vào
<img width="1919" height="1079" alt="Screenshot 2026-04-14 160509" src="https://github.com/user-attachments/assets/69c4b91a-0133-43d3-b841-ba21e50b5a9c" />
 GÕ lệnh để kiểm tra xem số dòng
 <img width="1919" height="1079" alt="Screenshot 2026-04-14 163008" src="https://github.com/user-attachments/assets/2ec104a8-7a80-4854-8cfc-0095611cf175" />
Gõ lệnh để thêm (insert) 1 row vào bảng, với dữ liệu là thông tin cá nhân của sv đang làm bài (mỗi sv sẽ luôn khác nhau ở bước này).
<img width="1919" height="1079" alt="Screenshot 2026-04-14 164207" src="https://github.com/user-attachments/assets/20e50aac-9f3e-4e58-be8a-2814ef500c0f" />
Gõ lệnh để cập nhật(update) trường noisinh thành 'Sao Hoả' cho những dòng có noisinh và diachi đều là NULL.
<img width="1910" height="1079" alt="Screenshot 2026-04-14 212818" src="https://github.com/user-attachments/assets/31c6b98e-47fb-46da-8a5a-6a14ea11079a" />
 Tạo bảng SaoHoa 
 <img width="1914" height="1079" alt="Screenshot 2026-04-14 212935" src="https://github.com/user-attachments/assets/54bbf31c-80ab-4327-82ee-67f4ef5e1c7d" />
 <img width="1919" height="1079" alt="Screenshot 2026-04-14 213059" src="https://github.com/user-attachments/assets/24b87c27-932b-4718-b440-e3923148a561" />
Gõ lệnh xoá (delete) trong bảng SaoHoa những sinh viên cùng họ với em
<img width="1919" height="1079" alt="Screenshot 2026-04-14 213303" src="https://github.com/user-attachments/assets/ddac04ac-2c5d-4b4f-bb1d-5774786dca07" />
Xuất toàn bộ kết quả của các bước 6,7,8,9,10,11,12,13 ra file dulieu.sql ,
<img width="1919" height="1079" alt="Screenshot 2026-04-14 213426" src="https://github.com/user-attachments/assets/de2eb448-52b1-401e-93b8-50205c6a190e" />
<img width="1919" height="1075" alt="Screenshot 2026-04-14 213617" src="https://github.com/user-attachments/assets/11164dc3-35df-4d53-85b2-f1858ff04e09" />
<img width="1919" height="1079" alt="Screenshot 2026-04-14 214109" src="https://github.com/user-attachments/assets/5088c367-8dce-469d-b7b3-da42e77586fc" />
 Xoá csdl đã tạo
 <img width="1919" height="1079" alt="Screenshot 2026-04-14 214930" src="https://github.com/user-attachments/assets/84a6df6b-e0ca-4864-b3da-d6ea247d84b2" />
đã xóa 2 file lúc đầu
<img width="1919" height="1079" alt="Screenshot 2026-04-14 215123" src="https://github.com/user-attachments/assets/2c6e1982-6081-4d1f-8f8d-2069423c492b" />
<img width="1919" height="1079" alt="Screenshot 2026-04-14 215839" src="https://github.com/user-attachments/assets/e8ea38a5-f75a-4058-a548-b96c0feef197" />
<img width="1919" height="1079" alt="Screenshot 2026-04-14 222433" src="https://github.com/user-attachments/assets/9be52910-92eb-4025-aae7-db738d0d50b0" />
