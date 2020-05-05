# 概要
* Java内で様々ある認証情報取得方法を統一して扱うことのできる仕組み
※

# Authentication Mechanism
* どの認証を使うか決める（窓口をどれにするか）
e.g. Basic認証／フォーム認証／カスタムフォーム認証など

# Identity Store
* どのようにして認証するか決める
e.g. LDAP／DB／SSOなど

# SecurityContext
* Identity Storeで設定した認証・認可情報（PrincipalやRole）を保持しているオブジェクト
* コレを使い、認証・認可情報を取得する

### ※注意
* web.xmlでロールに正規表現を使うと、SecurityContexだとロールを判断してくれない
* Requestだと正規表現で、正常に判断してくれる

### 参考
* [Java EE Security APIが街にやってきた！](https://qiita.com/koduki/items/9fc33775f4684bfc3d35)
* [サンプル](https://github.com/rieckpil/blog-tutorials/tree/master/jsf-simple-login-with-java-ee-security-api)
* [サンプル](https://github.com/hantsy/javaee8-by-example-gitbook/blob/master/security-auth.md)
* [glassfish](https://github.com/eclipse-ee4j/soteria/blob/master/impl/src/main/java/org/glassfish/soteria/mechanisms/CustomFormAuthenticationMechanism.java)