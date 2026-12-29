# DarkFlat for OpenIDEA

这是从原始 DarkFlat IntelliJ Platform UI Theme 移植出的 OpenIDEA Theme Plugin。

## 本次改动
- 保留 DarkFlat 的暗色基调：`#1E1F22`。
- 保留原主题强调蓝：`#0985cc`。
- 选中标签改为仅显示底部 2px Indicator。
- 非激活窗口使用稍暗的蓝色 Indicator：`#086da8`。
- 选中标签背景与边框设为透明。
- 项目工具窗口背景与编辑器统一为 `#1E1F22`（通过 `--bg-elev`）。
- 编辑器背景通过 `--bg-editor` 设为 `#1E1F22`。
- Gutter 背景通过 OpenIDEA 实际 Token `--bg-editor-gutter` 同样设为 `#1E1F22`，与编辑器背景完全一致。

## 安装
在 OpenIDEA 中打开 **Settings → Plugins → ⚙ → Install Plugin from Package File…**，
选择本 ZIP 文件安装。随后在 **Settings → Plugins** 中应用 **DarkFlat for OpenIDEA**。

如果当前 OpenIDEA 版本尚未包含 PR #14508（选中标签下划线 Token），更新 IDE 后再使用该 Indicator 功能。

## 说明
原始 `Flat.theme.json` 属于 IntelliJ Platform 的 `themeProvider` 格式；
OpenIDEA 原生主题插件采用 `plugin.toml` + `themes/*.theme.json`（`id/name/kind/tokens`）
格式。因此这里单独提供 OpenIDEA 版本，没有破坏原始 IntelliJ/Android Studio 主题文件。
