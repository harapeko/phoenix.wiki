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

##コマンド確認
`$ mix -h`

[Rails(Ruby)と比べて理解するPhoenix(Elixir)〜コマンド編〜](http://qiita.com/konumashuri/items/923a45bec80b771d9372)

>mixはrailsで言うrakeとrails gなどの両方の役割を持っています。

##ルーティング追加
[elixir on phoenix ルーティングの書き方についてまとめてみた](http://qiita.com/su_mi/items/1ec1df829a2325ff71bc)
scope "/"のほうがウェブ
scope "/api"のほうがAPI