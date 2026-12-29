# v2.2.6 · 2026-11-29

这个版本没有功能变化，主要是发版前的许可整理：把 MIT 的适用范围、随包内核模块和 KOReader 生成数据各自的许可证说清楚。

## 许可调整

- 插件原创代码（`main.lua`、`lib/*.lua`、脚本、测试、文档、翻译）采用 **MIT**，文件头加 `SPDX-License-Identifier: MIT`。
- `koreader_actions.lua` 由 KOReader `frontend/dispatcher.lua` 生成，标注为 **AGPL-3.0-or-later**。
- `lib/modules/3.0.35-lab126/*.ko` 是 Amazon 原厂内核模块，标注为 **GPL-2.0**。
- 新增 `THIRD_PARTY_NOTICES.md`、`LICENSES/GPL-2.0.txt`、`LICENSES/AGPL-3.0.txt`。
- 发布包现在包含上述许可与声明文件；`LICENSE` 中的 MIT 只适用于未另行标注的原创文件。

## 安装

```sh
tar -xzf customkeymapper-v2.2.6.tar.gz -C /mnt/us/koreader/plugins/
```

安装后重启 KOReader。与 2.2.5 相比没有运行时代码变化，可直接覆盖升级。

## 校验

```
0f0e14d2c6b77befcca9e61f35ec56776f5cb2f70fb0720e3ecfda73f399134c  customkeymapper-v2.2.6.tar.gz
```

# v2.2.5 · 2026-11-29

修复 v2.2.2 引入的一个热插拔副作用：CKM 的“清理消失设备”扫描把 KOReader 的 `fake_events` 伪设备当成失效节点关闭，导致 powerd 的电源/休眠事件不再进入 KOReader。表现是：按电源键后触摸被锁住，但屏幕停在最后一页，不显示屏保；设备仍可能按自己的超时休眠，唤醒后状态也不正常。

## 修复

- 清理循环只处理真实 `/dev/input/*` 节点，跳过 `fake_events` 管道。
- `close_path()` 增加防御：任何非 evdev 路径一律不 close。

## 验证

Kindle Paperwhite 3 / `3.0.35-lab126` 真机验证，合成电源键和真实电源键均通过：

- `intoScreenSaver` 被调用；
- `readingprogress` 屏保正常绘制；
- `outofScreenSaver` 正常关闭屏保并恢复触摸；
- 真实按键可正常休眠/唤醒。

## 安装

```sh
tar -xzf customkeymapper-v2.2.5.tar.gz -C /mnt/us/koreader/plugins/
```

安装后重启 KOReader。

## 注意

KOSSH 开启时会设置 `com.lab126.powerd preventScreenSaver 1` 以保持 SSH/WiFi。此时 powerd 会直接忽略电源键（日志：`Prevent screen saver set. Ignoring power button`），这是 KOSSH 的预期行为，不是本插件的问题。

## 校验

```
b57be29e119ddc022556b1ba0aa018d7eb1064a53ef18fc0ac48096a14474f03  customkeymapper-v2.2.5.tar.gz
```
