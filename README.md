# 窗口相机 MOD (windowcam-mod)

原包: 窗口相机 v0.5.2 (`com.ebnbin.windowcamera`, ebnbin) —— 行走安全用的悬浮窗相机。

## MOD 线(modB)
- 待机版: 开窗 30 秒无操作自动待机(点按唤醒), 录像中不待机
- 两指缩放悬浮窗
- 手势三通道: activity-alias「相机开关」/ exported `dev.ToggleCameraActivity` / 广播 `com.ebnbin.windowcamera.TOGGLE`
- 拍照·录像直通: 「相机拍照」「相机录像」入口对悬浮窗直接执行动作(350ms 缓冲)
- 修复7: 单例字段 static 修复(IncompatibleClassChangeError) + ToggleCameraActivity 去 noHistory(首次点击即开窗)

## 待办(见 Issues)
- 动作捕捉: 拍摄时自动缩放 + 局部曝光 + 反光逆光过曝处理
- 增强模式: 各部位局部放大
- 行走安全: 由远及近之外的模式扩展

## 原则
一版本一源码: tag 即源码快照, Release 附件当场构建, `classes.dex sha256` 见 Release 说明。
