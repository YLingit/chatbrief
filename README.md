# ChatBrief 隐私政策 / Privacy Policy

生效日期 / Effective date · 2026-11-23
隐私说明版本 / Notice version · 2026-11

## 简体中文

### 处理范围与用途

ChatBrief 为您主动选定的 WhatsApp Web 群聊生成双语简报。您可以采集指定日期范围内的聊天，也可以自行导入归档。扩展处理消息、发送人标识、时间、引用、表情、图片、视频封面及您选择下载的媒体。它使用这些数据进行本地预览、可选翻译和 PNG、分页图片 ZIP 或 Markdown 导出。脱敏示例为内置虚构数据。

开发者没有接收聊天或媒体的服务器。扩展没有开发者后台、遥测、广告追踪或开发者账号登录。开发者无法在后台访问您的聊天、导出的文件或 API Key。

### 存放位置

全部聊天记录、图片与历史归档 100% 存储在您本机浏览器 IndexedDB 中，开发者服务器零留存。译文、视频封面和批注同样保存在本机。扩展设置、术语、标签、采集断点和隐私同意保存在本地 Chrome 扩展存储。API Key 默认保存在本次 Chrome 会话中。您明确选择保存时，扩展会在此 Chrome 配置的本地扩展存储中保留密钥。导出文件与简报不会包含配置里的 API Key。您下载图像、分页图片 ZIP 或 Markdown 时，文件写入您的设备。

### 您主动发起的第三方翻译

您主动点击「翻译」时，扩展会将待译文本、翻译所需的消息编号和匹配的术语，经 HTTPS 直接发往您配置的模型网关，并使用您的 API Key 鉴权。姓名、电话等若本来就在待译文本中，可能随文本一并发送。图片、视频、文件和完整归档留在本地。打开归档不会触发翻译。

您点击「测试连接」时，扩展只发送一条内置示例文本，用于验证所选网关和凭据。网关或其模型供应商可能依照自己的政策处理或保留请求。开发者不运营这些服务，也不会经由开发者的服务器转发请求。

### 权限

- `activeTab` 和 `scripting` 用于在您点击扩展后，于当前 WhatsApp Web 标签页显示采集界面并读取所选记录。
- `storage` 用于保存本机设置、术语、采集断点、密钥选项和隐私同意。`unlimitedStorage` 用于为本地 IndexedDB 的图片和大群归档提供存储容量。
- 可选站点权限仅在配置或测试网关时按所选站点向 Chrome 申请。当前版本的模型请求强制使用 HTTPS。

### 您的数据控制

您可以拒绝初次同意，或在「设置 → 隐私声明与数据清理」清空聊天、媒体、译文、设置、密钥和同意记录。清理同时尝试撤回已授予的可选网关权限。您也可在 Chrome 中管理站点权限，或单独删除归档。已下载的文件须由您在设备上处理。已经发送给模型服务的文本须按该服务的数据删除机制处理。

ChatBrief 在处理用户数据时遵守 Chrome Web Store 用户数据政策，包括 Limited Use 要求。扩展仅为所披露的简报用途处理这些数据。我们不会出售或将这些数据用于广告、信贷评估或后台人工审阅。 [Chrome Web Store Limited Use](https://developer.chrome.com/docs/webstore/program-policies/limited-use)

联系邮箱 · [2478475366@qq.com]

ChatBrief 是独立的第三方工具，与 WhatsApp 或 Meta Platforms, Inc. 无隶属或授权关系。

诊断信息由您主动复制或下载，仅含固定结构特征、选择器命中次数、脱敏路径与采集状态。分享由您决定。

## English

### Data and purpose

ChatBrief prepares bilingual briefings from WhatsApp Web chats you select. You can collect a selected date range or import an archive. ChatBrief handles messages, sender identifiers, timestamps, quotes, reactions, images, video covers and media you choose to save. It uses them for local previews, optional translation and PNG, zipped PNG pages and Markdown exports. The built-in sample is fictional.

The developer operates no collection server for chats or media and receives no chats, API keys or exported files. ChatBrief has no developer account system, telemetry or advertising trackers.

### Where data is stored

Chats, media, translations, annotations and archives are stored in IndexedDB in your Chrome profile. Local Chrome extension storage holds preferences, glossaries, labels, capture checkpoints and your privacy choice. Your API key stays in the current Chrome session by default. If you select the option to save it, it persists in this Chrome profile's local extension storage. The configured key is excluded from exported briefings. Files you download are saved to your device.

### Translation you start

When you click Translate, ChatBrief sends the text to translate, the message identifiers needed to associate translations, and matching glossary terms directly over HTTPS to the gateway you configure. Names or phone numbers included in the source text can travel with that text. Images, videos, files and full archives stay in the browser. Opening an archive does not start translation.

When you click Test connection, ChatBrief sends a built-in sample phrase to validate your chosen gateway and API key. Your gateway and its model providers may handle or retain requests under their own policies. The developer does not run those services or proxy these requests.

### Permissions

- `activeTab` and `scripting` let ChatBrief show its capture panel and read the selected records in your current WhatsApp Web tab after you click the extension.
- `storage` saves local settings and your privacy choice. `unlimitedStorage` supports local IndexedDB archives containing images and larger chat histories.
- Optional host access is requested for the specific gateway origin when you configure or test it. Model requests in this release use HTTPS.

Diagnostics are generated locally on request. They contain structural counts, a sanitized page location and capture timing or status. You choose whether to share the file.

### Your controls

You may decline the initial notice, delete individual archives, or use Settings → Privacy notice and data cleanup to erase local archives, media, translations, settings, keys and consent. Cleanup also attempts to revoke optional gateway grants. Chrome offers separate controls for site permissions. Manage already downloaded files on your device. Use your model provider's own deletion tools for data already sent to that service.

ChatBrief's use of user data adheres to the Chrome Web Store User Data Policy, including the Limited Use requirements. We use it for the disclosed briefing purpose. We do not sell that data or use it for advertising, creditworthiness or developer-side human review. [Chrome Web Store Limited Use](https://developer.chrome.com/docs/webstore/program-policies/limited-use)

Privacy contact · [2478475366@qq.co]

ChatBrief is an independent third-party tool and is not affiliated with or endorsed by WhatsApp or Meta Platforms, Inc.

模型服务商直接收取 API 费用，ChatBrief 不经手、不加价。Your model provider bills API usage directly. ChatBrief does not collect or mark up those fees.
