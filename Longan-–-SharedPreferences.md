## 保存键值对数据

通过 Kotlin 委托的方式使用 `SharedPreferences` 。

```kotlin
var isFirst: Boolean by sharedPreferences("first", default = true)
```

读取或修改该属性的值会使用 `SharedPreferences` 进行读写操作。

支持委托以下数据类型。

| 类型    | 默认值 |
| ------- | ------ |
| Int     | 需要   |
| Boolean | 需要   |
| Long    | 需要   |
| Float   | 需要   |
| String  | 需要   |
| String? | 不需要 |

## 使用 `SharedPreferencesOwner`

如果一个类实现 `SharedPreferencesOwner` 接口，那么在该类使用  `SharedPreferences`  委托可以不传 key。

```kotlin
object DataRepository : SharedPreferencesOwner {
  var isFirst: Boolean by sharedPreferences(default = true)
}
```

默认会使用类名 + 属性名作为 key。

对于一次操作保存多个数据的情况，推荐下面的写法。

```kotlin
object DataRepository : SharedPreferencesOwner {
  private const val KEY_NAME = "name"
  private const val KEY_POSITION = "position"

  val name: String? by sharedPreferences(KEY_USER)
  val position: Int by sharedPreferences(KEY_POSITION, default = -1)

  fun save(name: String, position: Int) {
    sharedPreferences.edit {
      putString(KEY_NAME, name)
      putInt(KEY_POSITION, position)
    }
  }
}
```

委托的属性定义为 `val` 只能读取数据，而写的操作是通过 `sharedPreferences` 对象实现一次性保存多个数据。`sharedPreferences` 对象可通过 `SharedPreferencesOwner` 接口得到。

## 修改共享偏好设置文件

修改默认创建或访问的共享偏好设置文件。

```kotlin
defaultSharedPreferences = sharedPreferencesOf(name, mode)
```

如果一个类实现 `SharedPreferencesOwner` 接口，可重写 `sharedPreferences` 属性。

```kotlin
object DataRepository : SharedPreferencesOwner {
  override val sharedPreferences get() = sharedPreferencesOf(name, mode)
}
```