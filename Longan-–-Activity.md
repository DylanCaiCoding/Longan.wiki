## 跳转 Activity 

简单地跳转：

```kotlin
startActivity<SomeOtherActivity>()
```

带参数跳转：

```kotlin
startActivity<SomeOtherActivity>("id" to 5)
```

带参数跳转推荐用下面的写法：

```kotlin
class SomeActivity : AppCompatActivity() {
  private val id: String by safeIntentExtras(KEY_ID)

  //...

  companion object {
    private const val KEY_ID = "id"

    fun start(id: String) {
      startActivity<SomeActivity>(KEY_ID to id)
    }
  }
}
```

编写一个静态的 `start()` 方法传入所需的参数并跳转，在跳转的页面通过委托的方式获取值，可查看 [Intent](https://github.com/DylanCaiCoding/Longan/wiki/Longan-%E2%80%93-Intents) 的用法。

需要调用静态方法跳转，手动跳转容易传漏或传错参数。

```kotlin
SomeActivity.start(id)
```

## 带参数结束 Activity

在 `startActivityForResult()` 跳转的页面往往需要在结束的时候带上回调的结果，一般需要几行代码来实现。比如：

```kotlin
val intent = Intent()
intent.putExtra("id", 5)
intent.putExtra("name", name)
setResult(RESULT_OK, intent)
finish()
```

几行代码有点繁琐，所以提供了一种更简单的方式能用一行代码实现：

```kotlin
finishWithResult("id" to 5, "name" to name)
```

## Activity 堆栈管理

提供了常用的 Activity 堆栈管理功能：

| 方法或属性                          | 作用                            |
| ----------------------------------- | ------------------------------- |
| `activityList`                      | 获取 Activity 堆栈的列表        |
| `topActivity`                       | 获取栈顶的 Activity             |
| `isActivityExistsInStack<T>()`      | 判断 Activity 是否在堆栈中      |
| `finishActivity<T>()`               | 结束某个 Activity               |
| `finishAllActivities()`             | 结束所有 Activity               |
| `finishAllActivitiesExceptNewest()` | 结束除了最新以外的所有 Activity |

## Activity 常见使用场景

快速实现一些常见的功能：

| 方法或属性                                                  | 作用                           |
| ----------------------------------------------------------- | ------------------------------ |
| `pressBackTwiceToExit(toastText, [delayMillis])`    | 双击返回退出应用               |
| `pressBackTwiceToExit([delayMillis]) { //toast }`           | 双击返回退出应用，自定义 toast |
| `pressBackToNotExit()`                                      | 点击返回不退出应用             |
| `checkPermission(permission)`                               | 判断是否授予了权限             |
| `context`, `activity`, `fragmentActivity`, `lifecycleOwner` | 用于 this 不是 Activity 的情况，无需指明哪个 this |

方括号 `[]` 中的参数是可选的。
