# 湯口は宇宙ラジオ

Hugo-based podcast website with automatic RSS feed generation.

## Features

- Podcast RSS feed generation compliant with iTunes/Apple Podcasts
- GitHub Pages hosting via GitHub Actions
- Automatic episode numbering
- Audio metadata extraction (duration, file size) during build

## ローカル開発環境のセットアップ

### 必要なツール

- Git
- Go (1.18以上)
- Hugo

### Hugo のインストール

#### macOS (Homebrew を使用)
```bash
brew install hugo
```

#### Go を使用したインストール
```bash
go install github.com/gohugoio/hugo@latest
```

#### その他のプラットフォーム
[Hugo公式サイト](https://gohugo.io/installation/)を参照してください。

### プロジェクトのセットアップ

1. リポジトリをクローン
   ```bash
   git clone https://github.com/enkake/yuguchiwauchu-radio.git
   cd yuguchiwauchu-radio
   ```

2. Hugo の動作確認
   ```bash
   hugo version
   ```

## ビルド方法

### 開発サーバーの起動

ドラフト記事を含めて開発サーバーを起動:
```bash
hugo server -D
```

ドラフトを除外して起動:
```bash
hugo server
```

開発サーバーは `http://localhost:1313/` でアクセスできます。
ファイルの変更は自動的に反映されます。

### 本番用ビルド

#### 基本的なビルド
```bash
hugo
```

ビルド結果は `public/` ディレクトリに生成されます。

#### 最適化されたビルド（minify）
```bash
hugo --minify
```

#### ベースURLを指定してビルド
```bash
hugo --baseURL https://yourdomain.com/
```

### ビルド前の音声メタデータ処理

エピソードの音声ファイルのメタデータを追加:
```bash
./scripts/process-audio-simple.sh
```

### RSS フィードの確認

ビルド後、以下のファイルでPodcast RSSフィードを確認できます:
```
public/podcast.xml
```

## エピソードの作成

新しいエピソードを作成:
```bash
hugo new content episodes/002-episode-title.md
```

エピソードファイルの例 (`content/episodes/002-episode-title.md`):
```yaml
---
title: "第2回: エピソードタイトル"
date: 2024-01-22T10:00:00+09:00
draft: false
audio: "https://example.com/episodes/002.mp3"
thumbnail: "/images/episodes/002-thumbnail.jpg"
description: "エピソードの説明文"
audio_length: 10485760  # 音声ファイルのサイズ（バイト）
audio_type: "audio/mpeg"
audio_duration: "00:30:00"  # 再生時間（HH:MM:SS）
---

エピソードの内容をMarkdownで記述...
```

## デプロイ

### GitHub Pages へのデプロイ

1. GitHub リポジトリの Settings > Pages で Source を "GitHub Actions" に設定
2. main または master ブランチにプッシュすると自動的にデプロイされます

```bash
git add .
git commit -m "Add new episode"
git push origin main
```

## 設定

`hugo.yaml` で以下の項目を設定できます:

- `baseURL`: サイトのベースURL
- `title`: サイトタイトル
- `params.description`: Podcast の説明
- `params.itunes`: iTunes/Apple Podcasts 用メタデータ
- `params.defaultThumbnail`: デフォルトのサムネイル画像パス

## GitHub Actions の設定

### ワークフローの権限の設定（必須）

音声メタデータの自動更新PRは、GitHub Actions が標準で発行する `GITHUB_TOKEN` で作成します。Personal Access Token（`GH_PAT`）の設定は不要です。

`GITHUB_TOKEN` でPRを作成できるように、以下の設定を有効にしてください：

1. **Organization の設定**（リポジトリが Organization に属する場合。先にこちらを有効にしないと、リポジトリ側で選択できません）
   - Organization の Settings > Actions > General > Workflow permissions
   - "Allow GitHub Actions to create and approve pull requests" にチェックを入れて Save

2. **リポジトリの設定**
   - リポジトリの Settings > Actions > General > Workflow permissions
   - "Allow GitHub Actions to create and approve pull requests" にチェックを入れて Save

これで、エピソードファイルがプッシュされると自動的に音声メタデータを取得し、更新PRが作成されます。

注意: `GITHUB_TOKEN` で作成されたPRやプッシュは、他のワークフローを起動しません。自動更新PRにはチェックが付かないため、差分（`audio_length` / `audio_type` / `audio_duration`）を確認してマージしてください。マージ後のプッシュでワークフローが再度実行され、メタデータが検証されます。

### ワークフローの選択

プロジェクトには2つのワークフローが含まれています：

1. **`audio-metadata.yml`** (デフォルト・有効)
   - ブランチごとに1つのPRを作成・更新
   - レビューが必要な場合に推奨

2. **`audio-metadata-direct.yml`** (無効)
   - 現在のブランチに直接コミット
   - 自動化を優先する場合に推奨
   
ワークフローを切り替えるには：
```bash
# PR作成版を無効化
mv .github/workflows/audio-metadata.yml .github/workflows/audio-metadata.yml.disabled

# 直接コミット版を有効化
mv .github/workflows/audio-metadata-direct.yml.disabled .github/workflows/audio-metadata-direct.yml
```