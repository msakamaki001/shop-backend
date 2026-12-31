```mermaid
sequenceDiagram
    actor Admin as かんりしゃ
    participant Auth as 認証
    participant Menu as メニュー
    participant Product as 商品
    participant Output as 出力

    Admin->>Auth: ログイン
    alt 認証成功
        Auth->>Menu: せんい
    else 認証失敗
        Auth-->>Admin: パスワードエラー
    end

    Menu->>Product: CRUD
    Product-->>Menu: もどる

    Product->>Output: データ
    Output-->>Menu: もどる

    Menu->>Output: CSV出力
    Auth-->>Admin: もどる
```
