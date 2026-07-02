# 方块火线 BlockFire（voxel-shooter）

我的世界 × 第一人称射击的组合网页游戏：体素方块世界（可挖可建）+ 枪战守波（僵尸一波波来袭）。

## 技术栈

- 单文件 `index.html`，零构建、零依赖安装
- Three.js 0.160（jsdelivr CDN + importmap），需要联网加载
- 世界渲染：每种方块一个 `InstancedMesh`，只渲染暴露面方块，改动时整体重建
- 音效：WebAudio 振荡器合成，无音频资源文件

## 运行方式（首次运行 2026-07-02 验证通过）

```bash
python3 -m http.server 8642 --directory /Users/yb/OpenSource/projects/games/voxel-shooter
# 浏览器打开 http://localhost:8642
```

工作区 `.claude/launch.json` 已有 `voxel-shooter` 配置（端口 8642）。

## 玩法

- WASD 移动 / 空格跳 / Shift 疾跑；左键射击（子弹可击碎方块，爆头 2 倍伤害）；右键放置方块（1-4 切换：泥土/石头/木板/原木）；R 换弹
- 僵尸波次制，每波 `3 + 2×波数` 只；僵尸爬不上 >1.2 格落差 → 搭墙/高台是核心防守策略
- 底层（y=0）为不可破坏基岩；脱战 5 秒后缓慢回血

## 调试钩子

`window.__game` 暴露 game/player/zombies/blocks/tryShoot/tryPlace 等；`window.__forceMouse = true` 可绕过指针锁定检查（无头浏览器测试用）。
