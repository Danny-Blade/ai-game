# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run

### 编译

```bash
tsc -p . --outDir bin/js
```

VSCode 快捷键：`Ctrl+Shift+B` 执行默认编译任务（配置在 .vscode/tasks.json）。

### 运行与调试（F5）

VSCode 中按 `F5` 选择启动配置（配置在 .vscode/launch.json），两种方式均会自动先执行 tsc 编译：

| 配置名 | 方式 | 说明 |
|--------|------|------|
| **Live Server 启动**（推荐） | HTTP 服务器 | 需安装 VSCode Live Server 扩展，先右键 bin/index.html → "Open with Live Server"，再 F5 启动 Chrome 调试（端口 9223） |
| **Chrome 直接打开** | file:// 协议 | 直接用 Chrome 打开 bin/index.html，自动添加 --allow-file-access-from-files 和 --disable-web-security 标志（端口 9220） |

两种方式均支持 sourceMaps，可在 TypeScript 源码中设置断点调试。

### 发布

发布目标（.laya/pubset.json）：
- web-mobile → release/web-mobile
- wxgame（微信小游戏）→ release/wxgame

## Architecture

LayaAir 1.7.19 的 3D 跑酷游戏，TypeScript 编写，使用命名空间模式（`module touch {}`, `module game2 {}`）。

### 入口流程

```
LayaAir3D (src/LayaAir3D.ts)
→ Laya3D.init(750x1334)
→ 加载资源（atlas、字体）
→ GameModule.instance.init()
→ GameScene 初始化
```

### 核心模块

| 目录 | 职责 |
|------|------|
| src/base/ | 基础工具层：屏幕配置(Config)、对象池(Pool)、平台检测(GameBaseData)、HTTP、数学工具 |
| src/game/ | 旧版游戏逻辑：GameModule(主控制器)、GameScene(3D场景)、GameFactory(对象池创建)、GameData(数据持久化) |
| src/game2/ | 重构版游戏：GameControl(场景/相机/输入)、GameWorld(赛道管理)、BallControl(球体物理)，更模块化 |
| src/view/ | UI层：IndexView(主页)、GameView(HUD)、GameResultView(结算)、各种对话框 |
| src/ui/ | LayaIDE 自动生成的 UI 代码，勿手动修改 |
| src/sdkhelper/ | 平台/广告集成：SdkHelper(平台抽象)、IronSourceHelper、PayHelper、EventLogger |
| src/wechat/ | 微信小游戏适配（当前大部分已注释） |
| src/config/ | 多语言文本（lang.ts, lang1.ts） |

### 双游戏模式架构

项目中 game/ 和 game2/ 两套游戏逻辑并存：
- **game/**（旧版）：通过 `startOldGame()` 启动，GameModule 为中心事件枢纽
- **game2/**（新版）：通过 `startGame2()` 启动，GameControl 管理场景，GameWorld 管理赛道块

### 关键设计模式

- **单例**：GameModule.instance、GameFactory.instance、GameData.instance、EventCenter.instance
- **对象池**：Pool<T> 封装 Laya.Pool，用于障碍物、特效等游戏对象复用
- **事件系统**：GameEvent 常量 + Laya.EventDispatcher，GameModule 是中心事件枢纽
- **自定义材质**：CustomMaterial 实现雾效、弯道变形、透明度等 shader 效果

### 多平台支持

通过 GameBaseData 检测运行平台：
- **H5/Web**：浏览器 Canvas 渲染
- **Native Mobile**：Laya Conch 运行时（IronSource 广告、支付）
- **微信小游戏**：wxgame 适配
- **Facebook Instant Games**：minigame.vip SDK（bin/minigame.json 配置广告、排行榜）

### 游戏模式

- SINGLE_PLAYER：跑 x 米
- MULTIPLE_PLAYER：超越 x 个玩家
- CHALLENGE：PK 关卡（5 个难度等级）

### 资源结构（bin/）

- res/atlas/ — UI 图集（core、index、game、head 等）
- res/skin/ — 球体皮肤（skin0-29.png，共 30 款）
- res/scene/ — 3D 模型（.lh 文件）
- res/sounds/ — 音效和背景音乐
- libs/ — Laya 框架库（core、webgl、d3、ui、ani、html）

### 脚本加载顺序

bin/index.html 按顺序加载：Laya 框架 → SDK helpers → game2 模块 → game 模块 → view 层 → LayaAir3D.js（入口）
