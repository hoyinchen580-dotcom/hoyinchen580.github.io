# Offer 捕手 - 学生求职匹配智能体

智能简历匹配与职位追踪，帮助求职者高效管理求职全流程。

## 一、项目概述

面向高校学生的 AI 求职辅助工具，提供职位浏览、简历管理、目标设定、技能成长路径等一站式功能。

## 二、技术栈

- **前端框架**：Vue 3（CDN 引入，零构建）
- **UI 组件库**：TDesign Vue Next（CDN 引入）
- **数据存储**：localStorage 本地存储（账号隔离，纯前端）
- **密码安全**：Web Crypto API（SHA-256 哈希）
- **无后端依赖**：不需要云函数或数据库，纯粹的单页应用

## 三、AI 工具选型理由

### 3.1 核心技术选型

- **CodeBuddy AI IDE + Agent**：支持全程自然语言开发，内置 TDesign/Vue 3 生态，集成 CloudBase 直接上线。

## 四、关键配置

### 4.3 环境配置

- 现代浏览器即可运行，CDN 加载 Vue 3 + TDesign，零构建；
- 部署用 CloudBase 静态托管。

## 五、账号系统

- **纯本机存储**：所有数据（账号密码、CV、目标、收藏等）存储在浏览器 `localStorage` 中
- **账号隔离**：不同账号的数据用 `OC_{username}_` 前缀完全隔离，互不干扰
- **密码安全**：使用 SHA-256 哈希存储，不保存明文
- **注册要求**：用户名 3~20 位（支持中英文/数字/下划线），密码至少 6 位

## 六、部署

- **线上地址**：https://offer-catcher-aihr-camp-d602e32f-1440943447.tcloudbaseapp.com/offer-catcher.html
- **环境 ID**：`offer-catcher-aihr-camp-d602e32f`
- **控制台**：https://tcb.cloud.tencent.com/dev?envId=offer-catcher-aihr-camp-d602e32f#/static-hosting
- **部署平台**：CloudBase 静态托管

## 七、附录

技术参考：
- Vue 3 官方文档：https://vuejs.org
- TDesign 组件库：https://tdesign.tencent.com
- CloudBase 文档：https://docs.cloudbase.net
