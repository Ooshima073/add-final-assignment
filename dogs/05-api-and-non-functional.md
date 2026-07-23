# API・非機能要件

## API エンドポイント一覧

| メソッド | パス | 説明 |
|----------|------|------|
| POST | /api/auth/register | ユーザー登録 |
| GET | /api/records | 記録一覧取得（クエリで絞り込み） |
| POST | /api/records | 記録作成 |
| GET | /api/records/[id] | 記録詳細取得 |
| PUT | /api/records/[id] | 記録更新 |
| DELETE | /api/records/[id] | 記録削除 |
| GET | /api/subjects | 科目一覧取得 |
| POST | /api/subjects | 科目作成 |
| PUT | /api/subjects/[id] | 科目更新 |
| DELETE | /api/subjects/[id] | 科目削除 |
| GET | /api/goals | 目標一覧取得 |
| POST | /api/goals | 目標作成・更新（upsert） |
| GET | /api/stats | 統計データ取得 |

## 非機能要件

- レスポンスタイム: 画面遷移 1秒以内
- セキュリティ: パスワードはbcryptでハッシュ化、APIは認証セッション必須
- モバイル対応: Tailwind CSSによるレスポンシブデザイン
