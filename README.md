<p align="right">
  <a href="#english">English</a> · <a href="#中文">中文</a> · <a href="#日本語">日本語</a>
</p>

# dropage-deploy

[Dropage](https://dropage.online) · [SKILL.md](./SKILL.md) · [ClawHub](https://clawhub.ai/jiantoucn/skills/dropage-deploy) · [Tencent SkillHub](https://skillhub.cloud.tencent.com/skills/dropage-deploy)

## English

An AI agent skill for deploying HTML pages and static websites to Dropage and getting a public URL. This repository contains the skill documentation, not the Dropage server or client source code.

- Upload a single `.html` file or a supported archive.
- Choose an expiry and optionally limit visits.
- Get a public link, QR code URL, and expiration time. Displaying the QR code does not consume a visit.

Install or update the skill using [SKILL.md](https://dropage.online/dropage-deploy.md). Ask your agent to deploy an HTML file or archive. See [the full skill](./SKILL.md) for API details and troubleshooting.

## 中文

一个用于将 HTML 页面和静态网站部署到 Dropage 的 AI Agent Skill，可快速生成公开访问链接。本仓库仅包含 Skill 文档，不包含 Dropage 服务端或客户端源代码。

- 支持单个 `.html` 文件和网页压缩包。
- 可自定义有效期和访问次数。
- 返回公开链接、二维码地址和过期时间；展示二维码不会消耗访问次数。

通过 [SKILL.md](https://dropage.online/dropage-deploy.md) 安装或更新 Skill，然后让 Agent 部署 HTML 文件或压缩包。详细接口和错误处理请参阅 [完整 Skill](./SKILL.md)。

## 日本語

HTML ページや静的サイトを Dropage にデプロイし、公開 URL を取得する AI エージェント向けのスキルです。このリポジトリにはスキル文書のみが含まれ、Dropage のサーバーやクライアントのソースコードは含まれません。

- 単一の `.html` ファイルや対応アーカイブをアップロード。
- 有効期間とアクセス回数制限を設定可能。
- 公開 URL、QR コードの URL、有効期限を取得。QR コードの表示はアクセス回数に含まれません。

[SKILL.md](https://dropage.online/dropage-deploy.md) からスキルをインストールまたは更新し、エージェントに HTML やアーカイブのデプロイを依頼してください。API やエラー対応の詳細は[スキル文書](./SKILL.md)をご覧ください。

## Quick start / 快速使用 / クイックスタート

```bash
# Windows
curl.exe -sS -F "file=@index.html" https://dropage.online/api/upload

# macOS / Linux
curl -sS -F "file=@index.html" https://dropage.online/api/upload
```

Optional fields / 可选字段 / オプション: `expiry=1h`, `max_visits=0`.

## Limits / 限制 / 制限

| Item / 项目 / 項目 | Value / 说明 / 値 |
| --- | --- |
| File types / 文件格式 / ファイル形式 | `.html`, `.zip`, `.tar`, `.tar.gz`, `.tgz` |
| Maximum size / 最大大小 / 最大サイズ | 30 MB |
| Archive / 压缩包 / アーカイブ | ≤ 50 files; lowercase `index.html` |
| Expiry / 有效期 / 有効期間 | `1h` (default), `6h`, `24h`, `7d`, `14d` |
| Visit limit / 访问限制 / アクセス制限 | `0` (unlimited/default), `1`, `10` |
| Retention / 文件保留 / ファイル保持 | 30 days from upload |

Archive: lowercase `index.html` must be at the root after removing at most one common outer folder. / 压缩包最多自动移除一层公共外部目录，之后根目录必须有小写 `index.html`。 / 共通の最上位フォルダを最大 1 階層取り除いた後、ルートに小文字の `index.html` が必要です。

Long-expiry daily quotas / 长有效期每日配额 / 長期有効期限の日次上限：

| Expiry | Site-wide/day | Per IP/day |
| --- | ---: | ---: |
| `7d` | 50 | 5 |
| `14d` | 10 | 1 |

Reset: 00:00 UTC+8. All uploads are rate-limited: 3/min, 30/30 min, 45/hour per IP; 1,000/hour site-wide. For detailed rules, see [SKILL.md](./SKILL.md).

## More / 更多 / その他

- [Server status / 服务器状态 / サーバー状況](https://dropage.online/status)
- [Changelog / 更新日志 / 更新履歴](https://dropage.online/status#changelog)
- Public aggregate statistics: [`/api/stats`](https://dropage.online/api/stats)
