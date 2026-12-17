# Three Scope Map 3.0 · 冰蓝纯玻璃

这是独立预设备份，基于[宋夏天Dazzle 的原始项目](https://github.com/songsummer920-dazzle/three-scope-map-skill/tree/f8c93697c010801e203c9b9f49f6ef2e889ee6fb)。作者全平台ID：宋夏天Dazzle；公众号：送你整个夏天。上游代码未改动。使用与分发请保留原始声明并遵守 [LICENSE](./LICENSE)、[NOTICE](./NOTICE) 和 [第三方声明](./THIRD_PARTY_NOTICES.md)。

[下载配置](./presets/glacier-glass.json) · [上游使用说明](./README.md)

## 视觉选择

默认直接显示全国 3D 地图，使用纯玻璃材质、冰蓝色 #1CBAFF、均衡画质，关闭底部扩散。需要地球开场时将 initialMode 切换为 earth，使用点阵全息地球。组件层的选择颜色、区划数据与联动逻辑由接入项目提供。

## 本地快速预览

在此分支的仓库根目录运行，使用 Python 3.9+ 和 Node.js 22.12+。my-glass-map 应是一个新目录。

```sh
python3 three-scope-map/scripts/create_map_project.py my-glass-map --preset fui --framework vue
cd my-glass-map
npm ci
npm run dev -- --open "/?earth=hologram&style=smooth-glass&primary=%231CBAFF&wave=none&quality=balanced&mode=china"
```

React 项目把第一条命令的 `--framework vue` 换成 `--framework react`。如浏览器没有自动打开，可在终端显示的本地地址后追加上面的查询参数。把 `mode=china` 换成 `mode=earth` 可预览地球开场。

## 固定为组件配置

仓库的 [JSON](./presets/glacier-glass.json) 是 FuiEarth 属性集合。生成器不会自动读取该文件。复制到项目内后，用下方方式传入，或按相同值写成组件参数。TypeScript 启用严格检查时可将 JSON 对象转存为 `export const preset = { ... } as const`，保留各项字面量类型。

- Vue 使用 `<FuiEarth v-bind="preset" />`。
- React 使用 `<FuiEarth {...preset} />`。

这条分支只保存可复用配色和材质选择。同步上游时先更新 main，再按需合入预设分支。
