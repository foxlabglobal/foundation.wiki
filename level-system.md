### Thông tin

Level System hiện tại sử dụng `Prefab` để lưu trữ thông tin của một level, và sử dụng `Addressable` để tải level runtime

Lưu ý là để tránh kích thước của prefab lớn bạn có thể cân nhắc sử dụng SciptableObject để lưu trữ thông tin setting cho dữ liệu dùng chung mà script sử dụng ở trong prefab level để đảm bảo giảm số lượng ref tạo ra bên ở trong file YALM. ngoài ra cũng nên sử dụng prefab variant đối với với những biến thể.


Bạn có thể tìm thấy menu của `Level System` ở trong `Wizard`.
Nếu bạn chưa cài Addressable thì Level System yêu cầu bạn cần cài `Addressable` để có thể sử dụng được. Nhấn button Install để tự động cài package `Addressable`. Nếu bạn đã cài package Addressable thì button Install sẽ không xuất hiện nữa thay vào đó là button Open Level Editor để mở window hỗ trợ việc xếp level nhanh hơn bằng việc chọn sẵn các prefab bạn có thể tìm thấy [thông tin về level editor ở đây]( https://github.com/pancake-llc/heart/wiki/level-editor)


### Thiết kế

Thành phần chính của level system bao gồm `LevelSetting`  `LevelComponent` và `LevelCoordinator`

#### Level Setting

![image](https://github.com/pancake-llc/heart/assets/44673303/3de8f109-d940-40b5-9eba-56863167fab4)

Chứa cài đặt cho một nhóm level nhất định như level setting cho level normal  riêng, level setting cho level boss riêng.

- TotalLevel : tổng số level của nhóm level này
- NumberInSegment : tổng số level loại này trong một segment là bao nhiêu
- Schema : Cấu trúc tên prefab của level trong nhóm này
- LevelType : Kiểu chung của nhóm level này
- LevelLoopReplace : Danh sách những level được thay thế bằng một level khác khi loop lại level (chẳng hạn như thay thế các level có tutorial hoặc các level quá dễ)

#### Level Component

![image](https://github.com/pancake-llc/heart/assets/44673303/7ea9be6f-0d43-40ea-a695-10a5c70fbddf)

![image](https://github.com/pancake-llc/heart/assets/44673303/7eda8a26-2331-49b2-97dd-7310e13e479c)


- `originLevelIndex` : là index gốc của level, ex : originLevelIndex  = 10 trong tổng số 100 level
- `currentLevelIndex` : là index hiện tại, ex : currentLevelIndex = 137 tức là đã loop lại lần 1
- `winEvent` : event sẽ được gọi khi mà win level ( bạn có thể logevent tracking win level ở đây)
- `loseEvent` : event sẽ được gọi khi mà lose level
- `replayEvent` : event sẽ được gọi khi mà replay level
- `skipEvent` : event sẽ được gọi khi mà skip level

Là abstract class vì vậy giả sử bạn cần xử lý cho nhóm level normal của mình hãy tạo script `NormalLevel` sau đấy kế thừa `LevelComponent` và implemnet các abstract method sau đó thì triển khai code của riêng bạn


#### Level Coordinator

![image](https://github.com/pancake-llc/heart/assets/44673303/8e27dac1-676f-4c5a-b939-95676b697e24)


- Id : để phân biệt trong trường hợp bạn có nhiều level coordinator
- CurrentLevelIndex : Lưu trữ vị trí hiện tại
- EventLoadLevel : event dùng để load level theo CurrentLevelIndex
- EventGetNextLevelLoaded : event dùng để lấy level đã load hiện tại
- EventGetPreviousLevelLoaded : event dùng để lấy level trước đó sau khi đã gọi EventLoadLevel
- LoopType : Kiểu loop level , shuffle sẽ trộn level sau khi đến lượt loop level
- LevelSetting: Được coi như là bản đồ phân bổ các loại level sẽ được phân phối, để dễ hình dung hơn bạn có thể nhìn vào ảnh phía trên, LevelSettings chúng ta có 6 phần tử `Normal`, `Normal2`, `Boss`, `Normal`, `Normal2`, `Special`. Tức là level sẽ được phân bổ theo thứ tự xuất hiện này. Ngoài ra mỗi level setting lại có thuộc tính là `NumberInSegment` thuộc tính này chỉ ra số lượng loại level này xuất hiện trong lược đồ level. 

Như ở đây `NumberInSegment` của level Normal là 2<br>
`NumberInSegment` của level Normal2 là 2<br>
`NumberInSegment` của level Boss là 1<br>
`NumberInSegment` của level Special là 1<br>

Như vậy ta có lược đồ được hình thành theo LevelSettings ở trên sẽ là `N, N, N2, N2, B, N, N, N2, N2, S`
cứ như vậy thứ tự level sẽ lặp lại theo lược đồ này

