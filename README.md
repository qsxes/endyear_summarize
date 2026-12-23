# 个人时光机 · 年终述职

非线性互动网页，用于校企年终述职现场投屏演示。纯前端静态站点，零 CDN 依赖、零构建步骤，本地双击 `index.html` 即可打开，可直接部署到 GitHub Pages。

## 结构

```
时光机网页/
├── index.html              # 全部结构 + 样式 + 脚本 + 数据（单文件）
├── assets/
│   ├── cover.png           # 项目封面汇报页
│   ├── arch.png            # 四端协作
│   ├── flow-c.png          # C 端链路
│   ├── flow-b.png          # B 端链路
│   ├── demo-3d.png         # 3D 商品详情效果
│   └── demo-ai.png         # AI 导购对话效果
└── .github/workflows/deploy.yml   # GitHub Actions 部署
```

## 本地打开

双击 `index.html`，或任意静态服务器（如 `python -m http.server`）指向本目录。

## 部署到 GitHub Pages

1. 新建 GitHub 仓库，把本目录内容推上去（`index.html` 在仓库根目录）。
2. 仓库 `Settings → Pages`：Source 选 **GitHub Actions**。
3. 推送到 `main` 分支，workflow 会自动构建部署。
4. 首次需在 Pages 设置里把 `environment` 允许 Actions 部署（workflow 已配置好，首次运行若报权限，去 Pages 里把 Source 切到 Actions 即可）。

## 操作说明（现场）

- 点节点 / 里程碑 → 展开详情面板；`Esc` 关闭回到控制台。
- `←` / `→` 在当前站点内切换；`T` 讲稿层；`/` 提示。
- 顶栏「首尾对照」= 贯穿轴 P0↔P5 同屏；「开始导览」可随时中断。
- 直接访问 `网址#节点id`（如 `#C3`）可跳转到指定节点。
- 探索度（已点亮 X / 17）仅存本机，刷新保留。

## 数据口径

所有节点、文案、数值均以同目录 `年终述职_时光机分镜.md`（v1.4）为唯一真源生成，未引用原始成绩图与 xlsx；公开仓库只含本人数据。
