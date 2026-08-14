# ICL Project Hub

International Community Lab（ICL）運営向けの社内ポータルです。Notion を正として、タスク管理・予定調整・イベント告知文の作成をブラウザから行います。運営メンバーは Notion にログインせず、このアプリ経由で日常作業ができます。

技術スタックは **Next.js 15（App Router） / React 19 / TypeScript / Tailwind CSS 4** です。データは `@notionhq/client` 経由で Notion データベースに読み書きします。本番は Vercel にデプロイされています。

```
運営メンバー（ブラウザ）
    ↓  URL + パスワード（任意）
Vercel（このアプリ）
    ↓  NOTION_API_KEY（サーバー側のみ）
Notion（Project / Schedule Drafts / Calendar / イベント日程）
```

- 内部ページは検索エンジンにインデックスされません（`robots: noindex`）。
- 公開イベント一覧 `/events` のみインデックス対象で、Basic 認証も免除されます。
- UI のラベルは英語 / 日本語の併記です。

---

## 1. プロジェクト概要

ICL は東京で文化交流ミートアップを開催するコミュニティです。このリポジトリは、運営の「日常作業の入口」として次の役割を持ちます。

| やりたいこと | このアプリ | Notion 側 |
|---|---|---|
| タスク追加・期限確認・議題管理 | `/projects` | Project データベース |
| 空き時間入力 → 候補振り分け → 出欠確定 | Hub カレンダー + `/schedule` | Schedule Drafts / Calendar of availability |
| Meetup / Instagram 告知文の作成と完了管理 | `/market` | イベント日程・カフェ確定表 |
| ゲスト向けの開催予定公開 | `/events`（認証なし） | 同上 |
| 開催後の数字・手順書 | （案内のみ） | Event Log / ICL Master |

記録・手順の本体は Notion「ICL Master」にあり、このアプリはそこへ同期するフロントエンドです。メンバー・運営ページ（`/ops`）は準備中で、当面は Notion の Team & Ops を使います。

---

## 2. フォルダ・ファイル構造

```
icl_doc/
├── app/                  # 画面・API（Next.js App Router）
├── lib/                  # Notion 連携・ドメインロジック
├── scripts/              # Notion 初期化・移行用のワンショットスクリプト
├── middleware.ts         # Basic 認証
├── package.json
├── .env.example          # 環境変数のひな型
├── DEPLOY.md             # 運営への共有・Vercel デプロイ手順
└── notion_schema.md      # ICL Master ワークスペースのスキーマ記録
```

### UI・画面関連

| パス | 役割 |
|---|---|
| `app/layout.tsx` | ルートレイアウト。タイトル「ICL Project Hub」、全体の背景色・フォント |
| `app/globals.css` | Tailwind CSS 4 のエントリ |
| `app/page.tsx` | Hub トップ。カレンダー、早見表、各部署へのカード |
| `app/HubCalendar.tsx` | Hub 上のチームカレンダー（確定表示 / Phase 1 空き入力 / Phase 2 振り分け） |
| `app/projects/page.tsx` | 課題ダッシュボード（今週期限・次回議題・全件テーブル・クイック追加・詳細モーダル） |
| `app/schedule/page.tsx` | Phase 3 予定調整（候補追加、出欠、確定、月カレンダー） |
| `app/schedule/MonthCalendar.tsx` | 確定イベントの月次カレンダー（ホバーで詳細） |
| `app/schedule/schedule-ui.ts` | スケジュール画面の影・カテゴリ色トークン |
| `app/market/page.tsx` | マーケ投稿ヘルパー（イベント作成、Meetup/IG 文案コピー、完了） |
| `app/events/page.tsx` | ゲスト向け開催予定一覧（Meetup 申込リンク） |
| `app/events/layout.tsx` | 公開ページ用メタデータ（index 許可、OGP） |
| `lib/ui/bilingual.ts` | `enJa()` — 「English / 日本語」ラベル生成 |

### ロジック・データ処理関連

**API ルート（サーバー側。Notion API キーはここだけが使う）**

| パス | メソッド | 役割 |
|---|---|---|
| `app/api/tasks/route.ts` | GET / POST | タスク一覧取得、タイトルだけのクイック追加 |
| `app/api/tasks/[id]/route.ts` | PATCH | Done / 次回議題チェックの更新 |
| `app/api/schedule/route.ts` | GET / POST | 予定データ取得。候補作成・参加可能・辞退・Hub 空きトグル・Hub プラン作成 |
| `app/api/schedule/[id]/route.ts` | DELETE | 候補または参加可能レコードの取消 |
| `app/api/schedule/confirm/route.ts` | POST | 候補を確定し Calendar of availability へ書き込み |
| `app/api/schedule/poll/route.ts` | DELETE | 調整（poll）単位の一括取消 |
| `app/api/market/route.ts` | GET / POST / PATCH | 予定イベントの取得・作成・マーケ完了/再開・チャネル送付チェック |

**Notion クライアントとドメイン**

| パス | 役割 |
|---|---|
| `lib/notion/client.ts` | Notion クライアントと各 DB ID の取得 |
| `lib/notion/project-schema.ts` | Project タスクの型・プロパティ名・カテゴリ |
| `lib/notion/project-tasks.ts` | Project DB の照会・タスク作成 |
| `lib/notion/parse-project-task.ts` | Notion ページ → `ProjectTask` |
| `lib/notion/task-filters.ts` | 7日以内期限・議題・未完了の仕分け |
| `lib/notion/schedule-schema.ts` | 予定ドラフト / 確定イベント / Hub 空きの型。メンバーは Asaka / Theo / Makiko |
| `lib/notion/schedule.ts` | 予定の CRUD、Hub 空き、確定処理の中核 |
| `lib/notion/schedule-rsvp.ts` | 出欠状態（pending / available / declined）の判定 |
| `lib/notion/parse-schedule.ts` | Notion ページ → ドラフト / 確定イベント |
| `lib/notion/notion-datetime.ts` | 日本時間（JST）での日時正規化・表示 |
| `lib/notion/event-marketing.ts` | イベント日程 DB の CRUD と Meetup/Instagram 文案生成 |
| `lib/notion/meeting-minutes.ts` | MTG 振り分け時に議事録テンプレページを作成 |
| `lib/notion/parse-page-properties.ts` | title / date / checkbox など汎用パーサ |
| `lib/hub-availability.ts` | 30分枠・ヒートマップ・月グリッドなど空き時間の計算 |
| `lib/hub-confirmed-events.ts` | 確定イベントを Hub カレンダー用に整形 |
| `lib/event-pricing.ts` | 参加費の既定値（1,000円）と表示フォーマット |

**運用・移行スクリプト（アプリ本体からは呼ばれない）**

| パス | 役割 |
|---|---|
| `scripts/setup-notion-project-hub.mjs` | Project Hub 用 Notion ページ・プロパティの初期セットアップ |
| `scripts/setup-project-checkboxes.mjs` | 旧 Checkbox を Done / 次回議題へ移行 |
| `scripts/fix-project-views.mjs` | 上記のエイリアス（非推奨） |
| `scripts/migrate-project-tracker-tasks.mjs` | Project Tracker ページ上のチェックリストを DB 行へ移行 |
| `scripts/cleanup-project-tracker.mjs` | Tracker ページの不要ブロック整理とビュー調整 |
| `scripts/finish-notion-project-hub.mjs` | Hub セットアップの仕上げ |
| `scripts/refine-project-tasks.mjs` | 既存タスクのカテゴリ・期限などの整備 |
| `scripts/process-meeting-2026-07-12.mjs` | 特定ミーティング結果をタスクへ反映するワンショット |

### 設定・環境関連

| パス | 役割 |
|---|---|
| `.env.example` | 必要な環境変数の一覧（実キーは入れない） |
| `.env.local` | ローカル用の実値（Git 管理外） |
| `middleware.ts` | `SITE_PASSWORD` があるとき Basic 認証。`/events` は除外 |
| `vercel.json` | Vercel 上で Next.js として扱う指定 |
| `tsconfig.json` | `@/*` パスエイリアス |
| `postcss.config.mjs` | Tailwind CSS 4（`@tailwindcss/postcss`） |
| `package.json` | `dev` / `build` / `start` / `deploy` |
| `DEPLOY.md` | 運営への URL 共有と Vercel 環境変数の手順 |
| `notion_schema.md` | ICL Master 配下のページ・DB 構造のスナップショット |

---

## 3. 主要機能

### Hub（`/`）

- 確定済み予定の月カレンダー（閲覧専用）
- **Phase 1 · 空き入力**: 回答者（Asaka / Theo / Makiko）を選び、9:00–22:00 の 30 分枠をタップして空きを登録
- **Phase 2 · 振り分け**: メンバーの空きが重なる枠をヒートマップ表示し、MTG / Event / Other として候補を作成
  - MTG の場合は議事録空ページと Project 課題も自動作成
  - Event / Other は候補 + Project 課題（議事録なし）
- 各機能ページへの導線と「やりたいこと → 開く場所」早見表

### 課題・プロジェクト（`/projects`）

- 7 日以内に期限がある未完了タスク
- 「次回議題」チェックが付いたタスク
- 全プロジェクトのテーブル
- 画面下部からタイトルだけで Notion に追加
- カードを開いて **Done** / **Next Meeting Agenda** を切り替え（Notion に即同期）。Done は確認ダイアログあり

### 予定調整（`/schedule`）— Phase 3

- 候補日時の追加（タイトル・カテゴリ・提案者・開始・所要時間）
- 枠ごとにメンバー名をタップして参加可能 / 未回答を切替。ダブルクリックでイベント全体を辞退
- 候補の確定 → Calendar of availability に `[MTG]` / `[Event]` / `[Other]` 付きで書き込み（タグ `ICL-App`）
- 候補・調整単位の削除
- 未回答者向けリマインド文のコピー
- 確定済みの一覧 / 月カレンダー表示（JST）

### マーケティング（`/market`）

- イベント日程 DB へ新規イベントを作成
- Meetup 用・Instagram 用の告知文を自動生成してコピー
- 投稿後に「完了して非表示」。完了済みの再表示・未完了への戻しも可能

### 公開イベント（`/events`）

- 今後の開催予定をゲスト向けに表示（日時・カフェ・参加費・言語・定員・Meetup 申込）
- Basic 認証の対象外

### アクセス制御

- `SITE_PASSWORD` 未設定: 開発時はオープン
- 設定時: ブラウザの Basic 認証（ユーザー名は任意、パスワードが環境変数と一致すれば可）
- Notion API キーはサーバー側のみ。フロントには出さない

---

## 4. セットアップ・実行手順

### 前提

- Node.js（このリポジトリの Next.js 15 が動くバージョン）
- Notion インテグレーション（Internal Integration）と、対象データベースへのコネクト

### 1. 依存関係

```bash
cd icl_doc
npm install
```

### 2. 環境変数

`.env.example` をコピーして `.env.local` を作成します。

```bash
cp .env.example .env.local
```

| 変数 | 必須 | 説明 |
|---|---|---|
| `NOTION_API_KEY` | ✅ | Notion インテグレーションのシークレット |
| `NOTION_DATABASE_ID` | ✅ | Project データベース |
| `NOTION_SCHEDULE_DRAFT_DATABASE_ID` | ✅ | Schedule Drafts（候補・空き・出欠） |
| `NOTION_CALENDAR_DATABASE_ID` | ✅ | Calendar of availability（確定予定） |
| `NOTION_MEETING_MINUTES_PARENT_ID` | 任意 | 議事録の親ページ（未設定時は ICL Master 配下の既定 ID） |
| `NOTION_EVENT_SCHEDULE_DATABASE_ID` | 任意 | イベント日程・カフェ確定表（未設定時は既定 ID） |
| `SITE_PASSWORD` | 推奨 | ダッシュボードの共有パスワード。空なら認証なし |

各データベースは Notion 側でインテグレーションと共有（「…」→「コネクト」）してください。

### 3. 開発サーバー

```bash
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開きます。ポート 3000 が残っている場合は:

```bash
npm run dev:clean
```

### 4. 本番ビルド（ローカル確認）

```bash
npm run build
npm start
```

### 5. デプロイ

運営への URL 共有と Vercel 環境変数の詳細は [DEPLOY.md](./DEPLOY.md) を参照してください。

```bash
npm run deploy
```

本番 URL（運営チーム用）: https://icl-project-lilac.vercel.app

Vercel にも同じ環境変数を設定します。`SITE_PASSWORD` を入れた場合、ユーザー名は任意、パスワードはその値です。

**共有してよいもの:** ダッシュボード URL と（設定していれば）パスワード  
**共有しないもの:** `NOTION_API_KEY`、`.env.local`、リポジトリ本体
