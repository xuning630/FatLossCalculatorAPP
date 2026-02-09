# 减脂计算器 iOS 安装指南

本文件夹包含了将“减脂计算器”发布为 iPhone 可安装 App 所需的所有文件。

## 📂 文件说明

1.  **index.html**: 核心程序文件，已添加 iOS 适配代码。
2.  **icon.png**: 应用图标（您提供的图片）。
3.  **manifest.json**: 配置文件，告诉手机这是一个 Web App。
4.  **sw.js**: 服务工作线程，支持离线访问。

## 🚀 如何发布与安装

### 第一步：上传到 GitHub

1.  登录 GitHub，创建一个新仓库（例如命名为 `FatLossApp`）。
2.  将本文件夹（`上传`）中的**所有文件**上传到该仓库。
3.  进入仓库的 **Settings** -> **Pages**。
4.  在 **Build and deployment** 下，将 Source 设置为 `main` 分支（或 master），并点击 Save。
5.  等待几分钟，GitHub 会给您生成一个链接（例如 `https://yourname.github.io/FatLossApp/`）。

### 第二步：在 iPhone 上安装

1.  打开 iPhone 的 **Safari 浏览器**。
2.  访问上一步生成的链接。
3.  点击底部的 **分享按钮** (Share)。
4.  向下滑动，找到并点击 **“添加到主屏幕” (Add to Home Screen)**。
5.  点击右上角的 **“添加”**。

🎉 现在，您的桌面上就会出现“减脂计算器”的图标，点击它就像打开原生 App 一样，且没有浏览器地址栏干扰！
