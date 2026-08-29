### 并发比较

| 特性 | GCD 队列 | Swift Actors |
| :--- | :--- | :--- |
| **模型** | 底层，基于闭包。 | 高层，语言级别。 |
| **安全性** | 手动管理；容易发生数据竞争。 | 内置数据竞争保护。 |
| **机制** | 线程池和调度。 | Actor 隔离和协作式多任务处理。 |

* **GCD 队列**
    * 手动控制优先级。
    * 存在优先级反转的风险。
* **Swift Actors**
    * 自动同步。
    * 使用 `await` 管理挂起点。

#### 任务清单
- [x] 定义数据模型
- [x] 实现同步
- [ ] 优化性能

> “并发不仅仅是并行运行任务，更是安全地管理对共享状态的访问。”

[Apple 文档：Swift 并发](https://developer.apple.com/documentation/swift/concurrency)

```swift
actor BankAccount {
    var balance = 0
    func deposit(amount: Int) { balance += amount }
}
```

系统使用 $HOME 来定位用户文件，并使用 $PATH 来查找可执行二进制文件。