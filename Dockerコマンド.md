## フロント
### コンテナ起動
`docker-compose up` コンテナを起動。自動的に`yarn run dev` が実行されるようになっている

http://localhost:3000 にページが表示される

`docker-compose down` コンテナを停止します

### コンテナ操作
`docker-compose run <image名> <コマンド>` 単独のイメージを操作する

`docker-compose run --rm <image名> <コマンド>` 単独コンテナ終了時に、コンテナ自動的に削除

`docker-compose exec app /bin/sh` appのコンテナに入る。他のコンテナも同様に。この場合shコマンドが使える

出る場合はexit

### 凡例
- 依存関係がおかしくなってupがきかない。runコマンドでnode_modulesを消したい。

`docker-compose run --rm app /bin/sh -c "cd app/front && rm -rf node_modules/"`