<p align="right">
  <a href="#english">English</a> · <a href="#中文">简体中文</a> · <a href="#日本語">日本語</a>
</p>

<h1 align="center">dropage-deploy</h1>

<p align="center"><strong>From your AI agent to the web.</strong></p>
<p align="center">HTML · Static Websites · Shareable Links · QR Codes</p>
<p align="center">
  <a href="https://dropage.online"><strong>Website</strong></a> ·
  <a href="https://dropage.online/status">Service Status</a> ·
  <a href="https://dropage.online/status#changelog">Changelog</a>
</p>

## Installation / 安装 / インストール

| ClawHub | Tencent SkillHub | Direct / 手动 / 手動 |
| :---: | :---: | :---: |
| [Install Skill](https://clawhub.ai/jiantoucn/skills/dropage-deploy) | [Install Skill](https://skillhub.cloud.tencent.com/skills/dropage-deploy) | [Get SKILL.md](https://dropage.online/dropage-deploy.md) |

---

## English

Publish an HTML page or static website by simply asking your AI agent. This repository contains the skill, not the hosting service's source code.

- **Deploy:** single HTML files or static site archives.
- **Control:** choose an expiration time and optional visit limit.
- **Share:** receive the public URL, expiration time and QR code URL. Displaying the QR code does not consume a visit.

**Try asking your agent:**

> Publish `site.zip` for 24 hours, limit it to 10 visits, and send me the link and QR code.

## 中文

一句话让 AI 助手发布 HTML 页面或静态网站。本仓库仅提供 Skill，不包含托管服务的源代码。

- **部署：** 支持单个 HTML 文件及静态网站压缩包。
- **控制：** 自定义有效期与访问次数上限。
- **分享：** 获取公开链接、过期时间与二维码地址。展示二维码不消耗访问次数。

**试着对 AI 助手说：**

> 把 `site.zip` 发布 24 小时，最多允许访问 10 次，再把链接和二维码发给我。

## 日本語

AI エージェントに頼むだけで HTML ページや静的サイトを公開できます。このリポジトリにはスキルのみが含まれ、ホスティングサービスのソースコードは含まれません。

- **公開：** 単一の HTML ファイルや静的サイトのアーカイブに対応。
- **設定：** 有効期間とアクセス回数の上限を指定可能。
- **共有：** 公開 URL、有効期限、QR コードの URL を取得。QR コードの表示はアクセス回数に含まれません。

**AI エージェントへの依頼例：**

> `site.zip` を24時間、アクセス上限10回で公開して、URL と QR コードを送って。

---

## Specifications / 规格 / 仕様

| English | 中文 | 日本語 | Value / 参数 / 値 |
| --- | --- | --- | --- |
| File formats | 文件格式 | ファイル形式 | `.html` `.zip` `.tar` `.tar.gz` `.tgz` |
| Upload size | 上传大小 | 容量上限 | 30 MB |
| Archive files | 文件数 | ファイル数 | ≤ 50 |
| Entry file | 入口文件 | エントリー | `index.html`¹ |
| Expiry | 有效期 | 有効期間 | **1h** · 6h · 24h · 7d · 14d |
| Visit limit | 访问上限 | アクセス上限 | **0** (∞) · 1 · 10 |
| Storage retention | 文件保留期 | 保存期間 | 30 days |

<sub>Bold = Default · 粗体为默认值 · 太字は初期値</sub>

<sub>¹ At the archive root; one common enclosing folder is automatically unwrapped.<br>压缩包根目录需包含小写的 index.html，支持自动移除一层公共外层目录。<br>アーカイブのルートに小文字の index.html が必要です。共通の最上位フォルダは1階層まで自動で取り除かれます。</sub>

<p align="center">
  <a href="./SKILL.md"><strong>Full Skill · API</strong></a> ·
  <a href="./SKILL.md#daily-quotas-and-user-reminders">Daily Quotas</a>
</p>
