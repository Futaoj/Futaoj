<p align="center">
  <img src="./signal.gif" alt="Han Wang · Futaoj，暮色中的山间信号塔" width="100%">
</p>

<div align="center">

# 汪涵 · Han Wang

**Forward Deployed Engineer**

<p>
  <a href="#projects">开源项目</a>
  &nbsp;·&nbsp;
  <a href="#stack">技术栈</a>
  &nbsp;·&nbsp;
  <a href="#beyond-code">代码之外</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/zheznanohana/nekodrop/pulls?q=is%3Apr+author%3AFutaoj+is%3Amerged">NekoDrop 贡献记录 ↗</a>
</p>

</div>

> 专注于**全栈开发与物联网边缘协同**，同时探索**多智能体、RAG 知识库与本地大模型推理**。<br>
> 我享受与用户一起定位日常流程中最费力的那一步，快速写出原型，并将其稳定部署到真实设备上。

<br>

<a id="projects"></a>

## <img src="./assets/radio.png" width="24" align="absmiddle" alt=""> 开源项目

### [NekoDrop](https://github.com/zheznanohana/nekodrop) &nbsp;<sub><code>开源贡献</code> · Windows 跨设备互传</sub>

用笔记本自带无线网卡在 Windows 上收发 AirDrop 文件，同时保持 Wi-Fi 正常联网；同步支持安卓互传、华为分享、Quick Share 与 LocalSend 等协议。

- **架构重构**：参与 [Rust 后端重构 (#442)](https://github.com/zheznanohana/nekodrop/pull/442)，将核心服务、插件 SDK 与命令行工具解耦为独立模块
- **协议扩展**：为华为分享与 Quick Share 编写原生插件 ([查看 PR #466 ↗](https://github.com/zheznanohana/nekodrop/pull/466))
- **现场排障**：针对多网卡环境下「平板点击接受却提示对方取消发送」的问题，定位到连接建立时跨网卡选址不一致，统一三个传输通道使用协商地址并补齐分阶段日志 ([查看修复 #228 ↗](https://github.com/zheznanohana/nekodrop/pull/228))

`Rust` `C++` `Windows WLAN` `TCP / UDP` `GitHub Actions`

<!-- 暂时隐藏的项目卡片，需要展示时取消注释即可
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
-->

<br>

<a id="stack"></a>

## <img src="./assets/chip.png" width="24" align="absmiddle" alt=""> 技术栈

| 领域 | 技术与实践 |
| :--- | :--- |
| **系统与网络** | `Rust` `C++` `Windows 服务` `WLAN` `TCP / UDP` `CoAP` `局域网设备发现` |
| **全栈与移动端** | `Python` `Flask` `HTTP API` `WebSocket` `Kotlin` `Android` `Compose Multiplatform` `Material 3` `Ktor` |
| **物联网与边缘计算** | `IoT 设备接入` `边缘节点协同` `跨设备通信` `多端算力组网` |
| **智能体与知识库** | `多智能体协作` `RAG` `知识库检索` `本地大模型推理` |
| **工程工具** | `CLI 工具开发` `Git` `GitHub Actions` `Gradle` `自动化测试与故障诊断` |

<br>

<a id="beyond-code"></a>

## <img src="./assets/sunset.png" width="24" align="absmiddle" alt=""> 代码之外

- 曾在多项技术竞赛中获奖
- 喜欢折腾终端工具链，给手边的设备组网、共享算力
- 热衷 3D 打印，也喜欢拆解常用开源工具，弄清楚它们底层的运作方式
