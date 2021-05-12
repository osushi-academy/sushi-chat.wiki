# Githubの運用フロー
## レビュー
フロント・サーバーともに1人以上のapproveでマージ。基本的にレビュワーがマージする。

## ブランチ命名規則
`/{ユーザー名}/{front or server}/xxxxx`

## コミット命名規則
```
feat: A new feature
fix: A bug fix
docs: Documentation only changes
style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)
refactor: A code change that neither fixes a bug nor adds a feature
perf: A code change that improves performance
test: Adding missing or correcting existing tests
chore: Changes to the build process or auxiliary tools and libraries such as documentation generation
```
[参考](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#type)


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