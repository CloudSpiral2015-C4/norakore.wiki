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