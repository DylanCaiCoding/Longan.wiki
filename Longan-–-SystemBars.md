使用最新的 `WindowInsets` 实现，兼容了 Android 10。

## SystemBars

应用全屏：

```kotlin
isFullScreen = true
```

## StatusBar

实现沉浸式状态栏，并且给标题栏的顶边距增加状态栏高度，可以适配刘海水滴屏：

```kotlin
immerseStatusBar(lightMode = false)
toolbar.addStatusBarHeightToMarginTop()
// toolbar.addStatusBarHeightToPaddingTop()
```

其它状态栏操作：

| 方法或属性                                   | 作用                           |
| -------------------------------------------- | ------------------------------ |
| `transparentStatusBar()`                     | 透明状态栏                     |
| `statusBarColor`                             | 设置或获取状态栏颜色           |
| `isLightStatusBar`                           | 设置或判断状态栏是否为浅色模式 |
| `isStatusBarVisible`                         | 设置或判断状态栏是否为显示     |
| `statusBarHeight`                            | 获取状态栏高度                 |

## NavigationBar

对底部虚拟导航栏进行操作。

| 方法或属性                                         | 作用                               |
| -------------------------------------------------- | ---------------------------------- |
| `navigationBarColor`                               | 设置或获取状态栏颜色               |
| `isLightNavigationBar`                             | 设置或判断状态栏是否为浅色模式     |
| `isNavigationBarVisible`                           | 设置或判断状态栏是否为显示         |
| `navigationBarHeight`                              | 获取状态栏高度                     |

