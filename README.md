# LiquidGlass for Douyin & WeChat

为 iPhone 上的抖音和微信打造的 iOS 26 风格液态玻璃视觉增强。

目标：把抖音、微信的整体风格改为苹果同款液态玻璃，包括但不限于底部导航栏、顶部导航栏、聊天列表、聊天页、发现页等。

## 重要说明

这不是一个普通的 App Store IPA。普通 IPA 装到 iPhone 上改不了系统文件，也改不了其他 App 的界面。

这个项目走注入路线：通过 TrollStore / 越狱注入，在抖音、微信启动时 Hook 它们的 UIKit 界面，再按 iOS 26 的 Liquid Glass 效果重绘。参考思路来自本账号 Star 的项目：Erosion-CN、GestaltX、mond、LiveContainer、misaka26、worse_query 等改 MobileGestalt / 系统配置、拿沙箱外权限的做法。

## 适用范围

- 设备：iPhone，iOS 26 风格的液态玻璃
- 目标 App：抖音、微信
- 覆盖界面：底部导航栏、顶部导航栏、聊天列表、聊天页、朋友圈 / 发现页等，后续按页面逐步覆盖

## 风险提示

- 修改第三方 App 界面可能违反抖音、微信的使用条款，有封号风险，请自行评估。
- 需要特定 iOS 版本和 TrollStore / 越狱环境，不同版本效果可能不同。
- 本项目目前是初始脚手架，README 和实现思路先行，可用的注入代码后续逐步开发和测试。

## 路线图

1. 液态玻璃组件库：按 iOS 26 效果做导航栏、气泡、卡片的玻璃材质
2. 抖音注入：底部导航栏、视频页顶部栏先行
3. 微信注入：底部导航栏、聊天列表、聊天页
4. 设置开关：按 App、按页面开关液态玻璃效果

## 参考

- Erosion-CN、GestaltX、mond：MobileGestalt 与系统配置修改
- LiveContainer：iOS App 运行与注入思路
- misaka26、worse_query：TrollRestore / 沙箱逃逸思路
