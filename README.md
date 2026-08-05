[English](./README.en.md)

<!-- codex-github-rules:bilingual-summary -->
> **中文简介**：从 Autodesk Forge Viewer 提取并简化的 Three.js 地面反射演示
>
> **English summary**: A Three.js ground-reflection demo extracted and simplified from Autodesk Forge Viewer

---
# ground-reflection-threejs

一个基于 Three.js 的地面倒影最小示例，核心实现思路提取并整理自 Autodesk Forge Viewer 的 ground reflection 方案。

## 在线演示

- GitHub Pages：`https://chenjiamian.github.io/ground-reflection-threejs/`

## 这是什么

这个仓库聚焦于一件事：

- 把 Autodesk Forge Viewer 里“镜像相机 + 离屏反射纹理 + 模糊 + 屏幕空间回投到地面”的核心路径，拆成一个尽量小、尽量直白的独立示例。

因此它的特点是：

- 只有一个 `index.html`
- 便于直接阅读和调试
- 重点在“实现路径可见”，而不是做成通用材质封装

## 来源说明

这里的实现思路不是凭空设计的，而是从 Autodesk Forge Viewer / APS Viewer 的地面反射实现中提取、整理并简化出来的独立 demo。

保留下来的关键思路包括：

- 使用镜像相机把场景渲染到反射纹理
- 对反射纹理做双 pass 高斯模糊
- 在屏幕空间中用视线与地面平面求交，再把反射纹理回投到地面
- 利用深度关系让前景物体遮挡倒影

## 和另一个反射仓库的区别

如果你是从我的另一个仓库 [`GroundMirrorReflect`](https://github.com/CHENJIAMIAN/GroundMirrorReflect) 过来的，这两个仓库的目标不同：

### `ground-reflection-threejs`

- 目标是提取 Autodesk Forge Viewer 风格的地面倒影路径
- 重点是“镜像相机 + 屏幕空间回投”
- 代码尽量小，适合看原理、排查透视和裁剪问题
- 目前是单文件 demo，适合二次提取

### `GroundMirrorReflect`

- 仓库地址：[`CHENJIAMIAN/GroundMirrorReflect`](https://github.com/CHENJIAMIAN/GroundMirrorReflect)
- 在线演示：`https://chenjiamian.github.io/GroundMirrorReflect/`
- 目标是做一个更偏材质/效果导向的镜面模糊地面方案
- 技术路线基于 `Reflector+`、`ReflectorNode`、`BlurNode`、`PhongNodeMaterial`
- 支持更多偏“效果调参”的能力，例如扰动、纹理输入、颜色控制等

可以这样理解：

- 想看 Autodesk Forge Viewer 风格地面倒影是怎么落地的，看当前仓库
- 想看更偏效果化、材质化的模糊镜面地面方案，看 `GroundMirrorReflect`

双向跳转：

- 当前仓库 -> [`GroundMirrorReflect`](https://github.com/CHENJIAMIAN/GroundMirrorReflect)
- `GroundMirrorReflect` -> 当前仓库（会在对方 README 中补回链）

## 运行方式

启动任意静态文件服务器即可：

```powershell
python -m http.server 4173
```

然后访问：

```text
http://127.0.0.1:4173
```

## 当前示例包含什么

- 地面倒影开关
- `alpha` 反射强度
- `blurRadius` 模糊半径
- `fadeAngle` 视角淡出

## 适合什么场景

- 研究 Autodesk Forge Viewer / APS Viewer 的地面反射思路
- 把大型 Viewer 内部实现拆成可验证的最小示例
- 在自己的 Three.js 项目里移植类似 ground reflection
- 排查倒影透视、相机镜像、屏幕空间回投、反射模糊等问题

## 文件结构

- `index.html`：完整 demo 和全部核心逻辑

## License

MIT
