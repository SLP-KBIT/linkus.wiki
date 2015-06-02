## User

| 属性名 | 型 | 制約 | 初期値 | 概要 |
|---|---|---|---|---|
| sid | string | not null | | |
| name | string | not null | | |
| email | string | not null | | |
| laboratory | integer | not null | | |
| position | integer | not null | | |
| phone | string | not null | | |
| address | string | | | |
| birthday | datetime | | | |
| is_admin | boolean | not null | false | |
| is_active | boolean | not null | true | |

## Group

| 属性名 | 型 | 制約 | 初期値 | 概要 |
|---|---|---|---|---|
| name | string | not null | | |
| position | integer | not null | | |
| user_id | integer | not null | | |
