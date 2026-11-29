# KOReader Gesture Patches

Two independent KOReader user patches for touch e-readers: **center tap to open the bottom configuration menu** and **swipe inwards from either edge to go back**.

**Status:** Confirmed working by the author on a Kindle Oasis 2 with KOReader 2026.07.2 and a customized UI. Other devices, versions, and third-party plugin screens are not yet verified.

## Features

| Patch | Behavior |
| --- | --- |
| [`2-center-tap-bottom-menu.lua`](2-center-tap-bottom-menu.lua) | Tapping the central region (horizontal 33–67%, vertical 25–75%) while reading opens the bottom configuration menu. Left and right reading tap zones remain unchanged. |
| [`2-edge-swipe-back-experimental.lua`](2-edge-swipe-back-experimental.lua) | An inward swipe starting within the leftmost/rightmost 6% (excluding top/bottom 12%) closes a topmost modal when possible; on the plain reading screen, it returns to the KOReader file browser/book list using `ReaderUI:onHome()`. At the file browser root it does nothing. |

These are **user patches**, not `.koplugin` plugins. They change KOReader behavior in memory and create no background processes, polling tasks, timers, or network requests.

## Installation

1. Download either or both `.lua` files from this repository (or the release archive).
2. Copy the files directly into `koreader/patches/` on your e-reader. Create the directory if needed.
3. **Fully quit and restart KOReader**.

To uninstall, remove the corresponding `.lua` file from `koreader/patches/` and fully restart KOReader. Backup any existing same-named file first.

## Limitations

- The edge-swipe patch is **experimental**, and relies on KOReader's `UIManager:sendEvent` event behavior. Other patches that also replace this method may conflict.
- Third-party plugins (for example WeRead/RSS) may implement their own navigation layers. Universal Android-style back navigation inside their screens is **not guaranteed**.
- The center-tap patch modifies `ReaderConfig:initGesListener`; custom touch-zone patches may conflict, and some books/menus can override the center gesture.
- This is a community contribution, not an official KOReader feature. **Only one device / version combination has been user-tested.**

## Compatibility

- **Tested:** Kindle Oasis 2, KOReader 2026.07.2 (author-reported); custom QuickUI and SimpleUI installed.
- **Not tested:** Kobo, PocketBook, Android, other Kindle models, different KOReader versions.

Please report compatibility results in GitHub Issues with your device model, KOReader version, and any relevant `crash.log` excerpt **after removing personal data**.

## 中文说明

这是一组可分别安装的 KOReader 手势补丁：

- **中央点击打开底部设置菜单**：阅读界面点击屏幕水平 33%–67%、垂直 25%–75% 的区域，呼出底部设置菜单。不会改变左右两侧的点击翻页设置。
- **左右边缘滑动返回（实验性）**：从左右边缘 6% 区域向内滑动；有弹窗时尽可能关闭弹窗，直接阅读时退出当前书籍返回 KOReader 文件浏览器/书架。避免从顶部和底部各 12% 的位置起手。在书架首页滑动不会退出 KOReader。

**安装**：将 `.lua` 文件放进设备的 `koreader/patches/`，完全退出并重启 KOReader。卸载则移走对应文件并重启。

**兼容性**：目前仅作者在 Kindle Oasis 2 / KOReader 2026.07.2 上确认工作，其他设备及插件内部页面尚未验证。若出现异常，先移除补丁并重启。

## Acknowledgements & License

Designed for [KOReader](https://github.com/koreader/koreader) and its user-patch mechanism. These patches are not affiliated with the KOReader team.

Distributed under the **GNU GPL v3.0**; see [LICENSE](LICENSE).
