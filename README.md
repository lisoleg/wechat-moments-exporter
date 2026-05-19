# 微信朋友圈导出工具

纯前端 Web 工具，用于解析微信本地数据库并导出朋友圈数据。

## 功能特性

- 上传微信 SQLite 数据库文件（.db / .sqlite / .sqlite3）
- 自动识别朋友圈相关数据表
- 数据预览
- 支持导出三种格式：HTML、Markdown、JSON

## 使用方法

1. 使用 [WeChatMsg](https://github.com/LC044/WeChatMsg) 等开源工具导出微信数据库
2. 在浏览器中打开 `wechat-moments-exporter.html`
3. 上传数据库文件
4. 预览数据并选择导出格式

## 技术栈

- 纯前端 HTML + Tailwind CSS
- SQL.js（浏览器端 SQLite 解析）
- 无后端，数据不离开用户设备

## 安全说明

- 所有数据仅在浏览器本地处理
- 不会上传到任何服务器
- 建议仅用于个人数据备份

## 许可证

MIT License
