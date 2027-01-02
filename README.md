# Nuôi bé cùng nhau

Game 3D góc nhìn thứ nhất cho hai người, cùng nuôi một em bé từ lúc sơ sinh tới tuổi mười tám. Cả game nằm trong `index.html`, mở bằng Chrome hoặc Edge trên máy tính.

## Chơi chung từ xa

1. Một người bấm **Tạo phòng**, **Tạo phòng mới**, rồi gửi mã 5 số (hoặc lời mời) cho người kia.
2. Người kia mở game, bấm **Vào phòng có sẵn**, nhập mã 5 số.
3. Người tạo phòng bấm **Bắt đầu**.

Cả hai người nên tải lại trang để dùng cùng một bản.

## Điều khiển trên máy tính

- W A S D để đi, di chuột để nhìn.
- Chuột trái: lấy, bế, đặt. Chuột phải: làm việc. Chỉ cần bấm một lần.
- Space: nhảy. Giữ Shift: chạy. Ctrl (hoặc C): ngồi, bấm lần nữa để đứng.

## Cách nối hai máy

Hai máy tìm nhau qua trạm MQTT công cộng (EMQX, HiveMQ, Mosquitto) rồi nối thẳng với nhau. Mạng nào chặn nối thẳng thì dữ liệu đi qua trạm, đã mã hóa bằng khóa rút từ mã phòng.

Hình ảnh dựng bằng [three.js](https://threejs.org), giấy phép MIT (`three-LICENSE.txt`).
