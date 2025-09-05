# Grooving - 街舞活动通微信小程序

> 找到你的下一场舞动。

Grooving 是一个面向全国街舞爱好者与主办方的活动聚合与发现平台（微信小程序），聚焦：比赛、课程、Workshop、Party、Jam 等。目标是解决活动信息分散、筛选困难、错过报名、不易对比的问题，为舞者和主办方建立结构化、可信赖的聚合入口。

## 🎯 核心价值
- 用户：按城市 / 舞种 / 日期等快速筛选活动，收藏 & 订阅提醒，不再错过
- 主办方：统一发布入口，降低推广成本，获得曝光与数据反馈
- 平台：沉淀标签/结构数据，为票务、报名、推荐、社区打基础

## 🧭 功能阶段路线（Milestones）
| 阶段 | 目标 | 关键能力 |
| ---- | ---- | -------- |
| M0 | 初始规范 | 原型、UI、数据模型定义 |
| M1 | MVP 浏览 | 活动列表/筛选/详情/收藏/发布+审核 |
| M2 | 增强互动 | 订阅提醒、认证主办方、举报风控、数据埋点 |
| M3 | 优化与推荐 | 数据看板、推荐排序、性能优化 |
| M4 | 商务扩展 | 报名+支付、置顶推广、主办方主页 |

详细需求见 [docs/PRD.md](docs/PRD.md)

## 🗂️ 目录结构（初稿）
```
grooving-miniapp/
├── README.md
├── .gitignore
├── docs/
│   └── PRD.md
├── miniprogram/
│   ├── app.js
│   ├── app.json
│   ├── app.wxss
│   └── pages/
│       └── .keep
├── cloudfunctions/
│   └── placeholder.md
└── scripts/
    └── .keep
```

## 🧪 开发环境建议
- Node.js LTS（>=18）
- 微信开发者工具（基础库建议 >= 2.32）
- 包管理：npm / pnpm（推荐）
- 若使用云开发：启用 云函数 / 数据库 / 存储 / 内容安全

## 🚀 快速开始（后续填充）
1. 克隆仓库：`git clone https://github.com/jr-MS/grooving-miniapp.git`
2. 打开微信开发者工具，导入 miniprogram 目录
3. 配置云开发环境 ID（如果使用云开发）
4. 运行并预览

## 📊 埋点计划（摘要）
- page_view, filter_apply, activity_view, contact_click, favorite_add/remove, share_trigger, organizer_submit, subscribe_reminder 等
- 详见 PRD Tracking 章节

## 🔐 合规与风控
- 采用微信内容安全接口（文本/图片）
- 组织者微信号加密存储
- 防批量爬取：分页 + 懒加载 + 频控
- 举报 & 审核流闭环处理

## 🧱 技术栈（建议）
| 层 | 技术 |
| -- | ---- |
| 前端 | 微信小程序原生（后期可考虑 Taro 多端） |
| 后端（初期） | 微信云开发（云函数 + 云数据库） |
| 后端（扩展） | Node.js (NestJS/Koa) + MongoDB/PostgreSQL + Redis |
| 订阅任务 | 云函数定时触发 |
| 安全 | 内容安全接口 + AES 加密敏感字段 |

## 🗺️ 演进展望
- 报名/票务/支付
- 排行推荐 & 个性化
- 地图模式 & 城市热度
- Battle 实时对阵展示
- 舞者个人履历 & 数据画像
- 赛事直播/回放入口

## 🤝 贡献（后续可加）
欢迎通过 Issue / PR 提出改进建议。（当前阶段可先通过内部讨论）

## 📌 状态
当前：初始化仓库 & 同步 PRD

---
© 2025 Grooving Project.（暂不设置License，若需开源协议后续补充)