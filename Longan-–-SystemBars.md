部分功能使用最新的 `WindowInsets` 实现，兼容了 Android 10。

## SystemBars

应用全屏：

```kotlin
areSystemBarsVisible = true
```

## StatusBar

对状态栏进行操作，或者给控件的边距增减状态栏高度。

| 方法或属性                                   | 作用                           |
| -------------------------------------------- | ------------------------------ |
| `immerseStatusBar([lightMode])`              | 沉浸式状态栏                   |
| `transparentStatusBar()`                     | 透明状态栏                     |
| `statusBarColor`                             | 设置或获取状态栏颜色           |
| `isLightStatusBar`                           | 设置或判断状态栏是否为浅色模式 |
| `isStatusBarVisible`                         | 设置或判断状态栏是否为显示     |
| `statusBarHeight`                            | 获取状态栏高度                 |
| `View.addStatusBarHeightToMarginTop()`       | 控件的顶部外边距增加状态栏高度 |
| `View.subtractStatusBarHeightToMarginTop()`  | 控件的顶部外边距减少状态栏高度 |
| `View.addStatusBarHeightToPaddingTop()`      | 控件的顶部内边距增加状态栏高度 |
| `View.subtractStatusBarHeightToPaddingTop()` | 控件的顶部内边距减少状态栏高度 |

方括号 `[]` 中的参数是可选的。

## NavigationBar

对底部虚拟导航栏进行操作，或者给控件的边距增减虚拟导航栏高度。

| 方法或属性                                         | 作用                               |
| -------------------------------------------------- | ---------------------------------- |
| `navigationBarColor`                               | 设置或获取状态栏颜色               |
| `isLightNavigationBar`                             | 设置或判断状态栏是否为浅色模式     |
| `isNavigationBarVisible`                           | 设置或判断状态栏是否为显示         |
| `navigationBarHeight`                              | 获取状态栏高度                     |
| `View.addNavigationBarHeightToMarginBottom()`      | 控件的底部外边距增加虚拟导航栏高度 |
| `View.subtractNavigationBarHeightToMarginBottom()` | 控件的底部外边距减少虚拟导航栏高度 |

