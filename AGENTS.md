# AGENTS.md

このファイルはAIエージェント（Claude等）がこのリポジトリで作業する際のガイドラインを定義します。

---

## プロジェクト概要

**学習記録アプリ（Study Tracker）**  
Next.js + TypeScript + Prisma + SQLite で構築する学習時間管理Webアプリ。

詳細仕様は `specification.md` を参照。

---

## 技術スタック

- **Next.js 14** (App Router)
- **TypeScript** (strict mode)
- **Prisma** (ORM)
- **SQLite** (開発DB)
- **Tailwind CSS** (スタイリング)
- **NextAuth.js** (認証)
- **React Hook Form + Zod** (フォーム・バリデーション)
- **Recharts** (グラフ)

---

## ディレクトリ規則

```
src/
├── app/           # Next.js App Router のページ・レイアウト・APIルート
│   ├── (auth)/    # 認証不要ページ群（ログイン・登録）
│   └── (app)/     # 認証必須ページ群
├── components/    # Reactコンポーネント
│   ├── ui/        # Button, Input, Modal など汎用UI
│   ├── layout/    # Header, Sidebar, Footer
│   └── charts/    # グラフ系コンポーネント
├── lib/           # ユーティリティ・設定
│   ├── prisma.ts  # Prismaクライアントシングルトン（必ずここからimport）
│   ├── auth.ts    # NextAuth設定
│   └── validations.ts  # Zodスキーマ定義
└── types/
    └── index.ts   # 共通型定義
```

---

## コーディング規則

### 全般
- TypeScript の `strict: true` を維持する。`any` 型の使用は禁止。
- ESLint・Prettier の設定に従うこと。
- コンポーネントは関数コンポーネントのみ使用（クラスコンポーネント禁止）。
- `export default` はページコンポーネントのみ。その他は named export を使用。

### ファイル命名規則
| 対象 | 規則 | 例 |
|---|---|---|
| コンポーネント | PascalCase | `StudyRecordForm.tsx` |
| ユーティリティ・lib | camelCase | `formatDuration.ts` |
| 型定義 | PascalCase (型名) | `StudyRecord`, `Subject` |
| APIルート | Next.js規則 | `route.ts` |

### Prisma
- Prismaクライアントは `src/lib/prisma.ts` のシングルトンを使用すること。直接 `new PrismaClient()` は禁止。
- マイグレーションは `npx prisma migrate dev --name <変更内容>` で作成。
- スキーマ変更後は必ず `npx prisma generate` を実行。

### 認証
- API Route では必ず `getServerSession()` でセッションを検証してから処理する。
- 未認証の場合は `401` を返す。
- クライアントコンポーネントでは `useSession()` フックを使用。

### APIレスポンス形式
```typescript
// 成功
{ data: T }

// エラー
{ error: string }
```

### バリデーション
- フォームバリデーションは Zod スキーマを `src/lib/validations.ts` に定義。
- APIルートでも同じZodスキーマを使ってサーバーサイドバリデーションを行う。

---

## コマンド一覧

```bash
# 開発サーバー起動
npm run dev

# ビルド
npm run build

# 型チェック
npx tsc --noEmit

# Lintチェック
npm run lint

# DBマイグレーション
npx prisma migrate dev --name <説明>

# Prismaクライアント生成
npx prisma generate

# Prisma Studio（DB GUI）
npx prisma studio

# シードデータ投入
npx prisma db seed
```

---

## 実装の優先順位

AIエージェントが機能を実装する際は以下の順序で進めること。

1. **Prismaスキーマ・マイグレーション** - DBの土台を先に確定
2. **型定義** (`src/types/index.ts`) - 全体で共有する型を定義
3. **Zodバリデーション** (`src/lib/validations.ts`) - バリデーションルールを定義
4. **APIルート** (`src/app/api/`) - バックエンドロジックを実装
5. **UIコンポーネント** (`src/components/`) - 汎用パーツを作成
6. **ページ** (`src/app/(app)/`) - 画面を組み立てる

---

## 注意事項

- `specification.md` の仕様と矛盾する実装をしないこと。仕様変更が必要な場合は `specification.md` も同時に更新する。
- 環境変数は `.env` で管理し、`.env.example` にキーのみを記載する。シークレットをコードにハードコードしない。
- SQLiteのDBファイル（`*.db`, `*.db-journal`）は `.gitignore` に追加する。
- `node_modules/` や `.next/` はコミットしない。
- コンポーネントに直接データフェッチロジックを書かない。APIルート経由で取得する。

---

## 環境変数

| 変数名 | 説明 | 例 |
|---|---|---|
| `DATABASE_URL` | SQLite接続URL | `file:./dev.db` |
| `NEXTAUTH_SECRET` | NextAuth署名シークレット | ランダム文字列 |
| `NEXTAUTH_URL` | アプリのベースURL | `http://localhost:3000` |
