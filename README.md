# 星芽冒险（RetroQuest）

一款面向 Android 手机的原创 8-bit 横版闯关小游戏。采用经典掌机/学习机时代的像素风格，但角色、敌人、地图、文字与音效均为原创设计，不包含任天堂《超级马力欧》角色、关卡、图片或音乐素材。

## 当前玩法

- 横屏全屏游戏，触屏方向键与跳跃键
- 经典平台跳跃、重力与碰撞
- 收集金币、顶开箱子、踩败软泥怪
- 多段地形、平台、管道、坑洞与终点旗帜
- 分数、金币、生命值、暂停与通关/失败画面
- 音效由 Web Audio 实时合成，不依赖联网资源

## 构建 Android APK

本项目可在 Android Studio 中打开。使用 JDK 17、Android SDK 35 和 Gradle 8.9：

```bash
gradle --no-daemon :app:assembleDebug
```

生成位置：`app/build/outputs/apk/debug/app-debug.apk`。

## GitHub 自动打包

将整个项目推送到 GitHub 仓库的 `main` 或 `master` 分支，或在 Actions 页面手动运行 **Build Android APK**。构建成功后，在对应工作流运行记录底部的 **Artifacts** 下载 `xingya-adventure-debug-apk`。推送 `v1.0.0` 形式的 tag 时，还会把 APK 附加到 GitHub Release。

## 安装

下载 APK 到 Android 手机，允许浏览器/文件管理器安装该来源的应用，然后点 APK 安装即可。此版本是未上架 Play 商店的 debug 签名构建。