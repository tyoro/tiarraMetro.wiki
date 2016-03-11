#1 tiarraMetro Wiki

##1.2 概要
tiarra の WEB フロントエンド tiarraMetro に関する Wiki です。

インストールに関しては、下記の記事を参考に気合で何とかしてください。

[tiarraMetro *  導入 *  tyoro.exe](http://exe.tyo.ro/tiarrametro/introduction.html)

##1.2 パラメータ

こちらでは conf.yml で設定できる項目について説明しています。
なお、設定例などはパッケージ内の [misc/conf.yml.min](https://github.com/tyoro/tiarraMetro/blob/master/misc/conf.yml.min) や [misc/conf.yml.full](https://github.com/tyoro/tiarraMetro/blob/master/misc/conf.yml.full) などを参考にしていただく事もできます。

まだまだ書きかけ。

###1.2.3 システムの設定

* my_name

自身の表示名。
irc にログインしている ID に関係なく、こちらで設定した 名前が自分の名前として使われる。
wide などでは名前が被っている時に勝手に短縮されたりsufixが付いたりするが、そーゆーものは反映されない。


* password_md5

パスワードの設定。
デフォルトのパスワードは 0000 となっている為、実際に運用する際はこちらのパラメータでパスワードを設定してあげる。

* データベース系 

DATABASE_HOST,DATABASE_ID,DATABASE_PASS,DATABASE_NAME
各自名前通り。
インストールの手引きなどを参照。


* tiarra_socket_name

unix ソケットのソケット名。
インストールの手引きなどを参照。

* mountPoint
URLのパスを設定。
ドメインのトップに設置できない場合、こちらに設置先までのパスを設定する。


* cookie_save_time
* base_uri
* search_log_around_num

* update_time

更新を確認する時間。
デフォルトだと3秒感覚。

###1.2.5 表示設定

* page_title

ブラウザのタイトル欄に表示する文字を設定する。

* theme
* accent
* style
* channel_list_label
* channel_list_sort

* wallparper

* on_icon
* on_twitter_link

nick の横に twitter のアイコンを表示する。


* on_image

画像を展開表示する。
1 を設定すると50%縮小した画像に(縦は最大150px)
2 を設定すると50px固定に縮小し、クリックで原寸表示となる。

* emoji
* template
* icon_server_uri

* alias
* auto_tail_delete

他者の nick を置換したり、wide ネット等で付与される nick 末尾の _ を排除する。
これにより、表示される nick を固定でき、on_icon 等で表示する twitter icon などが正しく表示される。

* side_channel_list
* single_mode

* web_notification

WEB_Notification による通知を受ける。


###1.2.4 機能の有効化・設定

* shorten_url
* shorten_url_api_key
* expand_url

* pickup_word
* pickup_channel

* disable_swipe
* disable_icon_hideout

* channel_filter

チャンネル一覧に表示しないチャンネルを設定する。

* patrol_channel

投稿欄下部にあるバー(通称便利棒)をクリックした際に、未読とキーワードヒットが存在しない場合、
設定したチャンネルを巡回する事ができる。




###1.2.5 ポップアップメニューに関する設定
* log_popup_menu
* quickpost_auto_close

TwitterIRCGateway を利用している場合の fav や re、rt 、FacebookIRCGateway の like など、
チャンネルの suffix 毎にポップアップするメニューを切り替える機能。
![ポップアップメニューのサンプル画像](http://exe.tyo.ro/tiarraMetro/popupmenu.png)

けっこう複雑に設定できるが、詳細は [misc/conf.yml.full](https://github.com/tyoro/tiarraMetro/blob/master/misc/conf.yml.full) を参照。

###1.2.6 キーマッピング
* keymapping

チャンネルの切り替えや、ログを読み進める際に使えるキーマッピングを設定する
詳細は [misc/conf.yml.full](https://github.com/tyoro/tiarraMetro/blob/master/misc/conf.yml.full) を参照。