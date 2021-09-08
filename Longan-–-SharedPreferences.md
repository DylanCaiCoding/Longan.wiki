## 保存键值对数据

实现 `SharedPreferencesOwner` 接口，即可通过 Kotlin 委托的方式使用 `SharedPreferences` 。

```kotlin
object DataRepository : SharedPreferencesOwner {
  var i: Int by sharedPreferences(-1)
  var b: Boolean by sharedPreferences(false)
  var l: Long by sharedPreferences(-1L)
  var f: Float by sharedPreferences(-1f)
  var s1: String by sharedPreferences("cn")
  var s2: String? by sharedPreferences()
  var set: Set<String> by sharedPreferences(emptySet())
}
```

读取或修改委托的属性值会使用 `SharedPreferences` 进行读写操作。

支持委托的类型：`Int, Boolean, Long, Float, String, String?, Set<String>`。

对于一次操作保存多个数据的情况，可以通过 `SharedPreferencesOwner` 接口得到 `sharedPreferences` 对象进行操作。

```kotlin
val name: String?
  get() = sharedPreferences.getString(KEY_NAME, null)
val position: Int
  get() = sharedPreferences.getInt(KEY_POSITION, -1)

fun save(name: String, position: Int) {
  sharedPreferences.edit {
    putString(KEY_NAME, name)
    putInt(KEY_POSITION, position)
  }
}
```

## 修改共享偏好设置文件

修改默认创建或访问的共享偏好设置文件。

```kotlin
initSharedPreferences(name, mode)
```

还可以重写 `SharedPreferencesOwner` 接口的 `sharedPreferences` 属性进行修改。

```kotlin
object DataRepository : SharedPreferencesOwner {
  override val sharedPreferences get() = sharedPreferencesOf(name, mode)
}
```
