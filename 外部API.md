# この猫なに猫？API
> http://www.metadata.co.jp/whatcatAPIgaiyou.html

## 利用方法
1. ユーザ登録をしてuser/passを取得する
  * メールアドレス空欄でも通った
  * チーム用としてaws.consoleと同じuser/passで登録しました
2. http://whatcat.ap.mextractr.net/api_query に上記ユーザをbasic認証で追加し，判定したい画像のバイナリをPOSTする

## memo
* ファイルのアップロードはmultipart形式で受付
* ユーザ認証をせずにAPIを叩くと***502 Bad Gateway***が返ってくる
  * 401とか403とか407とかじゃないのかよ...

## 参考
basic認証の部分は削ってます

```
*   Trying 183.77.230.41...
* Connected to whatcat.ap.mextractr.net (183.77.230.41) port 80 (#0)
* Server auth using Basic with user 'medalhkr'
> POST /api_query HTTP/1.1
> Host: whatcat.ap.mextractr.net
> Authorization: Basic bWV==
> User-Agent: curl/7.45.0
> Accept: */*
> Content-Length: 30792
> Expect: 100-continue
> Content-Type: multipart/form-data; boundary=------------------------c65b439d4a4fa3c7
> 
< HTTP/1.1 100 Continue
< HTTP/1.1 200 OK
< Date: Sun, 01 Nov 2015 10:29:04 GMT
< Server: WSGIServer/0.1 Python/2.7.6
< Vary: Accept,Cookie
< X-Frame-Options: SAMEORIGIN
< Content-Type: application/json
< Allow: POST, OPTIONS
< Connection: close
< Transfer-Encoding: chunked
< 
* Closing connection 0
[["Bambino_cat",0.23855368793010712],["Cymric",0.19740165770053864],["american_curl",0.12433081865310669],["bombay_cat",0.07376733422279358],["American_Keuda",0.06537336856126785]]
```



# ネコサーチAPI
> http://www.neko-search.com/api_info.php

## 利用方法
公式ページの説明にあるようにパラメータを指定してGETする
> http://api.neko-search.com/v1/?type=(search|protect)&area=(都道府県名)

### type
> 'search'(探されている猫の情報)、もしくは'protect'(保護されている猫)を記述してください。  
> type自体の指定がない場合は両方を含むデータが返されます。

### area
> 都道府県名を記述してください。  
> 名称は○○県や○○府など、都道府県の文字まで記述してくださ  
> area自体の記述がない場合は全都道府県を含むデータが返されます。

## memo
戻り値のJSONは，日本語部分が**unicodeエスケープシーケンス形式**で表現されている

## 参考
`$ curl 'http://api.neko-search.com/v1/?type=search&area=京都府'`

```
{"units":[
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1685","name":"\u30de\u30ea","area":"\u4eac\u90fd\u5e9c\u4eac\u90fd\u5e02\u5317\u533a\u7d2b\u91ce\u77f3\u7adc\u753a","best_feature":"\u771f\u3063\u767d\u306e\u9577\u6bdb\u306e\u30da\u30eb\u30b7\u30e3\u7cfb\u3067\u3059","body_color":"\u771f\u3063\u767d","eye_color":"\u9ec4\u8272","pict_url":"http:\/\/www.neko-search.com\/img\/units\/26dca3d661f4662c1bf905c625c91dd6.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1654","name":"\u30d0\u30ed\u30f3","area":"\u4eac\u90fd\u5e9c\u4eac\u90fd\u5e02\u53f3\u4eac\u533a\u5d6f\u5ce8\u91ce\u6771\u7530\u753a","best_feature":"\u3057\u3063\u307d\u304c\u77ed\u304f\u3066\u82e5\u5e72\u307d\u3061\u3083\u3063\u3068\u3057\u3066\u3044\u307e\u3059\u3002","body_color":"\u30b0\u30ec\u30fc\u3067\u9ed2\u7e1e\u6a21\u69d8","eye_color":"\u30b0\u30ea\u30fc\u30f3","pict_url":"http:\/\/www.neko-search.com\/img\/units\/10c293cae52cd9f863753b740563f09f.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1648","name":"\u30cf\u30ca\u3061\u3083\u3093","area":"\u4eac\u90fd\u5e9c\u4eac\u90fd\u5e02\u4f0f\u898b\u533a\u6df1\u8349\u98ef\u98df\u753a","best_feature":"\u30d4\u30af\u30b7\u30fc\u3068\u30c9\u30e9\u30b4\u30f3\u30ea\u30fc\u306b\u4f3c\u305f\u96d1\u7a2e","body_color":"\u80cc\u4e2d\u306e\u67c4\u306f\u306f\u3063\u304d\u308a\u305b\u305a\u3001\u8336\u8272\u3068\u7070\u8272\u306e\u6bdb\u8272\u3067\u3059","eye_color":"\u9ec4\u8272\u3001\u9854\u306e\u5272\u306b\u5927\u304d\u304f\u611f\u3058\u307e\u3059\u3002","pict_url":"http:\/\/www.neko-search.com\/img\/units\/4647d924aa9062c86cdfcdf0f161cf6e.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1639","name":"\u3059\u307f\u308c","area":"\u4eac\u90fd\u5e9c\u4eac\u90fd\u5e02\u5de6\u4eac\u533a\u4e00\u4e57\u5bfa\u585a\u672c\u753a","best_feature":"\u5168\u8eab\u30b0\u30ec\u30fc\u3000\u8d64\u3044\u9996\u8f2a\u3092\u3057\u3066\u3044\u307e\u3059","body_color":"\u30b0\u30ec\u30fc","eye_color":"\u30b0\u30ea\u30fc\u30f3","pict_url":"http:\/\/www.neko-search.com\/img\/units\/nophoto.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1554","name":"\u30cf\u30ca","area":"\u4eac\u90fd\u5e9c\u4e2d\u4eac\u533a\u685d\u5c4b\u753a","best_feature":"\u30ad\u30b8\u30c8\u30e9","body_color":"\u8336\u3068\u9ed2","eye_color":"\u9ec4\u8272\u3063\u307d\u3044","pict_url":"http:\/\/www.neko-search.com\/img\/units\/b0e536b3ce4ed506d5823bfe3bd0c1f1.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1420","name":"\u30b3\u30f3","area":"\u4eac\u90fd\u5e9c\u4eac\u90fd\u5e02\u4e0b\u4eac\u533a\u77f3\u4e95\u7b52\u753a","best_feature":"\u30cf\u30c1\u30ef\u30ec \u9ed2\u3068\u767d\u3067\u3059\u3002","body_color":"\u9ed2\u3068\u767d\u306e\u30cf\u30c1\u30ef\u30ec","eye_color":"\u9ec4\u8272","pict_url":"http:\/\/www.neko-search.com\/img\/units\/676a346b1dd1d09cd4a8cf71f2e0ebe4.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1377","name":"\u30c6\u30c8","area":"\u4eac\u90fd\u5e9c\u4eac\u90fd\u5e02\u4f0f\u898b\u533a\u918d\u9190\u9ad8\u7551\u753a","best_feature":"\u9752\u306e\u9996\u8f2a\u3057\u3066\u3044\u3066\u9234\u3064\u304d\u3067\u3059\u3002","body_color":"\u30b0\u30ec\u30fc\u3068\u9ed2\u3001\u9996\u5468\u308a\u3068\u304a\u8179\u306f\u767d","eye_color":"\u9ed2\u76ee\u306e\u5468\u308a\u304c\u7dd1\u3001\u5168\u4f53\u306f\u9ec4\u8272","pict_url":"http:\/\/www.neko-search.com\/img\/units\/00caccf9e809c5b1757f672587a2e490.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1375","name":"\u3068\u306b\u3083\u30fc","area":"\u4eac\u90fd\u5e9c\u57ce\u967d\u5e02\u4e45\u4e16\u4e0a\u5927\u8c37","best_feature":"\u8336\u30c8\u30e9","body_color":"\u8336\u30c8\u30e9(\u8336\u8272\u306e\u864e\u6a21\u69d8\u3001\u767d\u306f\u6df7\u3056\u3063\u3066\u3044\u306a\u3044)","eye_color":"\u30b4\u30fc\u30eb\u30c9","pict_url":"http:\/\/www.neko-search.com\/img\/units\/bf94204c940ec93ea93d74782a8f839d.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1280","name":"\u3082\u3048","area":"\u4eac\u90fd\u5e9c\u57ce\u967d\u5e02\u5bcc\u91ce","best_feature":"\u767d\u9ed2\u306f\u3061\u308f\u308c","body_color":"\u767d\u9ed2","eye_color":"\u91d1\u8336\u8272","pict_url":"http:\/\/www.neko-search.com\/img\/units\/nophoto.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1099","name":"\u30df\u30e5\u30a6","area":"\u4eac\u90fd\u5e9c\u4e80\u5ca1\u5e02\u7be0\u753a\u5e83\u7530","best_feature":"\u304b\u306a\u308a \u5927\u304d\u3081\u3067\u3059\u3002","body_color":"\u767d\u3068\u9ed2  \u53bb\u52e2\u6e08\u307f","eye_color":"","pict_url":"http:\/\/www.neko-search.com\/img\/units\/nophoto.jpg"}
]}
```

```
{"units":[
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1685","name":"マリ","area":"京都府京都市北区紫野石竜町","best_feature":"真っ白の長毛のペルシャ系です","body_color":"真っ白","eye_color":"黄色","pict_url":"http:\/\/www.neko-search.com\/img\/units\/26dca3d661f4662c1bf905c625c91dd6.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1654","name":"バロン","area":"京都府京都市右京区嵯峨野東田町","best_feature":"しっぽが短くて若干ぽちゃっとしています。","body_color":"グレーで黒縞模様","eye_color":"グリーン","pict_url":"http:\/\/www.neko-search.com\/img\/units\/10c293cae52cd9f863753b740563f09f.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1648","name":"ハナちゃん","area":"京都府京都市伏見区深草飯食町","best_feature":"ピクシーとドラゴンリーに似た雑種","body_color":"背中の柄ははっきりせず、茶色と灰色の毛色です","eye_color":"黄色、顔の割に大きく感じます。","pict_url":"http:\/\/www.neko-search.com\/img\/units\/4647d924aa9062c86cdfcdf0f161cf6e.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1639","name":"すみれ","area":"京都府京都市左京区一乗寺塚本町","best_feature":"全身グレー　赤い首輪をしています","body_color":"グレー","eye_color":"グリーン","pict_url":"http:\/\/www.neko-search.com\/img\/units\/nophoto.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1554","name":"ハナ","area":"京都府中京区桝屋町","best_feature":"キジトラ","body_color":"茶と黒","eye_color":"黄色っぽい","pict_url":"http:\/\/www.neko-search.com\/img\/units\/b0e536b3ce4ed506d5823bfe3bd0c1f1.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1420","name":"コン","area":"京都府京都市下京区石井筒町","best_feature":"ハチワレ 黒と白です。","body_color":"黒と白のハチワレ","eye_color":"黄色","pict_url":"http:\/\/www.neko-search.com\/img\/units\/676a346b1dd1d09cd4a8cf71f2e0ebe4.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1377","name":"テト","area":"京都府京都市伏見区醍醐高畑町","best_feature":"青の首輪していて鈴つきです。","body_color":"グレーと黒、首周りとお腹は白","eye_color":"黒目の周りが緑、全体は黄色","pict_url":"http:\/\/www.neko-search.com\/img\/units\/00caccf9e809c5b1757f672587a2e490.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1375","name":"とにゃー","area":"京都府城陽市久世上大谷","best_feature":"茶トラ","body_color":"茶トラ(茶色の虎模様、白は混ざっていない)","eye_color":"ゴールド","pict_url":"http:\/\/www.neko-search.com\/img\/units\/bf94204c940ec93ea93d74782a8f839d.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1280","name":"もえ","area":"京都府城陽市富野","best_feature":"白黒はちわれ","body_color":"白黒","eye_color":"金茶色","pict_url":"http:\/\/www.neko-search.com\/img\/units\/nophoto.jpg"},
{"site_url":"http:\/\/www.neko-search.com\/unit.php?id=1099","name":"ミュウ","area":"京都府亀岡市篠町広田","best_feature":"かなり 大きめです。","body_color":"白と黒  去勢済み","eye_color":"","pict_url":"http:\/\/www.neko-search.com\/img\/units\/nophoto.jpg"}
]}
```