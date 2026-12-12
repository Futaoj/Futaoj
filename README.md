![Han Wang · Futaoj，暮色中的山间信号塔](./signal.gif)

<h1 align="center">汪涵 · Han Wang</h1>
<p align="center">
  <strong>职业方向 · Forward Deployed Engineer</strong><br>
  <a href="#projects">开源项目</a>　·　<a href="#stack">技术栈</a>　·　<a href="https://github.com/zheznanohana/nekodrop/pulls?q=is%3Apr+author%3AFutaoj+is%3Amerged">NekoDrop 贡献记录 ↗</a>
</p>

我专注于**全栈开发与物联网边缘协同**，也在探索**多智能体、RAG 知识库和本地大模型推理**。我想做的工作，是和用户一起找出日常流程中最费力的那一步，写出原型，再把它部署到他们实际使用的设备上。

<a id="projects"></a>

## <img src="./assets/radio.png" width="28" alt=""> 开源项目

### [NekoDrop](https://github.com/zheznanohana/nekodrop)　<sub>开源贡献 · Windows 跨设备互传</sub>

用笔记本自带的无线网卡，在 Windows 上收发 AirDrop 文件，同时保持 Wi-Fi 上网。项目还支持安卓互传、华为分享、Quick Share 和 LocalSend 等协议。

我参与了 [Rust 后端重构](https://github.com/zheznanohana/nekodrop/pull/442)，将核心服务、插件 SDK 和命令行工具拆成独立模块，并为 [华为分享与 Quick Share 编写原生插件](https://github.com/zheznanohana/nekodrop/pull/466)。

> **一次现场排障**　平板明明收到了文件邀请，点「接受」却显示「对方取消发送」。我发现，多网卡电脑建立连接时可能用上另一个 IP，于是让三个传输通道都使用协商时选定的地址，并补上分阶段日志。[查看修复 #228 ↗](https://github.com/zheznanohana/nekodrop/pull/228)

`Rust`　`C++`　`Windows WLAN`　`TCP / UDP`　`GitHub Actions`

<table>
<tr>
<td width="50%" valign="top">

#### <a href="https://github.com/Futaoj/lark_wechat_sync">Lark WeChat Sync ↗</a>

**飞书与企业微信之间的消息桥**

双向转发文字、图片和文件。接入微信插件后，也能在个人微信里收到飞书消息。

`Python` `Flask` `WebSocket`

</td>
<td width="50%" valign="top">

#### <a href="https://github.com/Futaoj/Rsser">Rsser ↗</a>

**Android RSS 阅读器**

把订阅管理放到阅读入口旁边，选好信息源就能回到文章列表。[看看阅读界面 ↗](https://github.com/Futaoj/Rsser#运行截图)

`Kotlin` `Compose` `Ktor`

</td>
</tr>
</table>

<a id="stack"></a>

## <img src="./assets/chip.png" width="28" alt=""> 技术栈

| 领域 | 技术与实践 |
| :--- | :--- |
| 全栈与移动端 | Python · Flask · HTTP API · WebSocket · Kotlin · Android · Compose Multiplatform · Material 3 · Ktor |
| 系统与网络 | Rust · C++ · Windows 服务 · WLAN · TCP / UDP · CoAP · 局域网设备发现 |
| 物联网与边缘计算 | IoT 设备接入 · 边缘节点协同 · 跨设备通信 · 多端算力组网 |
| 智能体与知识库 | 多智能体协作 · 检索增强生成（RAG）· 知识库检索 · 本地大模型推理 |
| 工程工具 | CLI 工具开发 · Git · GitHub Actions · Gradle · 自动化测试与故障诊断 |

## <img src="./assets/sunset.png" width="28" alt=""> 代码之外

我曾在多项竞赛中获奖。平时喜欢折腾终端工具链，给手边的设备组网、共享算力，也喜欢玩 3D 打印。我也喜欢拆解常用的开源工具，看看它们是怎么工作的。
