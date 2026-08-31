# GAMES

CS2 道具点位库，基于 [Mintlify](https://mintlify.com) 构建。

按地图分为三个 tab：**Dust2** / **Inferno** / **Mirage**，每张图下按道具类型（烟雾弹 / 燃烧瓶 / 闪光弹 / 手雷）和区域（A / B / 中路等）组织。

## 本地预览

```bash
npm i -g mint
mint dev
```

打开 http://localhost:3000。

## 目录结构

```
docs.json                     # 导航配置，改动点位后需同步
cs2/lineup/<地图>/overview.mdx  # 每张图的概览页
cs2/lineup/<地图>/<道具>/<区域>/<点位>.mdx
cs2/images/maps/              # 地图俯视图
cs2/images/lineups/           # 点位截图（站位 / 瞄准点）
```

## 补充一个点位

1. 打开对应的 `.mdx`，填写「投掷方式」表格里的站位、瞄准点、投掷方式。
2. 把游戏内截图放进 `cs2/images/lineups/<地图>/<道具>/<区域>/`，
   命名为 `<点位>-stand.jpg`（站位）和 `<点位>-aim.jpg`（瞄准点）。
3. 删掉页面里的 `<Note>` 提示，取消下方 `{/* ... */}` 注释块。

新增点位时，除了建 `.mdx` 文件，还要把页面路径加进 `docs.json` 的对应分组。
