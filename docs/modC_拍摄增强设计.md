# 窗口相机 modC · 拍摄增强设计（动作捕捉缩放 / 局部曝光 / 反光逆光过曝 / 各部位局部放大）

> 状态：设计定稿，待实施。参考件已镜像：`windowcam-mod` release `refs-xiaomi14-camera`。
> 前置阅读：`docs/SESSION-ARCHIVE-2026-12-09.md` 第三节（modB 手势链）。

## 一、参考件（已归位）

| 文件 | 身份（manifest 实测） | 用途 |
|---|---|---|
| `ref_xiaomi14_CameraTools_com.xiaomi.cameratools_v25.02.18.14.0.apk` (14.9 MB) | `com.xiaomi.cameratools` v25.02.18.14.0（小米相机工具/校准，`CalibrationCheckActivity`） | 设备端相机校准/标定行为参考 |
| `ref_xiaomi14_MiuiCamera_com.android.camera_v6.1.000490.0.apk` (179 MB) | `com.android.camera` v6.1.000490.0（小米14 HyperOS 原生相机本体，5 个 dex） | 交互参考：点按对焦/测光、EV 快捷、变焦条行为 |

两件此前误挂在 mahjong-calc-mod 的 `v1.32.1` 与无 tag release（互为副本，sha256 一致），2026-12-10 已按「各归仓库」移至 windowcam-mod 并清理原处。
运行期能力探测不走静态逆向：直接在设备上读 `CameraCharacteristics`（zoom/EV/AE 区域支持度）比反编译小米相机可靠。

## 二、注入点实测（v0.5.2 源码考古结论）

本 APP 无第三方相机库：`d/e/b/j/*` 即 ebnbin 自家 `WindowCameraView` Kotlin 库，**直连 camera2**（R8 已剥掉全部 zoom/exposure 通路——全树零处 `SCALER_CROP_REGION`/`CONTROL_AE_*` 引用，所以要「无中生有」补桩）。

| # | 位置 | 现状 | modC 动作 |
|---|---|---|---|
| 1 | `d/e/b/j/a/g.smali` `onConfigured`（照片预览会话） | `createCaptureRequest(1=PREVIEW)` → addTarget(预览面) → build → setRepeatingRequest | builder 上补 `dev/CameraEnhance.apply()` |
| 2 | `d/e/b/j/a/i.smali` `onConfigured`（录像会话） | `createCaptureRequest(3=RECORD)` → addTarget×2(预览+MediaRecorder) → build → setRepeatingRequest | 同上 |
| 3 | `d/e/b/j/a/k.smali` ~L944（静态拍照） | `createCaptureRequest(2=STILL_CAPTURE)` → `capture()` 一次性请求 | 同上（否则照片与预览所见不一致） |
| 4 | 动作管线（modB 已打通） | 手势/快捷方式/广播 → 动作字符串 → 枚举 → `WindowCameraView.a(枚举)` | 枚举增 `zoom_in/zoom_out/cycle_ev/tap_focus` 等新键 |
| 5 | `WindowCameraView.onTouchEvent` | 已有 `PinchScaleListener`（modB：两指缩悬浮窗窗体） | 点按坐标 → 相机测光/变焦区域（窗体缩放与相机缩放两码事，可并存） |

引擎载体：`d/e/b/j/a/k`（`WindowCameraViewCameraDelegate`）字段 `a=CameraDevice, b=CameraCaptureSession, c=ImageReader, d=MediaRecorder`；`WindowCameraService.b` 静态单例（修复7）可达悬浮窗 View。

## 三、能力与档位（按落地难度分级）

### C1 · 自动缩放（动作捕捉）
- **C1a 周期巡航**（无感知依赖）：复用 modB Handler 基建，按时间轴 ramps `SCALER_CROP_REGION`（活动阵列 `SENSOR_INFO_ACTIVE_ARRAY_SIZE` 等比内缩 rect），逐请求小步平滑——行走安全「定时拉近-回远」即此档。
- **C1b 点按区域变焦**：点按坐标归一化 → crop 中心平移+放大。
- **C1c 真动作捕捉**（重工程）：预览外加 `YUV_420_888` ImageReader 面 → 分块亮度差分 → 运动质心驱动 crop。需新写帧分析器，smali 体量大，**建议后续用「手写小桩 + 帧分析类」两段式**，先不做。

### C2 · 局部曝光（点按测光）
- `CONTROL_AE_REGIONS` + `CONTROL_AF_REGIONS`（`MeteringRectangle[]`，坐标换算同 C1b），设备不支持则静默降级（先查 `CONTROL_MAX_REGIONS_AE/AF`）。

### C3 · 反光/逆光/过曝
- 快捷 `CONTROL_AE_EXPOSURE_COMPENSATION`（±步进，界取 `CONTROL_AE_EXPOSURE_COMPENSATION_RANGE`）：循环 EV 动作一键 -2→0→+2。
- 逆光可再试 `CONTROL_SCENE_MODE`（废弃但多数机型仍认）/ `TONEMAP_MODE`（支持面窄，探测后开）。
- C2 点按测光本身即是对付逆光/反光的主力（对暗部测光拉曝光）。

### C4 · 增强模式：各部位局部放大
- 预设 crop 集合（脸/手/桌面…各=一个归一化矩形 + 放大倍率），动作键循环切换，切换即 C1a 的平滑 ramp，与 `PinchScaleListener` 窗体缩放共存。

### C5 · 行走安全窗口模式扩展（独立 issue 已建）
- `in_x/in_y/out_x/out_y/is_out_enabled`（`d/e/b/g/d` 偏好）= 窗体出入场动画；「由远及近」= 入场动画。新模式=新预设曲线，纯窗体层，不涉相机。

## 四、实施切法

1. **C0 基础桩**（第一刀，低风险）：新类 `com/ebnbin/windowcamera/dev/CameraEnhance.smali`——静态状态（zoom/EV/AE 矩形）+ `apply(Landroid/hardware/camera2/CaptureRequest$Builder;)V`（内含支持度探测与静默降级）；三处 builder（§二 1/2/3）各插一行调用。跑 `smali_lint.py` → build.sh 构建 → 真机冒烟：无操作时行为与修复7 完全一致。
2. **C1b+C2**：动作枚举 + onTouchEvent 坐标 → `CameraEnhance`（点按=测光+变焦同触点）。
3. **C3**：`cycle_ev` 动作键。
4. **C4**：预设矩形循环键。
5. **C1a/C5**：时间轴 ramp（相机 crop 与窗体尺寸双轨）。
6. 每步一 tag 一 release，与 modB 同证书（mahjong_mod.p12）覆盖安装不丢权限。

## 五、风险与原则

- 手写 smali 一律过寄存器静态检查（`scripts/smali_lint.py`），编辑枚举类（Kotlin `$values` 数组）时长度/索引同步改。
- crop 计算钳制在活动阵列内；`setRepeatingRequest` 全链 try-catch，任何 camera2 异常只打日志不崩（悬浮窗是长期驻留进程，稳定性优先）。
- 静态拍照请求（#3）漏打桩会出现「预览所见 ≠ 拍出所得」，三处必须同批上。
