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
* 誰が利用しても良い（公開していい情報を返す）APIのみ公開する

* 社内：必要
#### 社内システム：必要
* 社員が利用する
* APIを使って良いユーザー・権限があるか確認が必要
* 社員が利用するため、簡易な認証（Basic認証）で十分

※APIを使って良い社内システムかどうかは、インフラがファイアウォールで設定

## 認証の実装
### 方式
* リクエスト～API実行、の間にフィルターを作り、そこで認証を行う

### 実装手順
#### 認証を行うフィルタークラスを作る
* ContainerRequestFilter（フィルターのインターフェース）をimplementsする
* @Providerと@PreMatchingをクラスに付ける

#### ContainerRequestFilter#filterを実装する
* Basic認証を行う
* SecurityContextにプリンシパルとロールを設定する
```java
@Provider
@PreMatching
@Priority(Priorities.AUTHENTICATION)
public class WebResourceSecurityFilter implements ContainerRequestFilter {

    @Override
    public void filter(final ContainerRequestContext requestContext) throws IOException {

        // Basic認証を行い、ユーザー名とロールを取得する（※過程は省略）
        String name = "ユーザー名";
        List<String> roles = Arrays.asList("admin", "user");

        // SecurityContextにプリンシパルとロールを設定する
        SecurityContext securityContext = new SecurityContext() {

            @Override
            public Principal getUserPrincipal() {
                return new CallerPrincipal("ユーザー名");
            }

            @Override
            public boolean isUserInRole(final String role) {
                return roles.contains(role);
            }

            @Override
            public boolean isSecure() {
                return true;
            }

            @Override
            public String getAuthenticationScheme() {
                return "BASIC";
            }

        requestContext.setSecurityContext(securityContext);
    }
```
### 参考
* [アノテーションでJAX-RSリソースへのアクセスを制限する](https://qiita.com/sengoku/items/742c09b68d155988a10f)
*[Jersey REST API Security Example](https://howtodoinjava.com/jersey/jersey-rest-security/)

## 認可の実装
### 方式
* JavaEEのセキュリティアノテーションを利用する

### 実装手順
1. web.xmlに、セキュリティアノテーションを利用できるようにするための設定をする
1. 認可を行うクラス／メソッドにセキュリティアノテーションを付ける
```xml
<!-- RESTで認可処理を行う場合、必要 -->
<context-param>
    <param-name>resteasy.role.based.security</param-name>
    <param-value>true</param-value>
</context-param>
```
```java
@Path("ping")
@RolesAllowed({"admin", "user"})
public class PingPongResource {

	/**
	 * 以下URLで実行される
	 * http://localhost:8080/sample-webapp-jsf/webresources/ping
	 * @return
	 */
	@GET
        @RolesAllowed("admin")
	public String pong() {
		return "Pong";
	}
}
```
### 参考
* [stack overflow](https://ja.stackoverflow.com/questions/20174/javax-annotation-security-rolesallowed%E3%82%A2%E3%83%8E%E3%83%86%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
* [JBoss Community Archive](https://developer.jboss.org/thread/248877) 
