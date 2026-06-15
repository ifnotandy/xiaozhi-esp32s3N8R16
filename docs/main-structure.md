# main/ 目录结构详解

本文档详细分析 `main/` 目录下的所有文件和模块组织。

---

## 目录总览

```
main/
├── main.cc                      # 入口点 app_main()
├── application.cc/h             # 核心应用（单例，事件驱动主循环）
├── device_state.h               # 设备状态枚举
├── device_state_machine.cc/h    # 状态机
├── mcp_server.cc/h              # MCP 工具服务器
├── ota.cc/h                     # OTA 升级
├── settings.cc/h                # NVS 持久化设置
├── assets.cc/h                  # 资源管理（字体/表情）
├── system_info.cc/h             # 系统信息
├── CMakeLists.txt               # 主组件构建配置
├── Kconfig.projbuild            # Kconfig 菜单配置
├── idf_component.yml            # 依赖声明
│
├── audio/                       # 音频子系统（34 个文件）
├── display/                     # 显示子系统（24 个文件）
├── protocols/                   # 通信协议（6 个文件）
├── led/                         # LED 控制（7 个文件）
├── boards/                      # 板级支持包（100+ 板子）
└── assets/                      # 资源文件（多语言/音效）
```

---

## 一、根目录文件（核心模块）

### 1. main.cc — 入口点

**职责**：ESP32 程序入口，初始化 NVS 并启动 Application。

```cpp
extern "C" void app_main(void) {
    nvs_flash_init();                    // 初始化 NVS
    auto& app = Application::GetInstance();
    app.Initialize();                    // 初始化所有子系统
    app.Run();                           // 进入主事件循环（永不返回）
}
```

---

### 2. application.cc/h — 核心应用

**职责**：单例模式，管理设备全生命周期，事件驱动主循环。

**关键成员**：
| 成员 | 类型 | 职责 |
|------|------|------|
| `event_group_` | `EventGroupHandle_t` | FreeRTOS 事件组，驱动主循环 |
| `state_machine_` | `DeviceStateMachine` | 设备状态机 |
| `audio_service_` | `AudioService` | 音频服务 |
| `protocol_` | `unique_ptr<Protocol>` | 通信协议（WebSocket/MQTT） |
| `ota_` | `unique_ptr<Ota>` | OTA 升级 |
| `main_tasks_` | `deque<function>` | 调度任务队列 |

**关键方法**：
| 方法 | 职责 |
|------|------|
| `Initialize()` | 初始化显示、音频、网络、MCP |
| `Run()` | 主事件循环（永不返回） |
| `Schedule()` | 线程安全的任务调度 |
| `SetDeviceState()` | 请求状态转换 |
| `Alert()` | 显示告警 |
| `ToggleChatState()` | 切换对话状态 |
| `ResetProtocol()` | 重置协议资源 |

**事件位定义**：
```cpp
#define MAIN_EVENT_SCHEDULE             (1 << 0)   // 有调度任务
#define MAIN_EVENT_SEND_AUDIO           (1 << 1)   // 音频数据就绪
#define MAIN_EVENT_WAKE_WORD_DETECTED   (1 << 2)   // 唤醒词检测
#define MAIN_EVENT_VAD_CHANGE           (1 << 3)   // VAD 状态变化
#define MAIN_EVENT_ERROR                (1 << 4)   // 错误
#define MAIN_EVENT_NETWORK_CONNECTED    (1 << 7)   // 网络连接
#define MAIN_EVENT_NETWORK_DISCONNECTED (1 << 8)   // 网络断开
#define MAIN_EVENT_TOGGLE_CHAT          (1 << 9)   // 切换对话
#define MAIN_EVENT_START_LISTENING      (1 << 10)  // 开始监听
#define MAIN_EVENT_STOP_LISTENING       (1 << 11)  // 停止监听
#define MAIN_EVENT_STATE_CHANGED        (1 << 12)  // 状态变化
```

---

### 3. device_state.h — 设备状态枚举

```cpp
enum DeviceState {
    kDeviceStateUnknown,         // 未知
    kDeviceStateStarting,        // 启动中
    kDeviceStateWifiConfiguring, // WiFi 配置
    kDeviceStateIdle,            // 空闲
    kDeviceStateConnecting,      // 连接中
    kDeviceStateListening,       // 监听中
    kDeviceStateSpeaking,        // 播放中
    kDeviceStateUpgrading,       // 升级中
    kDeviceStateActivating,      // 激活中
    kDeviceStateAudioTesting,    // 音频测试
    kDeviceStateFatalError       // 致命错误
};
```

---

### 4. device_state_machine.cc/h — 状态机

**职责**：管理设备状态转换，验证转换合法性，通知状态变化。

**关键方法**：
| 方法 | 职责 |
|------|------|
| `TransitionTo(state)` | 尝试转换到目标状态 |
| `CanTransitionTo(target)` | 检查转换是否合法 |
| `AddStateChangeListener(callback)` | 注册状态变化监听器 |
| `GetStateName(state)` | 获取状态名称字符串 |

**设计特点**：
- 使用 `std::atomic` 保证线程安全
- 观察者模式通知状态变化
- 严格验证状态转换合法性

---

### 5. mcp_server.cc/h — MCP 工具服务器

**职责**：实现 JSON-RPC 2.0 协议，让 LLM 调用设备端工具。

**核心类**：
| 类 | 职责 |
|----|------|
| `Property` | 工具参数定义（boolean/integer/string） |
| `PropertyList` | 参数列表 |
| `McpTool` | 工具定义（名称+描述+参数+回调） |
| `McpServer` | 工具管理器（单例） |

**内置工具**：
| 工具名 | 类型 | 描述 |
|--------|------|------|
| `self.get_device_status` | AI 可见 | 获取设备状态 |
| `self.audio_speaker.set_volume` | AI 可见 | 设置音量 |
| `self.screen.set_brightness` | AI 可见 | 设置亮度 |
| `self.screen.set_theme` | AI 可见 | 切换主题 |
| `self.camera.take_photo` | AI 可见 | 拍照 |
| `self.get_system_info` | 用户专用 | 获取系统信息 |
| `self.reboot` | 用户专用 | 重启设备 |
| `self.upgrade_firmware` | 用户专用 | 升级固件 |
| `self.screen.snapshot` | 用户专用 | 截屏 |
| `self.screen.preview_image` | 用户专用 | 预览图片 |
| `self.assets.set_download_url` | 用户专用 | 设置资源 URL |

**JSON-RPC 方法**：
| 方法 | 职责 |
|------|------|
| `initialize` | 初始化握手 |
| `tools/list` | 返回工具列表（支持分页） |
| `tools/call` | 执行工具调用 |

---

### 6. ota.cc/h — OTA 升级

**职责**：固件版本检查、设备激活、OTA 升级。

**关键方法**：
| 方法 | 职责 |
|------|------|
| `CheckVersion()` | 检查新版本 |
| `Activate()` | 激活设备（绑定账号） |
| `StartUpgrade(callback)` | 开始 OTA 升级 |
| `Upgrade(url, callback)` | 通用升级方法 |
| `HasNewVersion()` | 是否有新版本 |
| `HasMqttConfig()` | 是否有 MQTT 配置 |
| `HasWebsocketConfig()` | 是否有 WebSocket 配置 |
| `HasActivationCode()` | 是否有激活码 |

---

### 7. settings.cc/h — NVS 持久化设置

**职责**：基于 ESP-IDF NVS 的键值存储。

**关键方法**：
| 方法 | 职责 |
|------|------|
| `GetString(key, default)` | 读取字符串 |
| `SetString(key, value)` | 写入字符串 |
| `GetInt(key, default)` | 读取整数 |
| `SetInt(key, value)` | 写入整数 |
| `GetBool(key, default)` | 读取布尔 |
| `SetBool(key, value)` | 写入布尔 |
| `EraseKey(key)` | 删除键 |
| `EraseAll()` | 清空所有 |

**使用示例**：
```cpp
Settings settings("board", true);      // 命名空间 "board"，读写模式
settings.SetString("uuid", uuid_str);  // 写入
std::string uuid = settings.GetString("uuid"); // 读取
```

---

### 8. assets.cc/h — 资源管理

**职责**：管理字体、表情、音效等可热更新资源。

**策略模式**：
```cpp
class AssetStrategy {
    virtual bool Apply(Assets*, bool refresh) = 0;
    virtual bool InitializePartition(Assets*) = 0;
    virtual bool GetAssetData(Assets*, const string& name, void*& ptr, size_t& size) = 0;
};

class LvglStrategy : public AssetStrategy { /* LVGL 资源 */ };
class EmoteStrategy : public AssetStrategy { /* 表情资源 */ };
```

**关键方法**：
| 方法 | 职责 |
|------|------|
| `Download(url, callback)` | 从 URL 下载资源 |
| `Apply(refresh)` | 应用资源到系统 |
| `GetAssetData(name, ptr, size)` | 获取资源数据 |

---

### 9. system_info.cc/h — 系统信息

**职责**：获取设备硬件和软件信息。

**关键方法**：
| 方法 | 职责 |
|------|------|
| `GetFlashSize()` | 获取 Flash 大小 |
| `GetPsramSize()` | 获取 PSRAM 大小 |
| `GetMacAddress()` | 获取 MAC 地址 |
| `GetChipModelName()` | 获取芯片型号 |
| `GetMinimumFreeHeapSize()` | 获取最小可用堆内存 |

---

## 二、audio/ — 音频子系统

### 目录结构

```
audio/
├── audio_codec.cc/h             # 编解码器基类
├── audio_service.cc/h           # 音频服务（三任务架构）
├── audio_processor.h            # 音频处理器接口
├── wake_word.h                  # 唤醒词接口
├── codecs/                      # 硬件编解码器实现
│   ├── box_audio_codec.cc/h     # ESP-BOX 双芯片
│   ├── es8311_audio_codec.cc/h  # ES8311
│   ├── es8374_audio_codec.cc/h  # ES8374
│   ├── es8388_audio_codec.cc/h  # ES8388
│   ├── es8389_audio_codec.cc/h  # ES8389
│   ├── no_audio_codec.cc/h      # 原始 I2S
│   └── dummy_audio_codec.cc/h   # 空实现
├── processors/                  # 音频处理器
│   ├── afe_audio_processor.cc/h # AFE（AEC/降噪/VAD）
│   ├── no_audio_processor.cc/h  # 直通
│   └── audio_debugger.cc/h      # UDP 调试
├── wake_words/                  # 唤醒词引擎
│   ├── afe_wake_word.cc/h       # AFE + WakeNet
│   ├── esp_wake_word.cc/h       # 仅 WakeNet
│   └── custom_wake_word.cc/h    # MultiNet 自定义
└── demuxer/
    └── ogg_demuxer.cc/h         # OGG/Opus 解封装
```

### 核心模块

#### AudioService — 音频服务

**职责**：管理音频编解码、处理、传输的三任务架构。

**数据流**：
```
上行：MIC → [处理器] → {编码队列} → [Opus 编码] → {发送队列} → 服务器
下行：服务器 → {解码队列} → [Opus 解码] → {播放队列} → 扬声器
```

**三个 FreeRTOS 任务**：
| 任务 | 优先级 | 职责 |
|------|--------|------|
| `AudioInputTask` | 8 | 读取麦克风，喂给唤醒词和处理器 |
| `OpusCodecTask` | 2 | Opus 编码/解码 |
| `AudioOutputTask` | 4 | 写入扬声器 |

**关键方法**：
| 方法 | 职责 |
|------|------|
| `Initialize(codec)` | 初始化音频服务 |
| `Start()` / `Stop()` | 启动/停止 |
| `PushPacketToDecodeQueue()` | 推入解码队列 |
| `PopPacketFromSendQueue()` | 从发送队列取出 |
| `PlaySound(sound)` | 播放音效 |
| `EnableWakeWordDetection()` | 启用/禁用唤醒词 |
| `EnableVoiceProcessing()` | 启用/禁用语音处理 |

#### AudioCodec — 编解码器基类

```cpp
class AudioCodec {
    virtual void SetOutputVolume(int volume);
    virtual void SetInputGain(float gain);
    virtual void EnableInput(bool enable);
    virtual void EnableOutput(bool enable);
    virtual void OutputData(vector<int16_t>& data);
    virtual bool InputData(vector<int16_t>& data);
    virtual void Start();
protected:
    virtual int Read(int16_t* dest, int samples) = 0;
    virtual int Write(const int16_t* data, int samples) = 0;
};
```

**继承体系**：
```
AudioCodec
├── NoAudioCodec（原始 I2S）
│   ├── NoAudioCodecDuplex（全双工）
│   ├── NoAudioCodecSimplex（半双工）
│   └── NoAudioCodecSimplexPdm（PDM 麦克风）
├── Es8311AudioCodec
├── Es8374AudioCodec
├── Es8388AudioCodec
├── Es839AudioCodec
├── BoxAudioCodec（ES7210 + ES8311）
└── DummyAudioCodec（空实现）
```

#### AudioProcessor — 音频处理器接口

```cpp
class AudioProcessor {
    virtual void Initialize(AudioCodec*, int frame_duration_ms, srmodel_list_t*) = 0;
    virtual void Feed(vector<int16_t>&& data) = 0;
    virtual void OnOutput(callback) = 0;
    virtual void OnVadStateChange(callback) = 0;
    virtual void Start() / Stop() = 0;
    virtual void EnableDeviceAec(bool enable) = 0;
};
```

**实现**：
- `AfeAudioProcessor` — ESP-ADF AFE（AEC/NS/VAD），独立任务运行
- `NoAudioProcessor` — 直通，不做处理

#### WakeWord — 唤醒词接口

```cpp
class WakeWord {
    virtual bool Initialize(AudioCodec*, srmodel_list_t*) = 0;
    virtual void Feed(const vector<int16_t>& data) = 0;
    virtual void OnWakeWordDetected(callback) = 0;
    virtual void EncodeWakeWordData() = 0;
    virtual bool GetWakeWordOpus(vector<uint8_t>& opus) = 0;
};
```

**实现选择**：
```
有 ESP_MN_PREFIX → CustomWakeWord（MultiNet）
有 ESP_WN_PREFIX + S3/P4 → AfeWakeWord（AFE + WakeNet）
有 ESP_WN_PREFIX + 其他 → EspWakeWord（仅 WakeNet）
否则 → 无唤醒词
```

---

## 三、display/ — 显示子系统

### 目录结构

```
display/
├── display.cc/h                 # Display 基类
├── lcd_display.cc/h             # LCD 显示
├── oled_display.cc/h            # OLED 显示
├── emote_display.cc/h           # 表情动画引擎
└── lvgl_display/
    ├── lvgl_display.cc/h        # LvglDisplay 中间层
    ├── lvgl_theme.cc/h          # 主题系统
    ├── lvgl_font.cc/h           # 字体管理
    ├── lvgl_image.cc/h          # 图片管理
    ├── emoji_collection.cc/h    # 表情集合
    ├── gif/                     # GIF 解码器
    └── jpg/                     # JPEG 工具
```

### 类层次结构

```
Display（抽象基类）
├── NoDisplay                    # 空实现
├── LvglDisplay                  # LVGL 中间层
│   ├── LcdDisplay               # LCD 基类
│   │   ├── SpiLcdDisplay        # SPI 接口
│   │   ├── RgbLcdDisplay        # RGB 接口
│   │   └── MipiLcdDisplay       # MIPI-DSI 接口
│   └── OledDisplay              # OLED 显示
└── EmoteDisplay                 # 表情引擎（非 LVGL）
```

### Display 基类接口

```cpp
class Display {
    virtual void SetStatus(const char* status);
    virtual void ShowNotification(const char* msg, int duration_ms);
    virtual void SetEmotion(const char* emotion);
    virtual void SetChatMessage(const char* role, const char* content);
    virtual void ClearChatMessages();
    virtual void SetTheme(Theme* theme);
    virtual void UpdateStatusBar(bool update_all);
    virtual void SetPowerSaveMode(bool on);
    virtual void SetupUI();
protected:
    virtual bool Lock(int timeout_ms) = 0;
    virtual void Unlock() = 0;
};
```

### LCD 显示

**两种 UI 风格**（通过 `CONFIG_USE_WECHAT_MESSAGE_STYLE` 选择）：

**默认风格**：
```
┌─────────────────────┐
│  [状态栏: 网络/电量]  │
│                     │
│      😊 表情         │
│                     │
│  AI 回复的文本...    │
└─────────────────────┘
```

**微信风格**：
```
┌─────────────────────┐
│  [状态栏]           │
│  ┌─────────────┐    │
│  │ AI: 你好！   │    │
│  └─────────────┘    │
│         ┌────────┐  │
│         │ 用户: Hi│  │
│         └────────┘  │
└─────────────────────┘
```

### 主题系统

```cpp
class LvglTheme : public Theme {
    lv_color_t background_color_, text_color_;
    lv_color_t user_bubble_color_, assistant_bubble_color_;
    shared_ptr<LvglFont> text_font_, icon_font_;
    shared_ptr<LvglImage> background_image_;
    shared_ptr<EmojiCollection> emoji_collection_;
};
```

内置主题：
- **"light"**：白色背景，黑色文字，绿色用户气泡
- **"dark"**：黑色背景，白色文字，灰色气泡

### 表情集合

21 种内置情绪：
```
neutral, happy, laughing, funny, sad, angry, crying, loving,
embarrassed, surprised, shocked, thinking, winking, cool,
relaxed, delicious, kissy, confident, sleepy, silly, confused
```

两种分辨率：
- `Twemoji32`：32x32 像素
- `Twemoji64`：64x64 像素

---

## 四、protocols/ — 通信协议

### 文件结构

```
protocols/
├── protocol.cc/h                # Protocol 基类
├── websocket_protocol.cc/h      # WebSocket 协议
└── mqtt_protocol.cc/h           # MQTT + UDP 协议
```

### Protocol 基类

```cpp
class Protocol {
    // 回调注册
    void OnIncomingAudio(callback);
    void OnIncomingJson(callback);
    void OnAudioChannelOpened(callback);
    void OnAudioChannelClosed(callback);
    void OnNetworkError(callback);

    // 纯虚函数
    virtual bool Start() = 0;
    virtual bool OpenAudioChannel() = 0;
    virtual void CloseAudioChannel(bool send_goodbye) = 0;
    virtual bool SendAudio(unique_ptr<AudioStreamPacket>) = 0;

    // 可选重写
    virtual void SendWakeWordDetected(const string& wake_word);
    virtual void SendStartListening(ListeningMode mode);
    virtual void SendStopListening();
    virtual void SendAbortSpeaking(AbortReason reason);
    virtual void SendMcpMessage(const string& message);
};
```

### WebSocket 协议

**连接流程**：
1. 从 NVS 读取 url, token, version
2. 创建 WebSocket，设置 HTTP 头
3. 发送 client hello → 等待 server hello
4. 提取 session_id, audio_params
5. 开始音频流传输

**二进制协议版本**：
- v1：原始 Opus 负载
- v2：BinaryProtocol2 头（14 字节）+ Opus
- v3：BinaryProtocol3 头（4 字节）+ Opus

### MQTT + UDP 协议

**连接流程**：
1. MQTT 连接（端口 8883）
2. 通过 MQTT 发送 hello → 获取 UDP 地址和 AES 密钥
3. 创建 UDP socket
4. 音频通过加密 UDP 传输

**加密方式**：AES-128-CTR，16 字节 nonce

---

## 五、led/ — LED 控制

### 文件结构

```
led/
├── led.h                        # Led 基类
├── single_led.cc/h              # 单色 LED
├── circular_strip.cc/h          # 环形灯带
└── gpio_led.cc/h                # GPIO LED
```

### Led 基类

```cpp
class Led {
    virtual void OnStateChanged() = 0;  // 根据设备状态变化
};
```

---

## 六、boards/ — 板级支持包

### 目录结构

```
boards/
├── common/                      # 共享组件（48 个文件）
│   ├── board.cc/h               # Board 基类
│   ├── wifi_board.cc/h          # WiFi 板子
│   ├── ml307_board.cc/h         # 4G 板子
│   ├── button.cc/h              # 按钮
│   ├── backlight.cc/h           # 背光
│   └── ...                      # 其他共享组件
├── esp-box-3/                   # 100+ 板子目录
├── m5stack-core-s3/
├── waveshare/                   # 30+ Waveshare 板子
└── ...
```

### 共享组件分类

#### 网络基类
| 文件 | 职责 |
|------|------|
| `board.cc/h` | Board 基类 + 单例 + UUID |
| `wifi_board.cc/h` | WiFi 网络管理 |
| `ml307_board.cc/h` | ML307 4G 模组 |
| `nt26_board.cc/h` | NT26 以太网 |
| `dual_network_board.cc/h` | 双网络切换 |
| `rndis_board.cc/h` | USB RNDIS |

#### 外设驱动
| 文件 | 职责 |
|------|------|
| `button.cc/h` | 按钮（GPIO/ADC） |
| `knob.cc/h` | 旋钮编码器 |
| `backlight.cc/h` | 背光控制 |
| `i2c_device.cc/h` | I2C 设备基类 |
| `axp2101.cc/h` | AXP2101 PMIC |
| `sy6970.cc/h` | SY6970 充电 IC |
| `adc_battery_monitor.cc/h` | ADC 电量检测 |
| `esp32_camera.cc/h` | ESP32 摄像头 |
| `esp_video.cc/h` | ESP 视频 |

#### 系统工具
| 文件 | 职责 |
|------|------|
| `power_save_timer.cc/h` | 省电定时器 |
| `sleep_timer.cc/h` | 睡眠定时器 |
| `system_reset.cc/h` | 系统重置 |
| `press_to_talk_mcp_tool.cc/h` | MCP 按键说话 |
| `lamp_controller.h` | GPIO 灯控 |
| `blufi.cpp/h` | 蓝牙配网 |
| `afsk_demod.cc/h` | AFSK 音频解调 |

### 板子实现模式

每个板子目录典型结构：
```
boards/esp-box-3/
├── config.json          # 构建配置
├── config.h             # 硬件引脚定义
├── esp_box3_board.cc    # Board 子类实现
└── README.md            # 文档
```

典型板子类：
```cpp
class EspBox3Board : public WifiBoard {
    void InitializeI2c() { /* ... */ }
    void InitializeDisplay() { /* ... */ }
    void InitializeButtons() { /* ... */ }
public:
    EspBox3Board() {
        InitializeI2c();
        InitializeDisplay();
        InitializeButtons();
    }
    AudioCodec* GetAudioCodec() override { /* ... */ }
    Display* GetDisplay() override { /* ... */ }
    std::string GetBoardType() override { return "esp-box-3"; }
};
DECLARE_BOARD(EspBox3Board);
```

---

## 七、assets/ — 资源文件

### 目录结构

```
assets/
├── lang_config.h                # 自动生成的语言配置
├── common/                      # 通用音效
│   ├── exclamation.ogg
│   ├── low_battery.ogg
│   ├── popup.ogg
│   ├── success.ogg
│   └── vibration.ogg
└── locales/                     # 多语言
    ├── zh-CN/                   # 中文
    │   ├── language.json        # 翻译文本
    │   └── *.ogg                # 语音提示
    ├── en-US/                   # 英文
    ├── ja-JP/                   # 日文
    └── ...                      # 35+ 语言
```

---

## 八、文件统计

| 目录 | .h 文件 | .cc/.cpp 文件 | 合计 |
|------|---------|--------------|------|
| 根目录 | 9 | 8 | 17 |
| audio/ | 18 | 16 | 34 |
| display/ | 12 | 12 | 24 |
| protocols/ | 3 | 3 | 6 |
| led/ | 4 | 3 | 7 |
| boards/common/ | 24 | 24 | 48 |
| **合计** | **70** | **66** | **136** |

> 注：boards/ 下还有 100+ 板子目录，每个目录 1-5 个文件，未计入上表。
