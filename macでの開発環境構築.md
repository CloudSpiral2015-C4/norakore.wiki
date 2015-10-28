pbl.zip相当の環境をmacに構築する

# やったこと

* jdk, tomcat, httpd, mongoをインストール
* localhost/*/apiでtomcatのapiにアクセスできるようにする
* httpdでworkspace上の*/webにアクセスできるようにする


## 各種バージョンなど
デプロイサーバではそれぞれ以下のバージョンになっているので，ここでもそれに合わせる．

* httpd 2.2
* java 7
* tomcat 7

java / tomcatについては，java7/8, tomcat7/8 それぞれ全組み合わせでできたが，
特にこだわりがなければデプロイサーバに合わせるといいと思う．

# 手順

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


## httpd
こちらもbrewにて．

    $ brew install homebrew/apache/httpd22

### ポート変更
brewのhttpdはデフォルトのポートが8080になっているので，普通の80に変更する．

`/usr/local/etc/apache2/2.2/httpd.conf`  
` Listen 8080 -> Listen 80`

### /webへのアクセス
workspaceの/web/にアクセスできるようにする．

理想的にはhttpd.confでaliasを設定すべきだが，パーミッションとかでうまく行かなかったので
DocumentRootにシンボリックリンクを貼って対応する．

以下は`~/Documents/norakore`がプロジェクトのディレクトリになっている場合．

    $ mkdir /usr/local/var/www/htdocs/norakore  
    $ ln -s ~/Documents/norakore/web /usr/local/var/www/htdocs/norakore/


### tomcatへのアクセス
Port80でtomcatにアクセスする．

`/usr/local/etc/apache2/2.2/conf.d/proxy_ajp.conf (new file)`  

```
# for tomcat
ProxyPassMatch ^/(.*)/api/(.*) ajp://localhost:8009/$1/api/$2
```

### httpdの起動 / 再起動

    $ sudo apachectl start
    $ sudo apachectl restart


## mongodb
    $ brew install mongodb
    $ mongod --config /usr/local/etc/mongod.conf --fork  # mongod起動



# memo
mongo初回起動の時はAPIの動作が微妙にうまく行かず，APIを叩いたあとにmongodをkillしないとレスポンスがこなかった．