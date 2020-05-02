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