参考和保留了 `Anko` 部分功能。

## 创建 `Intent`

通常 Intent 每增加一个额外的参数或 flag，就需要增加一行代码。例如：

```kotlin
val intent = Intent(this, SomeOtherActivity::class.java)
intent.putExtra("id", 5)
intent.setFlag(Intent.FLAG_ACTIVITY_SINGLE_TOP)
startActivity(intent)
```

而 `Longan` 提供了更简单的方式实现上面的功能。

```kotlin
startActivity(intentOf<SomeOtherActivity>("id" to 5).singleTop())
```

## 获取  `Intent` 的数据

使用 `intentExtras()` 委托获取 `Intent` 的数据。

```kotlin
val name: String? by intentExtras(KEY_NAME)
val count: Int by intentExtras(KEY_COUNT, default = 0)
```

如果可以人为确保一定能获取到值，又不想传默认值，可以用 `safeIntentExtras()` 进行委托。

```kotlin
val phone: String by safeIntentExtras(KEY_PHONE)
```

## 常用的 `Intent`

快速执行常用 `Intent` 的功能：

| 方法                              | 作用                           |
| --------------------------------- | ------------------------------ |
| `dial(number)`                    | 拨号，无需权限                 |
| `makeCall(number)`                | 打电话，需要 `CALL_PHONE` 权限 |
| `sendSMS(number, [text])`         | 发送短信                       |
| `browse(url)`                     | 浏览网页                       |
| `email(email, [subject], [text])` | 发送邮件                       |
| `installAPK(uri)`                 | 安装 APK                       |

方括号 `[]` 中的参数是可选的。如果发送了 `Intent`，则方法返回 true。

分享功能是用 `ShareCompat` 实现，无返回值：

| 方法                                     | 作用               |
| ---------------------------------------- | ------------------ |
| `shareText(text, [title])`               | 分享文字           |
| `shareImage(uri, [title])`               | 分享单张图片       |
| `shareImages(uris, [title])`             | 分享多张图片       |
| `shareTextAndImage(text, uri, [title])`  | 分享文字和单张图片 |
| `shareTextAndImages(text, uris,[title])` | 分享文字和多张图片 |
| `shareFile(text, [title], [mimeType])`   | 分享单个文件       |
| `shareFiles(text, [title], [mimeType])`  | 分享多个文件       |

