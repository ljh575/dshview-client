# DSHView 1.2.1.5 发布说明 / Release Notes

版本 Version：1.2.1.5
日期 Date：2026-12-07
分支 Branch：6fe18d7-fixes

## 本版本变更 / Changes in this build

### 1.2.1.5（本次）

1. **发布包压缩优化**：zip 压缩级别从 `Optimal` 改为 `SmallestSize`，发布包由 267MB 降到 247MB。
   *Smaller release archive*: the zip now uses `SmallestSize` instead of `Optimal`, shrinking the package from 267MB to 247MB.

2. **修复增量构建的 `docs/docs` 嵌套**：构建脚本原本在输出目录已存在 `docs` 时会把源目录再套一层，导致 `docs/docs/` 随每次增量构建累积。
   *Fix nested `docs/docs` on incremental builds*: the build script re-nested the source `docs` folder into an existing destination on every incremental build.

3. **发布说明随包分发**：`RELEASE-NOTES.md` 纳入版本控制并由构建脚本复制进发布包。
   *Release notes ship with the package*: `RELEASE-NOTES.md` is version-controlled and copied into the package by the build script.

### 1.2.1.4

4. **任务栏图标跟随 ini 配置**：无边框窗口的任务栏图标此前会回退成 exe 的静态图标（官方图），与托盘里按 `icon=` 显示的图标不一致。现在窗口在 `WM_GETICON` 里直接返回运行时图标，任务栏与托盘统一跟随 `icon=` 配置。
   *Taskbar icon follows the ini*: the borderless window used to answer the taskbar with the exe's static icon, so it disagreed with the tray. The window now returns its runtime icon for `WM_GETICON`, so taskbar and tray follow `icon=` together.

## 图标行为说明 / How icons behave

- **exe 文件图标（资源管理器里看到的）固定为官方图**：这是编译期写进 exe 的静态图标，运行时无法更改。
  *The exe file icon is fixed to the official artwork. It is compiled into the binary and cannot change at runtime.*
- **任务栏图标与托盘图标跟随 `icon=`**：`default` = 官方图，`light` = 黑鲸，`dark` = 白鲸，`auto` = 跟随系统主题。
  *Taskbar and tray follow `icon=`: `default` = official, `light` = dark whale, `dark` = white whale, `auto` = follow the system theme.*
- **任务栏图标存在系统缓存**：Windows 会缓存任务栏按钮的图标，切换 `icon=` 后可能不会立刻刷新，重启资源管理器或重新登录后生效。这是 Windows 的已知行为。
  *The taskbar caches button icons, so a changed `icon=` may not repaint immediately; restarting Explorer or signing in again refreshes it.*
- **标题栏小鲸鱼跟随页面主题**：深色页面显示白鲸、浅色页面显示黑鲸，与 `icon=` 无关。
  *The title-bar whale follows the page theme, independent of `icon=`.*

## 说明 / Notes

5. **进程残留修复**：单实例互斥 + 退出时回收 WebView2 子进程，不再累积 msedgewebview2 进程。
   *Fix process leak*: single-instance mutex + teardown reaps msedgewebview2 children on exit, so the process count no longer creeps up.

6. **界面语言跟随 DSH 网页**：注入页面观察器监听 `<html lang>`，页面切换语言后菜单/对话框即时跟随，无需刷新窗口。
   *Language follows dsh web*: an injected observer watches `<html lang>`, so menus and dialogs switch language live without a reload.

7. **自绘标题栏**：无边框窗口 + 自绘标题栏（左侧图标+标题、右侧最小化/最大化/关闭），1px 细灰边，跟随 DSH 网页的深/浅主题即时切换。
   *Self-drawn title bar*: borderless window with a custom caption (icon+title left, minimize/maximize/close right), a 1px gray border, and instant dark/light switching that follows the dsh web theme.

8. **标题栏动态显示会话名**：标题栏显示 `{会话名} — DSHView`；无会话或页面仍为默认 "DeepSeek Harness" 时回退为 `DSHView`。
   *Dynamic title bar*: shows `{session} — DSHView`, falling back to `DSHView` when there is no session or the page still reads the default "DeepSeek Harness".

9. **退出加速**：关闭时窗口立即隐藏，WebView2 进程等待时间从 3 秒缩短到 800ms，退出不再卡顿。
   *Faster exit*: the window hides immediately on close and the WebView2 teardown wait drops from 3s to 800ms.

10. **原生右键菜单本地化**：启动时按 `lang` 配置传 `--lang`——`lang=zh`→中文、`lang=en`→英文、`lang=auto`→跟随系统语言。
    *Native context menu localization*: passes `--lang` at startup — `zh`→Chinese, `en`→English, `auto`→follows the OS language.

## 其他说明 / Other notes

- UI 保持 6fe18d7 风格（系统按钮/菜单、原生右键菜单），仅新增自绘标题栏。
  *UI stays at the 6fe18d7 style (system buttons/menus, native context menu); only the title bar is new.*

- 无窗口阴影：无边框窗口在 Windows 10 上无法获得原生柔光阴影。
  *No window shadow: a borderless window cannot get the native soft shadow on Windows 10.*

- 原生右键菜单语言由启动时 `--lang` 决定，无法在页面内切换语言时热切换。
  *The native context menu language is fixed by `--lang` at startup and cannot hot-switch with the in-page language.*

2. **发布包压缩优化**：zip 压缩级别从 `Optimal` 改为 `SmallestSize`，发布包由 267MB 降到 247MB（比 1.2.1.3 的 261MB 还小）。
   *Smaller release archive*: the zip now uses `SmallestSize` instead of `Optimal`, shrinking the package from 267MB to 247MB (smaller than 1.2.1.3's 261MB).

3. **修复增量构建的 `docs/docs` 嵌套**：构建脚本原本在输出目录已存在 `docs` 时会把源目录再套一层，导致 `docs/docs/` 每次构建累积一层。
   *Fix nested `docs/docs` on incremental builds*: the build script re-nested the source `docs` folder into an existing destination on every incremental build.

### 1.2.1.3

4. **最大化贴合工作区**：无边框窗口最大化时会盖住任务栏，现在限制到屏幕工作区（`WM_GETMINMAXINFO`）。
   *Maximize fits the working area*: the borderless window no longer covers the taskbar when maximized.

5. **双击标题栏最大化/还原**：标题栏双击切换最大化与还原，遵循系统双击时间。
   *Double-click the title bar* to toggle maximize/restore, honouring the system double-click time.

### 1.2.1.2 及更早

6. **进程残留修复**：单实例互斥 + 退出时回收 WebView2 子进程，不再累积 msedgewebview2 进程。
   *Fix process leak*: single-instance mutex + teardown reaps msedgewebview2 children on exit, so the process count no longer creeps up.

7. **界面语言跟随 DSH 网页**：注入页面观察器监听 `<html lang>`，页面切换语言后菜单/对话框即时跟随，无需刷新窗口。
   *Language follows dsh web*: an injected observer watches `<html lang>`, so menus and dialogs switch language live without a reload.

8. **自绘标题栏**：无边框窗口 + 自绘标题栏（左侧图标+标题、右侧最小化/最大化/关闭），1px 细灰边，跟随 DSH 网页的深/浅主题即时切换。
   *Self-drawn title bar*: borderless window with a custom caption (icon+title left, minimize/maximize/close right), a 1px gray border, and instant dark/light switching that follows the dsh web theme.

9. **标题栏鲸鱼图标**：深色页面显示白鲸、浅色页面显示黑鲸，跟随主题切换。
   *Title bar whale icon*: white whale on a dark page, dark whale on a light page, switching with the theme.

10. **标题栏动态显示会话名**：标题栏显示 `{会话名} — DSHView`；无会话或页面仍为默认 "DeepSeek Harness" 时回退为 `DSHView`。
    *Dynamic title bar*: shows `{session} — DSHView`, falling back to `DSHView` when there is no session or the page still reads the default "DeepSeek Harness".

11. **退出加速**：关闭时窗口立即隐藏，WebView2 进程等待时间从 3 秒缩短到 800ms，退出不再卡顿。
    *Faster exit*: the window hides immediately on close and the WebView2 teardown wait drops from 3s to 800ms.

12. **原生右键菜单本地化**：启动时按 `lang` 配置传 `--lang`——`lang=zh`→中文、`lang=en`→英文、`lang=auto`→跟随系统语言（解决中文系统下右键菜单是英文的问题）。
    *Native context menu localization*: passes `--lang` at startup — `zh`→Chinese, `en`→English, `auto`→follows the OS language (fixes the English context menu on a Chinese system).

## 说明 / Notes

- **图标三处的分工**：exe 的静态文件图标（资源管理器里看到的）固定为官方图，编译期决定、运行期不可变；**任务栏与托盘**跟随 `icon=` 配置，二者始终一致；**标题栏小鲸鱼**跟随页面深/浅主题，与 `icon=` 无关。
  *Icon ownership*: the exe's static file icon is the official artwork, fixed at compile time; **taskbar and tray** follow `icon=` and always agree; the **title-bar whale** follows the page theme, independent of `icon=`.

- UI 保持 6fe18d7 风格（系统按钮/菜单、原生右键菜单），仅新增自绘标题栏。
  *UI stays at the 6fe18d7 style (system buttons/menus, native context menu); only the title bar is new.*

- 无窗口阴影：无边框窗口在 Windows 10 上无法获得原生柔光阴影。
  *No window shadow: a borderless window cannot get the native soft shadow on Windows 10.*

- 原生右键菜单语言由启动时 `--lang` 决定，无法在页面内切换语言时热切换。
  *The native context menu language is fixed by `--lang` at startup and cannot hot-switch with the in-page language.*
