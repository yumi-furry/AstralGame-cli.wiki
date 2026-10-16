# Astral Game P2P Server
<img width="1312" height="235" alt="screenshot" src="https://github.com/user-attachments/assets/b2203a61-62a9-4419-af5f-e63e787b829c" />

基于 [Astral Game](https://github.com/AstralNext/AstralGame) 开发的服务器版 Astral 联机工具，适配 Debian/Ubuntu 无头服务器。内置 Web 管理界面，可通过浏览器管理服务器、创建/加入房间。当前版本 **1.5.1_1**。

## 核心特性

- 无头服务器 + 内置 Web 管理界面，单目录部署即可维护整套服务
- 创建 / 加入游戏房间，支持短码、`AG1.` 离线串与完整邀请链接
- 守护进程自动恢复：开机自动加入 / 自动创建预设房间
- WebSocket 事件推送，1.4.2_4 起支持第三方服务发送控制指令
- SMTP 邮件通知：房间码变动自动发送同风格 HTML 邮件
- 1.5.1_1 起：响应式面板（手机 / 平板 / 电脑三档自适应）与操作记录（登录 / 修改按 IP 留痕，保留 14 天）

## 快速上手

```bash
# 上传二进制与配置到服务器后
cd /opt/astral-server
sudo ./astral-server run
# 浏览器访问 http://服务器IP:8080 打开 Web 管理端
```

完整部署流程见[快速开始](quick-start.md)。

## 文档导航

### 入门

- [项目概述](introduction.md)
- [快速开始](quick-start.md)
- [从源码编译](build-from-source.md)
- [命令行接口 CLI](cli-commands.md)

### 配置与运维

- [配置参考](configuration.md)
- [守护进程自动联网](daemon-auto-connect.md)

### 接口与集成

- [WebSocket 事件推送](websocket-events.md)
- [REST API 参考](rest-api.md)
- [联机房间操作](rooms.md)
- [SMTP 邮件通知](smtp-notifications.md)

### 扩展功能

- [中继服务器与游戏目录](relay-servers.md)
- [在线更新](online-update.md)

### 接入第三方

- [MCSM 管理面板自定义卡片](mcsm-custom-card.md)
