# 概要
* JavaEEが用意している、アクセス制限（認証・認可）をするための機能
* web.xmlを使い設定する
※～JavaEE7は、RealmはAPサーバで管理する
※JavaEE8のSecurity APIでJavaソース上でRealmを定義できるようになり、RealmをAPサーバで管理しなくても良くなった

# 用語
* Principal：認証できたユーザー情報を保持しているオブジェクト。認証できていないとNULL
* Role：ユーザーの権限。Groupと呼ばれることもある（e.g. システム管理者、参照者など）
* Realm：ユーザー情報と権限を管理しているデータソース（e.e. LDAP, DB, プロパティファイルなど）

# PrincipalとRole
web.xmlで行う

## security-constraint
### web-resource-collection
アクセス制限対象のWebページを決める
※ログインページ以外を設定する

### auth-constraint
アクセスを許可する権限を決める

### user-data-constraint
許可する通信のセキュリティの度合いを決める
* NONE：どれでもOK
* INTEGRAL：改竄できない通信ならOK
* CONFIDENTIAL：暗号化されている通信ならOK

## login-config
どの認証をするか決める（e.g. Basic認証／フォーム認証など）

## security-role
セキュリティ対象の権限を決める

### 例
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

# 補足：JBoss（WildFly）でのRealm設定
## 2種類のセキュリティ
### Elytron
主流の方法（メリットはまだ調べてない）

[Configure an Elytron JDBC Realm on WildFly](http://www.mastertheboss.com/jboss-server/jboss-security/configure-an-elytron-jdbc-realm-on-wildfly-11)

### Legacy
従来の方法

[JBoss Community Archive](https://developer.jboss.org/thread/239020)

### 参考
[TECHSCORE](https://www.techscore.com/tech/Java/JavaEE/Servlet/10/)
[Hishidama](https://www.ne.jp/asahi/hishidama/home/tech/java/j2ee/web_xml.html)

## APサーバで設定したRealmとWebアプリの紐づけ
jboss-web.xmlで行う

例
```xml
<?xml version="1.0" encoding="UTF-8"?>
<jboss-web xmlns="http://www.jboss.com/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.jboss.com/xml/ns/javaee http://www.jboss.org/schema/jbossas/jboss-web_8_0.xsd"
    version="8.0">

    <security-domain>jaspitest</security-domain>
</jboss-web>

```
