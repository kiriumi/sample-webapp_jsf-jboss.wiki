# 目的
* JavaEEが用意している、認証認可の機能
* web.xmlを使い設定する
※～JavaEE7は、RealmはAPサーバで管理する
※JavaEE8のSecurity APIでJavaソース上でRealmを定義できるようになり、RealmをAPサーバで管理しなくても良くなった

# 用語
* Principal：認証できたユーザー情報を保持しているオブジェクト。認証できていないとNULL
* Role：ユーザーの権限（e.g. システム管理者、参照者など）
* Realm：ユーザー情報と権限を管理しているデータソース（e.e. LDAP, DB, プロパティファイルなど）

security-constraint

login-config

security-role

```xml
<security-constraint>
    <web-resource-collection>
        <web-resource-name>Sample Pages</web-resource-name>
        <url-pattern>/application/*</url-pattern>
        <!-- <http-method>GET</http-method> 記述していない場合、全てのHTTPメソッドが対象になる -->
    </web-resource-collection>

    <auth-constraint>
        <role-name>*</role-name>
    </auth-constraint>

    <!-- <user-data-constraint> -->
    <!-- <transport-guarantee>CONFIDENTIAL</transport-guarantee> -->
    <!-- </user-data-constraint> -->
</security-constraint>

<login-config>
    <auth-method>FORM</auth-method>
    <realm-name>Sample Realm</realm-name>
    <form-login-config>
        <form-login-page>/login.xhtml</form-login-page>
        <form-error-page>/error.xhtml</form-error-page>
    </form-login-config>
</login-config>

<security-role>
    <role-name>*</role-name>
</security-role>
```
### 参考
[TECHSCORE](https://www.techscore.com/tech/Java/JavaEE/Servlet/10/)

