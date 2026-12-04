# 第三方组件许可证声明

M3U播放器 本体为私有版权（[LICENSE](LICENSE)，All rights reserved），仅分发编译后的 APK。本文件说明 APK 中所使用的第三方组件、许可证、版权归属与获取途径，满足 LGPL / Apache 2.0 等许可证的分发义务。

**APK 内附带本文件的精简版**：`assets/THIRD_PARTY_LICENSES.txt` 会随 APK 一起分发，内含 LGPL 合规说明、Apache 2.0 组件清单与 Apache 2.0 许可证全文，供 APK 接收方查看。

## 一、LGPL 组件（需特别关注）

### libVLC 3.6.0 — LGPL-2.1-or-later

- 坐标：`org.videolan.android:libvlc-all:3.6.0`
- 用途：Media3 无法处理的音轨（如 MP2 / MPEG-L1 / L2）与部分协议的兜底播放内核
- 许可证：GNU Lesser General Public License, version 2.1（见 POM 声明）
- 版权：Copyright (C) VideoLAN 与 VLC 贡献者
- 上游源码：<https://code.videolan.org/videolan/vlc-android/>
- 许可证全文：<https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html>

**合规说明**：
- 本应用通过 Gradle 依赖以 **AAR 动态链接** 方式使用 libVLC，未修改其源码，未将 libVLC 代码合并进本项目源码。
- 按 LGPL 第 6 条，用户可自行替换 `libvlc-all` 版本或构建产物后重新打包本应用；本项目不构成对 libVLC 的静态链接或派生修改。
- libVLC 的完整源代码（含本项目实际使用的 3.6.0 版本）可从上游 Git 仓库获取：
  `git clone https://code.videolan.org/videolan/vlc-android.git`，检出 `3.6.0` 对应标签。
- 本项目保留 libVLC 的独立 AAR 形式分发，未剥离其 `.so` 库与 JNI 接口标识。
- 若接收方修改了 libVLC 并以本应用为载体重新分发，该修改部分须按 LGPL-2.1 开源，并随分发物提供对应源码或书面源码获取承诺；本项目对这类再分发行为不承担责任。

## 二、Apache License 2.0 组件

以下组件均采用 Apache License 2.0，许可证全文见 <https://www.apache.org/licenses/LICENSE-2.0>：

| 组件 | 坐标 | 用途 |
|---|---|---|
| AndroidX Core KTX | `androidx.core:core-ktx:1.13.1` | Android 基础库 |
| AndroidX AppCompat | `androidx.appcompat:appcompat:1.7.0` | 兼容性支持 |
| Material Components | `com.google.android.material:material:1.12.0` | Material UI |
| ConstraintLayout | `androidx.constraintlayout:constraintlayout:2.1.4` | 布局 |
| RecyclerView | `androidx.recyclerview:recyclerview:1.3.2` | 列表 |
| Activity KTX | `androidx.activity:activity-ktx:1.9.2` | Activity 扩展 |
| Lifecycle Runtime / ViewModel KTX | `androidx.lifecycle:*:2.8.4` | 生命周期与 ViewModel |
| Kotlin Coroutines | `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1` | 协程 |
| Room Runtime / KTX / Compiler | `androidx.room:*:2.6.1` | 本地数据库 |
| DataStore Preferences | `androidx.datastore:datastore-preferences:1.1.1` | 设置存储 |
| OkHttp | `com.squareup.okhttp3:okhttp:4.12.0` | 网络请求 |
| Coil | `io.coil-kt:coil:2.7.0` | 图片加载 |
| Media3 ExoPlayer + HLS + DASH + DataSource-OkHttp + UI | `androidx.media3:*:1.4.1` | 主播放内核 |
| ZXing Core | `com.google.zxing:core:3.5.3` | 本地生成扫码推送的二维码（不涉及相机） |

各 AAR 依赖中的 `LICENSE` / `NOTICE` 文件**不会**由 Gradle 自动打进 APK 的 `META-INF/`（实测确认）。为满足 Apache 2.0 第 4(a)、4(d) 条，本项目把许可证全文与组件清单汇总到 `assets/THIRD_PARTY_LICENSES.txt`，随 APK 分发。

## 三、测试依赖（不进入正式 APK）

| 组件 | 许可证 |
|---|---|
| JUnit 4.13.2 | Eclipse Public License 1.0 |
| org.json 20240303 | The JSON License |

## 四、关于频道台标

本项目**不内置任何台标库，也不打包、不分发任何台标图片**，代码中没有来自第三方台标仓库的索引、文件名清单或匹配逻辑。

应用显示的台标只有一个来源：**用户导入的直播源中自带的 `tvg-logo` 字段（M3U）**。图片由用户设备按需从网络获取，不随 APK 分发；源里若用老 `cdn.jsdelivr.net` / `fastly.jsdelivr.net` 节点（会 301 跳到 `raw.githubusercontent.com`、国内基本超时），加载前会改写到 `gcore.jsdelivr.net`。

源没给台标或加载失败时显示频道名文字占位；用户也可在设置里关闭「显示台标」，此时应用不会加载任何台标图片。

台标图片的版权与商标权归相应电视台/权利人所有；本项目仅将其用于标识频道身份，不主张任何权利，也不承担第三方图床与源内容的可用性、合法性责任。

## 五、应用图标与字体

- **启动图标、品牌标记、TV 横幅**：由作者使用 AI 图像工具生成后调整，属本项目的原创视觉素材，未采用第三方图标库、未临摹任何现有品牌标志。AI 生成工具的许可条款允许生成物商用；作者对生成结果做了实质性选择与修改。
- 这些图形仅用于标识本应用本身。若与任何第三方商标、卡通形象或美术作品构成相似，属巧合，本项目不主张该等权利，收到权利人异议时会更换素材。
- **字体**：未打包任何字体文件。界面使用 Android 系统字体（`sans-serif-medium`、`monospace`），字体版权与许可由设备系统提供，本项目不分发字体。

## 六、本项目

- 项目名：M3U播放器（M3UPlayer）
- 版权：Copyright (C) 2026 zhongyishenghi
- 许可证：**私有版权，All rights reserved**，见 [LICENSE](LICENSE)。源码不公开，仅授权按原样使用 APK。

本项目按"原样"分发，不作任何明示或暗示的担保。
