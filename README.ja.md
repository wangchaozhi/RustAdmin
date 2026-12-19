<div align="center">

<img src="mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="RustAdmin Logo" />

# RustAdmin

**JWT デュアルトークン認証・RBAC・レスポンシブ UI を備えた Rust + React フルスタック管理コンソール**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/RustAdmin?color=007aff&label=Release)](https://github.com/wangchaozhi/RustAdmin/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/RustAdmin?style=flat&color=f59e0b)](https://github.com/wangchaozhi/RustAdmin/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/RustAdmin/releases/latest)

</div>

Harbor 管理コンソール：デスクトップとモバイルの両方に対応した Rust + React フルスタック管理システムです。

## 機能

- **JWT デュアルトークン認証**：Access トークン（15 分）+ Refresh トークン（7 日間）、リフレッシュトークンのハッシュ保存とローテーション。
- **RBAC 権限モデル**：組み込みの `admin` / `editor` / `viewer` ロールに加え、カスタムロールと権限チェックボックス、エンドポイント単位の認可チェックに対応。
- **ユーザー管理**：検索、ページネーション、新規作成、編集、無効化、削除（自己保護ルール付き）。
- **プロフィール管理**：プロフィール編集、パスワード変更（旧パスワード検証後、全セッションを失効）、ログインセッションの確認とログアウト。
- **システムお知らせ**：重要度別（通知・重要・緊急）の公開と下書き、ユーザー別の既読管理、ナビゲーションの未読バッジ。
- **データエクスポート**：現在の検索条件でユーザー一覧・監査ログをワンクリックで CSV 出力（Excel 対応の UTF-8 BOM 付き）。
- **監査ログ**：ログインとすべての書き込み操作を IP アドレス付きで自動記録。
- **ダッシュボード**：ユーザー統計、直近 7 日間のログイントレンド、最近の操作履歴。
- **レスポンシブ UI**：1024px 以上はサイドバーレイアウト、モバイルではトップバー + ボトムタブ、テーブルは自動的にカード表示へ切り替え。

## アーキテクチャ

```text
backend/                      Rust (Axum 0.7 + SQLx + SQLite)
├── migrations/               起動時に自動実行される SQL マイグレーション（0001 初期 / 0002 セッション・デバイス / 0003 お知らせ）
└── src/
    ├── main.rs               エントリポイント：ログ・DB プール・マイグレーション・CORS・ルーティング
    ├── config.rs             環境変数設定
    ├── error.rs              統一 ApiError → HTTP レスポンス
    ├── state.rs              AppState（DB プール + 設定）
    ├── auth.rs               Argon2 ハッシュ、JWT（セッション sid 含む）発行/検証、認証ミドルウェア、権限チェック
    ├── perms.rs              権限カタログ（ロールエディターの描画と検証に使用）
    ├── csv.rs                軽量 CSV 生成（RFC 4180 エスケープ + BOM）
    ├── models.rs             エンティティとリクエスト/レスポンス DTO
    ├── repo/                 データアクセス層（users / roles / tokens / audit / announce）
    └── routes/               HTTP ハンドラー（auth / users / role / announce / export / misc）

frontend/                     React 18 + TypeScript + Vite
└── src/
    ├── api/client.ts         fetch ラッパー：トークン付与、401 自動リフレッシュ再試行、認証付き CSV ダウンロード
    ├── store/auth.tsx        認証 Context：ログイン、ログアウト、セッション復元、リフレッシュ、権限判定
    ├── layouts/AdminLayout   レスポンシブ骨格（サイドバー / ボトムタブ、お知らせ未読バッジ）
    ├── pages/                Login · Dashboard · Users · Roles · Audit · Announcements · Profile
    └── styles.css            デザイントークン + レスポンシブスタイル
```

## ローカル実行

バックエンド（Rust 1.75+ が必要）：

```bash
cd backend
cp .env.example .env        # JWT_SECRET を変更してください！
cargo run                   # http://localhost:8080
```

フロントエンド（Node 18+ が必要）：

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173（/api は 8080 へプロキシ）
```

初回起動時に管理者アカウント `admin / Admin@12345` が自動作成されます。ログイン後すぐにパスワードを変更してください。

## Docker

```bash
docker compose up --build
# フロントエンド: http://localhost:5173、バックエンド: http://localhost:8080
```

## PostgreSQL への切り替え

1. `Cargo.toml` で `sqlx` の `sqlite` フィーチャーを `postgres` に変更します。
2. `main.rs` で `PgPoolOptions` を使用し、`AppState` を `PgPool` に変更します。
3. マイグレーションスクリプト内の SQLite 日付関数（`date('now')` など）を PostgreSQL の同等表現に置き換えます。
4. `DATABASE_URL=postgres://user:pass@host/db` を設定します。

リポジトリ層の SQL はパラメータ化クエリで記述されているため、ほとんど変更は不要です。

## 本番デプロイチェックリスト

- [ ] `JWT_SECRET` を 32 バイト以上のランダム文字列に変更する
- [ ] フロントエンドを `npm run build` し、Nginx / Caddy で配信して `/api` をリバースプロキシする
- [ ] サイト全体を HTTPS 化し、`FRONTEND_ORIGIN` を本番ドメインに設定する
- [ ] ログインエンドポイントにレート制限を追加する（例：`tower-governor`）
- [ ] データベースの定期バックアップを設定する（SQLite の場合は WAL モードを有効化）
