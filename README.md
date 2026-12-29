# 映间 MARGIN 源码拆解报告

> 6 万行代码重画 B 站，权限只申请了两个。

本仓库是对开源项目 [jiuyang5354/bilibili-margin](https://github.com/jiuyang5354/bilibili-margin)（映间 MARGIN，MIT，v0.70.60）的源码深度解析：12 个 IIFE 入口加 13 个路由模块的 MV3 构建、Shadow DOM 换皮与接管两条路线、15 秒时间片的足迹热力图、WebGPU 动态壁纸，以及把 447 KB 入口砍到 34 KB 的性能工程。

- 在线阅读：<https://htwok.cn/posts/bilibili-margin/>
- 报告正文：[`report.md`](./report.md)（约 1.7 万字，含 8 张配图）
- 配图目录：[`images/`](./images/)（8 张 WebP，均为自制图表）
- 被拆解的原项目：<https://github.com/jiuyang5354/bilibili-margin>

## 目录

```
.
├── README.md                  # 本文件
├── report.md                  # 报告正文
└── images/                    # 配图（WebP）
    ├── 01-cover.webp          # 封面：标题与数据卡
    ├── 02-codebase.webp       # 代码体量分布：UI 组件占一半
    ├── 03-architecture.webp   # 架构：五种执行环境
    ├── 04-build-pipeline.webp # 构建：四次 Vite 打包与三套产物
    ├── 05-startup.webp        # 启动：先藏原版，再按路由加载
    ├── 06-footprint.webp      # 足迹：15 秒时间片与历史回填
    ├── 07-performance.webp    # 性能：447 KB → 34 KB 与挂载代价
    └── 08-release-rhythm.webp # 节奏：55 天 192 个版本
```

## 报告章节

1. 开箱：276 个文件，6 万行源码
2. 架构：一个扩展，五种执行环境
3. 构建：12 个 IIFE、13 个路由模块、1 个懒加载包
4. 启动：和闪烁赛跑
5. 路由：只认地址的状态机
6. 两套皮肤：换皮与接管
7. 设计系统：写在 CSS 注释里的规范
8. 交互：Ctrl+K 与「液态玻璃」
9. 足迹热力图：15 秒一片的时间账本
10. 动态壁纸与 WebGPU
11. 权限与隐私：只申请两个权限
12. 性能：从 447 KB 到 34 KB，以及代价
13. 质量与节奏：55 天 192 个版本
14. 工程评价

## 关键数据

| 项目 | 数值 |
| --- | --- |
| 仓库 | jiuyang5354/bilibili-margin（MIT） |
| 版本 | v0.70.60（2026-12-20 发布） |
| 社区 | 约 1,357 Star / 86 Fork |
| 源码体量 | 276 个文件、60,499 行、3.2 MB（`src/`） |
| 测试体量 | 181 个文件、26,496 行（`tests/`） |
| 发布节奏 | 2026-10-27 建仓，55 天内 192 个版本 |
| 扩展权限 | `storage`、`alarms` 两项 + `app.bilibili.com` host |
| 入口体积 | `content.js` 约 34 KB（拆包前 447 KB） |

## 说明

- 本项目非映间 MARGIN 官方文档，报告与图表为第三方独立分析，源码与产品版权归原作者所有（MIT 许可）。
- 报告中引用的数字来自对 v0.70.60 源码的逐目录统计与阅读；截图未使用（图表为按源码数据重绘）。
