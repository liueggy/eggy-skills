# Orion 原生界面取样

固定版本 [RookieEnough/Orion-Store 2f6ad989](https://github.com/RookieEnough/Orion-Store/tree/2f6ad989af397c4a2e35b23c5997043a2259fe51)。以下为原生 Compose 源码观察，取样范围不含旧版网页。尺寸单位 dp（density-independent pixel），角度单位为度。链接可回查，离线时直接使用下列参数。

## 色彩与文字

[Palettes.kt 13–45](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Palettes.kt#L13-L45) 中 Orion 预设的四个模式见 [colors.json](colors.json)。dusk 和 oled 已展开 dark 的覆盖值。每套 48 个角色，未包含其他预设和系统动态取色。浅色主按钮 #4C4ECD 配 #FBF7FF，浅色主容器 #7478F8 配黑字。不要混用两组前景。[Theme.kt 103–114](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Theme.kt#L103-L114) 同步缩放字号和行高。[Theme.kt 155–183](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Theme.kt#L155-L183) 可选择动态配色，关闭动画切换至 InstantMotion，其余使用 MotionScheme.expressive()。这些命名规格没有在此处定义统一毫秒数。

## 设置与选择

- [Settings.kt 370–386](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Settings.kt#L370-L386) 整组裁切半径 28，行间空隙 2，行半径 4，底色 surfaceContainer。左侧色调图标，中间 titleMedium 和可选说明，右边控件。让组的轮廓承担分组任务。
- [Settings.kt 410–418](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Settings.kt#L410-L418) Selectable 内边距 18，标题加粗，下方可有 bodySmall。未选 surfaceContainerHigh、半径 16，选中 primaryContainer、半径 28。圆角使用 fastSpatialSpec。
- [Settings.kt 435–443](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Settings.kt#L435-L443) QuickTile 高 76，水平内边距 16，图标 24。关态 surfaceContainerHigh/onSurface，开态 primary/onPrimary。圆角 20 → 36 用 defaultSpatialSpec，两个颜色用 defaultEffectsSpec。状态变化时图标 0.6 → 1 用 fastSpatialSpec。缩放只作用于图标。

## 列表与进度

[StoreScreen.kt 345–359](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/StoreScreen.kt#L345-L359) 行水平默认缩进 16，常规图标 52，紧凑图标 44。按行在组内的位置决定轮廓。左滑收藏后行回位，保留条目。

[StoreScreen.kt 317–341](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/StoreScreen.kt#L317-L341) 尾部状态区固定 44，常态图标 20。可安装用宝石形和 primary，更新用太阳形和 tertiaryContainer，已安装用四叶形和 secondaryContainer，默认下载用六边饼干形和 surfaceContainerHighest。按下时 fastSpatialSpec 驱动同一进度 k 从 0 到 1，背景向圆形插值并旋转 45 × k，图标保持正立。calm 分支使用静态形状。

下载中保留槽位，中央图标 18。进度不大于零时显示不定进度，正值除以 100 后用 defaultSpatialSpec 更新圆形波浪指示器。[Detail.kt 337–340](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Detail.kt#L337-L340) 详情使用线形波浪指示器。迁移时若数据源能区分未知和真实零值，真实零值显示确定进度。

## 导航与详情

[Root.kt 409–432](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Root.kt#L409-L432) pill 模式常规高度 52，水平内边距 14，图文间距 8。紧凑时依次 48、10、4。选中项 secondaryContainer/onSecondaryContainer，未选透明底和 onSurfaceVariant。仅选中标签横向展开并淡入，退出反向。图标始终存在。

[Detail.kt 317–324](https://github.com/RookieEnough/Orion-Store/blob/2f6ad989af397c4a2e35b23c5997043a2259fe51/app/src/main/java/com/orion/store/ui/Detail.kt#L317-L324) 手机操作栏铺满宽度，顶角 28，水平 16、垂直 12，底部避让系统栏。宽屏居中悬浮，最大宽 560，外边距 16，内边距 10，圆角 36，阴影高度 6。两种布局按钮间距均为 8。
