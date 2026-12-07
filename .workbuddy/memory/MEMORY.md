# 项目约定

- 仓库 `game.ewbang.com` 用于收纳多个**静态网页小游戏**，每个游戏独占一个子目录，目录名用简短 ASCII 标识（如 `24point/`）。
- 游戏资源（图片等）放在各自子目录的 `assets/` 下，页面用相对路径引用，便于单独部署。
- 根目录 `index.html` 是游戏卡片首页；新增游戏时在首页脚本顶部的 `games` 数组追加一条配置（`title` / `cat` / `kicker` / `desc` / `href` / `tags` / `badge` / `icon`），不要改动已有游戏目录。`icon` 引用脚本顶部 `ICONS` 里的内联 SVG 字符串。
- 当前已有游戏：`24point/`（凑廿四）、`2048/`（数字合并）、`minesweeper/`（经典扫雷）。
- 视觉规范见根目录 `.impeccable.md`，是**两层体系**：首页（门户层）为明亮克制的目录页，参考 Cleverini——浅冷白底、白卡 18px 圆角、点阵缩略图、分类彩点、药丸筛选、`data-c="puzzle|number|classic"` 驱动配色；游戏页（游戏层）为 16-bit 街机厅（零圆角、3px 硬边框、硬阴影、棋盘=CRT 屏幕）。`2048/` 与 `minesweeper/` 已按街机风重做，`24point/` 仍是早前青绿桌游风（未重做，仅补了返回首页入口）。主题偏好统一存 `localStorage.gamehub.theme`，所有页面需在 `<head>` 内联脚本提前应用主题。
- 首页每个游戏的主分类决定卡片配色：凑廿四=益智（青绿）、2048=数字（琥珀）、扫雷=经典（紫）。tint / 边框 / 点阵一律用 `color-mix()` 从 `--c` 推导，深浅主题自动适配。
- 游戏内颜色分两层：`--page/--card/--ink` 等随主题切换；`--screen/--screen-2/--cell-*` 是棋盘专用固定深色，两套主题共用，改主题不得改棋盘配色。
- 每个游戏是**单文件 HTML**（样式与脚本内联，无构建），token 各自复制一份。改动后必须校验：HTML 解析、内嵌脚本 `node --check`、`getElementById` 引用齐全、配色对比度 ≥4.5。
- 移动端验证：headless Chrome 视口最小约 500px，测 390px 需把页面塞进 `<iframe width=390>` 再截图；截图命令需带 `--user-data-dir` 与 `--virtual-time-budget`。
