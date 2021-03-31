### メッセージを投稿する（`POST_COMMENT`）
  - Client to Sever 

#### コメントの場合
```ts
{
  "type": "comment"              // メッセージタイプ
  "id": string                   // フロントで生成したID
  "content": string              // コメントの中身
}
```

#### リアクションの場合
```ts
{
  "type": "reaction"             // メッセージタイプ
  "id": string                   // フロントで生成したID
  "reaction_to_id": string       // リアクションを送るメッセージのID
}
```


### コメントを配信する（`PUB_COMMENT`）
 - Server to Client

```ts
{
  "id": string                   // フロントで生成したID
  "type": "comment"              // メッセージタイプ
  "icon_id": string              // アイコンID 
  "timestamp": number            // 経過時間のタイムスタンプ
  "content": string              // メッセージの内容
}
```

```ts
{
  "id": string                   // フロントで生成したID
  "type": "comment"              // メッセージタイプ
  "icon_id": string              // アイコンID 
  "timestamp": number            // 経過時間のタイムスタンプ
  "reaction": {
     "id": string                // リアクションを行なった対象のメッセージID
     "content": string           // リアクションを行なった対象のメッセージの内容
   }
}
```




