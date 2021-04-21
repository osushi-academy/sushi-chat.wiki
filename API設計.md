## モデル
### ChatItemモデル
#### Messageモデル
```ts
type Message = {
  "id": string                   // アイテムID
  "topic_id": string             // トピックID
  "type": "message"              // コメントタイプ
  "icon_id": string              // アイコンID 
  "timestamp": number            // 経過時間のタイムスタンプ
  "content": string              // メッセージの内容
　"is_question": boolean         // 質問コメントかどうか
}
```

#### Reactionモデル
```ts
type Reaction = {
  "id": string                   // アイテムID
  "topic_id": string             // トピックID
  "type": "reaction"             // コメントタイプ
  "icon_id": string              // アイコンID 
  "timestamp": number            // 経過時間のタイムスタンプ
  "target": {
     "id": string                // リアクションを行なった対象のメッセージID
     "content": string           // リアクションを行なった対象のメッセージの内容
   }
}
```

#### ChatItemモデル
```ts
type ChatItem = Message | Reaction
```

### Topicモデル
```ts
type Topic = {
  "id": string
  "title": string
  "description": string
}
```

## コメントの送受信
### コメントを投稿する（`POST_CHAT_ITEM`）
#### メッセージの場合
Client to Sever 
```ts
{
  "type": "message"              // アイテムタイプ
  "id": string                   // フロントで生成したアイテムID
  "topic_id": string             // トピックID
  "content": string              // コメントの中身
  "isQuestion": boolean
}
```

#### リアクションの場合
Client to Sever 
```ts
{
  "type": "reaction"             // アイテムタイプ
  "id": string                   // フロントで生成したアイテムID
  "topic_id": string             // トピックID
  "reaction_to_id": string       // リアクションを送るメッセージのID
}
```

### コメントを配信する（`PUB_CHAT_ITEM`）
 - Server to Client

```ts
// 入力開始アクション
type InsertEditingAction = {
  type: "insert-editing",
  content: {
    id: string,
    topic_id: string
    icon_id: string
  }
}

// 入力中断アクション
type RemoveEditingAction = {
  type: "remove-editing"
  content: {
    "id": string
    "topic_id": string
  }
}

// 入力完了&チャット送信アクション
type ConfirmToSendAction = {
  type: "confirm-to-send",
  content: ChatItem
}

// チャット送信アクション（何らかの理由で入力中イベントが送信されていない状態でチャットが送信された場合）
type InsertChatItemAction = {
  type: "insert-chatitem",
  content: ChatItem
}
```

```ts
{
  actions: (InsertEditingAction | RemoveEditingAction | ConfirmToSendAction | InsertChatItemAction)[]
}
```


## 入力中の表示
### 入力開始を伝える（`START_EDIT`）
Client to Server
```ts
{
  "id": string        // フロントで生成したアイテムID
  "topic_id": string  // トピックID
}
```

### 入力終了を伝える（`END_EDIT`）
Client to Server
```ts
{
  "id": string        // フロントで生成したアイテムID
  "topic_id": string  // トピックID
}
```

## ルーム参加時
### ルームの参加を伝える（`ENTER_ROOM`）
Client to Server

[request]
```ts
{
  "room_id": string
  "icon_id": string
}
```

[response]
```ts
{
  "chatItems": Message[]
  "editingInfo": { id: number, topicId: number, iconId: number }[]
  "topics": Topic[]
  "active_user_count": number
}
```

### 新規ユーザーの入室を配信する（`PUB_ENTER_ROOM`）
Server to Client
```ts
{
  iconId: number
  activeUserCount: number
}
```

### ユーザーの退室を配信する（`PUB_LEAVE_ROOM`）
Server to Client
```ts
{
  iconId: number
  activeUserCount: number
}
```

## スタンプ
### スタンプを送信する（`POST_STAMP`）
```ts
{<empty>}
```

### スタンプを配信する（`PUB_STAMP`）
```ts
{
  count: number
}
```

## ルームを建てる
### ルームを立てる （`BUILD_ROOM`）
Client to Server

[request]
```ts
{
  "topics": Topics[]
}
```

[response]
```ts
{
  "room_id": Topics[]
}
```
