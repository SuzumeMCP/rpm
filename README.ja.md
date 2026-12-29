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

<p align="center">
  <a href="README.md">English</a> ・ <b>日本語</b>
</p>

> 🍬 **SuzumeMCP の Fedora / RHEL 系向け DNF/RPM リポジトリのメタデータと公開鍵のみ** を配信するリポジトリです。
>
> ✨ *MCP を、どの端末からでも。*

> 🚧 **SuzumeMCP はセルフホスト専用です。** 公式のクラウド版・ホスト版・SaaS 版は存在しません。下の「セルフホスト専用」の節と [NOTICE](NOTICE) の商標条項を見てね。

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
- 🔑 公開鍵（初回リリース時に配置）: `https://suzumemcp.dttjp.com/rpm/gpg.key`（`curl` で取得する場合は GitHub 直リンク: `https://raw.githubusercontent.com/SuzumeMCP/rpm/gh-pages/gpg.key`）

> 🔑 **公開鍵の状態:** `gpg.key` と `repodata/` のメタデータは初回リリース公開時に `gh-pages` ブランチへ配置します。2026-12-29 時点ではまだ配置していないため、上の公開鍵 URL（`suzumemcp.dttjp.com/rpm/gpg.key` と GitHub 直リンクの両方）は取得できません。下の設定は初回リリース後に利用できます。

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
| `main` | README・LICENSE・NOTICE |
| `gh-pages` | GitHub Pages 配信内容（`.nojekyll`, `index.html`、および将来のメタデータ／公開鍵） |

## 🔗 関連リンク

- 🏠 総括・仕様: <https://github.com/SuzumeMCP/suzumemcp>
- 📚 アーキテクチャ確定仕様 §5・§7: <https://github.com/SuzumeMCP/suzumemcp/blob/main/docs/architecture.md>
- 🎀 APT リポジトリ: <https://github.com/SuzumeMCP/apt>
- [コントリビューションガイド](https://github.com/SuzumeMCP/.github/blob/main/CONTRIBUTING.md) · [セキュリティ](https://github.com/SuzumeMCP/.github/blob/main/SECURITY.md)

## 🐤 セルフホスト専用

SuzumeMCP は **セルフホストのソフトウェア** です。SuzumeMCP に **公式のクラウド版・ホスト版・マネージド SaaS 版はありません**。SuzumeMCP Organization は、SuzumeMCP の名前を使う第三者のホスティングサービスを運営しておらず、推奨もしていません。

- ✅ 自前のサーバーでの運用、改修、自社製品への組み込み、自社の顧客や従業員への提供は、Apache License 2.0 の下で歓迎します（良識ある企業の利用も歓迎）。
- ⚠️ SuzumeMCP を使ったサービスを運用する場合でも、SuzumeMCP 公式のサービスであるかのように表示したり、公式の推奨・提携・関連があると示唆したりしないでください。
- 🚫 **Apache License 2.0 第6条** に基づき、事前の書面による許可なく、「SuzumeMCP」の名称・ワードマーク・ロゴを、ホスティングサービスの名称・ドメイン・ブランディングや、公式の推奨・提携の宣伝に使用することはできません。詳しくは [NOTICE](NOTICE) を見てね。

## 📜 ライセンス

**Apache License 2.0** — Copyright 2026 SuzumeMCP Contributors。詳しくは [LICENSE](LICENSE) と [NOTICE](NOTICE) を見てね。
