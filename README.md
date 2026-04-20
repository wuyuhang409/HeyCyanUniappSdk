# HeyCyan BLE SDK 说明

面向 **uni-app App 端**（Android / iOS）的蓝牙眼镜类设备 SDK：扫描连接、厂商 BLE 指令、通知解析、传输模式与媒体列表下载等。小程序不在支持范围内。

## 引用方式

```js
import heyCyanManager, {
	buildVendorPacket,
	AI_PHOTO_QUALITY_DEFAULT,
	AI_PHOTO_QUALITY_LEVELS,
	AI_PHOTO_QUALITY_MIN,
	AI_PHOTO_QUALITY_MAX,
	Permissions
} from '@/sdk/index.js'
```

- **默认导出**：`heyCyanManager`（`HeyCyanManager` 单例）；亦可 `import { heyCyanManager } from '@/sdk/index.js'`，二者为同一实例。
- **`Permissions`**：独立对象，封装蓝牙 / 定位 / WiFi / 存储 / 电话等检测与 Android 运行时申请；`HeyCyanManager` 上同名方法多为对其委托，便于链式业务代码。
- **`protocol.js` 再导出**：`buildVendorPacket`、`AI_PHOTO_QUALITY_*`（其余组包函数请直接从 `./protocol.js` 按需 import）。

## 目录结构

| 文件 | 作用 |
|------|------|
| `index.js` | 主逻辑：`HeyCyanManager`、权限、扫描连接、写特征、0x73 等通知解析、传输与下载 |
| `protocol.js` | 服务/特征 UUID、opcode、`DEVICE_MODE_*`、CRC 组包与各 `build*` 指令 |
| `opusOggMuxer.js` | 语音助手 Opus 帧合并为 Ogg（供 `voiceAssistantWakeupAudio` 等使用） |

## 日志

- `heyCyanManager.setLogger(fn)`：`fn(message, args)`，接管内部调试输出。
- `setNotifyDebugOptions({ logAll, logUnhandled })`：控制通知调试日志粒度（全量帧 / 未归类帧）。
- 事件 **`debugLog`**：格式化后的文本（与控制台 `_debug` 同源）。

## 权限与环境

| 能力 | `HeyCyanManager` / `Permissions` |
|------|-------------------------------------|
| 蓝牙已开（轻量） | `checkBluetoothPoweredOn()` |
| 蓝牙适配器 + 权限 | `checkBluetoothReady()` |
| 定位（会触发系统弹窗，按 opts） | `checkLocationReady(opts)` |
| 仅 Android 探测定位授权 | `checkLocationPermissionStatus()` |
| WLAN 已开 | `checkWifiPoweredOn()` |
| WiFi 打开 + 模块初始化 | `checkWifiReady()` |
| 相册/存储相关 | `checkStoragePermissionStatus()`、`requestStoragePermission()` |
| 电话状态（可选） | `checkPhoneStatePermission()` |
| 汇总 | `getPermissionDiagnostics(opts)` |
| 批量申请 Android 运行时权限 | `requestAndroidRuntimePermissions(opts)`、`requestAndroidPermissionsByNames(permissions)` |

`startScan` 默认会先做定位 + 蓝牙校验，可通过 `skipPermissionCheck: true` 跳过（见源码 options）。

## BLE：扫描、连接、通信

| 功能 | 方法 |
|------|------|
| 开始扫描 | `startScan({ serviceDataKeys, timeout, skipPermissionCheck, ... })` |
| 停止扫描 | `stopScan()` |
| 连接 | `connect({ deviceId, deviceName, serviceData })`；无 `serviceData` 时可复用上次同 `deviceId` 的缓存 |
| 断开 | `disconnect()` |
| 上次设备 | `getLastConnectedDevice()`（`uni.setStorageSync` 持久化） |
| 开通知 | `enableNotify()` |
| 原始写入 | `writeRaw(payload, logContext)`，`payload` 为 `ArrayBuffer` 或数字数组 |
| 外设占用快照 | `isPeripheralFreeNow()`、`getDeviceBusySnapshot()`、`debugDeviceBusySnapshot()` |

## 设备信息与模式

| 功能 | 方法 | 说明 |
|------|------|------|
| 配对后初始化 | `initAfterPair(opts)` | 串行：同步时间 + 查电量 |
| 同步时间 | `syncTime(opts)` | 发包并依赖通知确认 |
| 电量 | `getBattery(opts)` | |
| 固件/版本 | `getVersion(opts)` | |
| 媒体数量 | `getMediaCount(opts)` | 依赖 `0x73` 解析 |
| 拍照 | `takePhoto(opts)` | |
| AI 拍照 | `takeAIPhoto(thumbnailQuality, opts)` 或 `takeAIPhoto(opts)` | 清晰度见 `AI_PHOTO_QUALITY_*` |
| 录像 / 停录 | `startVideo(opts)` / `stopVideo(opts)` | |
| 录音 / 停录 | `startAudio(opts)` / `stopAudio(opts)` | |
| 拍摄前就绪 | `ensureCaptureReady(opts)` | 业务侧防并发占用 |
| 佩戴检测开关 | `setWearingDetection(enabled, opts)` | 可选等待 `wearingDetectionAck` |
| 查询佩戴检测状态 | `getWearingDetectionState(opts)` | 发包查询，结果由通知更新 |
| 佩戴检测缓存快照 | `getWearingDetectionSnapshot()` | 仅读本地缓存，不发包 |
| 恢复出厂设置 | `factoryReset(opts)` | 可选等待 `modeConfirm` / `factoryResetConfirm` |
| 重启设备 | `restartDevice(opts)` | 可选等待 `modeConfirm` / `deviceRestartConfirm` |

## 语音助手与语音唤醒

| 功能 | 方法 |
|------|------|
| 准备会话 | `voiceAssistantPrepare(opts)`（`0x54` 等，与抓包流程一致） |
| 进入 / 退出助手 | `startVoiceAssistant(opts)` / `stopVoiceAssistant(opts)`（`0x48` 等） |
| 会话心跳 | `sendVoiceAssistantHeartbeatPacket`、`startVoiceAssistantHeartbeatLoop` / `stopVoiceAssistantHeartbeatLoop` |
| 合并会话 | `startVoiceAssistantSession`、`attachVoiceAssistantChannelFromDevice` 等（见源码） |
| 调试 | `sendVoiceAssistantDebugRelay0100`、`sendVoiceWakeup` |
| 眼镜语音唤醒开关 | `setVoiceWakeupFeature(enabled, opts)`；状态来自 `0x44` Notify → `getVoiceWakeupFeatureSnapshot()` |

**音频合并与导出**

- `setVoiceAssistantAudioOptions({ enabled, idleMs, stripLeadingPerPacket, samplesPerPacket, inputSampleRate, ... })`
- `flushVoiceAssistantAudio()`
- `setVoiceStreamMergeOptions` / `flushVoiceStreamMerge`（`0x59` 通用流合并）

监听重点事件：**`voiceAssistantWakeupAudio`**（`phase`: `wakeup` | `opusFrame` | `tail` | `complete` | `error`）、**`aiSpeakState`**、**`voiceAssistantEnded`**、**`voiceWakeupFeatureState`** 等（见下节）。

`voiceAssistantWakeupAudio` 常见 payload（以 `sdk/index.js` 实际 `emit` 为准）：

- `phase: 'wakeup'`：`{ phase, reason, raw?, ts }`（会话开始）
- `phase: 'opusFrame'`：`{ phase, frame: Uint8Array, packetIndex, ts }`（逐帧 Opus）
- `phase: 'tail'`：`{ phase, raw, ts }`（设备尾包提示）
- `phase: 'complete'`：`{ phase, ogg: ArrayBuffer, opusPacketCount, totalBytes, raw, ts }`（合并完成）
- `phase: 'error'`：`{ phase, err, opusPacketCount, totalBytes, ts }`（Ogg 封装失败）

## 传输模式与媒体文件

| 功能 | 方法 |
|------|------|
| 进入传输 / 兼容入口 | `enterTransferMode`、`enterTransferModeCompat`、`enterTransferModeForFileSync` |
| 完整开热点流程 | `openTransferModeHotspotFullSequence(opts)` |
| 热点 SSID/密码解析 | 成功时 **`transferHotspot`**；失败 **`transferHotspotParseFailed`** |
| 查设备 WiFi IP | `requestDeviceIp`、`waitForDeviceIp` |
| 传输心跳 / 停传 | `sendTransferModeHeartbeat`、`stopTransferMode`、`resetP2P`、`enterTransfer` |
| 一键同步流程 | `syncData(opts)` | 媒体数量 + 开 WiFi + 等 IP 等（串行组合，见实现） |
| 拉列表 | `fetchMediaList(opts)` | HTTP，带重试 |
| 沙盒目录名 | `getSyncedMediaDirectory()` | 默认 `'_doc/uniapp_save'`（与 `uni.saveFile` 工作目录一致） |
| 列出已同步文件 | `listSyncedMediaFiles()` |
| 下载单个/批量 | `downloadMediaFile`、`downloadMediaFiles` |

**常量**：`HEY_CYAN_SYNC_MEDIA_SUBDIR`（`'hey_cyan_sync'`，历史/子目录命名参考；当前统一落盘逻辑以 `getSyncedMediaDirectory()` 为准）。

## 事件一览（`on` / `off`）

> 建议按“业务语义”监听事件，不必关心底层协议细节；除非你在做抓包联调。

| 事件名 | 含义（摘要） |
|--------|----------------|
| `deviceFound` | 扫描过程中发现设备（可用于设备列表展示） |
| `scanStart` / `scanStop` | 扫描状态变化（开始/停止） |
| `connected` / `disconnected` | 设备连接状态变化（已连接/已断开） |
| `error` | SDK 运行错误或操作失败（建议统一弹窗/Toast） |
| `debugLog` | SDK 调试日志文本（用于开发联调） |
| `syncTimeConfirm` | 同步时间结果回执 |
| `battery` | 电量与充电状态更新 |
| `versionInfo` | 设备固件/版本信息回传 |
| `mediaUpdate` | 媒体数量更新（拍照/录像/录音数量变化） |
| `mediaUpdateFrom41` | 媒体数量更新（兼容来源事件，可与 `mediaUpdate` 一起监听） |
| `transferHotspot` / `transferHotspotParseFailed` | 传输热点信息（成功解析/解析失败） |
| `transferHotspotSequenceComplete` | 一键开热点流程完成 |
| `deviceIp` | 设备上报的 WiFi IP 地址 |
| `modeConfirm` | 设备模式切换确认（如传输模式、重启、恢复出厂） |
| `transferError` | 传输模式相关错误码 |
| `photoTaken` / `photoChunk` | 拍照完成与缩略图分片数据 |
| `rawNotify` | 原始通知透传（仅调试建议使用） |
| `aiRecognize` / `micStart` / `voiceSessionActive` | 语音识别流程状态提示 |
| `voiceAssistantWakeupAudio` | 语音助手音频事件（wakeup/帧流/尾包/完成/错误） |
| `voiceAssistantEnded` | 语音助手会话结束 |
| `aiSpeak` / `aiSpeakState` | AI 播报状态变化 |
| `voiceWakeup` / `voiceWakeupStage` / `voiceWakeupFeatureState` | 语音唤醒流程事件与开关状态 |
| `heartbeat45` / `voiceHeartbeat` | 心跳相关事件（常用于链路保活观测） |
| `streamData59` / `voiceStreamMerged` | 语音流数据（原始分包/空闲后合并） |
| `voiceSession54` / `voiceInput` | 语音会话输入相关事件 |
| `memoryLow` / `volume` / `otaProgress` / `unbind` / `speakPause` / `recordFrame` | 其它设备状态事件 |

具体 payload 字段以 **`sdk/index.js`** 中 `this.emit` 为准。

## 任务示例：调用与回调参数

> 下面示例按常见任务拆分，展示“如何调用”和“事件回调参数长什么样”。
> 建议在页面销毁时用 `off(event, handler)` 清理监听，避免重复绑定。

### 1) 扫描设备

```js
import heyCyanManager from '@/sdk/index.js'

const onScanStart = () => {
	console.log('[scanStart] 扫描开始')
}

const onDeviceFound = (device) => {
	// device 来自 uni.onBluetoothDeviceFound 回调对象
	// 常见字段：device.deviceId / device.name / device.RSSI / device.serviceData
	console.log('[deviceFound]', device.deviceId, device.name, device.RSSI)
}

const onScanStop = () => {
	console.log('[scanStop] 扫描结束')
}

const onError = (err) => {
	// 常见：{ message, reason?, errCode?, errMsg? }
	console.log('[error]', err)
}

heyCyanManager
	.on('scanStart', onScanStart)
	.on('deviceFound', onDeviceFound)
	.on('scanStop', onScanStop)
	.on('error', onError)

await heyCyanManager.startScan({
	timeout: 8000,
	skipPermissionCheck: false
})
```

### 2) 连接设备并开启通知

```js
import heyCyanManager from '@/sdk/index.js'

const onConnected = (info) => {
	// { deviceId, deviceName, services }
	console.log('[connected]', info.deviceId, info.deviceName, info.services)
}

const onDisconnected = (info) => {
	// { deviceId, deviceName }
	console.log('[disconnected]', info)
}

heyCyanManager.on('connected', onConnected).on('disconnected', onDisconnected)

await heyCyanManager.connect({ deviceId, deviceName })
await heyCyanManager.enableNotify()
```

### 3) 查询媒体数量（监听数量变化）

```js
import heyCyanManager from '@/sdk/index.js'

const onMediaUpdate = (data) => {
	// 推荐直接打印确认字段，以 sdk/index.js emit 为准
	// 常见可见：photo/video/audio/total 等数量信息（随固件可能有差异）
	console.log('[mediaUpdate]', data)
}

const onMediaUpdateFrom41 = (data) => {
	// 兼容来源事件；业务侧可与 mediaUpdate 一起监听
	console.log('[mediaUpdateFrom41]', data)
}

heyCyanManager.on('mediaUpdate', onMediaUpdate).on('mediaUpdateFrom41', onMediaUpdateFrom41)

await heyCyanManager.getMediaCount()
```

### 4) 语音识别与语音助手音频

```js
import heyCyanManager from '@/sdk/index.js'

heyCyanManager.on('aiRecognize', (e) => {
	// { raw }
	console.log('[aiRecognize]', e)
})

heyCyanManager.on('micStart', (e) => {
	// { raw }
	console.log('[micStart]', e)
})

heyCyanManager.on('voiceSessionActive', (e) => {
	// { raw }
	console.log('[voiceSessionActive]', e)
})

heyCyanManager.on('voiceAssistantWakeupAudio', (e) => {
	// phase:
	// - wakeup  => { phase, reason, raw?, ts }
	// - opusFrame => { phase, frame: Uint8Array, packetIndex, ts }
	// - tail => { phase, raw, ts }
	// - complete => { phase, ogg: ArrayBuffer, opusPacketCount, totalBytes, raw, ts }
	// - error => { phase, err, opusPacketCount, totalBytes, ts }
	console.log('[voiceAssistantWakeupAudio]', e.phase, e)
})

await heyCyanManager.voiceAssistantPrepare()
await heyCyanManager.startVoiceAssistant()
```

### 5) 传输模式与设备 IP

```js
import heyCyanManager from '@/sdk/index.js'

heyCyanManager.on('transferHotspot', (hotspot) => {
	// { ssid, password }
	console.log('[transferHotspot]', hotspot)
})

heyCyanManager.on('deviceIp', (info) => {
	// { ip }
	console.log('[deviceIp]', info.ip)
})

heyCyanManager.on('transferError', (e) => {
	// { code }
	console.log('[transferError]', e.code)
})

await heyCyanManager.openTransferModeHotspotFullSequence()
const { ip } = await heyCyanManager.waitForDeviceIp()
console.log('设备IP=', ip)
```

## 全量方法速查（每个方法都有示例）

> 本节覆盖 `HeyCyanManager` 全部公开方法；示例以“可直接调用”为目标，参数按业务自行调整。

### A. 事件监听（`on` / `off`，继承自 EventBus）

```js
import heyCyanManager from '@/sdk/index.js'

const onError = (err) => {
	// err 常见字段：message / reason / errCode / errMsg
	console.log('[error]', err)
}

heyCyanManager.on('error', onError)
// ...业务结束后记得解绑
heyCyanManager.off('error', onError)
// 或清空某事件全部监听
heyCyanManager.off('error')
```

### B. 日志与调试

```js
import heyCyanManager from '@/sdk/index.js'

heyCyanManager.setLogger((message, ...args) => {
	console.log('[SDK]', message, ...args)
})

heyCyanManager.setNotifyDebugOptions({
	logAll: false,
	logUnhandled: true
})

// 原始写入（自定义协议调试）
await heyCyanManager.writeRaw([0x43, 0x00, 0x00], { button: '调试写包' })
```

### C. 权限与环境检查

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.checkBluetoothReady()
await heyCyanManager.checkBluetoothPoweredOn()
await heyCyanManager.checkLocationReady({ request: true })
await heyCyanManager.checkLocationPermissionStatus()
await heyCyanManager.checkWifiPoweredOn()
await heyCyanManager.checkWifiReady()
await heyCyanManager.checkStoragePermissionStatus()
await heyCyanManager.checkPhoneStatePermission()
await heyCyanManager.getPermissionDiagnostics({ includePhone: true })
await heyCyanManager.requestAndroidRuntimePermissions({ includePhone: true })
await heyCyanManager.requestAndroidPermissionsByNames([
	'android.permission.BLUETOOTH_SCAN',
	'android.permission.BLUETOOTH_CONNECT'
])
await heyCyanManager.requestStoragePermission()
```

### D. 扫描、连接、通知

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.startScan({ timeout: 8000 })
await heyCyanManager.stopScan()

await heyCyanManager.connect({ deviceId, deviceName })
await heyCyanManager.enableNotify()
await heyCyanManager.disconnect()

const last = heyCyanManager.getLastConnectedDevice()
console.log('lastDevice=', last)
```

### E. 设备状态与基础能力

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.syncTime()
await heyCyanManager.getBattery()
await heyCyanManager.getVersion()
await heyCyanManager.getMediaCount()
await heyCyanManager.initAfterPair()

const free = heyCyanManager.isPeripheralFreeNow()
const busy = heyCyanManager.getDeviceBusySnapshot()
const busyText = heyCyanManager.debugDeviceBusySnapshot()
console.log(free, busy, busyText)
```

### F. 拍照、录像、录音

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.ensureCaptureReady()
await heyCyanManager.takePhoto()
await heyCyanManager.takeAIPhoto() // 或 takeAIPhoto(3)
await heyCyanManager.startVideo()
await heyCyanManager.stopVideo()
await heyCyanManager.startAudio()
await heyCyanManager.stopAudio()
```

### G. 语音助手、唤醒与音频流

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.voiceAssistantPrepare()
await heyCyanManager.startVoiceAssistant()
await heyCyanManager.stopVoiceAssistant()

await heyCyanManager.setVoiceWakeupFeature(true)
const wakeupFeature = heyCyanManager.getVoiceWakeupFeatureSnapshot()
console.log('voiceWakeupFeature=', wakeupFeature)

await heyCyanManager.attachVoiceAssistantChannelFromDevice({
	sendPrepare: true,
	startHeartbeat: true
})
await heyCyanManager.sendVoiceAssistantDebugRelay0100()
await heyCyanManager.sendVoiceWakeup()
await heyCyanManager.sendVoiceAssistantHeartbeatPacket()
await heyCyanManager.startVoiceAssistantSession({ startHeartbeat: true })

heyCyanManager.startVoiceAssistantHeartbeatLoop({ intervalMs: 3000 })
heyCyanManager.stopVoiceAssistantHeartbeatLoop()

heyCyanManager.setVoiceAssistantAudioOptions({
	enabled: true,
	idleMs: 220,
	stripLeadingPerPacket: 0,
	samplesPerPacket: 960,
	inputSampleRate: 16000
})
heyCyanManager.flushVoiceAssistantAudio()

heyCyanManager.setVoiceStreamMergeOptions({ enabled: true, idleMs: 240 })
heyCyanManager.flushVoiceStreamMerge()
```

### H. 传输模式、热点与 IP

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.enterTransferMode()
await heyCyanManager.enterTransferModeCompat()
await heyCyanManager.sendTransferModeHeartbeat()
await heyCyanManager.enterTransferModeForFileSync({
	sendHeartbeat: true,
	withCompatFallback: true
})
await heyCyanManager.enterTransfer() // 与 enterTransferMode 同类入口
await heyCyanManager.stopTransferMode({ waitConfirm: true })
await heyCyanManager.resetP2P()

await heyCyanManager.requestDeviceIp()
const ipRes = await heyCyanManager.waitForDeviceIp({ maxRetries: 8 })
console.log('deviceIp=', ipRes)

await heyCyanManager.openTransferModeHotspotFullSequence({
	compactLog: true,
	onComplete: (result) => console.log('hotspot sequence done:', result)
})
```

### I. 佩戴检测、重启与恢复出厂

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.setWearingDetection(true, { waitAck: true })
await heyCyanManager.getWearingDetectionState()
const wearing = heyCyanManager.getWearingDetectionSnapshot()
console.log('wearing=', wearing)

await heyCyanManager.restartDevice({ waitConfirm: true })
await heyCyanManager.factoryReset({ waitConfirm: true })
```

### J. 媒体同步与下载

```js
import heyCyanManager from '@/sdk/index.js'

await heyCyanManager.syncData({
	onStep: (s) => console.log('[syncData step]', s)
})

const mediaList = await heyCyanManager.fetchMediaList({ retries: 3 })
console.log('mediaList=', mediaList)

const dir = heyCyanManager.getSyncedMediaDirectory()
console.log('saveDir=', dir)

const localFiles = await heyCyanManager.listSyncedMediaFiles()
console.log('localFiles=', localFiles)

const one = await heyCyanManager.downloadMediaFile({
	url: 'http://192.168.1.1/DCIM/xxx.jpg',
	filename: 'xxx.jpg',
	save: true
})
console.log('downloadOne=', one)

const batch = await heyCyanManager.downloadMediaFiles({
	files: [
		{ url: 'http://192.168.1.1/DCIM/a.jpg', filename: 'a.jpg' },
		{ url: 'http://192.168.1.1/DCIM/b.mp4', filename: 'b.mp4' }
	],
	save: true,
	onProgress: (p) => {
		// p 常见字段：index / total / progress / file / message
		console.log('[downloadBatch progress]', p)
	}
})
console.log('downloadBatch=', batch)
```

## 协议扩展与调试

自定义 opcode 可组包后写入：

```js
import heyCyanManager, { buildVendorPacket } from '@/sdk/index.js'

await heyCyanManager.writeRaw(
	buildVendorPacket(0x??, [/* payload 字节 */]),
	{ button: '自定义' }
)
```

`protocol.js` 中还导出 **`SERVICE_DE5BF728`**、**`CHAR_WRITE_F72A`**、**`CHAR_NOTIFY_F729`** 及各类 **`build*`**，可与抓包对照。

## 已知限制与待补

- 部分 **`0x73` 子类型**、硬件侧语音唤醒细分事件：仍以实机通知与日志为准，文档不逐字节保证与所有固件一致。

更细的语音助手包序、**`0x54` / `0x48` / `0x73`** 说明见 **`protocol.js` 顶部注释**与 **`index.js` 文件头注释**。
