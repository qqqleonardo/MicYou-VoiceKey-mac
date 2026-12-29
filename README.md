# VoiceKey Mac — MicYou 原生插件 (macOS)

Windows 版 [VoiceKey](https://github.com/Denlist/MicYou-VoiceKey)（Denlist）的 macOS 对应实现：检测手机音频电平，在 HID 层自动触发语音输入按键，静音后自动结束，免提完成语音输入。

## 功能

- **免按模式（默认 `mode: toggle`）**：检测到语音 → 按一下快捷键（按下 120ms 再松开）→ 豆包「免按模式」开始/结束。
- **长按模式（`mode: hold`）**：检测到语音 → 按住快捷键不放 → 静音超时后松开，对应「按住说话，松手结束」。
- 默认按键 `right_option`（右 Option），可填 `left_option` / `right_command` / `fn` / `f5` 等。
- 检测到手机音频（`onlyWhenStreaming`）才触发；静音 `silenceMs` 或超过 `maxHoldMs` 自动结束。

## 系统要求

- macOS（arm64 或 x86_64，universal dylib）
- MicYou 2.x（插件 API v2，Native 运行时）
- 辅助功能权限：系统设置 → 隐私与安全性 → 辅助功能 → 允许 **MicYou**（CGEventPost 需要）

## 构建与安装

```sh
./build.sh          # 编译 universal voicekey.dylib 并打包 plugin.zip
```

1. 在 MicYou 插件页点「从文件安装插件」，选 `plugin.zip`
2. 若已装过旧版，先删除旧版（同 id 重复导入会报 already installed）
3. 重启 MicYou（启用后必须重启才加载）
4. 系统设置 → 隐私与安全性 → 辅助功能，允许 MicYou
5. 豆包输入法语音设置：免按模式绑右 Option，麦克风选 BlackHole 2ch（或 MicYou 虚拟麦克风）

## 配置项

| 字段 | 默认 | 说明 |
|---|---|---|
| `enabled` | true | 启用插件 |
| `keys` | `right_option` | 触发按键 |
| `mode` | `toggle` | `toggle`（按一下）/ `hold`（按住） |
| `threshold` | 0.015 | 语音电平阈值 |
| `silenceMs` | 1200 | 静音判定(ms) |
| `minHoldMs` | 800 | 最短时长(ms) |
| `maxHoldMs` | 60000 | 最长时长(ms) |
| `startDelayMs` | 120 | 开始延迟(ms) |
| `cooldownMs` | 800 | 冷却时间(ms) |
| `onlyWhenStreaming` | true | 仅在音频流时触发 |

> 注意：豆包输入法的「长按模式」默认快捷键是 `fn`，而 macOS 上 `CGEventPost` 合成 `fn` 键无效（系统会吞掉）。用长按模式时请把豆包「长按模式」快捷键改绑为 `右 Option`，插件保持 `keys: right_option`。

## 已知问题（MicYou 2.3.0）

2.3.0 的 App 启用了 Hardened Runtime（`flags=0x10002 adhoc,runtime`）但没有 `com.apple.security.cs.disable-library-validation` entitlement，ad-hoc 签名的 native 插件会在 macOS 上被 Library Validation 拦掉（日志显示 `dlopen failed`）。临时解法：

```sh
codesign --force --deep --sign - --options runtime \
  --entitlements disable-lib-validation.plist /Applications/MicYou.app
```

（`disable-lib-validation.plist` 内容为 `com.apple.security.cs.disable-library-validation = true`。）

## 许可

Unlicense（公有领域）。
