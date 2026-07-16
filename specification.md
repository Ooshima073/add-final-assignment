# 学習記録アプリ 仕様書

## 概要

学習の記録・管理・振り返りを行うWebアプリケーション。  
科目ごとに学習時間を記録し、進捗の可視化や目標管理ができる。

---

## 技術選定

| カテゴリ | 技術 | 理由 |
|---|---|---|
| フレームワーク | Next.js 14 (App Router) | SSR/SSG・ファイルベースルーティング・API Routes が一体化 |
| 言語 | TypeScript | 型安全性による開発効率・バグ削減 |
| ORM | Prisma | 型安全なDB操作・マイグレーション管理が容易 |
| DB | SQLite | 外部サーバー不要・ローカル開発に最適 |
| スタイリング | Tailwind CSS | ユーティリティファーストで高速UI構築 |
| フォーム | React Hook Form + Zod | バリデーションと型推論の統合 |
| グラフ | Recharts | React向けの軽量チャートライブラリ |
| 認証 | NextAuth.js | メール/パスワード認証をシンプルに実装 |

---

## 画面一覧

| # | 画面名 | パス | 説明 |
|---|---|---|---|
| 1 | ログイン画面 | `/login` | メール・パスワードでログイン |
| 2 | ユーザー登録画面 | `/register` | 新規アカウント作成 |
| 3 | ダッシュボード | `/dashboard` | 今日の学習サマリー・週次グラフ・直近の記録一覧 |
| 4 | 学習記録一覧画面 | `/records` | 全記録の検索・絞り込み・ページネーション付き一覧 |
| 5 | 学習記録登録/編集画面 | `/records/new` `/records/[id]/edit` | 科目・日付・学習時間・メモを入力して記録 |
| 6 | 科目管理画面 | `/subjects` | 科目の追加・編集・削除 |
| 7 | 目標管理画面 | `/goals` | 科目ごとの目標時間設定と達成率表示 |
| 8 | 統計・レポート画面 | `/stats` | 月別・科目別の学習時間グラフ・ヒートマップ |

### 画面詳細

#### 1. ログイン画面 `/login`
- メールアドレス・パスワード入力フォーム
- バリデーションエラー表示
- 「アカウント登録はこちら」リンク

#### 2. ユーザー登録画面 `/register`
- ユーザー名・メールアドレス・パスワード・確認用パスワード
- Zodによるバリデーション（パスワード強度チェック含む）

#### 3. ダッシュボード `/dashboard`
- 今日の合計学習時間カード
- 今週の合計学習時間カード
- 週次棒グラフ（直近7日間）
- 直近5件の学習記録リスト
- 「記録を追加」ボタン（FAB）

#### 4. 学習記録一覧画面 `/records`
- 科目・日付範囲での絞り込み検索
- 記録一覧テーブル（日付・科目・時間・メモ）
- 編集・削除ボタン
- ページネーション（1ページ10件）

#### 5. 学習記録登録/編集画面 `/records/new` `/records/[id]/edit`
- 科目選択（プルダウン）
- 学習日（日付ピッカー）
- 学習時間（時・分入力）
- メモ（テキストエリア、任意）
- 保存・キャンセルボタン

#### 6. 科目管理画面 `/subjects`
- 科目一覧（名前・色ラベル・累計学習時間）
- 科目追加モーダル（名前・色選択）
- 編集・削除機能（削除時は紐づく記録の確認ダイアログ）

#### 7. 目標管理画面 `/goals`
- 科目ごとの月間目標時間設定
- 達成率プログレスバー表示
- 目標追加・編集フォーム

#### 8. 統計・レポート画面 `/stats`
- 月選択セレクター
- 科目別円グラフ（その月の割合）
- 月別棒グラフ（過去12ヶ月の推移）
- 学習日ヒートマップ（GitHub風カレンダー）

---

## DB設計

### ER図（テキスト表現）

```
User ─── StudyRecord
  └────── Subject ─── StudyRecord
              └────── Goal
```

### テーブル定義

#### `User` テーブル

| カラム名 | 型 | 制約 | 説明 |
|---|---|---|---|
| id | String | PK, UUID | ユーザーID |
| name | String | NOT NULL | 表示名 |
| email | String | UNIQUE, NOT NULL | メールアドレス |
| password | String | NOT NULL | ハッシュ化パスワード |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

#### `Subject` テーブル（科目）

| カラム名 | 型 | 制約 | 説明 |
|---|---|---|---|
| id | String | PK, UUID | 科目ID |
| name | String | NOT NULL | 科目名 |
| color | String | NOT NULL, default '#3B82F6' | 表示色（HEX） |
| userId | String | FK → User.id | 作成ユーザー |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

#### `StudyRecord` テーブル（学習記録）

| カラム名 | 型 | 制約 | 説明 |
|---|---|---|---|
| id | String | PK, UUID | 記録ID |
| date | DateTime | NOT NULL | 学習日 |
| durationMinutes | Int | NOT NULL | 学習時間（分） |
| memo | String | nullable | メモ |
| userId | String | FK → User.id | 記録ユーザー |
| subjectId | String | FK → Subject.id | 科目 |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

#### `Goal` テーブル（目標）

| カラム名 | 型 | 制約 | 説明 |
|---|---|---|---|
| id | String | PK, UUID | 目標ID |
| targetMinutes | Int | NOT NULL | 月間目標時間（分） |
| month | Int | NOT NULL | 対象月（1〜12） |
| year | Int | NOT NULL | 対象年 |
| userId | String | FK → User.id | 設定ユーザー |
| subjectId | String | FK → Subject.id | 対象科目 |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

**ユニーク制約:** `(userId, subjectId, year, month)` の組み合わせで重複不可

### Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")
}

model User {
  id           String        @id @default(uuid())
  name         String
  email        String        @unique
  password     String
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  subjects     Subject[]
  studyRecords StudyRecord[]
  goals        Goal[]
}

model Subject {
  id           String        @id @default(uuid())
  name         String
  color        String        @default("#3B82F6")
  userId       String
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt
  user         User          @relation(fields: [userId], references: [id], onDelete: Cascade)
  studyRecords StudyRecord[]
  goals        Goal[]
}

model StudyRecord {
  id              String   @id @default(uuid())
  date            DateTime
  durationMinutes Int
  memo            String?
  userId          String
  subjectId       String
  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  user            User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  subject         Subject  @relation(fields: [subjectId], references: [id], onDelete: Cascade)
}

model Goal {
  id            String   @id @default(uuid())
  targetMinutes Int
  month         Int
  year          Int
  userId        String
  subjectId     String
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt
  user          User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  subject       Subject  @relation(fields: [subjectId], references: [id], onDelete: Cascade)

  @@unique([userId, subjectId, year, month])
}
```

---

## ディレクトリ構成（予定）

```
study-tracker/
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/page.tsx
│   │   │   └── register/page.tsx
│   │   ├── (app)/
│   │   │   ├── dashboard/page.tsx
│   │   │   ├── records/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── new/page.tsx
│   │   │   │   └── [id]/edit/page.tsx
│   │   │   ├── subjects/page.tsx
│   │   │   ├── goals/page.tsx
│   │   │   └── stats/page.tsx
│   │   └── api/
│   │       ├── auth/[...nextauth]/route.ts
│   │       ├── records/route.ts
│   │       ├── records/[id]/route.ts
│   │       ├── subjects/route.ts
│   │       ├── subjects/[id]/route.ts
│   │       └── goals/route.ts
│   ├── components/
│   │   ├── ui/         # 汎用UIコンポーネント
│   │   ├── layout/     # ヘッダー・サイドバー
│   │   └── charts/     # グラフコンポーネント
│   ├── lib/
│   │   ├── prisma.ts   # Prismaクライアントシングルトン
│   │   ├── auth.ts     # NextAuth設定
│   │   └── validations.ts  # Zodスキーマ
│   └── types/
│       └── index.ts
├── .env
├── package.json
└── tsconfig.json
```

---

## API エンドポイント一覧

| メソッド | パス | 説明 |
|---|---|---|
| POST | `/api/auth/register` | ユーザー登録 |
| GET | `/api/records` | 記録一覧取得（クエリで絞り込み） |
| POST | `/api/records` | 記録作成 |
| GET | `/api/records/[id]` | 記録詳細取得 |
| PUT | `/api/records/[id]` | 記録更新 |
| DELETE | `/api/records/[id]` | 記録削除 |
| GET | `/api/subjects` | 科目一覧取得 |
| POST | `/api/subjects` | 科目作成 |
| PUT | `/api/subjects/[id]` | 科目更新 |
| DELETE | `/api/subjects/[id]` | 科目削除 |
| GET | `/api/goals` | 目標一覧取得 |
| POST | `/api/goals` | 目標作成・更新（upsert） |
| GET | `/api/stats` | 統計データ取得 |

---

## 非機能要件

- レスポンスタイム: 画面遷移 1秒以内
- セキュリティ: パスワードはbcryptでハッシュ化、APIは認証セッション必須
- モバイル対応: Tailwind CSSによるレスポンシブデザイン
