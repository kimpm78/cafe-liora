# Cafe Liora

Cafe Liora は、街角のベーカリーカフェを想定したシングルページアプリケーションです。  
落ち着いた色合い、写真を中心にしたレイアウト、モバイルでの操作性を意識して制作しています。

公開 URL: [https://kimpm78.github.io/cafe-liora/](https://kimpm78.github.io/cafe-liora/)

## コンセプト

サイト名は `Cafe Liora｜心ほどける、街角のカフェ`。  
焼きたてのパン、丁寧に淹れたコーヒー、ゆっくり過ごせる空間を伝えるため、UI/UX とビジュアル表現を中心に構成しています。

## ページ構成

- Hero
- Concept
- Menu
- Gallery
- Access
- Contact

## 主な実装内容

- Vue Router を使った SPA 構成
- セクションスクロールとアクティブナビゲーション表示
- モバイル用ハンバーガーメニュー
- モバイル下部 CTA
- メニューカテゴリーのフィルター UI
- カード切り替えアニメーション
- スクロール時のセクション表示アニメーション
- Google Maps 埋め込み用の Access セクション
- SCSS によるスタイル管理
- Docker Compose による開発環境

## 使用技術

- Vue 3
- TypeScript
- Vite
- Vue Router
- SCSS
- lucide icons
- Docker / Docker Compose

## セットアップ

```sh
npm install
```

## 開発サーバー

```sh
npm run dev
```

ローカルでは以下の URL で確認できます。

```text
http://localhost:5173/
```

## Docker で起動

```sh
docker compose up -d
```

停止する場合:

```sh
docker compose down
```

## ビルド

```sh
npm run build
```

ビルドのみ実行する場合:

```sh
npm run build-only
```

## 型チェック

```sh
npm run type-check
```

## Lint / Format

```sh
npm run lint
npm run format
```

## ディレクトリ構成

```text
src/
  assets/
    styles/
  components/
    layout/
    sections/
    ui/
  router/
  views/
```

## メモ

Google Maps など外部サービスの API キーを利用する場合は、`.env` に設定してください。  
`.env` は Git 管理対象外にしています。
