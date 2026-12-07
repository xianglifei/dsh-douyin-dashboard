# dsh-douyin-dashboard · 抖音工作台

> 线上介绍页：<https://xianglifei.github.io/dsh-douyin-dashboard/>

> [!WARNING]
> **项目状态说明（已停更 / 能力不可用）**
>
> 本版本的 DSH 插件设计方案与交互原型基于 `douyin-open-cli` **v1.0.4**（9 组命令、38 条子命令）制作。目前官方 `douyin-open-cli` 已升级至 **v1.0.12**，由于大部分开放接口已不再对外开放（当前仅保留 `auth`、`video list/text/parse`、`user favorites`、`self update` 等少量基础只读能力），**本项目中的核心功能已无法继续使用**。
>
> 本仓库现仅保留作为产品方案与交互原型归档，供设计参考。

DeepSeek Harness（DSH）Web 插件——原计划将本地 `douyin-open-cli`（v1.0.4）的全部 9 组命令、38 条子命令重构为普通用户一眼看懂、可直接点选操作的可视化工作台，并深度打通 DSH 对话上下文。

![抖音工作台界面原型预览](doc/预览%20-%20抖音工作台界面原型%20-%202026-12-04.png)

## 仓库结构

- [doc/设计方案 - 抖音工作台 - 2026-12-04.md](doc/设计方案%20-%20抖音工作台%20-%202026-12-04.md) — 完整产品方案、CLI 能力映射、交互规范、安全闸门与「明确不做」清单
- [artifacts/douyin-workbench-ui/project/canvas.json](artifacts/douyin-workbench-ui/project/canvas.json) — Open Artifact 可交互设计画布（含主工作台原型、首次扫码空态/失败保底态、38 条命令能力全景图）

## 本地预览交互原型

使用 Open Artifact 打开 `artifacts/douyin-workbench-ui` 即可在浏览器中查看、交互（点击画板右上角 **Play**）或继续批注修改。

## 原后续开发路线（已暂停）

> 因 `douyin-open-cli` 升级至 v1.0.12 后相关接口不再开放，以下开发计划已暂停：

1. 在本地完成 `douyin-open-cli auth login` 真实扫码授权，实测各接口返回字段（特别是封面 URL 与分身状态结构）。
2. 沿用 DSH 插件零构建单文件骨架（`package.json` + `cordis.patch.yml` + `index.js` + `client.js`）启动 V1 实现。
3. 落地 Host 端封面图轻量代理与写操作二次确认闸门。
