# LGTVController 发行版

LGTVController 是一款 WinUI 3 桌面应用，通过 LG WebOS 的 `ssap://` 协议控制电视的画面、声音与电源。

源码仓库（私有）：<https://github.com/DYZY-EX/LGTVController-Source>

## 下载

最新版本：`2026.1203.0824`

- [下载安装包（推荐）](https://github.com/DYZY-EX/LGTVController/releases/latest/download/LGTVController_Setup_v2026.1203.0824.exe)
- [下载便携包（解压即用）](https://github.com/DYZY-EX/LGTVController/releases/latest/download/LGTVController_Portable_v2026.1203.0824.zip)
- [查看全部版本](https://github.com/DYZY-EX/LGTVController/releases)

安装包使用 Inno Setup 7 编译，支持简体中文。程序跟随 Windows 浅色 / 深色主题，并声明 PerMonitorV2 DPI 感知以适配 4K 高分屏。

## 功能

- LG WebOS 设备发现与配对，支持 LG G5 / webOS 26。
- OLED 背光、亮度、对比度、色彩与快速预设。
- 音量、静音、唤醒、关屏、亮屏、关机。
- VRR 信息显示 / 关闭。
- 7 项全局快捷键，按画面设置与电源控制分类。
- 系统托盘菜单、关闭到托盘、单实例、连接保活与自动重连。
- 配置文件位置可自定义，默认保存在安装目录。
- 诊断日志导出；client-key 脱敏记录。

## 运行要求

- Windows 10 / 11。
- 电视与 PC 位于同一局域网，电视开启「LG 连接」并允许配对。
- 首次连接需要在电视上确认配对。

## 说明

发行版只包含编译产物与发布说明，不包含源码。源码位于私有仓库 `LGTVController-Source`。
