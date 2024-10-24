
```mermaid
graph TD;
    AIBrain-->AIContext;
    AIBrain-->AIAction;
    AIBrain-->Consideration;
    AIBrain-->Sensor;
```

### Requirement

- NavMeshAgent
- Sensor



### AI Action

Là một ScriptableObject biểu diễn một hành động cụ thể cho đối tượng. 

Mặc định nó sẽ có hai thuộc tính cơ bản :

+ targetTag : một string constant cho biết tag của đối tượng mà hành động nhắm tới
+ consideration : một scriptable object có kiểu là Consideration

Mỗi khi tạo mới một kiểu hành động cụ thể bạn cần kế thừa từ lớp AIAction và triển khai phương thức `Execute`, logic chính xử lý hành vi của hành động được viết ở đây.

Ngoài Execute ra AIAction có hai phương thức nữa là CalculatePiority dùng để tính toán mức độ ưu tiên dựa vào phép tính của Consideration và một phương thức virtual Initialize dùng để khởi tạo


### AI Context

Acts as a data communication bridge between `AIAction`, `Consideration` and the external environment. The data is stored as key-value pairs contained in a `Dictionary<string, object>` and manipulate the data through two methods `GetData` and `SetData`

We can also access AIBrain's `Agent` and `Sensor` through context.




