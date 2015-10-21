20151017 inomoto

# やったこと

macでjdkとtomcatをインストールして，alpacaをビルド -> tomcatからAPIアクセスをできるようにした．  
java7/8, tomcat7/8 それぞれ全組み合わせでできた．  
色々試行錯誤したあとに書いてるので，準備手順とか抜けてるかも．

ただし，デプロイサーバではjava7, tomcat7が動いているのでこだわりがなければこの構成のがよさげ．

## 環境
* Macbook Air Mid 2013
* El Capitan

# 手順
## eclipse svn alpaca
適当にやってください．alpaca_ansだとパスの関係なのかnotfoundだった．特に調べてない．
* Eclipseのインストールと日本語化 (http://kengo92i.hatenablog.jp/entry/2015/10/19/204045)
* EclipseのTomcatプラグインのインストール (http://kengo92i.hatenablog.jp/entry/2015/10/20/164619)

## jdk
Oracle公式より拾ってきてインストール．
* http://www.oracle.com/technetwork/jp/java/javase/downloads/jdk7-downloads-1880260.html
* http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

## tomcat
brewで拾ってくる．
* `$ brew install homebrew/versions/tomcat7  # tomcat7`
* `$ brew install tomcat  # tomcat8`

### CORSフィルター
tomcatにCORSフィルターのライブラリをセットアップする．

    $ cd /usr/local/Cellar/tomcat*/****/libexec/lib  
    $ curl -OL http://search.maven.org/remotecontent?filepath=com/thetransactioncompany/cors-filter/2.1.2/cors-filter-2.1.2.jar  
    $ curl -OL http://search.maven.org/remotecontent?filepath=com/thetransactioncompany/java-property-utils/1.9.1/java-property-utils-1.9.1.jar

tomcatのパスは適当に読み替えてください．

## mongodb
    $ brew install mongodb
    $ mongod --config /usr/local/etc/mongod.conf --fork  # mongod起動

# 結果
以下のAPIが動いた．
* http://localhost:8080/alpaca/api/report
* http://localhost:8080/alpaca/api/like

ただ，mongo初回起動の時は微妙にうまく行かず，APIを叩いたあとにmongodをkillしないとレスポンスがこなかった．