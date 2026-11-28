# 移动软件开发 期中实验：NotePad 记事本应用扩展

**学号：** 121052024016
**姓名：** 张贝贝

## 一、 基本功能完成情况
1. **增加时间戳显示**：在列表项布局中增加了 `TextView`，使用 `SimpleDateFormat` 将数据库中的毫秒时间戳格式化为 `yyyy-MM-dd HH:mm` 并展示。
2. **笔记查询功能**：在顶部菜单栏增加了 `SearchView`。利用 SQL 的 `LIKE` 语句，对 `title` 和 `note` 字段进行模糊匹配，实现实时列表过滤。

## 二、 扩展功能完成情况
1. **UI 美化（全局主题优化）**：修改了 `AndroidManifest.xml`，应用了原生的 `Theme.Material.Light.DarkActionBar` 主题，使顶部标题栏变成深色，提升了视觉体验。
2. **笔记排序功能**：在菜单中增加了排序选项，通过改变查询时的 `sortOrder` 参数，实现了按“修改时间”和“标题首字母”两种方式的排序切换。
3. **笔记背景颜色更换**：在编辑界面的菜单中增加了颜色选择功能，使用 `AlertDialog` 弹窗提供了多种背景色（白、黄、粉、蓝、绿、紫）供用户切换，美化了编辑体验。

## 三、 遇到的问题及解决
1. **新版系统兼容性**：新版 Android 12+ 强制要求带有 `intent-filter` 的组件声明 `android:exported`。已在 `AndroidManifest.xml` 中补充。
2. **Activity 闪退**：将旧版的隐式 Intent 修改为显式 Intent 跳转，解决了 `ActivityNotFoundException` 崩溃。
3. **Gradle 构建问题**：解决了一系列因 Gradle 插件版本和 SDK 版本过高导致的构建失败问题，最终通过手动指定兼容版本和阿里云镜像源成功编译。