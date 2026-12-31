# 英语宝（Bilingual Translate）

轻量级 Android 中英双语学习与流媒体双语字幕辅助工具，集成语音/文本互译、端侧 OCR 拍照翻译、神经网络语音朗读（TTS）、自定义大模型（LLM）对话，以及支持实时双语字幕的流媒体学习播放能力。

> **免责与合规声明**
> 1. 本项目仅提供翻译交互、字幕处理与通用媒体播放技术演示，**不存储、不分发任何受版权保护的第三方音视频资源**。
> 2. 在线翻译、TTS 语音合成、公开视频检索及大模型对话均依赖第三方接口或用户自行配置的服务凭据，请遵守对应平台的服务条款（ToS）与相关法律法规。
> 3. 用户自行填入的自定义接口地址、API Key 或播放列表，其合法性与版权归属由用户自行负责。
> 4. 本仓库代码仅供技术学习、语言辅助与个人研究交流，禁止用于任何商业侵权、恶意抓取或违法违规用途。

---

## 核心功能

### 1. 多模态中英翻译（默认开放）
- **文本与语音互译**（`BilingualTranslator.kt`）：支持中英文单词/短语释义、整句翻译及麦克风实时语音输入翻译。
- **端侧拍照/图片翻译**（`ImageTranslator.kt`）：基于 Google ML Kit 端侧文字识别提取英文区域，批量翻译后采样原图底色回填渲染。
- **自然语音朗读**（`TtsSpeaker.kt`）：支持多种音色（如晓晓 / 云希）朗读译文与对话回复，辅助口语跟读。
- **LLM 大模型对话**（`LlmClient.kt`）：兼容 OpenAI `/chat/completions` 协议，支持用户自行配置 `Base URL`、`API Key` 与模型名称（默认 `gpt-4o-mini`）。

### 2. 流媒体学习与双语字幕（需账户登录解锁）
- **双语字幕播放**（`HlsSubtitleTranslator.kt`）：基于 Media3 ExoPlayer 播放流媒体时，支持实时生成并叠加中英双语字幕，辅助听力与阅读训练。
- **多格式列表解析**（`LiveChannelRepo.kt`）：支持标准 M3U、TXT（`#genre#`）及 JSON 列表解析，内置本地加密保底列表（`assets/img.dat`）。
- **视频点播学习**（`BiliClient.kt`）：支持公开学习视频搜索、选集播放与纯音频后台跟听。

### 3. 安全与账户体系
- **Native 安全保护**（`vcore.cpp` / `AssetCrypto.kt`）：提供 APK 签名校验、运行环境检测与本地配置（AndroidKeyStore AES-GCM）加密存储。
- **轻量账户鉴权**（`MemberAuth.kt`）：支持账号登录与邀请码/卡密激活，按账户状态解锁扩展学习模式。

---

## 目录结构

```text
app/src/main/
├── cpp/
│   ├── CMakeLists.txt
│   └── vcore.cpp                  # Native 签名校验、环境检测与字符串混淆
├── java/com/bilingual/translate/
│   ├── MainActivity.kt            # 主界面、翻译/流媒体/点播模式调度与设置弹窗
│   ├── BilingualTranslator.kt     # 中英文本与语音翻译
│   ├── ImageTranslator.kt         # 端侧 ML Kit OCR 拍照翻译与底色回填
│   ├── TtsSpeaker.kt              # 语音合成朗读
│   ├── LlmClient.kt               # OpenAI 格式大模型对话客户端
│   ├── HlsSubtitleTranslator.kt   # 流媒体实时双语字幕
│   ├── LiveChannelRepo.kt         # 多格式播放列表解析与加密解密
│   ├── BiliClient.kt              # 公开视频检索与分集解析
│   ├── MemberAuth.kt              # 轻量会员鉴权与本地加密持久化
│   └── AssetCrypto.kt             # KeyStore 加密与 Native 接口封装
└── res/                           # 布局与资源文件
```

---

## 编译构建

项目使用 Gradle 8.9 与 AGP 构建，已内置 Windows 批处理脚本 [build.bat](build.bat)：

```bat
build.bat assembleDebug
```

> 首次编译前请在 `build.bat` 或环境变量中确认 `JAVA_HOME`（JDK 17+）与 `ANDROID_HOME`（Android SDK + NDK）路径正确。

---

## 权限说明

| 权限 | 用途 |
| :--- | :--- |
| `INTERNET` | 在线翻译、TTS 语音合成、LLM 对话及流媒体加载 |
| `CAMERA` | 拍照取词与图片文字翻译 |
| `RECORD_AUDIO` | 语音识别翻译 |
| `MODIFY_AUDIO_SETTINGS` | 音频播放与语音朗读调节 |

---

## 法律与合规提示

- **知识产权**：请勿将本工具用于传播、录制或再分发任何未经授权的受版权保护内容。
- **数据隐私**：麦克风录音与相机图片仅在用户主动触发翻译时使用；本地 API Key 与账户凭据均通过 AndroidKeyStore 加密保存，请勿在不信任的设备或第三方渠道分发安装包。
- **使用风险**：如因使用第三方接口、自定义源或违反目标服务条款导致的账号限制或法律责任，均由使用者自行承担。
