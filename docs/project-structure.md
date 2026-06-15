# XiaoZhi ESP32 项目结构详解

本文档详细介绍 XiaoZhi AI Chatbot 的代码架构和项目组织，帮助开发者快速理解整个系统。

---

## 目录总览

```
xiaozhi-esp32/
├── CMakeLists.txt                  # 顶层 CMake 配置（项目版本 2.2.6）
├── .clang-format                   # clang-format 代码风格配置（Google 风格变体）
├── .gitignore                      # Git 忽略规则
├── .github/
│   └── workflows/
│       └── build.yml               # GitHub Actions CI 构建流水线
├── main/                           # ★ 主应用程序代码（核心）
│   ├── CMakeLists.txt              # 主组件 CMake（板子选择 + 源文件收集）
│   ├── Kconfig.projbuild           # Kconfig 菜单配置（板子/语言/功能选项）
│   ├── main.cc                     # 入口点 app_main()
│   ├── application.cc/h            # ★ 核心应用逻辑（单例，事件驱动主循环）
│   ├── device_state.h              # 设备状态枚举定义
│   ├── device_state_machine.cc/h   # ★ 状态机（严格状态转换 + 观察者模式）
│   ├── mcp_server.cc/h             # ★ MCP 协议服务器（JSON-RPC 工具调用）
│   ├── ota.cc/h                    # OTA 固件升级
│   ├── settings.cc/h               # NVS 键值存储（持久化设置）
│   ├── assets.cc/h                 # ★ 资源管理（字体/表情/音效，策略模式）
│   ├── system_info.cc/h            # 系统信息查询
│   ├── audio/                      # ★ 音频子系统
│   ├── display/                    # ★ 显示子系统
│   ├── led/                        # LED 控制
│   ├── protocols/                  # ★ 通信协议
│   └── boards/                     # ★ 板级支持包（100+ 板子）
│       ├── common/                 # 共享板级组件（22 个文件对）
│       ├── esp-box-3/              # 示例：ESP-BOX-3
│       ├── waveshare/              # 嵌套厂商目录（30+ 子板）
│       └── ...                     # 其他 100+ 板子目录
├── assets/                         # 静态资源文件
│   ├── common/                     # 通用音效（OGG 格式）
│   └── locales/                    # 多语言资源（35+ 语言）
├── partitions/                     # 分区表配置
│   ├── v1/                         # v1 分区表（旧版，固定 model 分区）
│   └── v2/                         # v2 分区表（当前，支持 assets 热更新）
├── scripts/                        # 构建和工具脚本
│   ├── release.py                  # ★ 主构建脚本（编译 + 打包）
│   ├── gen_lang.py                 # 语言配置头文件生成
│   ├── build_default_assets.py     # 默认资源包构建
│   ├── versions.py                 # 版本管理
│   ├── download_github_runs.py     # 下载 CI 构建产物
│   └── audio_debug_server.py       # 音频调试服务器
├── managed_components/             # ESP-IDF 组件（自动管理，不提交到 Git）
└── docs/                           # 文档
    ├── project-structure.md        # 本文档
    ├── custom-board.md             # 自定义板子指南
    ├── code_style.md               # 代码风格指南
    ├── mcp-protocol.md             # MCP 协议交互流程
    ├── mcp-usage.md                # MCP IoT 控制使用
    ├── websocket.md                # WebSocket 通信协议
    └── mqtt-udp.md                 # MQTT + UDP 混合协议
```

---

## 一、核心架构（重点）

### 1. 应用主循环 — `Application` 单例

**文件**: [main/application.cc](../main/application.cc) / [main/application.h](../main/application.h)

`Application` 是整个系统的核心，采用**单例模式**，管理设备全生命周期。

#### 启动流程

```
app_main()                         # main.cc: 入口点
  ├── nvs_flash_init()             # 初始化 NVS（非易失性存储）
  ├── Application::GetInstance()   # 获取单例
  ├── app.Initialize()             # 初始化所有子系统
  └── app.Run()                    # 进入主事件循环（永不返回）
```

#### Initialize() 做了什么

```cpp
void Application::Initialize() {
    // 1. 获取板级单例
    auto& board = Board::GetInstance();
    SetDeviceState(kDeviceStateStarting);

    // 2. 设置显示界面
    auto display = board.GetDisplay();
    display->SetupUI();
    display->SetChatMessage("system", SystemInfo::GetUserAgent().c_str());

    // 3. 初始化音频服务
    auto codec = board.GetAudioCodec();
    audio_service_.Initialize(codec);
    audio_service_.Start();

    // 4. 注册音频回调
    //    - on_send_queue_available: 音频数据就绪，发送到服务器
    //    - on_wake_word_detected: 唤醒词检测到
    //    - on_vad_change: 语音活动检测变化

    // 5. 注册状态变化监听器
    state_machine_.AddStateChangeListener(...);

    // 6. 启动 1 秒心跳定时器（更新状态栏）
    esp_timer_start_periodic(clock_timer_handle_, 1000000);

    // 7. 注册 MCP 通用工具
    mcp_server.AddCommonTools();
    mcp_server.AddUserOnlyTools();

    // 8. 设置网络事件回调（WiFi/4G 状态变化）
    board.SetNetworkEventCallback(...);

    // 9. 启动网络连接（异步）
    board.StartNetwork();
}
```

#### Run() 事件循环

```cpp
void Application::Run() {
    while (true) {
        // 等待任意事件位被设置
        EventBits_t bits = xEventGroupWaitBits(event_group_, ...);

        // 处理各种事件
        if (bits & MAIN_EVENT_NETWORK_CONNECTED)    HandleNetworkConnectedEvent();
        if (bits & MAIN_EVENT_NETWORK_DISCONNECTED) HandleNetworkDisconnectedEvent();
        if (bits & MAIN_EVENT_WAKE_WORD_DETECTED)   HandleWakeWordDetectedEvent();
        if (bits & MAIN_EVENT_VAD_CHANGE)           HandleVadChangeEvent();
        if (bits & MAIN_EVENT_SEND_AUDIO)           HandleSendAudioEvent();
        if (bits & MAIN_EVENT_TOGGLE_CHAT)          HandleToggleChatEvent();
        if (bits & MAIN_EVENT_START_LISTENING)      HandleStartListeningEvent();
        if (bits & MAIN_EVENT_STOP_LISTENING)       HandleStopListeningEvent();
        if (bits & MAIN_EVENT_STATE_CHANGED)        HandleStateChangedEvent();
        if (bits & MAIN_EVENT_CLOCK_TICK)           HandleClockTickEvent();
        if (bits & MAIN_EVENT_ERROR)                HandleErrorEvent();
        if (bits & MAIN_EVENT_SCHEDULE)             HandleScheduledTasks();
    }
}
```

#### 关键事件位定义

| 事件位 | 值 | 触发时机 |
|--------|-----|----------|
| `MAIN_EVENT_SEND_AUDIO` | `1<<1` | 音频编码队列有数据就绪 |
| `MAIN_EVENT_WAKE_WORD_DETECTED` | `1<<2` | 唤醒词引擎检测到唤醒词 |
| `MAIN_EVENT_VAD_CHANGE` | `1<<3` | 语音活动检测状态变化（开始/停止说话） |
| `MAIN_EVENT_ERROR` | `1<<4` | 网络错误或其他错误 |
| `MAIN_EVENT_NETWORK_CONNECTED` | `1<<7` | 网络连接成功 |
| `MAIN_EVENT_NETWORK_DISCONNECTED` | `1<<8` | 网络断开 |
| `MAIN_EVENT_TOGGLE_CHAT` | `1<<9` | 用户按下按钮切换对话 |
| `MAIN_EVENT_START_LISTENING` | `1<<10` | 开始监听用户语音 |
| `MAIN_EVENT_STOP_LISTENING` | `1<<11` | 停止监听 |
| `MAIN_EVENT_STATE_CHANGED` | `1<<12` | 设备状态发生变化 |
| `MAIN_EVENT_SCHEDULE` | `1<<0` | 有调度任务需要执行 |

#### 线程安全调度机制

```cpp
// 任何线程都可以调度任务到主循环执行
void Application::Schedule(std::function<void()>&& callback) {
    std::lock_guard<std::mutex> lock(mutex_);
    main_tasks_.push_back(std::move(callback));
    xEventGroupSetBits(event_group_, MAIN_EVENT_SCHEDULE);
}
```

这确保了所有硬件操作（音频、显示、协议）都在主任务中串行执行，避免竞态条件。

---

### 2. 设备状态机 — `DeviceStateMachine`

**文件**: [main/device_state_machine.cc](../main/device_state_machine.cc) / [main/device_state.h](../main/device_state.h)

#### 状态定义

```
kDeviceStateUnknown          → 初始未知状态
kDeviceStateStarting         → 正在启动（初始化硬件）
kDeviceStateWifiConfiguring  → WiFi 配置模式（热点配网）
kDeviceStateIdle             → 空闲等待（显示时钟/表情）
kDeviceStateConnecting       → 正在连接服务器
kDeviceStateListening        → 正在监听用户语音
kDeviceStateSpeaking         → 正在播放 AI 回复
kDeviceStateUpgrading        → OTA 升级中
kDeviceStateActivating       → 设备激活中（绑定账号）
kDeviceStateAudioTesting     → 音频测试中
kDeviceStateFatalError       → 致命错误
```

#### 状态转换规则

```
Starting ──→ WifiConfiguring ──→ Connecting ──→ Idle
                                              ↗
Starting ──→ Connecting ──→ Idle ──→ Listening ──→ Speaking
                         ↑                        ↓
                         └────────────────────────┘

Idle ──→ Activating ──→ Idle
Idle ──→ Upgrading ──→ (reboot)
Any  ──→ FatalError
```

#### 观察者模式

```cpp
// 注册状态变化监听器
int listener_id = state_machine_.AddStateChangeListener(
    [](DeviceState old_state, DeviceState new_state) {
        // 响应状态变化
    }
);

// 移除监听器
state_machine_.RemoveStateChangeListener(listener_id);
```

---

### 3. 板级抽象层 — `Board`（重点）

**文件**: [main/boards/common/board.h](../main/boards/common/board.h)

Board 是整个硬件抽象的核心，采用**工厂模式 + 单例模式**。

#### 核心设计

```cpp
class Board {
public:
    // 单例获取（通过工厂函数 create_board() 创建具体板子）
    static Board& GetInstance() {
        static Board* instance = static_cast<Board*>(create_board());
        return *instance;
    }

    // ========== 纯虚函数（板子必须实现） ==========
    virtual std::string GetBoardType() = 0;           // 板子类型标识
    virtual AudioCodec* GetAudioCodec() = 0;          // 音频编解码器
    virtual NetworkInterface* GetNetwork() = 0;        // 网络接口
    virtual void StartNetwork() = 0;                   // 启动网络
    virtual const char* GetNetworkStateIcon() = 0;     // 网络状态图标
    virtual void SetPowerSaveLevel(PowerSaveLevel) = 0;// 省电模式
    virtual std::string GetBoardJson() = 0;            // 板子信息 JSON
    virtual std::string GetDeviceStatusJson() = 0;     // 设备状态 JSON

    // ========== 可选实现（有默认值） ==========
    virtual Led* GetLed();                             // LED 控制
    virtual Display* GetDisplay();                     // 显示屏
    virtual Camera* GetCamera();                       // 摄像头
    virtual Backlight* GetBacklight();                 // 背光
    virtual bool GetBatteryLevel(int&, bool&, bool&);  // 电量
    virtual bool GetTemperature(float&);               // 温度
    virtual void SetNetworkEventCallback(NetworkEventCallback);

protected:
    std::string uuid_;  // 设备唯一标识（首次启动时生成，存入 NVS）
};
```

#### 板子注册宏

```cpp
// 每个板子的 .cc 文件末尾使用此宏注册
#define DECLARE_BOARD(BOARD_CLASS_NAME) \
void* create_board() { \
    return new BOARD_CLASS_NAME(); \
}
```

#### 继承体系

```
Board (基类，main/boards/common/board.h)
├── WifiBoard        → WiFi 联网板子的公共实现（~80+ 板子）
├── Ml307Board       → ML307 4G 模组板子的公共实现
├── Nt26Board        → NT26 UART 以太网模组
├── DualNetworkBoard → 双网络（WiFi + 4G）板子
└── RndisBoard       → USB RNDIS 网络（ESP32-P4/S3）
```

#### 典型板子实现结构

以 ESP-BOX-3 为例：

```
main/boards/esp-box-3/
├── config.json          # 构建配置（目标芯片、sdkconfig 覆盖）
├── config.h             # 硬件引脚定义（#define 宏）
├── esp_box3_board.cc    # Board 子类实现
└── README.md            # 板子说明文档
```

**config.json**:
```json
{
    "target": "esp32s3",
    "builds": [
        {
            "name": "esp-box-3",
            "sdkconfig_append": [
                "CONFIG_USE_DEVICE_AEC=y"
            ]
        }
    ]
}
```

**config.h**（典型引脚定义）:
```cpp
#define AUDIO_INPUT_SAMPLE_RATE     16000
#define AUDIO_OUTPUT_SAMPLE_RATE    24000
#define AUDIO_I2S_GPIO_MCLK         GPIO_NUM_38
#define AUDIO_I2S_GPIO_BCLK         GPIO_NUM_14
#define AUDIO_I2S_GPIO_WS           GPIO_NUM_13
#define AUDIO_I2S_GPIO_DIN          GPIO_NUM_12
#define AUDIO_I2S_GPIO_DOUT         GPIO_NUM_11
#define AUDIO_CODEC_I2C_SDA_PIN     GPIO_NUM_48
#define AUDIO_CODEC_I2C_SCL_PIN     GPIO_NUM_47
#define BOOT_BUTTON_GPIO            GPIO_NUM_0
#define DISPLAY_WIDTH               320
#define DISPLAY_HEIGHT              240
#define DISPLAY_BACKLIGHT_PIN       GPIO_NUM_45
```

**esp_box3_board.cc**（简化示例）:
```cpp
class EspBox3Board : public WifiBoard {
private:
    i2c_master_bus_handle_t i2c_bus_;
    Button boot_button_;
    Display* display_;

    void InitializeI2c() { /* I2C 总线初始化 */ }
    void InitializeDisplay() { /* ILI9341 LCD 初始化 */ }
    void InitializeButtons() { /* Boot 按钮绑定 */ }

public:
    EspBox3Board() {
        InitializeI2c();
        InitializeDisplay();
        InitializeButtons();
        GetBacklight()->RestoreBrightness();
    }

    AudioCodec* GetAudioCodec() override {
        return new BoxAudioCodec(i2c_bus_, ...);
    }
    Display* GetDisplay() override { return display_; }
    std::string GetBoardType() override { return "esp-box-3"; }
    std::string GetBoardJson() override { /* ... */ }
    std::string GetDeviceStatusJson() override { /* ... */ }
};

DECLARE_BOARD(EspBox3Board);
```

---

### 4. 音频子系统 — `AudioService`（重点）

**文件**: [main/audio/audio_service.h](../main/audio/audio_service.h) / [main/audio/audio_service.cc](../main/audio/audio_service.cc)

音频系统是语音交互的核心，采用**三任务 + 多队列**架构。

#### 数据流

```
上行（麦克风 → 服务器）:
  MIC → [重采样到 16kHz] → [音频处理器/AEC/VAD] → {编码队列}
       → [Opus 编码器] → {发送队列} → 服务器

下行（服务器 → 扬声器）:
  服务器 → {解码队列} → [Opus 解码器] → [重采样到 codec 采样率]
         → {播放队列} → 扬声器
```

#### 三个 FreeRTOS 任务

| 任务 | 核心 | 优先级 | 职责 |
|------|------|--------|------|
| `AudioInputTask` | Core 0 | 8 | 读取麦克风数据，喂给唤醒词引擎和音频处理器 |
| `OpusCodecTask` | - | 2 | Opus 编码（PCM→Opus）和解码（Opus→PCM） |
| `AudioOutputTask` | - | 4 | 将解码后的 PCM 写入扬声器 |

#### AudioInputTask 详细流程

```
1. 等待事件组（唤醒词/音频处理器/音频测试 任一运行中）
2. 从 codec 读取 160 个采样（10ms @ 16kHz）
3. 如果 codec 采样率 ≠ 16kHz，应用重采样器
4. 将数据同时喂给：
   - wake_word_->Feed(data)      → 唤醒词检测
   - audio_processor_->Feed(data) → AEC/降噪/VAD
5. 可选：通过 AudioDebugger 发送原始音频到 UDP 调试服务器
```

#### OpusCodecTask 详细流程

```
编码路径:
  从 audio_encode_queue_ 取出 PCM 任务
  → esp_opus_enc_process() 编码为 Opus（16kHz, mono, 60ms, VBR, DTX）
  → 推入 audio_send_queue_（发送到服务器）

解码路径:
  从 audio_decode_queue_ 取出 Opus 包
  → esp_opus_dec_process() 解码为 PCM
  → 如果解码采样率 ≠ codec 输出采样率，应用重采样器
  → 推入 audio_playback_queue_（播放到扬声器）
```

#### 音频编解码器层次结构

```
AudioCodec (抽象基类，main/audio/audio_codec.h)
├── NoAudioCodec           → 原始 I2S（无专用音频芯片）
│   ├── NoAudioCodecDuplex       → 全双工（共享 BCLK/WS）
│   ├── NoAudioCodecSimplex      → 半双工（独立 I2S 端口）
│   └── NoAudioCodecSimplexPdm   → PDM 麦克风输入
├── Es8311AudioCodec       → ES8311 芯片驱动
├── Es8374AudioCodec       → ES8374 芯片驱动
├── Es8388AudioCodec       → ES8388 芯片驱动
├── Es8389AudioCodec       → ES8389 芯片驱动
├── BoxAudioCodec          → 双芯片（ES7210 输入 + ES8311 输出）
└── DummyAudioCodec        → 空实现（测试用）
```

#### 音频处理器（AudioProcessor）

**接口** ([main/audio/audio_processor.h](../main/audio/audio_processor.h)):
```cpp
class AudioProcessor {
    virtual void Initialize(AudioCodec* codec, int frame_duration_ms, srmodel_list_t*) = 0;
    virtual void Feed(std::vector<int16_t>&& data) = 0;  // 输入原始 PCM
    virtual void OnOutput(std::function<void(std::vector<int16_t>&&)> callback) = 0;  // 输出处理后 PCM
    virtual void OnVadStateChange(std::function<void(bool speaking)> callback) = 0;   // VAD 状态回调
    virtual void Start() = 0;
    virtual void Stop() = 0;
    virtual void EnableDeviceAec(bool enable) = 0;
};
```

**实现**:
- `AfeAudioProcessor` — 使用 ESP-ADF AFE 框架，支持 AEC（回声消除）、NS（降噪）、VAD（语音活动检测）。运行独立 FreeRTOS 任务，pinned to core。
- `NoAudioProcessor` — 直通实现，不做任何处理。

#### 唤醒词检测（WakeWord）

**接口** ([main/audio/wake_word.h](../main/audio/wake_word.h)):
```cpp
class WakeWord {
    virtual bool Initialize(AudioCodec* codec, srmodel_list_t*) = 0;
    virtual void Feed(const std::vector<int16_t>& data) = 0;
    virtual void OnWakeWordDetected(std::function<void(const std::string&)> callback) = 0;
    virtual void EncodeWakeWordData() = 0;       // 编码唤醒词音频为 Opus
    virtual bool GetWakeWordOpus(std::vector<uint8_t>& opus) = 0;  // 获取编码后的 Opus 包
};
```

**实现选择逻辑**:
```
如果有 ESP_MN_PREFIX 模型 → CustomWakeWord（MultiNet 自定义命令）
如果有 ESP_WN_PREFIX 模型:
  ESP32-S3/P4 → AfeWakeWord（AFE + WakeNet，支持 AEC）
  其他芯片    → EspWakeWord（仅 WakeNet，轻量级）
否则 → 无唤醒词
```

#### OGG 解封装器

**文件**: [main/audio/demuxer/ogg_demuxer.h](../main/audio/demuxer/ogg_demuxer.h)

用于解封装 OGG/Opus 音频文件（内置音效）。在 `AudioService::PlaySound()` 中使用：
```
OGG 文件 → OggDemuxer 提取 Opus 包 → 推入解码队列 → 播放到扬声器
```

#### 编译时配置

| Kconfig 选项 | 作用 |
|--------------|------|
| `CONFIG_USE_AUDIO_PROCESSOR` | 选择 AfeAudioProcessor vs NoAudioProcessor |
| `CONFIG_USE_DEVICE_AEC` | 启用设备端 AEC（回声消除） |
| `CONFIG_USE_SERVER_AEC` | 启用服务端 AEC（发送时间戳） |
| `CONFIG_USE_AUDIO_DEBUGGER` | 启用 UDP 音频调试 |
| `CONFIG_IDF_TARGET_ESP32S3` | 选择 AFE 唤醒词 vs 轻量级唤醒词 |

---

### 5. 通信协议 — `Protocol`（重点）

**文件**: [main/protocols/protocol.h](../main/protocols/protocol.h)

#### 协议接口

```cpp
class Protocol {
    // ========== 回调注册 ==========
    void OnIncomingAudio(callback);      // 收到服务器音频
    void OnIncomingJson(callback);       // 收到服务器 JSON 消息
    void OnAudioChannelOpened(callback); // 音频通道打开
    void OnAudioChannelClosed(callback); // 音频通道关闭
    void OnNetworkError(callback);       // 网络错误
    void OnConnected(callback);          // 连接成功
    void OnDisconnected(callback);       // 连接断开

    // ========== 纯虚函数 ==========
    virtual bool Start() = 0;
    virtual bool OpenAudioChannel() = 0;
    virtual void CloseAudioChannel(bool send_goodbye = true) = 0;
    virtual bool IsAudioChannelOpened() const = 0;
    virtual bool SendAudio(unique_ptr<AudioStreamPacket>) = 0;

    // ========== 可选重写（有默认实现） ==========
    virtual void SendWakeWordDetected(const string& wake_word);
    virtual void SendStartListening(ListeningMode mode);
    virtual void SendStopListening();
    virtual void SendAbortSpeaking(AbortReason reason);
    virtual void SendMcpMessage(const string& message);
};
```

#### 二进制协议格式

```cpp
// WebSocket v2 协议头（14 字节）
struct BinaryProtocol2 {
    uint16_t version;        // 版本号
    uint16_t type;           // 消息类型（0: OPUS, 1: JSON）
    uint32_t reserved;       // 保留
    uint32_t timestamp;      // 时间戳（用于服务端 AEC）
    uint32_t payload_size;   // 负载大小
    uint8_t payload[];       // 负载数据
} __attribute__((packed));

// WebSocket v3 / MQTT+UDP 协议头（4 字节）
struct BinaryProtocol3 {
    uint8_t type;            // 消息类型
    uint8_t reserved;        // 保留
    uint16_t payload_size;   // 负载大小
    uint8_t payload[];       // 负载数据
} __attribute__((packed));
```

#### 两种协议实现

##### WebSocket 协议 ([main/protocols/websocket_protocol.h](../main/protocols/websocket_protocol.h))

```
连接流程:
1. 从 NVS 读取 url, token, version
2. 创建 WebSocket，设置 HTTP 头（Authorization, Device-Id, Client-Id）
3. 连接服务器
4. 发送 client hello → 等待 server hello（10 秒超时）
5. 提取 session_id, audio_params（采样率、帧时长）
6. 开始音频流传输

音频传输:
- v1: 原始 Opus 负载（无头）
- v2: BinaryProtocol2 头 + Opus 负载
- v3: BinaryProtocol3 头 + Opus 负载

断开:
- CloseAudioChannel() 直接重置 WebSocket（无需发送 goodbye）
```

##### MQTT + UDP 协议 ([main/protocols/mqtt_protocol.h](../main/protocols/mqtt_protocol.h))

```
连接流程:
1. 从 NVS 读取 MQTT 配置（endpoint, client_id, username, password）
2. 创建 MQTT 客户端连接（端口 8883）
3. 通过 MQTT 发送 client hello → 等待 server hello
4. 提取 UDP 服务器地址、AES-128 密钥和 nonce
5. 创建 UDP socket 连接

音频传输:
- 所有音频包通过 UDP 发送
- 使用 AES-128-CTR 加密
- Nonce 结构: [type(1), flags(1), payload_len(2), ssrc(4), timestamp(4), sequence(4)]
- 支持序列号检测乱序包

断开:
- 重置 UDP socket
- 如果是客户端发起，通过 MQTT 发送 goodbye
```

---

### 6. MCP 服务器 — `McpServer`（重点）

**文件**: [main/mcp_server.cc](../main/mcp_server.cc) / [main/mcp_server.h](../main/mcp_server.h)

MCP (Model Context Protocol) 实现了 JSON-RPC 2.0 协议，让 LLM 能够调用设备端工具。

#### 核心类

```cpp
// 工具参数定义
class Property {
    string name_;
    PropertyType type_;  // kPropertyTypeBoolean / kPropertyTypeInteger / kPropertyTypeString
    variant<bool, int, string> value_;
    bool has_default_value_;
    optional<int> min_value_, max_value_;  // 整数范围限制
};

// 工具定义
class McpTool {
    string name_;
    string description_;
    PropertyList properties_;
    function<ReturnValue(const PropertyList&)> callback_;
    bool user_only_;  // true = 仅用户可见，AI 不可见
};

// 工具返回值类型
using ReturnValue = variant<bool, int, string, cJSON*, ImageContent*>;
```

#### 内置通用工具（AI 可见）

| 工具名 | 参数 | 描述 |
|--------|------|------|
| `self.get_device_status` | 无 | 获取设备实时状态（音量/电量/网络等） |
| `self.audio_speaker.set_volume` | `volume: int [0-100]` | 设置音量 |
| `self.screen.set_brightness` | `brightness: int [0-100]` | 设置屏幕亮度 |
| `self.screen.set_theme` | `theme: string` | 切换主题（light/dark） |
| `self.camera.take_photo` | `question: string` | 拍照并发送到视觉 API |

#### 用户专用工具（AI 不可见）

| 工具名 | 参数 | 描述 |
|--------|------|------|
| `self.get_system_info` | 无 | 获取系统信息 JSON |
| `self.reboot` | 无 | 重启设备（1 秒延迟） |
| `self.upgrade_firmware` | `url: string` | 从 URL 下载并安装固件 |
| `self.screen.get_info` | 无 | 获取屏幕信息 |
| `self.screen.snapshot` | `url: string, quality: int` | 截屏并上传为 JPEG |
| `self.screen.preview_image` | `url: string` | 下载图片并显示在屏幕上 |
| `self.assets.set_download_url` | `url: string` | 设置资源下载 URL |

#### JSON-RPC 消息处理

```cpp
// 支持的方法
"initialize"     → 返回协议版本、capabilities、服务器信息
"tools/list"     → 返回工具列表（支持分页，最大 8000 字节）
"tools/call"     → 执行工具调用（在主任务中调度执行）
```

#### MCP 消息完整流程

```
1. 服务器发送 {"type":"mcp","payload":{...}}
2. Protocol 触发 on_incoming_json_ 回调
3. Application 检测 type=="mcp"，提取 payload
4. McpServer::ParseMessage(payload) 解析 JSON-RPC
5. 工具执行通过 Application::Schedule() 调度到主任务
6. 执行结果通过 Application::SendMcpMessage(response) 发送
7. Protocol::SendMcpMessage 包装为 {"type":"mcp","payload":...} 发送
```

---

### 7. 显示子系统（重点）

**文件**: [main/display/](../main/display/)

#### 类层次结构

```
Display (抽象基类，display.h)
├── NoDisplay                    → 空实现
├── LvglDisplay                  → LVGL 图形库中间层
│   ├── LcdDisplay               → LCD 显示基类
│   │   ├── SpiLcdDisplay        → SPI 接口 LCD
│   │   ├── RgbLcdDisplay        → RGB 接口 LCD
│   │   └── MipiLcdDisplay       → MIPI-DSI 接口 LCD
│   └── OledDisplay              → 单色 OLED 显示
└── EmoteDisplay                 → 表情动画引擎（非 LVGL）
```

#### Display 基类接口

```cpp
class Display {
    virtual void SetStatus(const char* status);           // 设置状态文本
    virtual void ShowNotification(const char* msg, int ms); // 显示通知（自动消失）
    virtual void SetEmotion(const char* emotion);         // 设置表情
    virtual void SetChatMessage(const char* role, const char* content); // 设置聊天消息
    virtual void ClearChatMessages();                     // 清空聊天记录
    virtual void SetTheme(Theme* theme);                  // 设置主题
    virtual void UpdateStatusBar(bool update_all);        // 更新状态栏
    virtual void SetPowerSaveMode(bool on);               // 省电模式
    virtual void SetupUI();                               // 初始化 UI

protected:
    virtual bool Lock(int timeout_ms = 0) = 0;  // 获取显示锁
    virtual void Unlock() = 0;                   // 释放显示锁
};
```

#### LCD 显示实现

**SpiLcdDisplay** — SPI 接口 LCD:
- 初始化 `lv_init()`，配置 SPI DMA 缓冲区
- 颜色格式: `LV_COLOR_FORMAT_RGB565`
- 从 PSRAM 分配图片缓存（8MB PSRAM → 2MB 缓存）

**两种 UI 风格**（通过 `CONFIG_USE_WECHAT_MESSAGE_STYLE` 选择）:

**默认风格**: 居中表情/图标 + 底部滚动字幕
```
┌─────────────────────┐
│  [状态栏: 网络/电量]  │
│                     │
│      😊 表情         │
│                     │
│  AI 回复的文本...    │
└─────────────────────┘
```

**微信风格**: 滚动聊天界面，消息气泡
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

#### OLED 显示实现

**OledDisplay** — 单色 OLED（SSD1306/SH1106）:

两种布局（根据分辨率）:

**128x64**:
```
┌─────────────────────┐
│ 🔇 🔋 📶 12:34      │  ← 状态栏（16px）
│ ┌───┐               │
│ │ 😊│ AI 回复文本... │  ← 表情 + 聊天
│ └───┘               │
└─────────────────────┘
```

**128x32**:
```
┌─────────────────────┐
│ ┌───┐ 🔇🔋📶 12:34 │  ← 表情 + 状态栏
│ │ 😊│ AI 文本...    │  ← 聊天消息
│ └───┘               │
└─────────────────────┘
```

#### Emote 表情显示

**EmoteDisplay** — 独立于 LVGL 的表情动画引擎:
- 使用 `expression_emote` 库
- 30fps 刷新率，双缓冲 DMA
- 状态映射: LISTENING → `EMOTE_MGR_EVT_LISTEN`, SPEAKING → `EMOTE_MGR_EVT_SPEAK`
- 支持对话动画（`InsertAnimDialog` / `StopAnimDialog`）

#### 主题系统

```cpp
class LvglTheme : public Theme {
    // 颜色
    lv_color_t background_color_, text_color_;
    lv_color_t chat_background_color_;
    lv_color_t user_bubble_color_, assistant_bubble_color_;
    lv_color_t border_color_, low_battery_color_;

    // 字体
    shared_ptr<LvglFont> text_font_, icon_font_, large_icon_font_;

    // 图片
    shared_ptr<LvglImage> background_image_;

    // 表情集合
    shared_ptr<EmojiCollection> emoji_collection_;
};
```

内置主题:
- **"light"**: 白色背景，黑色文字，绿色用户气泡
- **"dark"**: 黑色背景，白色文字，灰色气泡

主题切换会动态更新所有 LVGL 控件样式（包括已有的聊天气泡）。

#### 显示锁机制

```cpp
class DisplayLockGuard {
    DisplayLockGuard(Display* display) {
        display_->Lock(30000);  // 30 秒超时
    }
    ~DisplayLockGuard() {
        display_->Unlock();
    }
};

// 使用方式
void LcdDisplay::SetStatus(const char* status) {
    DisplayLockGuard lock(this);  // RAII 锁
    // 安全操作 LVGL 控件...
}
```

- LCD/OLED: 委托给 `lvgl_port_lock()` / `lvgl_port_unlock()`
- EmoteDisplay: 空操作（引擎自己管理线程安全）

#### 表情集合

```cpp
class EmojiCollection {
    map<string, LvglImage*> emojis_;
    void AddEmoji(const string& name, LvglImage* image);
    LvglImage* GetEmojiImage(const string& name);
};
```

内置表情（21 种情绪）:
- Twemoji32: 32x32 像素（用于小屏幕）
- Twemoji64: 64x64 像素（用于大屏幕）

情绪列表: neutral, happy, laughing, funny, sad, angry, crying, loving, embarrassed, surprised, shocked, thinking, winking, cool, relaxed, delicious, kissy, confident, sleepy, silly, confused

#### GIF 解码器

```
gifdec.c          → 底层 GIF87a/89a 解码器（LZW 算法）
lvgl_gif.cc       → LVGL 集成控制器
  - 10ms 定时器驱动动画
  - 支持循环延迟
  - 支持 Helium MVE SIMD 加速
```

---

### 8. 资源系统 — `Assets`

**文件**: [main/assets.cc](../main/assets.cc) / [main/assets.h](../main/assets.h)

#### v2 分区表的 assets 分区

资源分区存储可热更新的内容：
- 唤醒词模型（wakenet/multinet）
- 字体文件（文本字体 + 图标字体）
- 表情包（PNG/GIF）
- 音效文件
- 主题配置

#### 策略模式

```cpp
class AssetStrategy {
    virtual bool Apply(Assets* assets, bool refresh_display_theme) = 0;
    virtual bool InitializePartition(Assets* assets) = 0;
    virtual bool GetAssetData(Assets* assets, const string& name, void*& ptr, size_t& size) = 0;
};

class LvglStrategy : public AssetStrategy { /* LVGL 资源 */ };
class EmoteStrategy : public AssetStrategy { /* 表情资源 */ };
```

#### 资源包二进制格式

```
┌─────────────────────────────────┐
│ 头部: 文件数(4B) + 校验和(4B) + 数据长度(4B) │
├─────────────────────────────────┤
│ 文件映射表:                       │
│   文件名(32B) + 大小(4B) + 偏移(4B)         │
│   + 宽度(2B) + 高度(2B)                      │
├─────────────────────────────────┤
│ 数据区:                         │
│   [0x5A5A 标记] + 文件内容       │
│   [0x5A5A 标记] + 文件内容       │
│   ...                           │
└─────────────────────────────────┘
```

---

### 9. OTA 升级

**文件**: [main/ota.cc](../main/ota.cc) / [main/ota.h](../main/ota.h)

```cpp
class Ota {
    esp_err_t CheckVersion();      // 检查新版本（从服务器获取）
    esp_err_t Activate();          // 激活设备（绑定账号）
    bool StartUpgrade(callback);   // 开始 OTA 升级
    static bool Upgrade(url, callback); // 通用升级方法

    bool HasNewVersion();          // 是否有新版本
    bool HasMqttConfig();          // 是否有 MQTT 配置
    bool HasWebsocketConfig();     // 是否有 WebSocket 配置
    bool HasActivationCode();      // 是否有激活码
};
```

---

## 二、板级支持包详解

### 板子目录统计

共 **100+ 板子目录**，覆盖 6 种 ESP 芯片：

| 芯片 | 板子数量 | 示例 |
|------|----------|------|
| ESP32-S3 | ~70+ | esp-box-3, m5stack-core-s3, atoms3r-echo-base |
| ESP32-C3 | ~9 | esp-hi, kevin-c3, xmini-c3, magiclick-c3 |
| ESP32-C6 | ~8 | waveshare esp32-c6-* 系列 |
| ESP32-P4 | ~5 | esp-p4-function-ev-board, m5stack-tab5 |
| ESP32-C5 | ~3 | esp-spot, movecall-moji2-esp32c5 |
| ESP32 | ~5 | bread-compact-esp32, esp32-cgc |

### 嵌套厂商目录

三个厂商使用嵌套目录结构：

```
main/boards/
├── waveshare/                  # 30+ 子板
│   ├── esp32-s3-touch-amoled-1.8/
│   ├── esp32-c6-lcd-1.69/
│   ├── esp32-p4-nano/
│   └── ...
├── lceda-course-examples/      # 3 子板
│   ├── eda-robot-pro/
│   ├── eda-super-bear/
│   └── eda-tv-pro/
└── rymcu/                      # 1 子板
    └── bigsmart/
```

### boards/common/ 共享组件（22 个文件对）

#### 网络基类

| 文件 | 职责 |
|------|------|
| `board.h/cc` | Board 基类 + 单例 + UUID 生成 + 系统信息 JSON |
| `wifi_board.h/cc` | WiFi 网络管理、配置模式 |
| `ml307_board.h/cc` | ML307 4G 模组（AT 指令 over UART） |
| `nt26_board.h/cc` | NT26 UART 以太网模组 |
| `dual_network_board.h/cc` | 双网络（WiFi + 4G）运行时切换 |
| `rndis_board.h/cc` | USB RNDIS 网络 |

#### 外设驱动

| 文件 | 职责 |
|------|------|
| `i2c_device.h/cc` | I2C 设备基类（ReadReg/WriteReg/ReadRegs） |
| `button.h/cc` | 按钮类（GPIO/ADC，点击/双击/长按/多击） |
| `knob.h/cc` | 旋转编码器旋钮 |
| `backlight.h/cc` | 背光控制（PWM，平滑过渡） |
| `axp2101.h/cc` | AXP2101 PMIC 驱动（电量/充电/关机） |
| `sy6970.h/cc` | SY6970 充电 IC 驱动 |
| `adc_battery_monitor.h/cc` | ADC 电量检测 |
| `esp32_camera.h/cc` | ESP32 摄像头驱动（JPEG 捕获） |
| `esp_video.h/cc` | ESP 视频子系统封装 |

#### 系统工具

| 文件 | 职责 |
|------|------|
| `power_save_timer.h/cc` | 省电定时器（可配置超时关机） |
| `sleep_timer.h/cc` | 轻睡眠/深睡眠管理 |
| `system_reset.h/cc` | NVS 重置/恢复出厂（按钮组合触发） |
| `press_to_talk_mcp_tool.h/cc` | MCP 工具：切换按键说话模式 |
| `lamp_controller.h` | GPIO 灯控 + MCP 服务器集成 |
| `blufi.cpp/h` | 蓝牙配网（BluFi 协议） |
| `afsk_demod.cc/h` | AFSK 音频信号解调（WiFi 凭据传输） |

---

## 三、构建系统

### 板子选择机制

```
Kconfig.projbuild 定义 CONFIG_BOARD_TYPE_* 选项
        ↓
main/CMakeLists.txt 根据 CONFIG_BOARD_TYPE_* 设置 BOARD_TYPE 变量
        ↓
file(GLOB BOARD_SOURCES boards/${BOARD_TYPE}/*.cc)
        ↓
idf_component_register(SRCS ${SOURCES} ...)
```

### release.py 构建流程

```bash
# 单板构建
python scripts/release.py esp-box-3 --name esp-box-3

# 全部构建
python scripts/release.py all

# 列出所有板子
python scripts/release.py --list-boards
```

**构建步骤**:
1. `idf.py set-target <target>` — 设置目标芯片
2. 追加 sdkconfig 配置
3. `idf.py build` — 编译
4. `idf.py merge-bin` — 合并分区二进制
5. 打包为 `releases/v<version>_<name>.zip`

### 语言生成脚本

```bash
python scripts/gen_lang.py --language zh-CN --output main/assets/lang_config.h
```

- 从 `assets/locales/<lang>/language.json` 加载翻译
- 以 en-US 为基准，目标语言覆盖
- 生成 `constexpr const char*` 字符串常量
- 生成 OGG 音效的 `extern` 声明

### 资源构建脚本

```bash
python scripts/build_default_assets.py \
    --sdkconfig build/sdkconfig \
    --builtin_text_font font_noto_basic_20_4 \
    --emoji_collection noto-emoji_128 \
    --output build/generated_assets.bin \
    --esp_sr_model_path <path> \
    --xiaozhi_fonts_path <path>
```

打包内容：
1. 语音识别模型（wakenet/multinet）
2. 文本字体（CBIN 格式）
3. 表情集合（PNG/GIF）
4. 自定义唤醒词配置

### CI 流水线

**文件**: [.github/workflows/build.yml](../.github/workflows/build.yml)

```
触发: push 到 main 或 ci/* 分支，PR 到 main

Stage 1 - prepare:
  - push → 编译全部变体
  - PR → 智能分析变更文件
    - main/* 变更 → 编译全部
    - main/boards/common/* 变更 → 编译全部
    - main/boards/<board>/* 变更 → 仅编译受影响板子
    - 其他 → 跳过

Stage 2 - build:
  - Docker: espressif/idf:v5.5.2
  - 矩阵构建，fail-fast: false
  - 上传 build/merged-binary.bin 为构建产物
```

---

## 四、Kconfig 配置选项

**文件**: [main/Kconfig.projbuild](../main/Kconfig.projbuild)

### 主要配置组

| 分类 | 选项 | 说明 |
|------|------|------|
| **OTA URL** | `OTA_URL` | 默认 `https://api.tenclass.net/xiaozhi/ota/` |
| **资源烧录** | `FLASH_DEFAULT_ASSETS` / `FLASH_CUSTOM_ASSETS` / `FLASH_EXPRESSION_ASSETS` / `FLASH_NONE_ASSETS` | 4 种资源烧录模式 |
| **语言** | `CONFIG_LANGUAGE_*` | 35+ 语言（zh-CN, en-US, ja-JP, ko-KR, ...） |
| **板子类型** | `CONFIG_BOARD_TYPE_*` | ~120 个板子变体 |
| **显示风格** | `CONFIG_USE_WECHAT_MESSAGE_STYLE` | 默认/微信/表情动画 |
| **OLED 类型** | `CONFIG_OLED_TYPE_*` | SSD1306 128x32/128x64, SH1106 128x64 |
| **LCD 类型** | `CONFIG_LCD_TYPE_*` | 16 种 LCD（ST7789, ST7735, ILI9341, ...） |
| **唤醒词** | `CONFIG_USE_*_WAKE_WORD` | 禁用/Wakenet/自定义唤醒词 |
| **音频处理** | `CONFIG_USE_AUDIO_PROCESSOR` | 降噪/设备端 AEC/服务端 AEC |
| **配网方式** | `CONFIG_USE_*_WIFI_PROVISIONING` | 热点/声波/BluFi |
| **摄像头** | `CONFIG_USE_CAMERA` | JPEG 输入/硬件编解码/调试模式 |

---

## 五、分区表

### v2 分区表（当前版本）

| 配置 | nvs | otadata | phy_init | ota_0 | ota_1 | assets |
|------|-----|---------|----------|-------|-------|--------|
| 4MB  | 16KB | 8KB | 4KB | 1.5MB | 1.5MB | 1MB |
| 8MB  | 16KB | 8KB | 4KB | 3MB | 3MB | 2MB |
| 16MB | 16KB | 8KB | 4KB | 4MB | 4MB | 8MB |
| 32MB | 200KB+840KB | 8KB | 4KB | 4MB | 4MB | 16MB |

**assets 分区特性**:
- 使用 SPIFFS 子类型
- 内存映射（mmap）高效访问
- 校验和验证数据完整性
- 支持渐进式下载
- 支持 OTA 热更新

### v1 分区表（旧版）

使用固定 `model` 分区（960KB），不支持资源热更新。v1 稳定版为 1.9.2。

---

## 六、代码风格

**文件**: [.clang-format](../.clang-format)

基于 Google C++ 风格，关键定制：

| 规则 | 值 |
|------|-----|
| 缩进 | 4 空格（Google 默认 2） |
| 行宽 | 100 字符 |
| 花括号 | Attach 风格（K&R） |
| 指针对齐 | 左对齐（`int* p`） |
| Include 排序 | 启用（ESP 头文件优先） |
| Tab | 禁用（仅空格） |
| 构造函数初始化列表 | 冒号前换行 |

---

## 七、关键设计模式总结

| 模式 | 应用位置 | 说明 |
|------|----------|------|
| **单例模式** | `Application`, `Board`, `McpServer`, `Assets`, `LvglThemeManager` | 全局唯一实例 |
| **工厂模式** | `create_board()` + `DECLARE_BOARD()` 宏 | 编译时板子选择 |
| **状态机模式** | `DeviceStateMachine` | 严格的设备状态管理 |
| **观察者模式** | 状态机回调、网络事件回调 | 事件驱动通知 |
| **策略模式** | `Assets::AssetStrategy` | 资源加载策略切换 |
| **事件循环** | `Application::Run()` | FreeRTOS 事件组驱动 |
| **生产者-消费者** | `AudioService` 队列系统 | 音频数据流处理 |
| **RAII** | `DisplayLockGuard` | 自动锁管理 |
| **回调模式** | `Protocol` 回调注册 | 异步事件处理 |
| **模板方法** | `Board` 虚函数 | 板子定制化 |

---

## 八、添加新板子的完整流程

1. **创建板子目录**: `main/boards/<board-name>/`
2. **创建硬件配置**: `config.h`（引脚定义、采样率、分辨率）
3. **创建构建配置**: `config.json`（目标芯片、sdkconfig 覆盖）
4. **实现 Board 子类**: 继承 `WifiBoard`/`Ml307Board`，实现纯虚函数
5. **注册板子**: 使用 `DECLARE_BOARD()` 宏
6. **添加 Kconfig 选项**: 在 `main/Kconfig.projbuild` 中添加 `CONFIG_BOARD_TYPE_*`
7. **添加 CMake 映射**: 在 `main/CMakeLists.txt` 中添加对应的 `elseif` 分支
8. **编译测试**: `python scripts/release.py <board-name> --name <board-name>`

详见 [自定义板子指南](custom-board.md)。
