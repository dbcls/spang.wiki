`LWP::Protocol::https` がないために、エラーになることがある。
```
$ spang endpoint -G
501 Protocol scheme 'https' is not supported (LWP::Protocol::https not installed)
--
LWP will support https URLs if the LWP::Protocol::https module
is installed.
```
=> `cpanm` を使ってインストールする。
```
$ cpanm LWP::Protocol::https
```

### Todo
* tdprunを整理する
  * 結果を描画するには、dotコマンドが必要
    * Linuxにインストールする場合: `$ sudo apt install graphviz`
