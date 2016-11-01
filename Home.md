Welcome to the phoenix wiki!

#起動関連
```console
#psql起動
$ sudo service postgresql start

# phoenix起動
$ mix phoenix.server
```

#パッケージはここ
https://hex.pm/

```console:rails
$ vim Gemfile
$ bundle install --path vendor/bundle
```

```console:phoenix
$ vim mix.exs
$ mix deps.get
```