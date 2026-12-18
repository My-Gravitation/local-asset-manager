<div align="center">
  <img src="https://github.com/user-attachments/assets/6d0b6e2b-ada3-481d-bd22-840d48efc66d" alt="Local Asset Manager Icon" width="88" />
  <h1>Local Asset Manager（本地素材图库）</h1>
  <p>
    <strong>本地优先（Local-First）的 Windows 桌面素材图库</strong><br/>
    直接索引现有硬盘目录 · 绝不搬运和锁定原文件 · 支持瀑布流、三栏拖拽归档、6 级评分、双内核/全景视频与随文件夹迁移
  </p>
  <p>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64%20%7C%20Android-0078D6?style=flat-square" alt="Windows x64 & Android" />
    <img src="https://img.shields.io/badge/Release-v0.33.20-2EA44F?style=flat-square" alt="Release v0.33.20" />
    <img src="https://img.shields.io/badge/Architecture-Local--First%20%C2%B7%20SQLite-4B5563?style=flat-square" alt="Local-First SQLite" />
    <img src="https://img.shields.io/badge/License-Proprietary%20(Personal%20Only)-B91C1C?style=flat-square" alt="Proprietary License" />
  </p>
  <p>
    <a href="https://github.com/My-Gravitation/local-asset-manager/releases/latest"><strong>📦 下载最新版安装程序（Windows v0.33.20 & Android v0.8.14）</strong></a>
    ·
    <a href="https://github.com/My-Gravitation/local-asset-manager/releases">查看全部版本发布说明</a>
    ·
    <a href="https://github.com/My-Gravitation/local-asset-manager/blob/main/LICENSE">许可协议</a>
  </p>
</div>

> [!CAUTION]
> **版权与使用限制声明（闭源专有软件 · 拟商业化发行）**
> `Copyright (c) 2026 My-Gravitation. All Rights Reserved.`
>
> 本软件（含安装包、文档、界面资源及相关内容）为**闭源专有软件（Not Open Source）**，版权所有者保留全部权利。目前仅允许个人用户免费下载官方发布的安装包用于**个人学习与个人非商业使用**。
> 未经版权所有者事先明确书面许可，**严禁任何个人、组织或第三方平台**：
> - 对本软件进行任何形式的**修改、二次开发、衍生创作或篡改**；
> - 对安装包或任何衍生版本进行**重新打包、镜像搬运、转售、收费或免费二次分发**；
> - **去除或隐藏**本软件与文档中的版权声明及许可提示；
> - 对二进制发行版进行**反向工程、反编译或反汇编**；
> - 将本软件用于**任何商业用途、盈利项目或托管服务**。
>
> 完整条款请阅读 [LICENSE](./LICENSE)。

---

## ✨ 为什么选择 Local Asset Manager

- **绝不搬运、不锁死原文件**：直接面向你硬盘中已有的文件夹建立可重建索引，保留原始目录层级；所有浏览、筛选、标签与评分过程对原素材保持**只读**。
- **三套组织维度相互独立**：真实**物理磁盘目录**、支持层级与“像相册一样多归属”的**虚拟素材文件夹**、支持树形嵌套与软删除回收站的**多维标签树**各自独立，互不打架。
- **随素材文件夹整夹迁移**：除 `<素材目录>/.lam-library/index.db` 外，标签、评分、虚拟分类与回收站会实时镜像写入 `<素材目录>/.media_meta/`。备份或换电脑时，只需拷贝素材根目录即可带走全部整理成果。
- **十万级规模依旧顺滑跟手**：基于独立线程 SQLite 索引与读写分离查图架构、**虚拟滚动网格**（仅渲染可见行附近几十个节点）、分批核对与两级缩略图缓存；打标、拖放与大库搜索并发时依旧毫秒级响应。

---

## 🖼️ 界面与功能预览

| 暗色自适应瀑布流工作台 | 空白橡皮筋框选与批量操作 |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/6e5a01f6-918a-4cce-8937-f9c80b17a494" alt="暗色瀑布流工作台" width="440" /> | <img src="https://github.com/user-attachments/assets/64dcc3ee-810b-4a5b-82e4-a52c34689d67" alt="空白框选与批量检查器" width="440" /> |
| **三栏沉浸式看图 & 右侧文件夹墙拖拽归档** | **Chromium / FFmpeg 双内核 & 360° 全景视频** |
| <img src="https://github.com/user-attachments/assets/231e1997-25e0-4e9c-978c-9a1829067415" alt="三栏看图与文件夹墙拖拽归类" width="440" /> | <img src="https://github.com/user-attachments/assets/8c10c445-9a31-4b67-b082-21fbee6cfc99" alt="双内核与 360 度全景视频播放" width="440" /> |

---

## 🚀 核心功能一览

| 模块 | 主要能力 |
| --- | --- |
| **多视图与敏捷检索** | 最短列**瀑布流**（横屏视频跨两列、竖屏视频 9:16 居中裁切）、**1:1 裁剪**、**1:1 适应**；底部 `88px–640px` 无级缩放滑块；关键词、文件类型、多标签（AND）、6 级最小评分与保存筛选条件。 |
| **三栏看图与快捷整理** | 同窗口看图器（不另开冗余窗口）：左栏混排缩略图瀑布条（移动图片后不强制回跳）、中央原图/播放舞台、右栏虚拟与磁盘文件夹墙，拖入即可完成虚拟归类或安全挪动磁盘原文件。 |
| **多格式与全景支持** | **图片**：主流格式原图自定义协议流式加载；<br>**视频**：支持 **Chromium** 原片直解与 **FFmpeg** 独立内核切换、倍速与拖拽定位，支持 **180° / 360° 等距柱状全景视频**（单目/左右/上下）拖拽环顾；<br>**压缩包漫画 & 设计稿**：原生只读提取 `ZIP / CBZ / RAR / CBR` 首图封面（数值自然排序）及 `PSD / PSB` 合成缩略图。 |
| **6 级星心评分 & 标签** | 顶栏、卡片、检查器、看图底栏全联动 `★ ★ ★ ★ ★ ♥`（1–5 星 + 第 6 级 ❤️ 最爱）；回车快速打标、逗号批量添加；删除标签先入回收站，恢复时连同关联与祖先一并还原。 |
| **安全文件操作 & 回收站** | 移动前预演清单确认、冲突永不静默覆盖（跳过或自动重命名）、跨盘复制大小校验后删源、支持撤销移动；**应用内素材回收站**支持查看大图与流式播视频，并可连同标签/评分一键还原；**重复检测**先尺寸预筛再分块 SHA-256。 |
| **多库切换 & 局域网协同** | 支持“一素材文件夹一独立库”，左上角下拉一键切库或原地新建；内置受控局域网 HTTP 同步服务，协同 **Android 配套客户端（v0.8.14）** 浏览目录、播放转码串流视频、看图展开文件夹墙拖拽整理、打分打标与管回收站。 |

---

## 📦 下载与快速开始

1. 前往 [**Releases 页面**](https://github.com/My-Gravitation/local-asset-manager/releases/latest) 下载 Windows x64 安装程序 `LocalAssetManager-0.33.20-setup.exe`（如使用手机端协同管理，请一并更新配套安卓安装包 `LocalAssetManager-0.8.14-trial.apk`），并在 PowerShell 核对页面提供的 **SHA-256** 校验值：
   ```powershell
   Get-FileHash .\LocalAssetManager-0.33.20-setup.exe -Algorithm SHA256
   ```
2. 运行安装向导（NSIS 非静默向导，支持自选安装路径；卸载程序会自动保留用户资料目录）。
3. 启动软件后选择你的素材文件夹即可完成建库与索引；若需手机局域网看视频与拖拽整理，请在桌面端升级至 `v0.33.20` 并开启局域网同步与同权控制。

> [!NOTE]
> 当前测试版安装程序尚未附带商业代码签名。如首次运行触发 Windows SmartScreen 拦截，请在确认 SHA-256 与发布页一致后点击 **「更多信息」 → 「仍要运行」**。

---

## ⌨️ 常用快捷键

| 快捷键 | 功能 | 作用域 |
| --- | --- | --- |
| `Space` / 双击 | 打开或关闭同窗口查看器 | 主网格 / 看图器 |
| `←` / `→` | 切换上一张 / 下一张素材 | 看图器 / 回收站大图 |
| `1`–`5` / `6` / `0` | 设为 1–5 星 / ❤️ 第 6 级最爱 / 清除评分 | 主网格 / 看图器 |
| `Ctrl + 滚轮` | 无级调整缩略图尺寸（或看图缩放大图） | 主网格 / 查看器侧栏 |
| `0` / `1` / `+` / `-` | 适应窗口 / 1:1 原始大小 / 放大 / 缩小 | 看图器 |
| `Ctrl + T` / `Ctrl + Shift + M` | 快速添加标签 / 加入素材文件夹 | 主网格 |
| `F2` / `Ctrl + F2` | 单项重命名 / 批量重命名 | 主网格 / 检查器 |
| `Ctrl + A` / `Delete` / `Esc` | 全选已加载项 / 移入回收站 / 分层取消或关闭 | 全局 |

---

## 💾 数据存放与备份原则

- `<素材目录>/.lam-library/index.db`：可重建的本地 SQLite 资产索引（删除后可重新扫描重建）。
- `<素材目录>/.media_meta/`：用户手写整理成果副本（标签树、评分、虚拟文件夹归属及 `trash/` 回收文件），自动与索引双向同步，扫描与监听自动跳过。
- **备份方法**：退出软件后，直接连同素材根目录下的 `.lam-library` 与 `.media_meta` 一起备份或拷贝至新设备，即可无损继承全部整理结果。

---

## 📜 版权与许可协议

`Copyright (c) 2026 My-Gravitation. All Rights Reserved.`

本项目**不开源**。仅允许个人用户免费下载官方发布的安装包及查看本仓库内容，用于个人学习与个人非商业用途；未经版权所有者事先书面许可，**严禁对代码、安装包、文档或界面资源进行任何形式的修改、二次开发、衍生创作、重新打包/镜像搬运、二次分发、去除署名、逆向工程/反编译以及任何商业使用**。完整条款见 [LICENSE](./LICENSE)。
