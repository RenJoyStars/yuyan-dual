<p align="center">
  <img src="docs/banner.png" alt="语燕输入法双屏版" width="100%">
</p>

<h1 align="center">语燕输入法双屏版</h1>

<p align="center">
  <strong>面向 AYN Thor 等双屏安卓掌机的语燕输入法维护版</strong><br>
  <sub>移除离线语音 · 修复远程桌面键盘 · 双屏布局精修 · 补全 Rime 词库</sub>
</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B%20arm64-1D1D1F?style=flat-square">
  <img alt="Rime" src="https://img.shields.io/badge/Engine-Rime-0071E3?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/License-GPL--3.0-6E6E73?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/RenJoyStars/yuyan-dual/releases/latest">下载最新 APK</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Maditer/YuyanDual">上游项目</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/RenJoyStars">维护者主页</a>
</p>

---

## 核心改动（基于 [Maditer/YuyanDual](https://github.com/Maditer/YuyanDual)）

| 模块 | 说明 |
| :--- | :--- |
| **精简离线语音** | 移除 sherpa-ncnn 离线语音与录音权限，大幅缩减安装包体积 |
| **远程桌面修复** | 修复 UU 远程等应用内点击输入框不弹出键盘的问题，强制键盘与输入框同屏 |
| **双屏界面整理** | 发送键改为胶囊形、按屏幕真实高度计算键盘高度、修复副屏切回主屏失灵与旋转重排 |
| **补全 Rime 词库** | 补回预编译 Rime 方案与词库文件，克隆源码即可直接编译出可用安装包 |
| **聊天回车即发送** | 微信、QQ、企业微信、钉钉、飞书内回车直接发送，长按回车保留换行（可在键盘设置开关） |

## 安装说明

1. 前往 [Releases](https://github.com/RenJoyStars/yuyan-dual/releases/latest) 下载 `arm64-v8a` 安装包；
2. 安装后在「系统 → 语言和输入法」中启用并设为默认输入法；
3. 首次打开会解压词库（约十余秒）。

> 包名为 `com.yuyan.pinyin.online.release`，与官方版不兼容，安装前请先卸载官方版。

## 开源协议

基于 [GNU General Public License v3.0](LICENSE) 开源，完整遵循上游协议并致谢原作者。
