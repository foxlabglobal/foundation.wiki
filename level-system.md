### Thông tin

Level System hiện tại sử dụng `Prefab` để lưu trữ thông tin của một level, và sử dụng `Addressable` để tải level runtime

Lưu ý là để tránh kích thước của prefab lớn bạn có thể cân nhắc sử dụng SciptableObject để lưu trữ thông tin setting cho dữ liệu dùng chung mà script sử dụng ở trong prefab level để đảm bảo giảm số lượng ref tạo ra bên ở trong file YALM. ngoài ra cũng nên sử dụng prefab variant đối với với những biến thể.


Bạn có thể tìm thấy menu của `Level System` ở trong `Wizard`.
Nếu bạn chưa cài Addressable thì Level System yêu cầu bạn cần cài `Addressable` để có thể sử dụng được. Nhấn button Install để tự động cài package `Addressable`. Nếu bạn đã cài package Addressable thì button Install sẽ không xuất hiện nữa thay vào đó là button Open Level Editor để mở window hỗ trợ việc xếp level nhanh hơn bằng việc chọn sẵn các prefab bạn có thể tìm thấy [thông tin về level editor ở đây]( https://github.com/pancake-llc/heart/wiki/level-editor)


### Thiết kế
Sẽ cập nhật sớm