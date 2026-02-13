# Notification 学习文档

## 总结

`NSNotification` 和 `NSNotificationCenter` 是 iOS/macOS 开发中实现**观察者模式**的核心机制，用于实现对象之间的松耦合通信。当某个事件发生时，发送者通过 NotificationCenter 广播通知，所有订阅了该通知的观察者都会收到回调，无需发送者知道观察者的具体信息。

---

## 一、核心概念

### 1.1 三个核心类

| 类名 | 作用 |
|------|------|
| `NSNotification` | 通知对象，包含名称、发送者、附加信息 |
| `NSNotificationCenter` | 通知中心，单例模式，负责通知的发送和接收 |
| `NSNotificationQueue` | 通知队列，用于异步发送通知，可合并相同通知 |

### 1.2 NSNotification 结构

```objc
@interface NSNotification : NSObject <NSCopying, NSCoding>

@property (readonly, copy) NSNotificationName name;  // 通知名称
@property (nullable, readonly, retain) id object;    // 发送者对象
@property (nullable, readonly, copy) NSDictionary *userInfo;  // 附加信息

@end
```

---

## 二、基本使用

### 2.1 发送通知

```objc
// 方式一：最简单，无附加信息
[[NSNotificationCenter defaultCenter] postNotificationName:@"UserDidLogin" object:nil];

// 方式二：携带发送者对象
[[NSNotificationCenter defaultCenter] postNotificationName:@"UserDidLogin" object:self];

// 方式三：携带 userInfo 字典
NSDictionary *userInfo = @{@"userId": @"12345", @"username": @"张三"};
[[NSNotificationCenter defaultCenter] postNotificationName:@"UserDidLogin" 
                                                    object:self 
                                                  userInfo:userInfo];
```

### 2.2 注册观察者

```objc
// 在需要监听的地方添加观察者
[[NSNotificationCenter defaultCenter] addObserver:self
                                       selector:@selector(handleUserLogin:)
                                           name:@"UserDidLogin"
                                         object:nil];

// 回调方法
- (void)handleUserLogin:(NSNotification *)notification {
    NSString *name = notification.name;
    id sender = notification.object;
    NSDictionary *userInfo = notification.userInfo;
    
    NSLog(@"收到登录通知，用户ID: %@", userInfo[@"userId"]);
}
```

### 2.3 使用 Block 方式注册（iOS 4+）

```objc
id observer = [[NSNotificationCenter defaultCenter] addObserverForName:@"UserDidLogin"
                                                                object:nil
                                                                 queue:[NSOperationQueue mainQueue]
                                                            usingBlock:^(NSNotification * _Nonnull note) {
    // 在主线程执行
    NSLog(@"用户已登录: %@", note.userInfo);
}];

// 注意：Block 方式需要手动移除观察者，否则可能造成内存泄漏
```

### 2.4 移除观察者

```objc
// 移除指定通知的观察
[[NSNotificationCenter defaultCenter] removeObserver:self name:@"UserDidLogin" object:nil];

// 移除所有观察（推荐在 dealloc 中调用）
[[NSNotificationCenter defaultCenter] removeObserver:self];
```

---

## 三、object 参数的作用

`addObserver` 和 `postNotification` 的 `object` 参数用于**过滤**：

- **添加观察者时**：`object` 为 `nil` 表示监听所有发送者的该通知；指定对象则只监听该对象发送的通知
- **发送通知时**：`object` 通常传 `self`，表示通知的发送者

```objc
// 只监听 userA 发送的 "DataUpdated" 通知
[[NSNotificationCenter defaultCenter] addObserver:self
                                       selector:@selector(dataUpdated:)
                                           name:@"DataUpdated"
                                         object:userA];
```

---

## 四、NSNotificationQueue 异步通知

`NSNotificationQueue` 可以将通知放入队列，实现异步发送，并可合并相同类型的通知。

```objc
// 获取当前线程的 NotificationQueue
NSNotificationQueue *queue = [NSNotificationQueue defaultQueue];

// 异步发送，合并相同通知
NSNotification *notification = [NSNotification notificationWithName:@"DataChanged" 
                                                             object:self 
                                                           userInfo:nil];
[queue enqueueNotification:notification 
              postingStyle:NSPostWhenIdle  // 当 RunLoop 空闲时发送
              coalesceMask:NSNotificationCoalescingOnName  // 按名称合并
                  forModes:@[NSDefaultRunLoopMode]];
```

**PostingStyle 选项：**
- `NSPostWhenIdle`：RunLoop 空闲时发送
- `NSPostASAP`：尽快发送
- `NSPostNow`：立即发送（等同于直接 postNotification）

---

## 五、常见系统通知

iOS 系统提供了大量预定义通知，例如：

| 通知名称 | 说明 |
|----------|------|
| `UIApplicationDidBecomeActiveNotification` | App 进入前台 |
| `UIApplicationWillResignActiveNotification` | App 即将进入后台 |
| `UIKeyboardWillShowNotification` | 键盘即将显示 |
| `UIKeyboardWillHideNotification` | 键盘即将隐藏 |
| `UITextFieldTextDidChangeNotification` | 文本框内容变化 |
| `AVPlayerItemDidPlayToEndTimeNotification` | 视频播放结束 |

---

## 六、注意事项与最佳实践

### 6.1 内存管理

- **必须移除观察者**：在 `dealloc` 中调用 `removeObserver:`，否则可能导致野指针崩溃
- **Block 方式**：`addObserverForName:object:queue:usingBlock:` 返回的 observer 需要保存并在适当时机移除

### 6.2 线程安全

- `NSNotificationCenter` 是线程安全的
- 通知的**发送**在**发送者所在线程**执行，观察者的回调也在**该线程**执行
- 若需在主线程更新 UI，可使用 `addObserverForName:object:queue:[NSOperationQueue mainQueue]` 指定队列

### 6.3 命名规范

建议使用常量定义通知名称，避免拼写错误：

```objc
// 定义
NSNotificationName const kUserDidLoginNotification = @"UserDidLogin";

// 使用
[[NSNotificationCenter defaultCenter] postNotificationName:kUserDidLoginNotification object:self];
```

### 6.4 与 KVO、Delegate 的对比

| 机制 | 适用场景 | 特点 |
|------|----------|------|
| Notification | 一对多、跨模块通信 | 松耦合，但需手动管理生命周期 |
| KVO | 监听对象属性变化 | 自动通知，但易产生崩溃和内存问题 |
| Delegate | 一对一回调 | 强类型，编译期检查 |

---

## 七、参考资源

- [Apple 官方文档 - NSNotificationCenter](https://developer.apple.com/documentation/foundation/nsnotificationcenter)
- [Apple 官方文档 - NSNotification](https://developer.apple.com/documentation/foundation/nsnotification)
- [NSNotification 与多线程](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Notifications/Articles/Threading.html)
