# DB設計

## ER図（テキスト表現）

User ─── StudyRecord
  └────── Subject ─── StudyRecord
              └────── Goal

## テーブル定義

### User テーブル

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| id | String | PK, UUID | ユーザーID |
| name | String | NOT NULL | 表示名 |
| email | String | UNIQUE, NOT NULL | メールアドレス |
| password | String | NOT NULL | ハッシュ化パスワード |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

### Subject テーブル（科目）

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| id | String | PK, UUID | 科目ID |
| name | String | NOT NULL | 科目名 |
| color | String | NOT NULL, default '#3B82F6' | 表示色 |
| userId | String | FK → User.id | 作成ユーザー |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

### StudyRecord テーブル（学習記録）

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| id | String | PK, UUID | 記録ID |
| date | DateTime | NOT NULL | 学習日 |
| durationMinutes | Int | NOT NULL | 学習時間（分） |
| memo | String | nullable | メモ |
| userId | String | FK → User.id | 記録ユーザー |
| subjectId | String | FK → Subject.id | 科目 |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

### Goal テーブル（目標）

| カラム名 | 型 | 制約 | 説明 |
|----------|----|------|------|
| id | String | PK, UUID | 目標ID |
| targetMinutes | Int | NOT NULL | 月間目標時間（分） |
| month | Int | NOT NULL | 対象月（1〜12） |
| year | Int | NOT NULL | 対象年 |
| userId | String | FK → User.id | 設定ユーザー |
| subjectId | String | FK → Subject.id | 対象科目 |
| createdAt | DateTime | NOT NULL, default now | 作成日時 |
| updatedAt | DateTime | NOT NULL, updatedAt | 更新日時 |

**ユニーク制約:** (userId, subjectId, year, month)

## Prisma Schema

```prisma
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
