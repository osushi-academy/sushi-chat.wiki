# Githubの運用フロー
## レビュー
フロント・サーバーともに1人以上のapproveでマージ。基本的にレビュワーがマージする。

## ブランチ名
`/{ユーザー名}/{front or server}/xxxxx`

## デプロイ（フロントエンド）
`main`ブランチは自動でVercelにデプロイされる（はず）

## ディレクトリ構成
```
sushi-chat
├── README.md
├── docker-compose.yml
├── app ... フロントエンド
│   ├── Dockerfile
│   └── front ... Nuxtのプロジェクト
│       ├── assets
│       ├── components
│       ├── layouts
│       ├── middleware
│       ├── node_modules
│       ├── nuxt.config.js
│       ├── package.json
│       ├── pages
│       ├── plugins
│       ├── README.md
│       ├── static
│       ├── store
│       └── test
```

# 開発ルール
## テスト
できればやる。