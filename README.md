<p align="center">
  <img src="https://raw.githubusercontent.com/SuzumeMCP/.github/main/assets/suzumemcp-banner.png" width="100%" alt="SuzumeMCP" />
</p>

<h1 align="center">SuzumeMCP</h1>
<p align="center"><b>🍬 rpm — DNF/RPM リポジトリのメタデータ＆公開鍵（Fedora / RHEL）</b></p>

<p align="center">
  <a href="https://suzumemcp.dttjp.com">🌐 公式サイト</a> ・
  <a href="https://github.com/SuzumeMCP">♡ GitHub Organization</a> ・
  <a href="https://github.com/SuzumeMCP/suzumemcp/releases">🎁 Releases</a> ・
  <a href="https://github.com/SuzumeMCP/plugins">🧸 Plugins</a>
</p>

> 🍬 **SuzumeMCP の Fedora / RHEL 系向け DNF/RPM リポジトリのメタデータと公開鍵のみ** を配信するリポジトリです。
>
> ✨ *MCP を、どの端末からでも。*

- 🌐 配信 URL（予定）: `https://suzumemcp.dttjp.com/rpm/`（GitHub Pages を有効化し、`gh-pages` ブランチから配信）
- 📦 ここに置くもの: `stable/repodata/`・`prerelease/repodata/` のメタデータと `gpg.key` のみ
- 🚫 **`.rpm` 本体は置きません** — 実体は [`SuzumeMCP/suzumemcp` の Releases](https://github.com/SuzumeMCP/suzumemcp/releases) にアップロードし、`createrepo_c --location-prefix="https://github.com/SuzumeMCP/suzumemcp/releases/download/<tag>"` で生成したメタデータから Releases を直リンクします（リダイレクト不要）

## 🎀 チャンネル構成

| ディレクトリ | 対応チャンネル |
| :--- | :--- |
| `stable/` | 安定版（Stable） |
| `prerelease/` | 準安定版（PreRelease） |

- `.rpm` パッケージ本体には Releases へアップロードする前に必ず GPG 署名を埋め込みます（`rpm --addsign <file>.rpm` または `rpmsign --addsign`）
- `repodata/repomd.xml` にも GPG 離脱署名（`repomd.xml.asc`）を付与します
- 🔑 公開鍵: `https://suzumemcp.dttjp.com/rpm/gpg.key`（`curl` で取得する場合は GitHub 直リンク: `https://raw.githubusercontent.com/SuzumeMCP/rpm/gh-pages/gpg.key`）

## 🐧 使い方（予定・パッケージ未公開）

> ⚠️ **注意:** `gpgkey=` に `raw.githubusercontent.com` の GitHub 直リンクを使っているのは、素の `curl` で公開鍵を取得したときに Cloudflare 無料プランの Bot Fight Mode が返す HTTP 403 を回避するためです。

```ini
# /etc/yum.repos.d/suzumemcp.repo
[suzumemcp-stable]
name=SuzumeMCP (Stable)
baseurl=https://suzumemcp.dttjp.com/rpm/stable/
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://raw.githubusercontent.com/SuzumeMCP/rpm/gh-pages/gpg.key

[suzumemcp-prerelease]
name=SuzumeMCP (PreRelease)
baseurl=https://suzumemcp.dttjp.com/rpm/prerelease/
enabled=0
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://raw.githubusercontent.com/SuzumeMCP/rpm/gh-pages/gpg.key
```

## 🌿 ブランチ構成

| ブランチ | 内容 |
| :--- | :--- |
| `main` | README・LICENSE |
| `gh-pages` | GitHub Pages 配信内容（`.nojekyll`, `index.html`、および将来のメタデータ／公開鍵） |

## 🔗 関連リンク

- 🏠 総括・仕様: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 アーキテクチャ確定仕様 §5・§7: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🎀 APT リポジトリ: <https://github.com/SuzumeMCP/apt>
- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [セキュリティ](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 📜 ライセンス

MIT — Copyright (c) 2026 SuzumeMCP Contributors
