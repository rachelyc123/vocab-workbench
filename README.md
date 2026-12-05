# 背单词工作台 Android 壳

这是一个极简 WebView 壳 APK，只负责打开固定在线页面。页面内容更新时无需重装 APK。

## 使用方法

1. 把本目录下的 `.github` 和 `vocab-apk` 两个文件夹上传到 `vocab-workbench` 仓库根目录。
2. 推送后 Actions 自动构建，APK 会发布到仓库的 Releases。
3. 下载 `app-debug.apk` 到安卓手机安装，允许安装未知来源应用。

## 热更新说明

- 页面地址写在 `vocab-apk/app/src/main/java/com/example/vocabapk/MainActivity.java` 的 `PAGE_URL`。
- App 每次启动禁用缓存加载页面，退出重进即可拿到最新版。
- 学习进度保存在该网址的浏览器本地存储中，链接不变则数据不丢。
- 需要改 URL 时，修改 `PAGE_URL` 并重新构建 APK；只改页面内容时无需重新构建。
