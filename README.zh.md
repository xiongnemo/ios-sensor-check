[English](README.md) | 中文

# Sensor Check

> 已并入 [System Check](https://github.com/xiongnemo/ios-system-check)（它的 Sensors 页），以后在那边更新。
> 这个仓库不再更新；发布版留着，给还在用的人。

一个把 iOS 应用能拿到的传感器和硬件输入都放在一屏上的小应用：每一项一行，实时数值（每秒刷新约 10 次），以及它在这台设备上
的状态——可用、这台设备没有、没有权限、等待数据。每一节下面写着数值来自哪个 API。为
[hakios-alioth](https://github.com/xiongnemo/hakios-alioth)（Redmi K40 / POCO F3 / 小米 Mi 11X 上的 iOS 16.5）写的：那里有的
传感器靠移植自己的垫片工作，有的还没有。目前只在这个移植上试过。

- 环境光（lux）：私有的 IOHIDEventSystemClient；拿不到时退回移植自己的 `sysctl kern.hakios.als_millilux`（标明是退路）；屏幕亮度
- 距离传感器
- 加速度计、陀螺仪、磁力计（原始值）、设备运动（姿态、重力、用户加速度、校准后的磁场）
- 气压计和相对高度、计步器（启动以来的步数）、运动状态
- 指南针（磁北、真北、精度）、定位（位置、精度、海拔、速度、授权状态）
- 电池电量和状态、温度状态、低电量模式
- 麦克风电平（平均和峰值 dBFS）
- 所有摄像头（类型、前后、名字）和摄像头权限，不拍照
- 蓝牙状态和授权
- 设备方向、音量键（音量和变化次数）
- 屏幕（最高帧率、分辨率、缩放）和 CADisplayLink 实测的帧率
- 多点触控：一块触摸板，显示现在几根手指、最多几根；有 3D Touch 时显示压力
- 触感反馈：轻 / 中 / 重、通知、振动的按钮，以及 Core Haptics 说这台设备有没有触感引擎

应用到前台时启动全部传感器，进入后台就全部停掉；每一项都先问有没有、有没有权限再用，缺了不会崩溃。

包名 `com.anzupop.ios.sensorcheck`，版本 1.1；最低 iOS 15.0，iPhone，竖屏。Objective-C 和系统框架，一个 `main.m`。

## 安装

从 [Releases](https://github.com/xiongnemo/ios-sensor-check/releases) 下载 `SensorCheck-1.1.ipa`。它没有苹果签名。kit 的
`assemble` 组装时已经把它放进包里的 `apps` 文件夹，移植每次启动都会装上；在手机上也可以用「IPA 安装」（IPA Installer）App
填下载地址安装。新装的话，[System Check](https://github.com/xiongnemo/ios-system-check) 里有这些，还有更多。没有在 iPhone 或
iPad 上试过。

## 编译

```sh
./build.sh                                                   # macOS，用 Xcode（GitHub Actions 就是这么编的）
CC=xnu-clang SDK=$THEOS/sdks/iPhoneOS16.5.sdk ./build.sh     # 一个面向 iOS、用 ld64 链接的 clang，加一份 iPhoneOS SDK
```

产物是 `build/SensorCheck.ipa`。环境光没有公开 API：应用要有 `com.apple.private.hid.client.event-monitor` 这项授权才看得到
光线传感器的 HID 服务，所以 PATH 上有 `ldid` 时 `build.sh` 用 `Entitlements.plist` 给程序签上这一项。没有 `ldid`
就保留链接器给的签名，在移植上光线那一行用退路。每次推送 GitHub Actions 都在 macOS 上编一次（作为那次运行的产物保存），
用的是 Homebrew 装的 ProcursusTeam 的 ldid（`ldid-procursus`）；打 `v<版本>` 标签时发布到 Releases。

## 许可

MIT（`LICENSE`）。
