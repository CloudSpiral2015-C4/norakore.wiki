「パッケージ・エクスプローラー」の何もないところで右クリック<br/>
　⇒　「Git」->「Git Repository as New Project」<br/>
　　⇒　GitHubのユーザー名、パスワードを入力<br/>
　　　⇒　URIに「https://github.com/CloudSpiral2015-C4/norakore.git」を入力<br/>
　　　　⇒　宛先は任意のローカルリポジトリのパスを指定<br/>
　　　　　⇒　「完了」<br/>

デプロイタスクに使うtomcatのwebappsへのパスを`build.properties`に記入しておいてください．

なぜか「bin」フォルダと「lib」フォルダだけ、コミット＆プッシュしても飛んでいってくれなかったので、上記の操作だけではエラーが出まくる。
とりあえず、GoogleDriveの「PBL2」にその二つのフォルダをいれておくので、各自ダウンロードして上記で指定したローカルリポジトリに追加してください。

##### 追記: 20151022 inomoto
（おそらくEclipseデフォルトの）gitignoreに\*.jarのエントリがあったのでlib/が追加されなかったらしい．  
なのでgitignoreにlib/\*を無視しない設定を追加してlib/\*.jarを追加しておいた．

ちなみにbin/はビルドした\*.classしか入ってないので，むしろリポジトリに追加しないほうがいい．同様にbuild/もignoreした．