Welcome to the phoenix wiki!

#起動関連
```console
#psql起動
$ sudo service postgresql start

# phoenix起動
$ mix phoenix.server
```

#参考URL
##Erlang
[Erlang](http://www.erlang.org/)

##Elixir
[Elixir](http://elixir-lang.org/)

[Elixir shool](https://elixirschool.com/jp/lessons/basics/basics/)

##psql
[PostgreSQLの基本的なコマンド](http://qiita.com/H-A-L/items/fe8cb0e0ee0041ff3ceb)

tableの中身どうやってみるんだっけーってなったのでメモ

```
$ psql
\l #データベース一覧の表示
\c データベース名 #データベースの選択
\dt #テーブル一覧の表示
\d テーブル名 #テーブル構造の表示
```

##コマンド確認
`$ mix -h`

[Rails(Ruby)と比べて理解するPhoenix(Elixir)〜コマンド編〜](http://qiita.com/konumashuri/items/923a45bec80b771d9372)

>mixはrailsで言うrakeとrails gなどの両方の役割を持っています。

##ルーティング追加
[elixir on phoenix ルーティングの書き方についてまとめてみた](http://qiita.com/su_mi/items/1ec1df829a2325ff71bc)

scope "/"のほうがウェブ

scope "/api"のほうがAPI

/adminみたいなのを作りたい時
```
scope "/admin", as: :admin do
  pipe_through :browser # Use the default browser stack

  resources "/users", UserController, except: [:new, :create]
end


# $ mix phoenix.routes 
admin_user_path  GET     /admin/users           UserController :index
admin_user_path  GET     /admin/users/:id/edit  UserController :edit
admin_user_path  GET     /admin/users/:id       UserController :show
admin_user_path  PATCH   /admin/users/:id       UserController :update
                 PUT     /admin/users/:id       UserController :update
admin_user_path  DELETE  /admin/users/:id       UserController :delete

```