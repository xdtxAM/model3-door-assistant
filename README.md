# 特斯拉车门助手

一款通过 iPhone 蓝牙在车辆附近控制特斯拉的 iOS App，无需登录特斯拉账号。支持 iOS 17 及以上版本，iOS 26 支持原生 Liquid Glass。

**[下载最新版 0.6.10 IPA](https://github.com/xdtxAM/model3-door-assistant/releases/download/v0.6.10/Model3Door-0.6.10-unsigned.ipa)** · [版本记录](https://github.com/xdtxAM/model3-door-assistant/releases)

安装包为未签名 IPA，需使用自己的有效签名及支持 App 扩展的签名工具安装。

## 界面预览

| 车辆 | 温控 |
| :---: | :---: |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/vehicle-dark.png"><img src="screenshots/vehicle.png" alt="车辆首页" width="260"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/climate-dark.png"><img src="screenshots/climate.png" alt="温控页面" width="260"></picture> |
| **充电** | **更多** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/charging-dark.png"><img src="screenshots/charging.png" alt="充电页面" width="260"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/more-dark.png"><img src="screenshots/more.png" alt="更多功能页面" width="260"></picture> |

*以上为新版界面的示例车况预览，支持浅色和深色外观。*

## 主要功能

- **车辆控制** — 四门门闩、车锁、前后备箱、车窗，支持长按防误触。
- **温控** — 空调、温度滑杆、分区调温、座椅加热与通风、方向盘加热。
- **充电** — 电量和续航、开始或停止充电、充电上限、电流和充电口。
- **车辆查询** — 胎压和车况、闪灯与鸣笛寻车。
- **快捷操作** — Siri、苹果快捷指令、长按 App 图标及可自定义的桌面小组件。

## 安装与配对

1. 下载 IPA 并签名安装，首次打开时允许蓝牙访问。
2. 在车辆附近进入设置，填写车辆 VIN，发送蓝牙配对请求。
3. 按车机提示刷卡确认，再返回 App 验证钥匙。

实际支持的操作取决于车型、年款和配置。钥匙配对信息保存在手机本地，建议随车携带实体卡片钥匙。

本项目为第三方独立开发，与 Tesla 无关联。车型图片取自 Tesla 官网配置器，版权归 Tesla 所有。
