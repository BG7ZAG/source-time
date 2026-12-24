# 源时 (SourceTime)

<p align="center">
  <a href="https://url.cloud.huawei.com/D0D1qLBUbK">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="vitepress/public/badges/appgallery-badge-dark.png">
      <img src="vitepress/public/badges/appgallery-badge-light.png" alt="在华为应用市场下载源时" height="56">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://bg7zag.github.io/source-time/">在线文档</a>
  &nbsp;·&nbsp;
  <a href="https://url.cloud.huawei.com/D0D1qLBUbK">华为应用市场</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/BG7ZAG/source-time">源码仓库</a>
  &nbsp;·&nbsp;
  <a href="https://gitcode.com/BG7ZAG/source-time">国内镜像</a>
</p>

鸿蒙 TOTP 动态口令工具｜本地离线优先｜WebDAV 端到端加密同步

**源** = 开源、数据本源｜**时** = 基于时间 TOTP 算法

源时是一款**纯本地优先、完全开源**、基于 HarmonyOS NEXT 原生开发的 TOTP 二因素身份验证器。核心能力包括 **TOTP 验证码管理**、**WebDAV 端到端加密同步**，以及**本机加密备份与恢复**。除用户主动配置的 WebDAV 备份外不进行网络通信，不上传第三方云端、不建立用户账号体系，所有凭据由用户自主掌控。

---

## 项目特色

- **离线优先 · 本地运算**
  查看、新增、删除验证码，修改加密密钥、复制验证码，全部无需联网，断网也能正常使用；WebDAV 仅作为同步与备份能力。

- **全程加密 · 明文备份显式可选**
  TOTP Secret 本地一律经用户密钥加密后存储；WebDAV 同步与加密备份只上传/保存密文。只有用户在「备份到本机（无加密）」中显式选择时才会生成明文 JSON，界面会明确提示风险。

- **用户掌控加密密钥**
  应用不内置固定主密钥，密钥由用户手动输入或一键随机生成（256-bit），生成后支持一键复制，可随时修改。

- **WebDAV 私有云同步**
  支持用户自建 WebDAV 服务器备份，**同步文件先加密再上传**，服务端永远只看到密文（云端文件名形如 `sourcetime-20261014-154512.enc`，每次推送生成一份带时间的快照，不覆盖历史）。

- **本机备份与恢复**
  备份可保存到设备任意位置：加密备份与 WebDAV 推送使用**同一份密文**，也可显式导出明文 JSON。恢复时自动识别两种格式，导入前展示口令预览并二次确认，避免误覆盖。

- **完全开源 · 透明可信**
  代码完全开源、无暗门、无统计、无埋点，安全可审计，拒绝闭源黑盒。

- **轻量简洁 · 原生鸿蒙**
  基于 HarmonyOS NEXT 原生开发（ArkTS / ArkUI），极简卡片式首页，体积小、功耗低，适配手机、平板、折叠屏设备。

---

## 核心功能

- ✅ 扫码录入（解析 `otpauth://totp/...` 二维码，确认后保存）
- ✅ 手动录入（发行方、账号、密钥、算法、位数、周期）
- ✅ 标准 TOTP 动态口令生成（RFC 6238，兼容全网 2FA 服务）
- ✅ 支持 SHA1 / SHA256 / SHA512，6 位 / 8 位，默认周期 30 秒
- ✅ 实时倒计时，点击验证码即复制，长按 / 左滑 / 菜单删除
- ✅ 本地加密单文件存储（`totp.db.enc`）
- ✅ 用户加密密钥：手动输入、随机生成、一键复制、修改
- ✅ 首次启动隐私政策弹窗，同意后方可进入（政策版本升级会重新征询）
- ✅ PIN 应用锁：进入后台自动上锁，输满 6 位正确 PIN 自动解锁
- ✅ WebDAV 配置、测试连接、手动 Push / Pull（同步目录自动逐级创建；已配置时连接表单默认折叠）
- ✅ 新增 / 删除后自动 Push，启动时自动 Pull（可关闭）
- ✅ 本机备份：加密（与 WebDAV 推送使用同一份密文）/ 无加密（明文 JSON，需显式选择）
- ✅ 本机恢复：自动识别加密与明文备份，预览口令并确认后导入
- ✅ 备份文件命名带时间戳（`sourcetime-YYYYMMDD-HHMMSS.enc` / `.json`）
- ✅ 同步队列防并发竞争，冲突策略 Last Write Wins
- ✅ 运行日志页：本机诊断记录，密钥与口令等敏感字段落盘前统一脱敏
- ✅ 离线可用，无常驻后台、无隐私上传

暂不实现：HOTP、密码管理、用户账号体系、自建云服务、分类标签、多文件同步、多版本历史、自动合并冲突、浏览器插件。

---

## 安全设计理念

市面上多数验证器要么强制厂商云同步、要么明文备份、要么闭源无法审计。

**源时 坚持三条安全原则：**

1. **本地为本**：原始凭据只存在用户本机，云端仅存加密副本；本地数据永远是第一优先级，同步失败绝不回滚本地操作
2. **自主可控**：同步服务器由用户自己搭建、自己管理
3. **默认全程密文**：加密备份、传输与存储全程加密；明文备份仅在用户显式选择「备份到本机（无加密）」时生成

**加密方案：**

```text
用户输入字符串 / 系统安全随机数（256-bit）
        ↓
PBKDF2-HMAC-SHA256（随机 16 Bytes Salt）
        ↓
AES-256-GCM（随机 IV，校验 Authentication Tag）
        ↓
加密单文件 totp.db.enc
```

强制安全要求：使用系统安全随机数、随机 Salt、随机 Nonce/IV、必须验证 Authentication Tag；禁止 ECB、无认证的 CBC、自行设计密码学算法、内置默认加密密钥、明文写入文件/Preferences/日志、明文上传 WebDAV。应用不会自动生成明文备份；「备份到本机（无加密）」必须由用户主动选择，界面会提示文件保管风险。

> 源时不会保存明文加密密钥，也不提供服务器端找回功能。若忘记或丢失密钥，已加密数据可能无法恢复，请务必妥善备份。

---

## 首次启动流程

```text
启动应用
   ↓
隐私政策弹窗（不同意 → 退出；同意并继续）
   ↓
加密密钥初始化（保护你的数据：输入 / 生成 / 复制密钥）
   ↓
首页（验证码列表）
```

隐私政策确认与加密密钥初始化是首次使用流程的一部分，不得绕过；隐私政策版本重大升级时会重新要求确认。

---

## 技术栈

| 项目 | 决策 |
| --- | --- |
| 平台 | HarmonyOS NEXT（手机 / 平板 / 2in1） |
| 开发语言 | ArkTS / ArkUI |
| TOTP | RFC 6238 |
| Hash | SHA1 / SHA256 / SHA512 |
| OTP 位数 | 6 / 8 |
| 默认周期 | 30 秒 |
| 加密 | AES-256-GCM |
| KDF | PBKDF2-HMAC-SHA256 |
| 随机密钥 | 256-bit |
| 本地格式 | 加密 JSON 单文件 `totp.db.enc` |
| 备份格式 | 加密快照 `sourcetime-<时间>.enc`；明文备份 `sourcetime-<时间>.json`（用户显式导出） |
| WebDAV | GET / PUT / PROPFIND |
| 同步模式 | Offline First |
| 冲突策略 | Last Write Wins |
| 密钥保管 | Asset Store Kit（DEVICE_UNLOCKED 档）+ 可选 PIN 应用锁 |
| 传输 | WebDAV 默认强制 https，明文 http 需用户在设置中显式开启 |
| 发布构建 | 代码混淆（顶层名 + 文件名；属性名混淆关闭以保持既有密文兼容） |
| 文档站 | VitePress + GitHub Pages |
| 发布渠道 | 华为应用市场（正式）；源码侧载（开发调试） |
| 开源协议 | MITNC-1.0（MIT + NO CLAUDE，见 `LICENSE`） |

架构分层：

```text
Page → ViewModel → Service → Storage / Crypto / WebDAV
```

页面不直接访问文件、Crypto API、WebDAV 与 TOTP 核心算法。

---

## 项目目录

```text
entry/src/main/ets/
├── pages/            HomePage / ScanPage / SettingsPage / SecurityPage / WebDavPage / PrivacyPolicyPage / AboutPage / LogPage
├── components/       AuroraBackground / TotpCard / AddTotpSheet / LocalBackupPreviewDialog / BackupPickerDialog / RenameDialog / PinLockOverlay / PrivacyDialog / EmptyState / HomeSearchField
├── viewmodel/        HomeViewModel / AddTotpViewModel
├── service/          TotpService / OtpParser / CryptoService / StorageService / LocalBackupService / SettingsService / SyncService / WebDavService / KeyStoreService / PinService / ClipboardService / LogStore
├── repository/       LocalRepository（本地加密文件读写）
├── model/            TotpItem / DatabaseModel / LocalBackup / WebDavConfig / SettingsModel / SyncModel / LogEntry / RemoteBackup
├── constants/        AppConstants / CryptoConstants / SyncConstants / LayoutConstants
├── theme/            GlassStyle（冰晶视觉：颜色、阴影、渐变与倒计时状态）
├── types/            Result / Errors（统一的 success + code + message 返回约定）
├── utils/            AppInfoUtils / Base32Utils / TimeUtils / UUIDUtils / Logger / Sanitizer / ColorUtils / UiText / AppContextHolder / DeviceAdapter
├── entryability/         EntryAbility（窗口与安全区、冷启动自动同步、前后台上锁）
└── entrybackupability/   EntryBackupAbility（系统备份恢复入口，当前已在配置中关闭）

.github/workflows/    GitHub Actions（文档站构建与 GitHub Pages 发布）
vitepress/            在线文档站（VitePress，中英双语）
```

---

## 下载安装

- **华为应用市场（推荐）**：&nbsp;<a href="https://url.cloud.huawei.com/D0D1qLBUbK"><picture><source media="(prefers-color-scheme: dark)" srcset="vitepress/public/badges/appgallery-badge-dark.png"><img src="vitepress/public/badges/appgallery-badge-light.png" alt="在华为应用市场下载源时" height="36" align="middle"></picture></a>
- **鸿蒙原生侧载**：自行构建 `entry-default-signed.hap` 后安装

华为应用市场是正式发布渠道，版本更新与更新日志以应用市场为准；本仓库不额外提供 Release 安装包。

---

## 在线文档

文档站：<https://bg7zag.github.io/source-time/>

包含快速开始、功能说明、WebDAV 同步、安全设计、架构与常见问题，支持中英文切换。

本地预览：

```bash
cd vitepress
npm install
npm run dev
```

文档站由 GitHub Actions 自动构建并发布到 GitHub Pages（推送 `main` 分支触发）。

---

## 使用场景

- 网站、后台、服务器、Git 平台、社交账号 2FA 二次验证
- 追求透明、安全、自主可控的用户
- 需要多设备同步，但不想把密钥交给第三方云厂商的用户
- 需要把加密备份保存到本机或自有存储，并随时安全恢复的用户

---

## 开源协议

本项目基于 MITNC-1.0 协议开放，欢迎学习、使用、提交 PR、Issue。
使用、二次分发请遵守开源协议，保留项目版权与许可声明。

---

## 致谢

如果项目对你有帮助，欢迎 Star、Fork、支持作者持续维护！

- 在线文档：<https://bg7zag.github.io/source-time/>
- 源码仓库：<https://github.com/BG7ZAG/source-time>
- 国内镜像：<https://gitcode.com/BG7ZAG/source-time>
- 华为应用市场：&nbsp;<a href="https://url.cloud.huawei.com/D0D1qLBUbK"><picture><source media="(prefers-color-scheme: dark)" srcset="vitepress/public/badges/appgallery-badge-dark.png"><img src="vitepress/public/badges/appgallery-badge-light.png" alt="在华为应用市场下载源时" height="36" align="middle"></picture></a>
