## コメントの送受信
### コメントを投稿する（`POST_COMMENT`）
  - Client to Sever 

#### メッセージの場合
```ts
{
  "type": "message"              // コメントタイプ
  "id": string                   // フロントで生成したID
  "content": string              // コメントの中身
}
```

#### リアクションの場合
```ts
{
  "type": "reaction"             // コメントタイプ
  "id": string                   // フロントで生成したID
  "reaction_to_id": string       // リアクションを送るメッセージのID
}
```


### コメントを配信する（`PUB_COMMENT`）
 - Server to Client

#### メッセージの場合
```ts
{
  "id": string                   // フロントで生成したID
  "type": "message"              // コメントタイプ
  "icon_id": string              // アイコンID 
  "timestamp": number            // 経過時間のタイムスタンプ
  "content": string              // メッセージの内容
}
```

#### リアクションの場合
```ts
{
  "id": string                   // フロントで生成したID
  "type": "reaction"             // コメントタイプ
  "icon_id": string              // アイコンID 
  "timestamp": number            // 経過時間のタイムスタンプ
  "reaction": {
     "id": string                // リアクションを行なった対象のメッセージID
     "content": string           // リアクションを行なった対象のメッセージの内容
   }
}
```

## 入力中の表示
### 入力開始を伝える（`START_INPUT`）
Client to Server
```ts
{<empty>}
```

### 入力終了を伝える（`END_INPUT`）
Client to Server
```ts
{<empty>}
```

