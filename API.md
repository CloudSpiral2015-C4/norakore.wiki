# にゃばたー関連

## /nyavatar
簡易にゃばたーのリストを取得する．  
フッターの「スキャにゃー」ボタン押したとき，または「探すページ」の入力フォームに場所を記入した後に「探す」ボタンを押したときに使用

#### parameters [GET]
* double lon: 現在位置（緯度）
* double lat: 現在位置（経度）

#### return
+ object NyavatarList
  + "list": [
    - object Nyavatar
    - object Nyavatar
    - ... ]

#### 使用例

```
request: [GET] /nyavatar?lon=34.7&lat=135.5
response: [JSON]
{"list":[
  {"date":"2015-10-30T23:11:12.033+09:00","iconID":"nullID","like":"0","location":{"lat":"0.0","lon":"0.0"},"lostCatID":"nullID","name":"arch","nyavatarID":"56337a80f8c3624575b05c0c","pictureID":"56337a80f8c3624574b05c0c"},
  {"date":"2015-10-31T00:21:24.507+09:00","iconID":"563374d831b1b0e408093a9f","like":"0","location":{"lat":"34.690083","lon":"135.1955112"},"lostCatID":"nullID","name":"archxxxx","nyavatarID":"56338af4f8c36245feee638d","pictureID":"56338af4f8c36245fdee638d"}
]}
```

#### 処理
##### サーバ
1. クエリとして受け取った「現在位置」を使って、決められた半径（緯度経度が±0.01°）の円内にいるにゃばたーオブジェクト全てをNyavatarsコレクションから取得
2. 取得したにゃばたーオブジェクトのリストをList&lt;Nyavatar>に変換して戻り値として返す

##### クライアント
1. 戻り値の中から写真IDとアイコンIDを使ってAPIを投げて、全ての戻り値を使って「簡易にゃばたーリスト」を画面に表示

#### 備考
サーチ範囲の大きさはサーバ側で指定する．現在はテスト用に超広範囲になっている．


## /mynyavatar
ユーザの所有しているにゃばたーを簡易にゃばたーのリストとして返す．
フッターの「Myにゃばたー」ボタンを押したときに使用．

#### parameters [GET]
* String userID: 検索されるユーザのユーザID

#### return
/nyavatarと同等
+ object NyavatarList
  + "list": [
    - object Nyavatar
    - object Nyavatar
    - ... ]

#### 使用例

```
request: [GET] /mynyavatar?userID=testUser
response: [JSON]
{"list":[
  {"date":"2015-10-30T23:11:12.033+09:00","iconID":"nullID","like":"0","location":{"lat":"0.0","lon":"0.0"},"lostCatID":"nullID","name":"arch","nyavatarID":"56337a80f8c3624575b05c0c","pictureID":"56337a80f8c3624574b05c0c"},
  {"date":"2015-10-31T00:21:24.507+09:00","iconID":"563374d831b1b0e408093a9f","like":"0","location":{"lat":"34.690083","lon":"135.1955112"},"lostCatID":"nullID","name":"archxxxx","nyavatarID":"56338af4f8c36245feee638d","pictureID":"56338af4f8c36245fdee638d"}
]}
```

#### 処理
##### サーバ
1. クエリとして受け取った「ユーザＩＤ」を使って、Usersコレクションの中からユーザオブジェクトを取得
2. ユーザオブジェクトの所持にゃばたーIDのリスト（nyavatars）を使って、Nyavatarsコレクションの中から所持にゃばたーオブジェクトを全て取得
3. 取得したにゃばたーオブジェクトをList<Nyavatar>に変換して戻り値として返す

##### クライアント
1. 戻り値の中から写真IDとアイコンIDを使ってAPIを投げて、全ての戻り値を使って「Myにゃばたーリストページ」を画面に表示



## /nyavatardetail
指定したにゃばたーIDのにゃばたー（詳細）を取得する．  
「Myにゃばたーページ」で任意のにゃばたーをタップ（クリック）したときに使用

#### parameters [GET]
* String nyavatarID: 取得するにゃばたーのID
* String userID: 検索されるユーザのユーザID

#### return
+ object NyavatarDetail

#### 使用例

```
request: [GET] /nyavatardetail?nyavatarID=56337a80f8c3624575b05c0c&userID=testUser
response: [JSON]
{"date":"2015-10-30T21:58:57.958+09:00","iconID":"nullID","isLiked":"false","like":"0","location":{"lat":"0.0","lon":"0.0"},"lostCatID":"nullID","name":"にゃんこたろうう","nyavatarID":"56336991f8c362456cb8884d","pictureID":"56336991f8c362456bb8884d","say":"お腹すいたにゃぁ～","type":"黒猫"}
```

#### 処理
##### サーバ
1. クエリとして受け取ったにゃばたーIDを使って、Nyavatarsコレクションの中からにゃばたーオブジェクトを取得
2. 取得したにゃばたーオブジェクトのlikeUsersの中にクエリとして受け取ったuserIDがあれば、NyavatarDetailのisLikedをtrueにする
3. 取得したにゃばたーオブジェクトのadvertisingIDがnullじゃなければ、NyavatarDetailのsayを広告（文章）に、nullならにゃばたーオブジェクトのsayをNyavatarDetailのsayにする
4. にゃばたーオブジェクト詳細（NyavatarDetail）を戻り値として返す

##### クライアント
1. 戻り値の中から写真IDとアイコンIDを使ってAPIを投げて、全ての戻り値を使って「Myにゃばたー詳細ページ」を画面に表示



## /register
新規にゃばたーを登録（アップロード）する．  
「アップロードページ」で「アップロード」ボタンを押したとき、ユーザが「もしかしてこの猫？」の中のどれも選択しなかったときに使用

#### parameters [POST]
登録したいにゃばたーの情報
+ String userID: ユーザID
+ String name: 猫名前
+ String type: 猫種類（不明有り⇒その際は、「この猫何猫API」を使用））
+ String picture: 猫写真（BASE64に変換後）
+ double lon: 位置情報（緯度）
+ double lat: 位置情報（経度）

#### return
* String nyavatarID: にゃばたーID
* int bonitos: かつお数

#### 使用例

```
request: [POST] /register
{"userID": "testUser", "name": "にゃんこたろう", "type": "黒猫", "picture": "data:image/jepg;base64, ...", "lon": 34.7, "lat": 135.5}
response: [JSON]

]}
```

#### 処理
##### サーバ
1. クエリとして受け取ったpictureをPicturesコレクションに追加
2. にゃばたーミニアイコンを選定（猫種類に合ったやつ）し、Iconsコレクションに追加
3. 猫写真ID、にゃばたーミニアイコンID、猫名前、猫種類、位置情報、アップロード時間をにゃばたーオブジェクトに追加
4. 猫がしゃべるセリフを決定して、にゃばたーオブジェクトに追加
5. ネコサーチAPIを位置情報をクエリとして投げて、アップロードされた猫情報と似てる猫があれば、その迷子猫情報が載ったサイトURLをにゃばたーオブジェクトに追加
6. にゃばたーオブジェクトをNyavatarsコレクションに追加
7. Usersコレクションの中からアップロードユーザのユーザオブジェクトを取得し、そのユーザオブジェクトのnyavatarsにアップロードされたにゃばたーオブジェクトのIDを追加
8. 戻り値として、アップロードされたにゃばたーオブジェクトのIDと、ランダムなかつお数を返す（その際、Usersコレクションのbonitosを追加することを忘れずに）

##### クライアント
1. 戻り値のにゃばたーIDをクエリとして、’ nyavatardetail ‘ APIを投げる
2. 戻り値の中の写真IDをクエリとして’ pic ’ APIを投げる、
     アイコンIDをクエリとして’ icon ’ APIを投げる
3. 全ての戻り値を画面に表示（「このにゃばたーゲットしたよ！」）
4. 戻り値のかつお数分だけ、画面上の「現在かつお数」に追加


## /like
にゃばたーの「likeUsers（お気に入り登録したユーザIDリスト）」にユーザを追加．  
「Myにゃばたー詳細ページ」で「いいね」ボタンを押したときに使用

#### parameters [GET]
* String nyavatarID
* String userID

#### return
* int like

#### 使用例

```
request: [GET] /like?nyavatarID=56337a80f8c3624575b05c0c&userID=testUser
response: [JSON]
{"like": 100}
]}
```

#### 処理
##### サーバ
1. クエリとして受け取ったnyavatarIDと一致するにゃばたーオブジェクトのlikeUsersにuserIDを追加
2. likeUsersの個数を戻り値として返す

##### クライアント
0. にゃばたーオブジェクト詳細(NyavatarDetail)のisLikedがtrueなら、「いいね」ボタンは押せない
1. 受け取ったlikeを画面に反映させる



## (未実装) /similaritycat
アップロードされた猫情報に類似したにゃばたーを返す．  
「アップロードページ」で「アップロード」ボタンを押したとき、または、にゃばたーリストを表示している画面で「見つけた」ボタンを押したときに使用

#### parameters [POST]
* String picture: BASE64でエンコード後の猫写真データ
* double lon: 現在位置（緯度）
* double lat: 現在位置（経度）
* String type: 猫種類（不明有り⇒その際は、「この猫何猫API」を使用）

#### return
+ list similarityNyavatarList: [object Nyavatar, ...]

#### 使用例

```
request: [POST] /similaritycat
{"picture": "data:image/jepg;base64, ...", "lon": 34.7, "lat": 135.5, "type": "アメリカン・ショートヘアー"}
response: [JSON]
{"similarityNyavatarList": [{ nyavatarID: "567a88...", name: "にゃんたろう", pictureID: "5625cd...", ... }, {}, {},...]}
]}
```

#### 処理
##### サーバ
1. クエリとして受け取ったパラメータ達を使って、Nyavatarsコレクションの中から、類似したにゃばたーオブジェクトを取得
2. 取得したにゃばたーオブジェクトをList<SimilarityNyavatar>に変換して戻り値として返す

##### クライアント
1. 戻り値として受け取ったにゃばたーリストを画面に表示（’picture’APIを投げる）
2. ユーザが表示したにゃばたーリストのうちどれかをタップしたなら、’ find ’ APIへ。どれもタップしなければ、’ register ’ APIへ



## /find
にゃばたーの最終発見時刻を更新し、ユーザににゃばたーとかつおをプレゼント．  
にゃばたーリストを表示している画面で「見つけた」ボタンを押した後に'findcheck'APIを投げてtrueだったとき、または、「アップロードページ」で「アップロード」ボタンを押した後に「もしかしてこの猫？」リストのうちどれかをタップした時に使用

#### parameters [GET]
* String nyavatarID: にゃばたーID
* String userID: ユーザID

#### return
* String nyavatarID: にゃばたーID
* int bonitos: かつお数

#### 使用例

```
request: [GET] /find?nyavatarID=56337a80f8c3624575b05c0c&userID=testUser
response: [JSON]
{"nyavatarID": "nya0001", "bonitos": 15}
]}
```

#### 処理
##### サーバ
1. クエリとして受け取ったnyavatarIDと一致するにゃばたーオブジェクトをNyavatarsコレクションの中から取得
2. 取得したにゃばたーオブジェクトのdateを現在時刻に変更
3. そのにゃばたーオブジェクトのnyavatarIDをユーザオブジェクトのnyavatarsに追加
4. ランダムなかつお数をユーザオブジェクトのbonitosに追加
5. そのnyavatarIDとランダムなかつお数を戻り値として返す

##### クライアント
1. 戻り値のnyavatarIDを使用して’ nyavatardetail ’ APIを投げて、戻り値を使って画面に表示（「このにゃばたーゲットしたよ！」）
2. 戻り値のかつお数分だけ、画面上の「現在かつお数」に追加



## （未実装）/findcheck
「見つけた」ボタンを押されたにゃばたーと、ユーザが写真ライブラリから選択した猫写真が類似しているかどうかをチェックして、'find'APIに投げる  
「見つけた」ボタンを押したときに使用（にゃばたーアップロード時の「もしかしてこの猫？」で選択された場合は、このAPIは呼ばれない）

#### parameters [GET]
* String nyavatarID: にゃばたーID
* String userID: ユーザID
* String pictureData: BASE64エンコード後の猫写真データ
* double lon: 現在位置（緯度）
* double lat: 現在位置（経度）


#### return
* api/findの戻り値 or null

#### 使用例

```
request: [POST] /findcheck
{"nyavatarID": "nya0001", "UserID": "user0001", "pictureData": "data:image/jepg;base64...", "lon": 34.7, "lat": 135.5}
response: [JSON]
{"nyavatarID": "nya0001", "bonitos": 15} or null
]}
```

#### 処理
##### サーバ
1. クエリとして受け取ったnyavatarIDと一致するにゃばたーオブジェクトをNyavatarsコレクションの中から取得
2. 取得したにゃばたーオブジェクトとpictureDataやlocationが類似していれば、userIDとnyavatarIDを使って’ find ’ APIを投げる
3. 類似していなければ、nullを戻り値として返す

##### クライアント
1. 戻り値がnullなら、「写真ライブラリから選択された猫写真は、選択されたにゃばたーと類似していない」旨を表示
2. 戻り値がnullでないなら、"find"APIのときと同じ

## /removenyavatar
DBから指定された にゃばたーを削除する．  
クライアントアプリには実装せず、DBを操作するために使用

#### parameters [GET]
* String nyavatarID: 削除したいにゃばたーID
* String userID: ユーザID

#### return
"success" or エラーメッセージ

#### 使用例

```
request: [GET] /removenyavatar?nyavatarID=563eb89357c3b0e46817658a
response: [JSON]
 "success"
```
```
request: [GET] /removenyavatar?nyavatarID=563eb89357c3b0e46817658a&userID=testUser
response: [JSON]
 "success"
```

#### 処理
##### サーバ
1. userIDがnullでない場合、指定されたユーザの持つnyavatarListの中から指定されたにゃばたーを削除
1. userIDがnullの場合、指定されたにゃばたーを持つユーザ全てに対してnyavatarListの中からにゃばたーを削除した後、DBからにゃばたーを削除
2. エラー無く終わった場合"success"を返す

#### 備考
userID を指定しなかった場合は、指定したにゃばたーを持つユーザ全てのMyにゃばたーリストから削除した後、にゃばたー本体を削除．  
userID を指定した場合は、そのユーザの持つMyにゃばたーリストの中から指定されたにゃばたーを削除.



# ユーザ関連

## /user
ユーザ情報を取得する．  
「ログインページ」で「ログイン」ボタンを押したとき、または、メインページ（猫部屋ページ）に戻ってきたときに使用．
ページ遷移の度に呼び出してもいいかも（アイテム交換、にゃばたーアップロードとか、リアルタイムにユーザ情報は変更されるため）

#### parameters [GET]
* String userID: ユーザID

#### return
+ object UserResult
  - String userID: ユーザID
  - String name: ユーザ名
  - int bonitos: 所持かつお数
  - list iconidList: [ iconID1, iconID2, ... ]
  - list itemidList: [ itemID1, itemID2, ... ]

#### 使用例

```
request: [GET] /user?userID=testUser
response: [JSON]
{"userID": "user0001", "name": "てすとユーザ", "bonitos": 1345, "iconidList": ["icon0001","icon0002","",...], itemidList: ["item0001","item0002","",...]}
```

#### 処理
##### サーバ
1. クエリとして受け取ったuserIDを使って、Usersコレクションの中から一致するユーザオブジェクトを取得する
2. 取得したユーザオブジェクトのnyavatarsを使って所持にゃばたーのミニアイコンIDリストを取得
3. 取得したユーザオブジェクトのitemidsを使って所持アイテムのIDリストを作成（ユーザオブジェクトのitemsは所持個数を把握するために重複アリになってるので、List<itemID>を作成するときは重複ナシにする）
4. userID, name, bonitos, iconidList, itemidListを戻り値として返す

##### クライアント
1. 戻り値のuserID, name, bonitosを画面に表示（メインページ（猫部屋ページ））
2. List<userID>を使用して’ icon ’ APIを投げてミニアイコン画像を取得し、猫部屋に表示 
3. フッターの「アイテム」ボタンを押されるときのために、itemidsは大事に持っておく


## /registeruser
ユーザを新規登録する.  
「ユーザ登録ページ」で「登録」ボタンを押したときに使用.  

#### parameters [POST]
* String userID: ユーザID
* String name: ユーザ名（表示名）
* String pass: パスワード
* String verificationPass: 確認用パスワード

#### return
+ object UserResult
  - String userID: ユーザID
  - String name: ユーザ名
  - int bonitos: 所持かつお数
  - list iconidList: [ iconID1, iconID2, ... ]
  - list itemidList: [ itemID1, itemID2, ... ]

#### 使用例

```
request: [POST] /registeruser
{ "userID": "insertUser", "name": "いんさーとゆーざ", "pass": "testPass", "verificationPass": "testPass" }
response: [JSON]
{"bonitos":"0","name":"いんさーとゆーざ","userID":"insertUser"}
※ iconidListとitemidList　は必ずnull
```

#### 処理
##### サーバ
1. 書式チェック
2. パスワードと確認用パスワードのチェック
3. userIDの重複チェック
4. Usersコレクションにユーザオブジェクトを追加（その際、nyavatarsとitemsは”[]”、sardinesは0、userTypeは”user”となる）
5. userIDとpassを使って ‘ user ’ APIを投げて、戻り値をそのまま返す

##### クライアント
1. ユーザ登録に成功しなかった場合は、その旨を表示
1. ユーザ登録に成功した場合は、’ user ’ APIを投げたときと同じ



## /login
ユーザIDとパスワードを指定して認証を行う．

#### parameters [GET]
* String userID: ユーザID
* String pass: パスワード

#### return
+ object VerifyResult
  - String userID: リクエストしたユーザID
  - bool result: 認証の可否
  - String message: 結果メッセージ

#### 使用例

```
request: [GET] /login?userID=testUser&pass=password
response: [JSON]
{"userID": "testUser", "result": true, "message": "ログインに成功しました"}
]}
```

```
request: [GET] /login?userID=testUser&pass=invalidpass
response: [JSON]
{"userID": "testUser", "result": false, "message": "パスワードが一致しません"}
]}
```

#### 処理
##### サーバ

##### クライアント



## /scanya
スキャにゃーを実行したユーザが取得したにゃばたーを返す.  
「スキャにゃーページ」で「スキャにゃー」ボタンを押したときに使用

#### parameters [POST]
+ String userID: ユーザID
+ double lon: 位置情報（緯度）
+ double lat: 位置情報（経度）
+ String itemID: 使用したアイテムID

#### return
* String nyavatarID: にゃばたーID
* int bonitos: かつお数

#### 使用例

```
request: [POST] /scanya
{ "userID": "scanyaUser", "lon": 135.69, "lat": 34.72, "itemID": "nullID" }
response: [JSON]
{ "bonitos": "10", "nyavatarID": "5634420531b1b0e4f6a4777f" }

```

#### 処理
##### サーバ
1. クエリとして受け取ったlon,latを使って、スキャにゃー候補となるにゃばたーの中から確率ルーレット（はずれあり）を回す（その際、すでに手に入れているにゃばたーであれば、「はずれ」とする）（ちなみに、itemIDが「またたび」のIDであれば、「はずれ」なし）
2. どれかのにゃばたーに当たった場合、userIDに一致するユーザオブジェクトをUsersコレクションの中から取得し、nyavatarsに当たったにゃばたーオブジェクトのIDを追加
3. 当たったにゃばたーオブジェクトのにゃばたーIDと、ランダムないわし数を戻り値として返す（その際、Usersコレクションのsardinesを追加することを忘れずに）
3. どれにも当たらなかった場合、nyavatarID="nullID", bonitos=0 を返す

##### クライアント
1. 戻り値としてのにゃばたーIDがnullIDじゃなければ、’ nyavatardetail ’ APIを投げて、NyavatarDetailの内容を画面に表示（「このにゃばたーゲットしたよ！」）
2. 戻り値のいわし数を画面上の「現在いわし数」に表示
3. nyavatarIDがnullIDなら、「あんにゃうん」だっけ。　その辺はあんじょうしてくれｂ






# アイテム関連

## （未実装）/itemids
全アイテムのIDリストを取得する．  
フッターの「ショップ」ボタンを押したときに使用

#### parameters [GET]
なし

#### return
* list itemids: 全アイテムのIDリスト
  - ["itemid1", "itemid2", "itemid3", ...]

#### 使用例

```
request: [GET] /itemids
response: [JSON]
{itemidList:  ["itemid1", "itemid2", "itemid3", ...]}
]}
```

#### 処理
##### サーバ
1. ItemsコレクションのIDだけを取得し、List<itemID>を作成
2. itemidsを戻り値として返す

##### クライアント
1. 戻り値のitemidsを使用して ‘ item ’ APIを投げて、戻り値のアイテムデータを画面に表示



# 外部APIプロキシ
これらのAPIの呼び出しURIは/norakore/api/{apiname}ではなく/norakore/**exapi**/{apiname}なので注意．

## exapi/nanineko

#### parameters [GET]
* String pictureID: 検索する写真のID

#### return
本家何猫APIの戻り値をそのまま返す
* list: [ ["猫種類1", ヒット率], ["猫種類2", ヒット率], ..., ["猫種類5", ヒット率] ]

レスポンスはapplication/jsonで返ってくる上にJSONとしてエラーの無いデータではあるが，
一つ一つの検索結果は**JSONオブジェクトではなくリスト**なので注意．


#### 使用例

```
request: [GET] exapi/nanineko?pictureID=56338af4f8c36245fdee638
response: [JSON]
[["Bambino_cat",0.23855368793010712],["Cymric",0.19740165770053864],["american_curl",0.12433081865310669],["bombay_cat",0.07376733422279358],["American_Keuda",0.06537336856126785]]
]}
```

#### 処理
##### サーバ

##### クライアント
このAPIは内部API(/register)から呼ぶためのものなのでクライアントの処理は無い




<!---

## /sample

#### parameters [GET]


#### return

#### 使用例

```
request: [GET] /mynyavatar?userID=testUser
response: [JSON]

]}
```

#### 処理
##### サーバ

##### クライアント

#### 備考

-->
