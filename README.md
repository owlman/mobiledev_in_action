# uni-app 移动端应用开发项目教材

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/zh-CN/docs/Web/HTML)
[![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=flat&logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![uni-app](https://img.shields.io/badge/uni--app-3.x-007AFF?style=flat&logo=uni-app&logoColor=white)](https://uniapp.dcloud.net.cn/)
[![HBuilderX](https://img.shields.io/badge/HBuilderX-IDE-FF6B00?style=flat&logo=hbuilderx&logoColor=white)](https://www.dcloud.io/hbuilderx.html)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

这是一本以真实项目为导向的uni-app移动端应用开发教材。通过五个精心设计的教学项目，逐步引导读者掌握使用JavaScript和uni-app框架开发跨平台移动端应用的核心技能。

> 本教材为项目实践系列第三册，建议结合前两册教材学习效果更佳。

---

## 📖 内容简介

本教材采用**项目驱动式教学**，以"凌雪冰熊"连锁饮料店的微信小程序开发为主线，设计了五个由浅入深的实战项目：

| 项目 | 主题 | 核心技能 |
|:---:|---|---|
| 项目1 | 启动界面设计 | uni-app环境搭建、项目创建、启动界面开发、微信小程序编译 |
| 项目2 | 导航界面设计 | 全局配置、页面配置、tabBar导航、第三方字体图标 |
| 项目3 | 首页界面设计 | 容器组件、图文组件、轮播图、多媒体组件 |
| 项目4 | 用户认证功能 | 表单组件、HTTP API调用、前端交互逻辑 |
| 项目5 | 线上交易功能 | 本地数据缓存、购物车、第三方支付集成 |

**学习收获**：

- ✅ 掌握uni-app框架的核心概念与开发方法
- ✅ 学会使用一套代码，发布到iOS、Android、H5、微信小程序等多平台
- ✅ 具备移动端应用界面设计与交互功能开发能力
- ✅ 理解前后端分离架构及HTTP API调用方式

---

## 📁 项目结构

```bash
├── Markdown/                    # 书稿内容（Markdown格式）
│   ├── 00.md                    # 前言 - 教学理念与课程概述
│   ├── 01.md                    # 项目1：移动端应用的启动界面设计
│   ├── 02.md                    # 项目2：移动端应用的导航界面设计
│   ├── 03.md                    # 项目3：移动端应用的首页界面设计
│   ├── 04.md                    # 项目4：移动端应用的用户认证功能
│   ├── 05.md                    # 项目5：移动端应用的线上交易功能
│   └── img/                     # 书稿配图
│
├── Examples/                    # 配套示例项目源码
│   ├── 00_helloUniapp/          # uni-app官方示例（官方提供）
│   ├── 00_uniappDemo/           # 基础uni-app项目模板
│   ├── 01_snowbearApp/          # "凌雪冰熊"连锁饮料店微信小程序完整项目
│   └── 01_snowbearbackend/      # 后端API服务
│
├── LICENSE                      # MIT 开源协议
├── README.md                    # 项目说明
└── .gitignore                   # Git 忽略配置
```

---

## 🛠 技术栈

| 类别 | 技术 |
|---|---|
| **跨平台框架** | uni-app 3.x (基于Vue.js) |
| **目标平台** | 微信小程序、iOS、Android、H5 |
| **开发工具** | HBuilderX |
| **后端通信** | HTTP REST API |
| **前端技术** | JavaScript、Vue.js、uni.scss |
| **项目配置** | pages.json、manifest.json |

---

## 🚀 快速开始

### 环境准备

1. **下载HBuilderX**
   - 访问 [DCloud官网](https://www.dcloud.io/hbuilderx.html) 下载App开发版

2. **创建项目**
   - 打开HBuilderX → 文件 → 新建 → 项目
   - 选择 `uni-app` → `默认模板`
   - 命名项目并设置保存路径

3. **运行项目**
   - 运行到内置浏览器：运行 → 运行到内置浏览器
   - 运行到微信小程序：运行 → 运行到小程序模拟器 → 微信开发者工具

### 使用本教材

1. 按照书稿章节顺序学习各项目
2. 参考 `Examples/` 中的示例代码
3. 动手实践每个项目任务
4. 完成章节后的作业进行自评

---

## 📚 教学内容

### 项目1：启动界面设计

- 移动端开发概述与跨平台解决方案
- uni-app开发环境搭建
- 项目创建与配置文件
- 启动界面开发
- 微信小程序/Android应用编译

### 项目2：导航界面设计

- uni-app项目目录结构详解
- `manifest.json` 全局配置
- `pages.json` 页面路由配置
- tabBar导航界面设计
- 第三方字体图标集成

### 项目3：首页界面设计

- 内置容器组件（view、swiper、scroll-view等）
- 内置图文组件（text、image、rich-text、progress等）
- 内置多媒体组件（video、audio等）
- 轮播图与图文列表开发

### 项目4：用户认证功能

- 内置表单组件（form、input、button等）
- HTTP API前后端通信
- 用户注册/登录功能实现
- 前端交互逻辑编写

### 项目5：线上交易功能

- 本地数据缓存API
- 购物车功能开发
- 第三方支付集成
- 多界面切换与状态管理

---

## 📋 读者须知

### 前置知识

本教材假设读者已具备以下基础知识：

- ✅ JavaScript基本语法
- ✅ 面向对象编程基础
- ✅ 异步编程概念（Promise/async-await）
- ✅ Vue.js框架使用经验

> 如果尚未掌握JavaScript或Vue.js，建议先阅读本系列教材：
>
> - 第一册：《Web应用开发项目教材》
> - 附送资料：《JavaScript快速入门手册》

### 学习建议

1. **注重实践**：每个项目都提供了详细的实施步骤，建议读者跟随操作
2. **理解原理**：不仅复制代码，要理解背后的设计思路
3. **完成作业**：每章末尾的作业是检验学习效果的重要手段
4. **举一反三**：尝试在项目基础上进行扩展和改良

---

## 🤝 开源许可

本项目采用 [MIT License](LICENSE) 开源。

您可以：

- ✅ 自由使用、复制、修改本教材内容
- ✅ 将本教材用于个人学习或课堂教学
- ✅ 在开源项目中引用或参考本教材内容

但请：

- ⚠️ 保留原作者的版权声明
- ⚠️ 明确标注本教材的来源

---

## 📝 致谢

感谢您选择本系列教材，希望它能帮助您更好地掌握移动端应用开发技术。

如有任何问题或建议，欢迎通过以下方式反馈：

- 在GitHub提交Issue
- 通过书稿中提供的联系方式与作者沟通

---

**祝你学习愉快！** ❄️🐻
