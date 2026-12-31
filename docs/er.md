# devlinks データベース設計（ER図）

## 1. ER図
erDiagram
    users ||--o{ works : "所有する (1対多)"

    users {
        string id PK "ユーザーID（システム内部用・UUID等）"
        string username UK "公開URL用ID（/[username]）"
        string email UK "ログイン識別用メールアドレス"
        string display_name "表示名"
        string bio "自己紹介文（NULL可）"
        datetime created_at "作成日時"
        datetime updated_at "更新日時"
    }

    works {
        string id PK "作品ID（UUID等）"
        string user_id FK "所有者のusers.id"
        string title "作品タイトル"
        string url "作品URL"
        string description "作品説明文（NULL可）"
        datetime created_at "作成日時"
        datetime updated_at "更新日時"
    }
## 2. テーブルごとの制約・設計メモ
### users（ユーザー）
| 列名 | 型 | 制約 | 役割 |
|---|---|---|---|
| `id` | TEXT | PK, NOT NULL | 不変の内部識別子（URL変更に耐えるため `username` と分離） |
| `username` | TEXT | UNIQUE, NOT NULL | 公開ページのURLに使う一意の文字列 |
| `email` | TEXT | UNIQUE, NOT NULL | GitHub/Googleログイン時の識別用 |
| `display_name` | TEXT | NOT NULL | 画面に表示される名前 |
| `bio` | TEXT | NULL可 | 自己紹介文（未入力でも登録可） |
| `created_at` | TIMESTAMP | NOT NULL | 登録日時 |
| `updated_at` | TIMESTAMP | NOT NULL | 最終更新日時 |

### works（作品リンク）
| 列名 | 型 | 制約 | 役割 |
|---|---|---|---|
| `id` | TEXT | PK, NOT NULL | 作品ごとの一意な識別子 |
| `user_id` | TEXT | FK (`users.id`), NOT NULL | 持ち主ユーザーとの紐づけ（親削除時は連鎖削除 `ON DELETE CASCADE`） |
| `title` | TEXT | NOT NULL | 作品タイトル |
| `url` | TEXT | NOT NULL | 遷移先のURL |
| `description` | TEXT | NULL可 | 作品の説明文（空欄でも登録可） |
| `created_at` | TIMESTAMP | NOT NULL | 作成日時 |
| `updated_at` | TIMESTAMP | NOT NULL | 最終更新日時 |

## 3. 設計上のルール・今は入れないもの
- 無料枠（1ユーザーあたり3件まで）の制限はアプリ側の処理でチェックする。
- 認証用ライブラリが要求する補助テーブル（セッション等）は、ログイン実装の日に追加する。
- 有料プラン用の列（`plan` など）はスコープ外のため今は作らず、必要になったときにマイグレーションで追加する。