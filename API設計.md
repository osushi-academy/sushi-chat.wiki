### メッセージを投稿する（`POST_COMMENT`）
  - Client to Sever 

#### コメントの場合
```js
{
  "type": "comment"              // メッセージタイプ
  "id": string                   // フロントで生成したID
  "content": string              // コメントの中身
}
```

#### リアクションの場合
```js
{
  "type": "reaction"             // メッセージタイプ
  "id": string                   // フロントで生成したID
  "reaction_to": string          // リアクションを送るメッセージのID
}
```


### コメントを配信する（`PUB_COMMENT`）
 - Server to Client
```
{
  "id": string
  "type": "comment"
  "iconId": string
  "timestamp": number
  "content": string
}
```

```
{
  "id": string
  "type": "reaction"
  "iconId": string
  "timestamp": number
  "reaction_to": number
  "reaction_content": string
}
```




