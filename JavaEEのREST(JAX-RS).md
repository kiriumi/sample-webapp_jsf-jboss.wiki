# 概要
* JAX-RS：JavaEEのWebAPIの１つ。RESTfulなWebサービスを作るための機能

# 実装方法
1. Applicationを拡張し、@ApplicationPathに既定のULRパスを指定したクラスを作る
1. URLパスに紐づく処理を行うクラス・メソッドを作成する
```java
@ApplicationPath("webresources")
public class RestConfig extends Application {
}
```
```java
@Path("ping")
public class PingPongResource {

	/**
	 * 以下URLで実行される
	 * http://localhost:8080/sample-webapp-jsf/webresources/ping
	 * @return
	 */
	@GET
	public String pong() {
		return "Pong";
	}
}
```
# 認証・認可
## 概要
* 公開しているAPIを使ってよいユーザ・権限であるか判断するため

### 認証・認可の必要性
#### 社外システム：不要
* 誰もが利用する
* 誰が利用して良い（公開してよい情報を返す）APIのみ公開する

* 社内：必要
#### 社内システム：必要
* 社員が利用する
* APIを使って良いユーザー・権限があるか確認が必要
* 社員が利用するため、簡易な認証（Basic認証）で十分

※APIを使って良い社内システムかどうかは、インフラがファイアウォールで設定

## 認可
