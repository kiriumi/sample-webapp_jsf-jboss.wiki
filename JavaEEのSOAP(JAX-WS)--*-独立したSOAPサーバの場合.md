# 用語
## Endpoint
* 公開した処理を行うクラス

## Publisher 
* SOAPサーバを起動し、Endpointを公開するクラス

## wsimport コマンド
* Java標準のコマンドの１つ（{JAVA_HOME}/binにある)
* 引数にSOAP通信を受け付けているURLを指定することで、SOAPのクライアントクラスを自動生成してくれる
* keepオプション：Javaソースファイルも生成してくれる
* pオプション：SOAPのクライアントのクラスのパッケージを指定する

### 例
```bash
wsimport -keep -p jp.co.sample http://localhost:8081/soap/user?wsdl
```

# 実装手順
## SOAPサーバ
1. Endpointを作る
1. Publisherを作る
1. Publisherを実行してSOAPサーバを起動し、Endpointを公開する

## SOAPクライアント
1. wsimportコマンドで、SOAPのクライアントクラスを生成する
1. SOAPのクライアントクラスをJarにする
1. 上記JarをSOAPクライアント用のJavaアプリケーションにビルドパスを通し、実行する

## デメリット
* CDIができない（＝サーバ側でDBアクセスできない）
* Endpointを改修する度に、SOAPクライアントのクラスを生成し直す必要があり、手間
* 公開するURLが変わる度に、SOAPクライアントのクラスを生成し直す必要があり、手間

# 注意点
SOAPサーバは、Webアプリケーションとは異なるポートで公開が必要

### 参考
* [Web Service – Web Service Client（JAX-WS）のサンプル作成](https://www.early2home.com/blog/programming/java/post-590.html)
* [JAX-WS でさくっと作る Web サービス](http://a4dosanddos.hatenablog.com/entry/2016/06/19/214622)