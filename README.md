# dropage-deploy

[Dropage](https://dropage.online) · **Install / 安装 / 導入:** [ClawHub](https://clawhub.ai/jiantoucn/skills/dropage-deploy) · [Tencent SkillHub](https://skillhub.cloud.tencent.com/skills/dropage-deploy) · [SKILL.md](https://dropage.online/dropage-deploy.md)

[English](#english) · [中文](#中文) · [日本語](#日本語)

## English

Ask your AI agent to publish an HTML file or static site. Get a temporary public link, its expiration time, and a QR code URL. Displaying the QR code doesn't consume a visit.

> Publish `site.zip` for 24 hours with a limit of 10 visits. Send me the link and QR code.

## 中文

让 AI 助手把 HTML 文件或静态网站发布成临时网页，获取公开链接、过期时间和二维码地址。展示二维码不会消耗访问次数。

> 把 `site.zip` 发布 24 小时，最多允许访问 10 次。把链接和二维码发给我。

## 日本語

AI エージェントに HTML ファイルや静的サイトの公開を頼むと、公開 URL、有効期限、QR コードの URL が返ります。QR コードの表示だけではアクセス回数に含まれません。

> `site.zip` を24時間、アクセス上限10回で公開して、URL と QR コードを送って。

## Upload limits / 上传限制 / アップロード制限

- **Files / 文件 / ファイル:** `.html`, `.zip`, `.tar`, `.tar.gz`, `.tgz` · ≤ 30 MB
- **Archives / 压缩包 / アーカイブ:** ≤ 50 files · lowercase `index.html` at root (one enclosing folder is OK)
- **Expiry / 有效期 / 有効期間:** `1h` (default), `6h`, `24h`, `7d`, `14d`
- **Visit limit / 访问次数 / アクセス回数:** `0` (unlimited/default), `1`, `10`

[Full skill & API / 完整 Skill 与接口 / スキル・API 仕様](./SKILL.md) · [Service status / 服务器状态 / 稼働状況](https://dropage.online/status) · [Changelog / 更新日志 / 更新履歴](https://dropage.online/status#changelog)
