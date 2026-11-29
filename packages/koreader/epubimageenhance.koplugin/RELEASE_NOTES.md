# v0.1.5 · 2026-08-13

## Changes
- Remove **Vividness** control (UI + native pipeline); keep saturation on color screens
- Derainbow **weak / medium / strong** presets (single FFT)
- Rebuilt per-device native libs for the updated pipeline ABI

## Install
Download `epubimageenhance.koplugin-v0.1.5.zip` and extract into KOReader `plugins/`.

# v0.1.4 · 2026-08-12

## 修复

- **Derainbow 真正生效**：KOReader 页面缓冲是 LuaJIT `cdata`，此前类型检查和 `string.format` 会在滤镜跑完后把绘制打回原图
- **鲜艳度过猛**：改为 vibrance（保护已鲜艳颜色），滑条幅度收小，避免霓虹色偏

## 使用

1. 解压到 `koreader/plugins/`
2. 重启 KOReader
3. 同时打开 **Img Enhance** 和 **Derainbow**

从旧版本升级请用本 zip **完整覆盖** 插件目录（须包含 `libs/`）。
